[Русский](gallery.md) · **English**

# MSKVpn web console

[Home](../README.en.md) · [Server installation with terminal screenshots](install.en.md) · [Administrator guide](guide.en.md) · [Download the interactive tour](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.73/MSKVpn-Demo-2.0.73-EN.html)

These screenshots show MSKVpn Server 2.0.73 in English. Names, addresses, latency and traffic figures are examples. Select any screenshot to view it at full size.

| Network overview | Monitoring |
| --- | --- |
| [![Current traffic paths through the network](overview.en.png)](overview.en.png) | [![Activity over the last ten minutes](monitoring.en.png)](monitoring.en.png) |
| A central server in Moscow and five regional nodes. The lines show latency to each exit. Ten of the 16 registered subscriptions have a device online. | Compare the two traffic peaks with CPU usage and system load. Select another node to check its gateway services separately. |

| Subscriptions | Issue QR |
| --- | --- |
| [![Subscription status and remaining quota](subscriptions.en.png)](subscriptions.en.png) | [![Creating a 30-day invitation for a phone](invite.en.png)](invite.en.png) |
| A subscription can be active while its device is offline. The console shows both states separately. The bar on the right shows quota usage. | The `demo-phone` subscription allows 30 GiB over 30 days. Its activation code lasts just 10 minutes. The demo does not generate a working code. |

| Device actions | Private networks |
| --- | --- |
| [![Actions for a linked device](actions.en.png)](actions.en.png) | [![Connections between devices](networks.en.png)](networks.en.png) |
| Open the menu for `atlas` to inspect activity, change subscription routes or transfer access to a different device. The current device belongs to two networks. | The laptop `atlas` can reach `docs` on TCP port 443 and `build` on TCP port 22 through the controller. Network membership alone leaves ports closed. |

| Permissions matrix | Network members |
| --- | --- |
| [![Which device can start each connection](matrix.en.png)](matrix.en.png) | [![Effective permissions for one device](members.en.png)](members.en.png) |
| Read from the source row to the destination column. The laptop `atlas` can open the portal on `docs` over TCP port 443. A new connection in the opposite direction is blocked. Red cells indicate explicit deny rules. | The device `atlas` belongs to two networks and can initiate connections to two services. It has no inbound permissions. Applying isolation affects all its networks at once. |

| Nodes | Routes |
| --- | --- |
| [![Checking a regional exit](nodes.en.png)](nodes.en.png) | [![Where a request will go](routes.en.png)](routes.en.png) |
| The Frankfurt node shows separate checks for SSH, AWG and HTTPS internet access. The speed test measures the path through that node. | Repositories use the DE region and video meetings use one specific node. The console shows the current exit. The first matching rule wins. |

| Rule conditions | Host and ports |
| --- | --- |
| [![One rule covering two domains](details.en.png)](details.en.png) | [![Separate endpoints for activation and regular connections](edge.en.png)](edge.en.png) |
| The central server handles `docs.example.com`, `wiki.example.com` and their subdomains. A match on either condition triggers the rule. | Both endpoints use `vpn.example.com` in this example. Activation uses UDP port 51821 and an active subscription uses UDP port 51820. Your server may use different ports. |

| Security | Android |
| --- | --- |
| [![Approving a console sign-in](security.en.png)](security.en.png) | [![Publishing an Android update](android.en.png)](android.en.png) |
| This example uses MSKDesk Auth to approve sign-ins. Below it are the SSH policy and block list for the controller and nodes. | Android 0.6.33 has version code 42. The administrator uploads the signed ZIP package to the console. The phone installs the APK. |

| Windows and Linux | Server update |
| --- | --- |
| [![Choosing the correct desktop update package](desktop.en.png)](desktop.en.png) | [![Updating the central server](update.en.png)](update.en.png) |
| Desktop 0.1.22 has four update packages, one for each combination of operating system and CPU architecture. | Back up the server, select the `.run` package and wait for verification to finish. Installation starts only after you confirm it. |

[Client downloads and updates](clients.en.md) · [Documentation](README.en.md)
