[Русский](console.md) · **English** · [MSKVpn](../README.en.md) · [All clients](clients.en.md) · [Changelog](../CHANGELOG.en.md)

# MSKVpn Console for headless Linux

**Install this client to route one Linux host through the VPN.** Manage its connection from a browser on your computer. If you use a graphical Linux desktop, choose [Desktop](clients.en.md#linux). See separate instructions for [UniFi gateways](ucg.en.md) and [MSKVpn servers](install.en.md).

> [!IMPORTANT]
> Use a dedicated Debian or Ubuntu host. Keep a backup way to sign in, such as your hosting provider’s console, in case the route changes. Keep Console off the MSKVpn controller, regional exit nodes and computers with Desktop installed.

**Prepare two terminals and a browser.** In terminal A, sign in to the Linux host over SSH as a user with `sudo` access. Open terminal B on your own computer and leave it at the local prompt. Use the browser on that same computer.

[Install](#package) · [Sign in](#panel) · [Connect](#connect) · [Troubleshoot and upgrade](#maintenance)

<a id="package"></a>

## 1. Install on the Linux host

**Terminal A.** Check the host.

~~~sh
dpkg --print-architecture
ps -p 1 -o comm=
test -c /dev/net/tun && echo 'TUN OK'
command -v curl
~~~

You should see `amd64` or `arm64`, then `systemd`, `TUN OK` and the path to `curl`. If only `curl` is missing, run `sudo apt update && sudo apt install curl ca-certificates`. Stop if any other check fails.

**Terminal A.** Copy the whole block. It selects **Console 0.1.23** for your architecture, downloads it from release 2.0.75 and checks its SHA-256 checksum.

~~~sh
mkdir -p ~/mskvpn-console/0.1.23 && cd ~/mskvpn-console/0.1.23
base=https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75
pkg="mskvpn-console_0.1.23_$(dpkg --print-architecture).deb"
curl -fL --retry 3 -o "$pkg" "$base/$pkg" &&
curl -fL --retry 3 -o SHA256SUMS.txt "$base/SHA256SUMS.txt" &&
LC_ALL=C sha256sum --check --ignore-missing SHA256SUMS.txt
~~~

Continue only if you see `mskvpn-console_0.1.23_amd64.deb: OK` or `mskvpn-console_0.1.23_arm64.deb: OK` for your architecture. Stop if the download fails or the checksum differs.

**Terminal A, same session.** The previous block set `$pkg`. If you opened a new terminal, repeat the download block first.

~~~sh
sudo apt install "./$pkg"
systemctl is-active mskvpn-console
~~~

Look for `active`. If the service failed to start, see [troubleshooting](#maintenance). At this point the management service is running. You still need to connect the VPN.

For manual verification, download the files here — [amd64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-console_0.1.23_amd64.deb) · [arm64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-console_0.1.23_arm64.deb) · [SHA256SUMS.txt](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/SHA256SUMS.txt).

<a id="panel"></a>

## 2. Open the local panel over SSH

**Terminal A.** Display the panel address and the command for the second terminal.

~~~sh
sudo mskvpn-console --address
~~~

**Terminal B on your computer.** Run the command displayed in A. The example below uses the default panel port `17840`. Replace `user@server` with your normal SSH username and host. If you use a custom public SSH port, add `-p 2222` before `user@server`, replacing `2222` with the external port.

~~~sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:17840:127.0.0.1:17840 user@server
~~~

Enter your SSH password if prompted. A blank terminal after sign-in is normal. Keep it open. Resolve any error before continuing. Keep the panel port private.

**Browser on your computer.** Visit <http://127.0.0.1:17840/>. Look for the MSKVpn Console sign-in page. If you changed the panel port, use the address shown in terminal A.

**Terminal A.** Request a single-use code.

~~~sh
sudo mskvpn-console
~~~

**In your browser**, enter the code within five minutes and select **Sign in**. This code opens the host’s local panel. You need a separate invitation for the VPN. Requesting a new code replaces the previous one. Reloading the tab requires a new sign-in, which ends the previous session.

<a id="connect"></a>

## 3. Connect the VPN

1. Ask your administrator for a separate QR code for this Linux host. If you manage the controller, open [Subscriptions → Issue QR](guide.en.md#2-create-a-subscription), fill in the details and select **Create QR → Download QR** to save the PNG on your computer.
2. In the local panel, select **Connection → Select file**, open the PNG and select **Add subscription**. If you received a JSON profile, choose it instead. Skip import if the subscription is already listed.
3. In **Settings**, check that the SSH ports match the ports the host listens on. If you use port forwarding, the external port can differ. Resolve any mismatch before connecting. To change the language, open **Settings → Language**.
4. Select **Connect VPN**. Keep terminal A open and try a fresh SSH session in another terminal. Access the required service from the Linux host and check that the subscription’s traffic counter increases in the controller. Your computer’s browser tests your computer’s route.
5. After checking connectivity, close the tab and press `Ctrl+C` in terminal B to stop the tunnel. The host stays connected to the VPN. To disconnect, repeat [step 2](#panel) and select **Disconnect VPN**.

By default only the management service starts at boot. Enable auto-connect after verifying access. Kill Switch limits direct application access to the physical network.

<a id="maintenance"></a>

## 4. Status and upgrades

| Problem | What to check |
| --- | --- |
| Panel unreachable | Keep B open, check the port shown in A and confirm the service is active. For `Address already in use`, check for an existing tunnel. |
| Code expired or tab reloaded | In A, run `sudo mskvpn-console` again and enter the latest code. |
| SSH unreachable after connecting | Use your backup access to check ports and logs. The panel port and internal SSH ports are configured in `/etc/default/mskvpn-console`. |

**Terminal A.** Check the service and logs. Remove personal details, codes and addresses before sharing a report.

~~~sh
sudo systemctl --no-pager status mskvpn-console
sudo journalctl -u mskvpn-console -n 50 --no-pager
~~~

To upgrade, repeat [step 1](#package) with the new Console package and its matching checksum list. Allow for a service restart. Skip import if your profile is already present. Package removal preserves the profile in `/var/lib/mskvpn-console`. It contains a private key. Keep it readable only by root.
