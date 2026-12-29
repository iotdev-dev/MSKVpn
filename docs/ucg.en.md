[Русский](ucg.md) · **English** · [MSKVpn](../README.en.md) · [All clients](clients.en.md) · [Changelog](../CHANGELOG.en.md)

<a id="downloads"></a>

# MSKVpn on UniFi Cloud Gateway — UCG Fiber and UCG Ultra

**UCG WAN 1.2.8** · [Print guide, 7-page PDF](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-1.2.8-EN.pdf) · [SHA-256](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/SHA256SUMS.txt)

Setup creates a separate WAN in UniFi. You decide which devices use it. Start with one phone. Reserve one unused physical port for as long as this client is running.

| Scenario | ZIP | Transfer to the gateway |
| --- | --- | --- |
| [First installation](#p2) | [Install-RU 1.2.8](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Install-RU.zip) | `mskvpn.run` + `setup.sh` |
| [1.2.4 → 1.2.8](#p6) | [Upgrade 1.2.8](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip) | `mskvpn.run` + `upgrade.sh` |

> **New installation.** Pages 2–5. Use Install-RU 1.2.8. Get a QR code when prompted. **Running 1.2.4? Go to [section 6](#p6).** No new QR code is needed. If 1.2.8 is confirmed, skip setup and upgrade. The wizard prompts are in Russian.

[1. Compatibility](#p1) · [2. Prepare your PC and gateway](#p2) · [3. Add the WAN in UniFi](#p3) · [4. Activate the subscription](#p4) · [5. Check one phone first](#p5) · [6. Upgrade 1.2.4 → 1.2.8](#p6) · [7. If something goes wrong](#p7)

<a id="p1"></a>

## 1. Compatibility and requirements

> **Where the controller address comes from**
>
> UCG WAN reads the address from the invitation and subscription. DNS SRV is supported. The controller needs a reachable public IPv4 address. Private or IPv6-only endpoints are unsupported.

### Gateways tested with 1.2.4

| Model | UniFi OS | Network | Test setup |
| --- | --- | --- | --- |
| UCG Fiber | 6.0.19 | 11.1.65 | WAN2 |
| UCG Ultra · A678 | 6.0.19 | 11.1.65 | WAN3 |

WAN, SLA and HTTPS were checked on these gateways with 1.2.4. UniFi assigns the WAN number. Initial setup, the 1.2.4 → 1.2.8 upgrade and rollback were tested in the lab. The direct upgrade was not tested on physical gateways. Reboots and firmware changes were outside the tests.

> [!WARNING]
> **Keep one physical port empty**
>
> Reserve a free port without a cable or SFP module for as long as the client runs. Keep the ISP uplink, your LAN and the connection used to manage the gateway on other ports.

The tunnel depends on your ISP. Work locally during a maintenance window. Keep the port empty even if Ultra does not detect a cable. The ZIP names end in RU because the wizard prompts are in Russian.

<a id="p2"></a>

## 2. Prepare your PC and gateway

Keep UniFi and MSKTerm open side by side. Run PC commands on Windows and gateway commands in the interactive SSH terminal.

### 1. Windows PC • verify the archive you received

Download the Install-RU archive from the release. Open its containing folder in File Explorer, type cmd in the address bar and press `Enter`. Run this command, adjusting the quoted filename if necessary.

**Windows PC   /   first installation**

~~~bat
certutil -hashfile "MSKVpn-UCG-WAN-1.2.8-Install-RU.zip" SHA256
~~~

**SHA-256   /   Install-RU.zip**

~~~text
ff7775ae01b3bce86c8fc0fa8a02450bfc0ba2f9ee50a635c1062719ba0a13ed
~~~

Compare all 64 characters, ignoring case. Stop on a mismatch. Extract the verified ZIP on the computer. The hash applies to the entire ZIP. Keep `mskvpn.run` and `setup.sh` together.

### 2. UniFi • save a backup

Download an offline backup from Settings → Control Plane → Backups. Enable console SSH under Settings → Control Plane → Console. Keep SSH off the public internet.

### 3. MSKTerm • connect to the gateway’s LAN IPv4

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

## 3. Add the WAN in UniFi

Keep SSH open. You only need two files at this point. Wait before requesting a QR invitation.

### 4. Gateway terminal • create a temporary directory

**Gateway   /   root**

~~~sh
mkdir -m 700 /tmp/mskvpn-setup
~~~

A successful command prints nothing. If the directory exists, leave the contents and permissions intact. Stop and check the previous operation on [page 7](#p7).

### 5. Files • upload mskvpn.run and setup.sh

In the MSKTerm file pane, open `/tmp/mskvpn-setup` on the gateway. Transfer both files from the same archive, preserving their names and contents. Start the wizard on the gateway.

**Gateway   /   start the wizard**

~~~sh
cd /tmp/mskvpn-setup && bash ./setup.sh
~~~

### 6. Read the wizard output

| Message | Next step |
| --- | --- |
| «Предлагается свободный порт…» | Record the physical port number. Add a connection using the settings below. |
| MSKVpn · WAN… · порт… | Check the port and settings. Skip to [page 4](#p4) without adding a duplicate. |
| «Нет свободного…» or an error | Stop. Keep the existing ISP and management connections intact. |

### 7. UniFi Network → Settings → Internet

Add a connection on the proposed port. For example, «порт 4 (eth3)» means physical jack 4. The WAN number can be different.

| New connection | Value |
| --- | --- |
| Name | MSKVpn   •   case sensitive, one connection only |
| Role | Failover or Backup. Exclude this WAN from active load balancing. |
| IPv4   /   SLA   /   VLAN | DHCP   /   Auto   /   VLAN off |

Save and wait for UniFi to apply the change. Press `Enter` at «Сохраните подключение в UniFi». Disconnected is expected before activation. Leave the primary WAN unchanged.

<a id="p4"></a>

## 4. Activate the subscription

Read the prompt each time. Type the uppercase English responses exactly as shown.

### 8. Follow the instructions for your model

> **UCG Fiber   /   UCGF**
>
> After checking the port, the wizard requests a QR file. Skip `TEST` and go directly to step 9.

> **UCG Ultra   /   UDRULT, A678 board**
>
> When prompted, type `TEST` and press `Enter`. The wizard checks DHCP without a QR code and restores the port. Wait for «Откат и повторная проверка прошли успешно». Stop if the test or rollback fails.

### 9. Request a QR code when asked for the file

Use Subscriptions → Issue QR on your controller for a dedicated gateway subscription, or ask your administrator to issue one. Download the original PNG and check the activation deadline.

Name your copy `invite.png`. Use a PNG of at most 384 KiB. Upload it through the file pane to the path below and check for a duplicate .png extension. Return to the terminal and press `Enter`.

**Path on the gateway   /   file location**

~~~text
/tmp/mskvpn-setup/invite.png
~~~

### 10. Stay at the terminal until the wizard finishes

| Prompt | How to respond |
| --- | --- |
| «Для установки введите…» | Type `INSTALL` and press `Enter`. This enables the service and autostart and may consume the QR code. |
| «MSKVpn ещё запускается…» | Press `Enter` once each time this prompt appears. To cancel at this prompt, type q and press `Enter`. |
| «Для сохранения введите…» | Check the exit and connection. Type `OK` and press `Enter` to commit the installation. |

> [!WARNING]
> **A blank Enter at the final prompt cancels installation**
>
> After `INSTALL`, you have up to 16 seconds per prompt. Follow the displayed countdown. If you miss it or lose SSH, see [page 7](#p7).

<a id="p5"></a>

## 5. Check one phone first

Online confirms gateway connectivity. A separate routing policy determines which devices use the MSKVpn connection.

### 11. Gateway • run these commands one at a time

**Gateway   /   use the wan2 path for both WAN2 and WAN3**

~~~sh
/data/mskvpn-wan2/mskvpn.run status
~~~

~~~sh
/data/mskvpn-wan2/mskvpn.run verify
~~~

| Command | Success indicators |
| --- | --- |
| `status` | `1.2.8-ucg-wan`, the chosen WAN, `confirmed`, `enabled` and `ActiveState=active`. |
| `verify` | Online, `native SLA healthy` and an `exit=` line. Record the external IPv4 after `exit=`. |

In UniFi, check that MSKVpn is Online and that the original uplink is still primary. Stop on any error. Only create a policy after a successful check.

### 12. Phone • note the IPv4 before adding a policy

Join Wi-Fi on this gateway. Disable mobile data and other VPNs. Visit the address below and record the `ip=` line. Cloudflare sees the outgoing IP. The `verify` command uses the same service.

Phone browser · <https://1.1.1.1/cdn-cgi/trace>

### 13. UniFi Network • select one device

Settings → Policy Table → Create New Policy → Route → Policy-Based. If your menus differ, look for Policy-Based Routing. Name the rule “Phone via MSKVpn”.

| Policy field | Selection |
| --- | --- |
| Source / Destination | Device / Network → select just this phone. Set destination to Any. |
| Interface / VPN Tunnel | Select the WAN named MSKVpn. |
| Kill Switch | On blocks matching traffic if the WAN fails. Off allows a fallback to another connection. |

Save. Reopen the address in a private tab. The `ip=` value should match `exit=` and differ from the original IPv4. A device outside the policy should keep its original exit. If both addresses were identical to start with, the result is inconclusive. This checks IPv4 only. See [page 7](#p7) for cleanup.

> For site-specific routes, use the gateway’s DNS. Secure DNS in your browser may return a different address.

<a id="p6"></a>

## 6. Direct upgrade from 1.2.4 to 1.2.8

Keep your subscription and WAN. No new QR code is needed. Expect a brief VPN outage. Back up UniFi and connect as root over local SSH as shown on page 2.

### 1. Check the gateway before upgrading

**Gateway   /   client status and file exchange support**

~~~sh
cd /data/mskvpn-wan2 && ./mskvpn.run status && ./mskvpn.run verify
mv --help | grep -F -- --exchange
~~~

Proceed only with `1.2.4-ucg-wan`, `confirmed`, `ActiveState=active`, WAN Online and healthy SLA. The second command must show `--exchange`. Stop if it is missing. Keep SSH open.

### 2. Check the ZIP and extract it on your computer

**Windows   /   open cmd in the ZIP folder**

~~~bat
certutil -hashfile "MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip" SHA256
~~~

**SHA-256   /   stop if any digit differs**

~~~text
697d32796987b6d4116b2fc2934f2d1e1e750ef41d714ba24b1133322741bbb9
~~~

### 3. Use a fresh directory and start the wizard

**Gateway   /   if the directory exists, stop and check the previous operation**

~~~sh
mkdir -m 700 /tmp/mskvpn-setup
~~~

Open Files in MSKTerm. Upload only `mskvpn.run` and `upgrade.sh` from the upgrade ZIP to `/tmp/mskvpn-setup`. Switch back to Terminal.

**Gateway   /   start upgrade**

~~~sh
cd /tmp/mskvpn-setup && bash ./upgrade.sh
~~~

> **4. Type `CONFIRM` within 30 seconds of the prompt**
>
> Wait for the exit check. If WAN is online, SLA is healthy and SSH still works, type `CONFIRM` and press Enter. Without confirmation, the previous version and profile are restored. If SSH drops, wait for recovery. Do not run the wizard again.

### 5. Open a new SSH session and check again

**Gateway   /   final check**

~~~sh
cd /data/mskvpn-wan2 && ./mskvpn.run status && ./mskvpn.run verify
~~~

Look for `1.2.8-ucg-wan` and the same health indicators as in step 1. If rolled back, verify 1.2.4. Check the phone’s exit on page 5. When the checks pass, clean up as shown on page 7.

<a id="p7"></a>

## 7. If something goes wrong

Restore local SSH access first. Check the state of the previous operation before starting another one.

### Check the installation state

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
| `confirmed` | Run verify from page 5. Expect 1.2.8 after the upgrade. If 1.2.4 has returned, check that it works. |
| `pending=…` | Without a signal from the wizard, rollback starts after about 32 seconds. Allow extra time for recovery and check the `status` again. |
| `not installed` | Check the physical port and primary WAN. If you entered `INSTALL`, you may need a new QR code. |
| `incomplete` or error | Stop and collect the service log for your administrator. Leave the port and working directory intact. |

**Gateway   /   recent service events**

~~~sh
journalctl -u mskvpn-wan2 -n 50 --no-pager
~~~

### Return the phone to its original route

Disable only the new rule in Policy Table and check the phone’s IPv4 again. The client stays installed. Rolling back a first installation leaves the WAN entry you created in UniFi.

### Clean up after the result is confirmed

In `/tmp/mskvpn-setup` remove only your temporary files, including `invite.png` if it remains. Remove the directory when empty. Keep `/data/mskvpn-wan2`. Never share the QR code, profile or unredacted logs. Turn SSH off if you enabled it just for this procedure.

### Ubiquiti documentation

[SSH](https://help.ui.com/hc/en-us/articles/204909374-Connecting-to-UniFi-with-Debug-Tools-SSH) · [Backups](https://help.ui.com/hc/en-us/articles/360008976393-Backups-and-Migration-in-UniFi) · [WAN / SLA](https://help.ui.com/hc/en-us/articles/360052548713-WAN-Failover-Load-Balancing-and-Port-Remapping-on-UniFi-Gateways) · [Policy-Based Routing](https://help.ui.com/hc/en-us/articles/12566175125783-UniFi-Gateway-Policy-Based-Routing)

[↑ Downloads](#downloads) · [Linux Console](console.en.md) · [Components and licenses](client-components.en.md)
