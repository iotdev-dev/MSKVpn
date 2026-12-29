[Русский](ucg.md) · **English** · [MSKVpn](../README.en.md) · [All clients](clients.en.md) · [Changelog](../CHANGELOG.en.md)

<a id="downloads"></a>

# MSKVpn on UCG Fiber and UCG Ultra

**UCG WAN 1.2.8** adds a WAN in UniFi. After setup you decide which devices use it. If you have an invitation you can skip installing a server. The wizard prompts are in Russian.

| Gateway state | Instructions | Download | Final response |
| --- | --- | --- | --- |
| No client yet | [Install from scratch](#p2) | [Install-RU](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Install-RU.zip) | `OK` |
| 1.2.4 · `confirmed` | [Upgrade without a QR code](#p6) | [Upgrade-from-1.2.4-RU](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip) | `CONFIRM` |
| 1.2.8 · `confirmed` | [Check the connection](#p5) | None | — |
| Lost the connection or unsure | [Check status](#p7) | Wait | — |

[Full PDF guide](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-1.2.8-EN.pdf) · [SHA-256](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/SHA256SUMS.txt)

<a id="p1"></a>
<a id="p2"></a>

## First installation

[Three-page quick start](MSKVpn-UCG-1.2.8-Quickstart-EN.pdf) · [Copyable commands](Commands-EN.txt)

Open UniFi in a browser and MSKTerm side by side. Run Windows commands on your PC and gateway commands in the SSH terminal. You need a working primary WAN and someone who can issue a QR invitation.

> [!WARNING]
> **Keep one physical port empty**
>
> Reserve a free port without a cable or SFP module for as long as the client runs. Keep the ISP uplink, your LAN and the connection used to manage the gateway on other ports.

**Models** · UCG Fiber and UCG Ultra with board A678. On Fiber the port must have had no link since boot. Keep `10.203.241.0/30` free. The controller needs a reachable public IPv4. Its address comes from the invitation.

### 1. Verify the ZIP on your PC

[Download MSKVpn-UCG-WAN-1.2.8-Install-RU.zip](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Install-RU.zip)

Open the download folder in File Explorer. Type `cmd` in the address bar and press `Enter`.

**Windows PC   /   first installation**

~~~bat
certutil -hashfile "MSKVpn-UCG-WAN-1.2.8-Install-RU.zip" SHA256
~~~

**SHA-256**

~~~text
89af7e4f5dca197ddaa9d5206e4e118b99854e619587774d73da405555c12c97
~~~

Stop if the digest differs. Extract the verified ZIP on your computer. The Russian Установка.pdf and Команды.txt stay on your computer. Use the English quick start above if needed.

### 2. Back up UniFi and connect to the gateway

Download an offline backup from Settings → Control Plane → Backups. Enable console SSH under Settings → Control Plane → Console. Keep SSH off the public internet.

#### Find the gateway and open SSH

**Windows PC   /   find Default Gateway on your active network**

~~~bat
ipconfig
~~~

In MSKTerm enter the gateway LAN IPv4, the console SSH port and the username root. Check the host key fingerprint with your administrator. Use your console SSH password or configured SSH key. Open Terminal and Files. An interactive SSH session plus SCP also works.

**Gateway   /   check disk space**

~~~sh
df -h /data
~~~

> **Before continuing**
>
> Allow at least 68 MiB free in /data. The subnet `10.203.241.0/30` must be unused and your primary WAN online. On Fiber, use a port that has had no link since boot.

<a id="p3"></a>

### 3. Upload two files and start the wizard

**Gateway   /   root**

~~~sh
mkdir -m 700 /tmp/mskvpn-setup
~~~

No output means the directory was created. If it already exists, stop and check the previous operation.

#### MSKTerm • Files tab

Open `/tmp/mskvpn-setup` on the gateway in MSKTerm. Upload only `mskvpn.run` and `setup.sh` from Install-RU. Keep both filenames unchanged. Return to Terminal.

**Gateway   /   start the wizard**

~~~sh
cd /tmp/mskvpn-setup && bash ./setup.sh
~~~

### 4. Create the MSKVpn connection in UniFi

| Message | Next step |
| --- | --- |
| «Предлагается свободный порт…» | Record the physical port number. Add a connection using the settings below. |
| MSKVpn · WAN… · порт… | Check the settings, then go to step 5. Skip the new WAN setup below. |
| «Нет свободного…» or an error | Stop. Keep the existing ISP and management connections intact. |

#### UniFi Network → Settings → Internet

Add a connection on the proposed port. For example, «порт 4 (eth3)» means physical jack 4. The WAN number can be different.

| New connection | Value |
| --- | --- |
| Name | MSKVpn   •   case sensitive, one connection only |
| Role | Failover or Backup. Exclude this WAN from active load balancing. |
| IPv4   /   SLA   /   VLAN | DHCP   /   Auto   /   VLAN off |

Save and wait for UniFi to apply the change. Press `Enter` at «Сохраните подключение в UniFi». Disconnected is expected before activation. Leave the primary WAN unchanged.

<a id="p4"></a>

### 5. Check the port and upload the QR code

- **UCG Fiber   /   UCGF** — The wizard asks for the QR after checking the port. Skip `TEST` on Fiber.

- **UCG Ultra   /   UDRULT, A678 board** — When prompted, type `TEST` and press `Enter`. The wizard checks DHCP without a QR code and restores the port. Wait for «Откат и повторная проверка прошли успешно». Stop if the test or rollback fails.

#### When the wizard requests the file

If your gateway QR code is still valid, use that PNG. Otherwise ask your administrator for one or open Subscriptions → Issue QR on the controller. Use a separate subscription for this gateway.

Name your copy `invite.png`. Use a PNG of at most 384 KiB. Upload it through the file pane to the path below and check for a duplicate .png extension. Return to the terminal and press `Enter`.

**Path on the gateway   /   file location**

`/tmp/mskvpn-setup/invite.png`

### 6. Confirm setup at the gateway terminal

| Prompt | How to respond |
| --- | --- |
| «Для установки введите…» | Type `INSTALL` and press `Enter`. This enables the service and autostart and may consume the QR code. |
| «MSKVpn ещё запускается…» | Press `Enter` once each time this prompt appears. To cancel at this prompt, type `q` and press `Enter`. |
| «Для сохранения введите…» | Check the exit and connection. Type `OK` and press `Enter` to commit the installation. |

> [!WARNING]
> **A blank `Enter` at the final prompt cancels installation**
>
> After `INSTALL`, you have up to 16 seconds per prompt. Follow the displayed countdown. If you miss it or lose SSH, [check the gateway status](#p7).

<a id="p5"></a>

### 7. Verify the VPN connection

Run one command at a time. The `wan2` path is the same for every WAN number. If either check fails, [check the installation](#p7) before adding a policy.

**Gateway   /   use the wan2 path for both WAN2 and WAN3**

~~~sh
/data/mskvpn-wan2/mskvpn.run status
~~~

~~~sh
/data/mskvpn-wan2/mskvpn.run verify
~~~

| Command | Success indicators |
| --- | --- |
| status | `1.2.8-ucg-wan`, the chosen WAN, `confirmed`, `enabled` and `ActiveState=active`. |
| verify | Online, `native SLA healthy` and an `exit=` line. Record the external IPv4 after `exit=`. |

In UniFi, check that MSKVpn is Online and that the original uplink is still primary. Stop on any error. Only create a policy after a successful check.

### 8. Route one device through the VPN

Join Wi-Fi on this gateway. Disable mobile data and other VPNs. Visit the address below and record the `ip=` line. Cloudflare sees the outgoing IP. The verify command uses the same service.

**Phone browser** · <https://1.1.1.1/cdn-cgi/trace>

#### UniFi Network • add a rule for the phone

Settings → Policy Table → Create New Policy → Route → Policy-Based. If your menus differ, look for Policy-Based Routing. Name the rule “Phone via MSKVpn”.

| Policy field | Selection |
| --- | --- |
| Source / Destination | Device / Network → select just this phone. Set destination to Any. |
| Interface / VPN Tunnel | Select the WAN named MSKVpn. |
| Kill Switch | On blocks matching traffic if the WAN fails. Off allows a fallback to another connection. |

Reload the address in a private tab. Compare `ip=` with `exit=` and your phone’s original IPv4. A changed address matching `exit=` confirms success. If both addresses were identical to start with, the test is inconclusive. This tests IPv4 only. Use the gateway’s DNS for site rules.

### 9. Remove temporary files

After verification remove only your `setup.sh`, `mskvpn.run` and `invite.png` from `/tmp/mskvpn-setup`, then the empty folder. Keep `/data/mskvpn-wan2`. Turn off SSH if you enabled it for setup.

**Done.** If the phone uses the intended exit, stop here.

---

<a id="p6"></a>

## Direct upgrade from 1.2.4 to 1.2.8

Use only the upgrade ZIP. The WAN assignment and subscription are preserved. **No QR or `setup.sh` is needed.** Expect a brief VPN outage. Use a separate local connection.

Back up UniFi under **Settings → Control Plane → Backups**. From another port on your LAN, open an SSH session as `root` to the gateway’s local IPv4. Verify the host key. Leave the reserved WAN port empty. Keep SSH off the internet.

### 1. On your computer, verify and extract the upgrade ZIP

[Download MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip)

**Windows   /   open cmd in the ZIP folder**

~~~bat
certutil -hashfile "MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip" SHA256
~~~

**SHA-256**

~~~text
697d32796987b6d4116b2fc2934f2d1e1e750ef41d714ba24b1133322741bbb9
~~~

Compare all 64 characters. Extract the ZIP on your PC only if the digest matches.

### 2. Check the gateway before upgrading

**Gateway   /   client status and file exchange support**

~~~sh
cd /data/mskvpn-wan2 && ./mskvpn.run status && ./mskvpn.run verify
~~~

~~~sh
df -h /data
~~~

~~~sh
mv --help | grep -F -- '--exchange'
~~~

Require `1.2.4-ucg-wan`, `confirmed`, `ActiveState=active`, WAN Online and a healthy SLA. Stop unless you see `--exchange` and at least 68 MiB free on /data.

### 3. Use a fresh directory and start the wizard

**Gateway   /   if the directory exists, stop and check the previous operation**

~~~sh
mkdir -m 700 /tmp/mskvpn-setup
~~~

Open Files in MSKTerm. Upload only `mskvpn.run` and `upgrade.sh` from the upgrade ZIP to `/tmp/mskvpn-setup`. Switch back to Terminal.

**Gateway   /   read step 4 before you start**

~~~sh
cd /tmp/mskvpn-setup && bash ./upgrade.sh
~~~

### 4. Type `CONFIRM` within 30 seconds of the prompt

> [!WARNING]
> Wait for the exit check. If WAN is online, SLA is healthy and SSH still works, type `CONFIRM` and press `Enter`. Without confirmation, the previous version and profile are restored. If SSH drops, wait for recovery. Do not run the wizard again.

### 5. Open a new SSH session and check again

**Gateway   /   final check**

~~~sh
cd /data/mskvpn-wan2 && ./mskvpn.run status && ./mskvpn.run verify
~~~

Expect `1.2.8-ucg-wan`, `confirmed` and a healthy WAN. After rollback, verify 1.2.4. After checking, remove your `upgrade.sh` and `mskvpn.run` from the temporary directory, then the empty directory.

---

<a id="p7"></a>

## If something goes wrong

Restore local SSH access first. Check the state of the previous operation before starting another one.

#### Check the installation state

**Interrupted first installation only   /   if the temporary package is executable**

~~~sh
/tmp/mskvpn-setup/mskvpn.run status
~~~

**If installed   /   check the version on the gateway**

~~~sh
/data/mskvpn-wan2/mskvpn.run status
~~~

| Result | Action |
| --- | --- |
| `confirmed` | Run verify from [step 7](#p5). Expect 1.2.8 after the upgrade. If 1.2.4 has returned, check that it works. |
| `pending=…` | Without a signal from the wizard, rollback starts after about 32 seconds. Allow extra time for recovery and check the status again. |
| `not installed` | Check the physical port and primary WAN. If you entered `INSTALL`, you may need a new QR code. |
| `incomplete` or error | Stop and collect the service log for your administrator. Leave the port and working directory intact. |

**Gateway   /   recent service events**

~~~sh
journalctl -u mskvpn-wan2 -n 50 --no-pager
~~~

#### Return the phone to its original route

Disable only the new rule in Policy Table and check the phone’s IPv4 again. The client stays installed. Rolling back a first installation leaves the WAN entry you created in UniFi.

#### Clean up after the result is confirmed

In `/tmp/mskvpn-setup` remove only your temporary files, including `invite.png` if it remains. Remove the directory when empty. Keep `/data/mskvpn-wan2`. Never share the QR code, profile or unredacted logs. Turn SSH off if you enabled it just for this procedure.

## Compatibility and test coverage

#### Gateways tested with 1.2.4

| Model | UniFi OS | Network | Test setup |
| --- | --- | --- | --- |
| UCG Fiber | 6.0.19 | 11.1.65 | WAN2 |
| UCG Ultra · A678 | 6.0.19 | 11.1.65 | WAN3 |

WAN, SLA and HTTPS were checked on these gateways with 1.2.4. UniFi assigns the WAN number. Initial setup, the 1.2.4 → 1.2.8 upgrade and rollback were tested in the lab. The direct upgrade was not tested on physical gateways. Reboots and firmware changes were outside the tests.

> **Where the controller address comes from**
>
> UCG WAN reads the address from the invitation and subscription. DNS SRV is supported. The controller needs a reachable public IPv4 address. Private or IPv6-only endpoints are unsupported.

**Ubiquiti documentation** · [SSH](https://help.ui.com/hc/en-us/articles/204909374-Connecting-to-UniFi-with-Debug-Tools-SSH) · [Backups](https://help.ui.com/hc/en-us/articles/360008976393-Backups-and-Migration-in-UniFi) · [WAN / SLA](https://help.ui.com/hc/en-us/articles/360052548713-WAN-Failover-Load-Balancing-and-Port-Remapping-on-UniFi-Gateways) · [Policy-Based Routing](https://help.ui.com/hc/en-us/articles/12566175125783-UniFi-Gateway-Policy-Based-Routing)

[↑ Downloads](#downloads) · [Linux Console](console.en.md) · [Components and licenses](client-components.en.md)
