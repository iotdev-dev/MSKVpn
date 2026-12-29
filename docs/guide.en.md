[Русский](guide.md) · **English**

[MSKVpn](../README.en.md) · [New server](install.en.md) · [Upgrade](server-upgrade.en.md) · [Clients](clients.en.md) · [Gallery](gallery.en.md)

# Give a device access and verify its connection

This guide covers MSKVpn Server 2.0.76 Standard. You can connect your first device with just the central server. Add regional nodes later if you need other internet exits.

**Each subscription is linked to one device.** If someone uses a phone and a laptop, create two subscriptions. That way, you can disable a lost phone while keeping the laptop connected.

## Choose the console language

Open the **Language** menu in the top right of the sign-in page. Choose **English**, **Русский** or **Automatic**. If the console opens in Russian, look for **Язык** and select **English**. In automatic mode, the console uses Russian for a Russian browser locale and English for all other locales.

The browser remembers your choice. The server installer and each client app have their own language settings. Use the site editor to change the text on your public website.

> [!TIP]
> If you are already signed in, save your changes before switching languages. The page will reload. Screenshots in this guide show the English interface of version 2.0.73 with sample data.

## 1. Sign in to the console

1. Open the full console URL printed by the installer. If you installed without a domain, run the SSH command from the installer on your computer, then open the local URL on the same computer.
2. Enter the **Administrator password** and select **Sign in**. If MSKDesk Auth is enabled, check that the request number on your phone matches the number in your browser, then approve the sign-in on your phone.
3. Open **Overview** and check that the central gateway shows **Running**. Under **Site and DNS → Host and ports**, check the host and UDP port for both **QR activation** and **Subscription connection**. The defaults are 51821/UDP for activation and 51820/UDP for subsequent connections. If you changed the ports, use the values in the console.

## 2. Create a subscription

Go to **Subscriptions → Issue QR**. Here is an example for a phone.

| Field | Example | How it works |
| --- | --- | --- |
| Subscription name | `demo-phone` | Use 1–48 characters. Start with a lowercase Latin letter or a digit. You can also use hyphens and underscores after the first character. |
| Starts, MSK | Now | Choose a future date to delay access until then. |
| Ends, MSK | In 30 days | The console uses Moscow time (UTC+3). |
| Quota, GiB | `30` | Uploads and downloads both count towards the quota. Use `0` for unlimited traffic. |
| QR validity, min | `10` | Choose 2–60 minutes. The code expires no later than the subscription. |

![Invitation for 30 days with a 30 GiB quota](invite.en.png)

Select **Create QR**. Check the name and expiry time in the dialog. Show the code to the user in person or select **Download QR** and send the file through a trusted channel.

> [!IMPORTANT]
> The code is for activation. Once linked, the device keeps its access until the subscription expires or the quota runs out. Keep the code out of public messages, bug reports and screenshots.

## 3. Connect the device

Download and install the [client for your platform](clients.en.md).

