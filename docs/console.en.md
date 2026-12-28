[Русский](console.md) · **English** · [MSKVpn](../README.en.md) · [All clients](clients.en.md) · [Changelog](../CHANGELOG.en.md)

# MSKVpn Console for headless Linux

[DEB · amd64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/mskvpn-console_0.1.23_amd64.deb) · [DEB · arm64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/mskvpn-console_0.1.23_arm64.deb) · [SHA-256](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/SHA256SUMS.txt)

**Console 0.1.23** routes the traffic of a dedicated Linux host through the VPN. Manage it from your computer over SSH with a browser. [UniFi gateways](ucg.en.md) use a separate package.

> [!IMPORTANT]
> Use Debian or Ubuntu with systemd and `/dev/net/tun`. This package conflicts with Desktop. Keep it off the MSKVpn controller and regional exit nodes. Retain a second way to reach the host in case its route changes.

## 1. Install on the Linux host

Save the DEB and `SHA256SUMS.txt` in the same folder. Check the architecture and checksum. Look for `OK` next to the correct DEB. Stop on any mismatch.

~~~sh
dpkg --print-architecture
LC_ALL=C sha256sum --check --ignore-missing SHA256SUMS.txt
~~~

Run **one** command for your architecture.

**amd64**

~~~sh
sudo apt install ./mskvpn-console_0.1.23_amd64.deb
~~~

**arm64**

~~~sh
sudo apt install ./mskvpn-console_0.1.23_arm64.deb
~~~

## 2. Open the local panel over SSH

On the **Linux host**, request a sign-in code.

~~~sh
sudo mskvpn-console
~~~

On **your computer**, open a second terminal and run the displayed command. Replace `user@server` with your normal login and host. For a nonstandard public SSH port, add `-p` followed by the external port before the username.

~~~sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:17840:127.0.0.1:17840 user@server
~~~

Keep the second terminal open. Visit <http://127.0.0.1:17840/> on your computer and enter the single-use code within five minutes. Keep the web port private. Requesting another code replaces the first one. A new sign-in ends the previous web session. Reloading the tab requires another sign-in.

## 3. Connect the VPN

1. Issue a separate invitation in the [controller console](guide.en.md). In the local panel, upload the original QR PNG or JSON from your computer.
2. Check the host’s internal SSH ports in settings. With port forwarding, use the ports on which the host listens. Check other essential services too. To change language, open **Settings → Language**.
3. Select **Connect VPN**. Check connectivity, open another regular SSH session to the host and verify that this subscription’s traffic counter increases in the controller. Closing the browser and SSH tunnel leaves the VPN connected.
4. By default only the service starts at boot. Enable auto-connect if needed. Kill Switch restricts direct application access to the physical network.

## 4. Status and upgrades

Check the service and log on the host. Remove private details before sharing any report.

~~~sh
sudo systemctl status mskvpn-console
sudo journalctl -u mskvpn-console -n 50 --no-pager
~~~

Configure ports in `/etc/default/mskvpn-console`. Update with `apt` and the matching `mskvpn-console` DEB. Package removal preserves the profile in `/var/lib/mskvpn-console`. This profile contains a private key. Keep it readable only by root.
