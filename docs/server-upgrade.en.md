[Русский](server-upgrade.md) · **English** · [All guides](README.en.md) · [Fresh installation](install.en.md)

# Upgrade MSKVpn Server Standard · 2.0.75 → 2.0.76

Schedule a short VPN outage and make a backup. Choose **one** method — [web console](#web) or [SSH](#ssh). Then [verify the result](#verify).

> [!IMPORTANT]
> Use this procedure only for the Standard edition. Connect independently of the VPN you are upgrading. If disconnected, check the task status before retrying.

<a id="backup"></a>

## Back up the server

Connect to the server over SSH. Run the command with administrator privileges. Omit `sudo` if you are logged in as `root`.

~~~sh
sudo /opt/awg-fleet/backup-center.sh "/root/mskvpn-backup-$(date +%Y%m%d-%H%M%S).tar.gz"
~~~

The backup utility briefly stops the gateway. If your configuration uses a custom path, pass it as the second argument. Wait for the command to succeed. Store the archive in a secure location off the server. It contains keys, settings and subscription data.

<a id="web"></a>

## Option A. Web console

**On your computer**, download [MSKVpn-Server-2.0.76.run](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-Server-2.0.76.run). On Windows, open PowerShell in the download folder.

~~~powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\MSKVpn-Server-2.0.76.run).Hash
~~~

On Linux use `sha256sum MSKVpn-Server-2.0.76.run`. Check all 64 characters. Stop if the hash differs.

~~~text
6a2fc3962791f8eac69e9ad09a21a283e7f27cdab6f96ae3048507fa6f0b2d71
~~~

1. Open **Обновление сервера → Выбрать пакет** (Server update → Select package). Choose `MSKVpn-Server-2.0.76.run` on your computer. The console checks the package without running the interactive wizard.
2. Click **Загрузить и проверить** (Upload and verify). Check that the server confirms version **2.0.76** and both **Ed25519** and **ML-DSA-65** signatures. If the upload is interrupted, select the same file again.
3. Click **Установить** (Install) and confirm the restart. The update task saves an additional backup in `/var/backups/mskvpn` and continues even if you close the tab.
4. Once the console reconnects, reopen **Server update** and look for **Update installed**. If the task stopped and the console offers recovery, select **Resume recovery**.

The Russian screenshots below show the previous upgrade to **2.0.75**. For this upgrade, look for **2.0.76** both before installation and after the restart.

| Before confirmation | After the upgrade |
| --- | --- |
| ![Both signatures confirmed](update-2.0.75-ready.png) | ![2.0.75 installed](update-2.0.75-done.png) |

**Skip option B and go to [verification](#verify).**

<a id="ssh"></a>

## Option B. SSH

On the server complete only [step 2 of the installation guide](install.en.md#step2). Return here once verification succeeds. Run the installer in the same terminal.

~~~sh
sudo sh ./MSKVpn-Server-2.0.76.run
~~~

Select the language in the interactive terminal. Setup skips domain prompts on a configured server. Keep the existing URL and password. Stop on errors. Once setup succeeds, restart the services.

~~~sh
sudo systemctl restart awg-fleet mskvpn-console
~~~

<a id="verify"></a>

## Verify either method

Run on the server over SSH.

~~~sh
sudo systemctl is-active awg-fleet mskvpn-console
sudo /opt/awg-fleet/mskvpn-server version
~~~

Verify that both services return `active` and the server reports version `2.0.76`. The screenshot illustrates the restart check on 2.0.72.

[![Gateway and console restart on 2.0.72 with two active lines](install-restart.png)](install-restart.png)

Test a device that is already enrolled. If you use regional nodes, open **Nodes**. The controller updates enabled nodes that are ready, one at a time. If the queue stops, resolve the reported problem in the node card and click **Retry agent update**.

For errors, see [troubleshooting](install.en.md#troubleshooting). Once the server is healthy, you can [publish client updates](clients.en.md#admin).

**Keep the clients from 2.0.75.** To try the new feature, [compare exits](route-tester.en.md) and stop after reviewing the results. The comparison leaves your rules unchanged.