| Client | What to do |
| --- | --- |
| [Android 0.6.34](clients.en.md#android) | On the **QR activation** screen, tap **Scan QR code**. If the image is already on your phone, tap **Select QR image**. Allow Android to set up the VPN connection when prompted. |
| [Windows](clients.en.md#windows) · [Linux Desktop](clients.en.md#linux) 0.1.23 | Save the original PNG from the console. On the **Add a subscription** screen in the installed client, click **Select PNG or JSON** and choose that file. |
| [Linux Console](console.en.md) | Open the local panel over SSH, choose the PNG and click **Add subscription**. |
| [UCG Fiber or Ultra](ucg.en.md#p2) | Upload a valid QR code when prompted in step 5. Issue one at this point if you do not have it yet. After activation, create a UniFi policy for one device. |

On Android, Windows and Linux, if the tunnel is still off after activation, select **Connect VPN**. On the device, open a website that should use the VPN.

## 4. Check that traffic is flowing

In **Subscriptions**, enter `demo-phone` in **Search by name**. Look at the two independent status columns.

- **Subscription → Active** means that the dates and quota allow access.
- **Connection → Online** means the server received an AWG packet or a handshake in the last 65 seconds. **Ping** may show a dash if the device does not respond to ICMP.

Select the wrench icon **Subscription actions** next to the name, then choose **Activity**. Keep the dialog open and reload the website on the client. Find the destination in the table and check **Exit**, **Sent** and **Last seen, MSK**. The console shows outbound TCP and UDP connections observed in the last 45 seconds. The **Subscription log** appears below.

![Subscription actions for the linked device atlas](actions.en.png)

## 5. Choose an exit for a website

**Which exit should I use?** Open **Routes → Route check → Compare exits**. The [route tester](route-tester.en.md) checks reachability through the controller and nodes without changing any rules. If you chose **Add to draft**, continue with draft review in the tester guide. The steps below show how to create the rule manually.

Try your first rule on a test subscription. Global routes affect all users.

1. Go to **Subscriptions → Subscription actions → Subscription routes → Add rule**.
2. Name the rule, for example `Portal`, and select an **Exit** using the table below.
3. Choose **Exact domain** and enter a hostname such as `portal.example.org` without `https://` or a path. To include the entire zone, choose **Domain and subdomains**. Select **Add to rule**.
4. Select **Check routes**. If an earlier rule already covers this address, review the order and move your rule up as needed. Select **Apply routes**.
5. Open **Routes → Route check**, scroll down to **Actual subscription route**, select the subscription, enter a real domain or IPv4 address and select **Check route**. The check uses IP addresses and the DNS cache. To see which exit an application actually uses, repeat the request from the device and open **Activity**.

| Exit | When to use it |
| --- | --- |
| Central server | Send traffic to the internet through the central server. |
| Region | Use an available node in a region. Under **Routes → Regions**, select the primary and backup exits, then select **Save priority**. |
| Node name and region code | Select a specific server from the list. If it becomes unavailable, the gateway blocks traffic matching this rule. |
| Block | Prevent connections to the selected destination. |

The gateway checks subscription rules first, then global rules under **Routes → Rules**. It uses the first rule with at least one matching condition. **Other traffic** handles the remaining destinations.

### Add a regional node

Go to **Nodes → Add regional node** and enter the public IPv4 address and SSH details of a separate VPS. Select **Check SSH**. Before confirming, compare the host key fingerprint with the one shown in your VPS console.

Enter the node name, two-letter region code and fully qualified domain name. Select **Continue to DNS**. For manual DNS, create the A record shown by the wizard, then select **Verify DNS and deploy**. If HE DNS is connected, select **Create DNS and deploy**. Wait for **Ready** and check **Internet** on the node card before directing traffic through it.

<a id="dns"></a>

### Refresh IP addresses for selected domains

When the IP address of a website changes, a route based on an old DNS answer can stop working. With Server 2.0.76, the controller can refresh IPv4 addresses in the background, even when nobody is visiting the site. It uses the TTL of A and CNAME records. After you reorder routes, the controller checks unexpired DNS answers against the new rule order.

**Add one hostname in the console.** In the [route tester](route-tester.en.md), enable **Refresh IPs from DNS** for an exact domain in a global rule. Applying the rule adds the hostname to the existing list without a restart.

**Replace the entire list over SSH.** The following commands set the complete list and require a service restart.

1. In **Routes**, apply the rule for the domain or its GeoSite category. Background refresh does not create a route.
2. On the controller, check the current configuration. A fresh installation has an empty list.

~~~sh
sudo /opt/awg-fleet/mskvpn-server routing-dns
~~~

3. Replace the example domains with your own. Each command sets the **entire list** of up to 64 public hostnames. Wildcards and IP addresses are unsupported. Restart the service to apply the list. This can briefly interrupt connections.

~~~sh
sudo /opt/awg-fleet/mskvpn-server routing-dns --domains=app.example.com,files.example.com
sudo systemctl restart awg-fleet
~~~

**If the gateway sees different IP addresses**, you can also use DNS answers from a trusted [UCG WAN 1.2.8 gateway](ucg.en.md). In step 3 use the commands below instead, replacing `office` with the name of an active gateway subscription. These answers travel through the VPN to your controller and apply only to that subscription. You can specify up to 32 names separated by commas. Reapply the settings if you rebind a subscription.

~~~sh
sudo /opt/awg-fleet/mskvpn-server routing-dns --domains=app.example.com,files.example.com --gateways=office
sudo systemctl restart awg-fleet
~~~

Run the command in step 2 again to check the saved names and gateway count. Test the site from a connected device. A browser using a separate encrypted DNS resolver may get different addresses.

To turn off background refresh and gateway reporting, run

~~~sh
sudo /opt/awg-fleet/mskvpn-server routing-dns --disable
sudo systemctl restart awg-fleet
~~~

## 6. Allow access to one service on a private network

In the [sample network](networks.en.png), the laptop `atlas` needs access to a portal on `docs` over TCP port 443. Link the two devices to separate subscriptions first. Network membership alone leaves ports closed.

1. Under **Private networks → Create network**, name the network, select both devices and choose **Add to draft**.
2. On the **Connections** tab, select the cell where the laptop row meets the destination column. Select **Add rule**.
3. Choose **Allow**, **TCP** and port `443`. Keep **Via controller** as the path and select **Add to draft**. Replies are allowed. A new connection initiated in the opposite direction requires a separate rule.
4. Open **Draft** and review all affected networks. Select **Review and apply → Apply**. Wait for the **confirmed by gateway** status.
5. From the laptop, open the service using the destination device’s VPN address. Check that the service is running on the destination and that its local firewall allows the connection.

![The Office network allows atlas to reach docs on TCP port 443](matrix.en.png)

An explicit deny rule in any shared network takes priority over allow rules in other networks. A deny rule remains in effect during a pause and after expiry until explicitly removed. When permissions change, check the notice at the top of the page for connections that were closed.

## 7. Change or end access

| Task | Steps in Subscriptions |
| --- | --- |
| Temporarily disable a device | In the **Subscription** column, select **Active** and confirm. Select **Disabled** to restore access. |
| Extend access or change the quota | Choose **Subscription actions → Edit**. Adjust the dates or total quota and select **Save**. To clear the traffic counters, use **Reset usage** separately. |
| Move access to a new device | Choose **Subscription actions → Transfer QR**. Confirming immediately unlinks the old device, even before the new one is activated. The code lasts up to 10 minutes. After activation, add the newly linked device to the appropriate private networks. |
| Revoke access for a lost device | Choose **Subscription actions → Revoke → Confirm** and check for **Revoked**. All QR codes issued for this subscription stop working. |
| Delete a subscription and its counters | Choose **Subscription actions → Delete → Delete subscription**. The management log records the action. |

## Troubleshoot a connection

| Symptom | What to check |
| --- | --- |
| **Awaiting activation** and the QR code has expired | Select **Issue QR** again with the same name and check the dates and quota. The new code replaces the previous one. For a device that has already been linked, use **Transfer QR**. |
| The client reads the QR code but activation stalls | Check **Activation host** and **Activation UDP port** under **Site and DNS → Host and ports**. Retry before the code expires. |
| **Scheduled**, **Expired** or **Quota reached** | Check the dates in Moscow time, traffic used and quota. A device transfer preserves the counters. |
| **Active** and **Offline** | Connect the client and generate traffic. Check the AWG host and ports under **Site and DNS → Host and ports** and the gateway status in **Overview**. |
| **Online**, but a website will not load | Check the domain rule and the actual exit in **Activity**. For a regional exit, check AWG and **Internet** on the node card. If only name resolution fails, open **Site and DNS → VPN DNS → Compare resolvers**. |
| A private network service is unreachable | Check the direction and port, effective permissions across shared networks, device isolation, gateway confirmation and the service on the destination. |

To review changes, open **Overview → Management log**. When reporting a problem, include the server and client versions, event time with time zone, expected result and error message. Remove usernames, addresses, keys, QR codes and the console path.

[New server](install.en.md) · [Upgrade](server-upgrade.en.md) · [Client setup](clients.en.md) · [Documentation](README.en.md)
