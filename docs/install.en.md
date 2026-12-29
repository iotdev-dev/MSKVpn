[MSKVpn](../README.en.md) / [Documentation](README.en.md) / Server installation · [Русский](install.md) | **English**

# Install MSKVpn Server 2.0.75

This guide takes you from the first SSH session on a fresh Linux VPS to a working connection on your phone or computer. You need a server with IPv4. You can add a domain later. Already running the standard edition of 2.0.74? Go straight to [Upgrade](#upgrade).

[Preparation](#preparation) · [Download](#download) · [Installation](#installation) · [Setup prompts](#setup-prompts) · [First sign-in](#first-sign-in) · [Verification](#verification) · [Troubleshooting](#troubleshooting) · [Upgrade](#upgrade)

| How to access the console | What to prepare | What to tell the wizard |
| --- | --- | --- |
| SSH tunnel, no domain | Working SSH access | Press **Enter** at the domain prompt |
| HTTPS with a domain | A hostname, DNS records and public access to TCP ports 80 and 443 | Enter your domain, optionally supply an email address and confirm certificate issuance |

> [!IMPORTANT]
> Use a dedicated server. The gateway enables IPv4 forwarding and configures inbound nftables rules. Other services may become unreachable from the internet. Open your provider’s recovery console before starting. Keep your current SSH session open until you have verified access in a second window.

The language prompt comes from the 2.0.73 setup wizard. The other eight terminal screenshots show **2.0.72** in Russian, replayed from test installations on Debian 12 x86‑64 with a local package mirror. The password and private console path are hidden. **2.0.75 begins with a language prompt.** Use the commands and checksum in this guide. The version, message language and APT output may differ from the screenshots.

**Replace `192.0.2.10`, `vpn.example.com`, `gw.example.com` and `admin` with your own values.**

## Preparation

### 1. Connect to your server

**On your computer**, open PowerShell or a terminal. Use your SSH username, external SSH port and server address.

~~~sh
ssh -p 22 admin@192.0.2.10
~~~

Run the following commands **on the server** until the guide says to switch back to your computer. Use an account with `sudo` privileges. If you are already logged in as `root` and `sudo` is unavailable, omit `sudo`. The text up to and including `#` in the screenshots is the shell prompt.

### 2. Check the operating system and ports

The server supports Debian 12 and 13 and Ubuntu 24.04 on x86‑64 and ARM64. It needs systemd, OpenSSH, TUN, nftables support and access to the operating system’s package repositories. On a minimal image without `ip` or `ss`, install `iproute2` first.

~~~sh
grep '^PRETTY_NAME=' /etc/os-release
uname -m
ps -p 1 -o comm=
test -c /dev/net/tun && echo "TUN OK"
ip -4 route get 1.1.1.1
sudo ss -H -ltnp | grep -E 'sshd|:9080 |:9081 '
~~~

[![Debian 12, x86_64, systemd, TUN device, IPv4 route and a single SSH port](install-preflight.png)](install-preflight.png)

Look for `x86_64` or `aarch64`, `systemd` and `TUN OK`. Find the address after `src` in the route output. If the VPS is behind NAT and shows an internal address, look up its public IPv4 address for step 5.

The example shows SSH listening on port 22 over both IPv4 and IPv6. This counts as **one** port. If `sshd` is missing from the output, run `systemctl status ssh.socket ssh.service --no-pager`. Setup supports socket activation. If SSH listens on multiple port numbers or uses port 80 or 443, resolve the conflict before installing.

| Default port | Purpose | What to do |
| --- | --- | --- |
| Actual SSH port, TCP | Administration and console tunnel | Allow access from your own addresses. Port 22 is an example |
| 51821/UDP | QR activation | Allow incoming traffic from devices you want to enroll |
| 51820/UDP | VPN connection after activation | Allow incoming traffic from VPN clients |
| 80/TCP | Domain validation | Allow public access for certificate issuance and renewal |
| 443/TCP | HTTPS console and website | Allow incoming traffic for public HTTPS |
| 9080 and 9081/TCP | Local console and internal service | Leave both ports free on the server and keep them private |

Check your provider’s firewall. Behind NAT, forward the required ports to the VPS, including **both UDP ports**. If you only use the console over SSH and do not host a public website, you can restrict external access to ports 80 and 443 at the provider.

### 3. Prepare DNS for HTTPS if needed

Create an **A** record for the console hostname pointing to the server’s public IPv4 address. All A records for this name must point to the expected address. Keep an **AAAA** record only if its IPv6 address is assigned to the server. A DNS proxy that returns its own address will cause validation to fail.

Check the records at your DNS provider or run the following commands. If `dig` is missing, run `sudo apt-get update && sudo apt-get install -y dnsutils` first.

~~~sh
dig +short A vpn.example.com
dig +short AAAA vpn.example.com
sudo ss -H -ltnp 'sport = :80 or sport = :443'
~~~

Check the addresses and the processes listening on the web ports. If another application uses port 80 or 443, or a separate nginx configuration already serves the domain, choose a different server or start with local console access.

## Download

### 4. Download the installer and verify its integrity

Open [release v2.0.75](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.75) or download the [standard installer](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-Server-2.0.75.run) and [SHA-256 list](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/SHA256SUMS.txt) directly on the server. One installer covers both architectures. You can skip GitHub’s automatic **Source code** archives.

If `curl` is missing, run `sudo apt-get update && sudo apt-get install -y curl ca-certificates`. Use a separate directory for this release.

~~~sh
mkdir -p ~/mskvpn/2.0.75
cd ~/mskvpn/2.0.75
base=https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75
curl -fL --retry 3 -o MSKVpn-Server-2.0.75.run "$base/MSKVpn-Server-2.0.75.run"
curl -fL --retry 3 -o SHA256SUMS.txt "$base/SHA256SUMS.txt"
LC_ALL=C sha256sum -c --ignore-missing SHA256SUMS.txt
~~~

**Stop** if either download fails or you do not see `MSKVpn-Server-2.0.75.run: OK`. The `--ignore-missing` option skips client packages you did not download. The expected SHA-256 for the server installer is

~~~text
3147f0eb6c294cc9cedc6365644ed05df49c95fdc22c2c3ef0ecb910876674be
~~~

The checksum file published with the release can detect download errors. To verify the file independently, compare the output of `sha256sum MSKVpn-Server-2.0.75.run` with a checksum obtained through a trusted channel. Then check the embedded archive.

~~~sh
sh ./MSKVpn-Server-2.0.75.run --check
~~~

[![Checksum and package verification in the terminal](install-verify.png)](install-verify.png)

`--check` runs the file’s shell wrapper and verifies the archive without installing anything. It skips the language prompt. Look for “Package verified. Setup did not run.” or “Пакет проверен. Установка не запускалась.” Stop if the check fails.

For the server alone, you can also download the separate [MSKVpn-Server-2.0.75.run.sha256](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-Server-2.0.75.run.sha256) into the same directory and check the download with `sha256sum -c MSKVpn-Server-2.0.75.run.sha256`.

## Installation

### 5. Choose one command

Use an interactive SSH session. Avoid redirecting input or output to a file or pipe. Setup skips prompts without a terminal. Running the installer through `sh` requires no `chmod +x`.

**Server with its own public IPv4 address.** If `src` from step 2 is correct, run the standard command.

~~~sh
sudo sh ./MSKVpn-Server-2.0.75.run
~~~

**Server behind NAT.** Supply the external IPv4 address so that setup can check DNS against the address clients see.

~~~sh
sudo env MSKVPN_PUBLIC_IPV4=192.0.2.10 sh ./MSKVpn-Server-2.0.75.run
~~~

**Separate VPN hostname.** Use this command if devices should connect to a different hostname.

~~~sh
sudo env MSKVPN_ENDPOINT_HOST=gw.example.com sh ./MSKVpn-Server-2.0.75.run
~~~

This hostname applies to both VPN endpoints. HTTPS must be enabled separately. Behind NAT, put both variables after `env` in a single command. The optional `MSKVPN_SSH_PORT=2222` checks the actual listening port on the server. It leaves the OpenSSH configuration unchanged.

**Select the installer language first.** Before verifying the package, an interactive 2.0.75 installation displays the following menu. The language in parentheses depends on the server locale.

[![Server 2.0.73 installer language prompt](install-language.png)](install-language.png)

Type **2** for English or **1** for Russian and press **Enter**. Pressing **Enter** alone selects Russian for a Russian locale and English for other locales. The console and client apps have independent language settings.

To skip just the language prompt, start your chosen command with `sudo env MSKVPN_LANG=en` or `sudo env MSKVPN_LANG=ru` before `sh`. Include any additional variables after `env` in the same command. Run setup only once. The separate setting `MSKVPN_NONINTERACTIVE=1` disables **all** setup prompts.

[![Package verification and APT package list update](install-start.png)](install-start.png)

Setup detects the architecture, unpacks the archive and runs APT. Dependencies include nftables, nginx, Certbot, Fail2ban and SQLite. Wait for the line showing the version, IPv4 address and SSH port. If the address is incorrect, stop before answering the domain question and review your network settings.

## Setup prompts

### 6. Choose how to reach the console

[![Detected IPv4 address and SSH port followed by the domain prompt](install-local.png)](install-local.png)

**SSH tunnel.** At `HTTPS and VPN domain (Enter for local console only)`, leave the field blank and press **Enter**. Setup continues immediately. Only the console is restricted to local access. Devices can still connect to the VPN over the UDP ports.

**HTTPS.** If you prepared DNS in step 3, answer the following three questions.

| Terminal prompt | What to enter |
| --- | --- |
| HTTPS and VPN domain | Enter just the hostname, such as `vpn.example.com`, without `https://`, a port or a path. Wait for the `DNS` line and check the IP address. |
| Let's Encrypt email | Enter an email address or press **Enter** to skip. |
| Accept the Let's Encrypt terms, issue a certificate and enable HTTPS? | Read the [terms](https://letsencrypt.org/repository/). If you agree, type `y`, `yes` or `да` and press **Enter**. A blank answer declines. |

[![DNS check, optional email and certificate consent prompt](install-domain.png)](install-domain.png)

The test server resolved `vpn.example.com` locally. The screenshot stops at the consent prompt. No certificate was requested for the example domain.

If you decline or see `HTTPS setup failed`, wait for the final URL and sign in over SSH. You can enable HTTPS later under **Site and DNS → HTTPS certificate**. Check the VPN addresses separately. Once DNS passes and you consent, the wizard uses the domain for VPN connections even if Certbot subsequently fails. Without an approved domain it uses IPv4. An explicit `MSKVPN_ENDPOINT_HOST` takes precedence.

### 7. Save the password and full URL

Setup creates the configuration and keys, configures Fail2ban and starts the services. The application is in `/opt/awg-fleet`, the configuration in `/etc/awg-fleet/config.json` and the data in `/var/lib/awg-fleet`.

> [!WARNING]
> The **Initial administrator password** appears only once, before the console starts. Save it immediately in a password manager. Keep the terminal output private.

If you requested a certificate, wait for nginx verification. Copy the **full console URL, including its individual path**. For local access, save the `ssh -N -L …` command as well. The screenshot shows an installation without a domain.

[![Initial password, two services starting, geo database status, SSH command and console URL](install-finish.png)](install-finish.png)

`[скрыт]` and `[скрыто]` mark information hidden in the screenshot. Your terminal will show the password and path. You can open the console while it reports `Geo databases · 0/6 · background update in progress`.

## First sign-in

### 8. Open the console on your computer

Use the last lines of setup to choose the appropriate method. In the console header, you can select **English**, **Русский** or **Automatic** even before signing in. Automatic mode follows the browser language. The selection is saved in that browser. Save any edits before changing the language, as the page reloads.

**If you see “MSKVpn console · https://…”.** Open the full link in a browser on your computer. Verify the hostname and certificate. If the website opens instead, check that you copied the path after the domain. If the browser reports a certificate error, check DNS and HTTPS configuration before entering your password.

**If you see “Local console · http://127.0.0.1:9080/…”.** Open a second PowerShell or terminal window on your computer. Use the SSH username, address and external port from step 1. Setup suggests `root`. The example below uses `admin`. With `ExitOnForwardFailure=yes`, SSH exits if it cannot bind the local port.

~~~sh
ssh -N -o ExitOnForwardFailure=yes -L 9080:127.0.0.1:9080 -p 22 admin@192.0.2.10
~~~

1. Authenticate with SSH as usual. The window may stay blank after sign-in. The `-N` option keeps the tunnel open without starting a remote shell.
2. Leave this window open. On **the same computer**, paste the full URL from the “Local console” line into your browser, including the path after `9080/`.
3. On **Console sign-in**, enter the **Administrator password** from step 7 and select **Sign in**. SSH and the console use separate credentials.
4. Keep the tunnel open through step 10. When finished, press **Ctrl+C** in the tunnel window. The services and VPN stay active. Repeat the command next time you need console access.

If port 9080 is busy on your computer, check for an existing tunnel to this server. Free the port or use another computer. The console checks the requested host and port. Replacing `127.0.0.1` with `localhost` or changing the port in the URL can cause a 404 error.

## Verification

### 9. Verify the services and version

Return to the first SSH window. Run these commands one at a time **on the server**.

~~~sh
sudo systemctl is-active awg-fleet mskvpn-console
sudo /opt/awg-fleet/mskvpn-server version
sudo env MSKVPN_LANG=en /opt/awg-fleet/mskvpn-server install-finish
~~~

[![Both services active, 2.0.72 example and console access details shown again](install-check.png)](install-check.png)

- Two `active` lines mean the gateway and console are running. The next command should return `2.0.75`.
- `install-finish` checks the console again and shows its URL. It does not display the password again. If the SSH command contains `SERVER_IP`, substitute the address from step 1 and verify the username and port.
- In **Routes → Geo databases**, check the six GeoIP and GeoSite files. The counter can show `0/6` while the background update runs. If you see “download failed”, check DNS resolution, system time and outbound HTTPS access. Wait for the listed retry time.

**HTTPS after setup.** On a fresh installation, the public website shows an under-construction page. Replace the placeholders in **Site and DNS** before publishing your content. The contact form and public email address start disabled. With the VPN connected, check that the configured website domain opens over HTTPS. Use your saved console URL and administrator credentials to sign in.

### 10. Connect your first device

1. In **Overview**, check that the controller is **Running**. Open **Site and DNS → Host and ports**. Confirm the external address and both ports against the provider’s settings. Defaults are **51821/UDP** for activation and **51820/UDP** for the subscription connection.
2. Open **Subscriptions → Issue QR**. Enter `demo-phone`, set the access period in Moscow time, a quota in GiB and a QR validity period, for example 10 minutes. Select **Create QR**.
3. Install the [client](clients.en.md). On Android select **QR activation → Scan QR code**. On Windows or Linux save the original image and click **Select PNG or JSON**. Each invitation is for one device.
4. Select **Connect VPN** and open a website on that device. Find `demo-phone` in **Subscriptions**. Check that it is **Online** and its traffic counter increases. **Active** alone means the subscription permits access.

[See the host and port settings](edge.en.png) · [Configure subscriptions and verify routing](guide.en.md)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Download, SHA-256 or `--check` failure | Stop. Confirm that the `.run` file and `SHA256SUMS.txt` are from the same release. Repeat step 4 in an empty directory. |
| No `TUN OK` or an nftables error | Check that the provider allows TUN and network rules. Use a full virtual machine if the container has restricted privileges. |
| No SSH port detected | Compare `sudo ss -ltnp` with `systemctl status ssh.socket ssh.service --no-pager`. The server must use a single SSH port number. Behind NAT, the external port can differ. |
| APT failed to install dependencies | Run `sudo apt-get update`. Check DNS, mirror access and free space with `df -h /`. If APT is busy, wait for the other operation to finish. |
| No language menu | Check `tty`. An explicit `MSKVPN_LANG=ru` or `MSKVPN_LANG=en` skips the menu. So do `--check` and `MSKVPN_NONINTERACTIVE=1`. |
| No domain prompt | Check `tty` and whether `/etc/awg-fleet/config.json` exists. Setup skips the initial configuration prompts without a terminal or on an existing installation. Keep the configuration file. Follow step 9. |
| HTTPS setup failed | Check A and AAAA records, inbound TCP ports 80 and 443, the nginx configuration and `sudo nginx -t`. Sign in over SSH and open **Site and DNS**. |
| Local console will not open | Confirm that the tunnel is running on the computer with the browser and that the URL includes the full path. Check `mskvpn-console` and port 9080 on the server. |
| QR scans but activation never finishes | Check the QR expiry time, activation hostname and inbound 51821/UDP. Issue a fresh invitation if the QR code has expired. |
| Activation succeeded but the device is offline | Check the subscription hostname, inbound 51820/UDP and the gateway status. If you changed either port, use the values in **Site and DNS**. |

If either service fails, check its status and recent messages on the server.

~~~sh
sudo systemctl --no-pager --full status awg-fleet mskvpn-console
sudo journalctl -u awg-fleet -u mskvpn-console -n 60 --no-pager
~~~

Before filing an [issue](https://github.com/iotdev-dev/MSKVpn/issues), remove passwords, keys, QR codes, addresses and the console path. Include only the lines that relate to the error.

## Upgrade

Use only the Standard installer on a Standard installation. If you lose contact, check the update status before trying again.

Schedule downtime to upgrade the standard edition **from 2.0.74 to 2.0.75**. Both methods use `MSKVpn-Server-2.0.75.run`. Download it on your computer for the web console method or on the server for SSH. Compare the SHA-256 with the value in [step 4](#download). Make a backup and choose **one** method. Update the controller first, then [publish the client packages](clients.en.md).

### Back up the controller

~~~sh
sudo /opt/awg-fleet/backup-center.sh "/root/mskvpn-backup-$(date +%Y%m%d-%H%M%S).tar.gz"
~~~

The backup utility briefly stops the gateway. If your configuration uses a custom path, pass it as the second argument. Wait for the command to succeed. Store the archive in a secure location off the server. It contains keys, settings and subscription data.

### Using the web console

The screenshots below show a test upgrade in Russian. English labels appear alongside the Russian ones.

1. Open **Обновление сервера → Выбрать пакет** (Server update → Select package). Choose `MSKVpn-Server-2.0.75.run` on your computer. The console checks the package without running the interactive wizard.
2. Click **Загрузить и проверить** (Upload and verify). Check that the server confirms version **2.0.75** and both **Ed25519** and **ML-DSA-65** signatures. If the upload is interrupted, select the same file again.
3. Click **Установить** (Install) and confirm the restart. The update task saves an additional backup in `/var/backups/mskvpn` and continues even if you close the tab.
4. Reopen **Server update** to check the result. If the task stopped and the console offers recovery, click **Продолжить восстановление** (Resume recovery).

| Before confirmation | After the upgrade |
| --- | --- |
| ![Both signatures confirmed](update-2.0.75-ready.png) | ![2.0.75 installed](update-2.0.75-done.png) |

### Using SSH

Download and verify the package on the server as described in [step 4](#download). Run each command from the directory containing the verified installer. Stop if any command fails.

~~~sh
sudo sh ./MSKVpn-Server-2.0.75.run
sudo systemctl restart awg-fleet mskvpn-console
sudo systemctl is-active awg-fleet mskvpn-console
sudo /opt/awg-fleet/mskvpn-server version
~~~

In an interactive terminal, choose your language as in step 5. An existing installation skips the domain prompts. Sign in using your saved console URL and password.

### After the upgrade

Verify that both services return `active` and the server reports version `2.0.75`. The screenshot illustrates the restart check on 2.0.72.

[![Gateway and console restart on 2.0.72 with two active lines](install-restart.png)](install-restart.png)

Test a device that is already enrolled. If you use regional nodes, open **Nodes**. The controller updates enabled nodes that are ready, one at a time. If the queue stops, resolve the reported problem in the node card and click **Retry agent update**.

[Back to top](#install-mskvpn-server-2075) · [Documentation](README.en.md) · [Clients](clients.en.md) · [Administrator guide](guide.en.md)
