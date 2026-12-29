[Русский](compare.md) · **English** · [Home](../README.en.md) · [Documentation](README.en.md)

# MSKVpn vs wg-easy and AmneziaVPN for a self-hosted VPN

If your phones already use WireGuard, start by checking which profiles you can keep. If you manage a family VPN, try three everyday tasks first. Can you revoke access for a lost phone, cap its data usage and let just one laptop reach your home portal?

**MSKVpn** combines an [AmneziaWG](components.en.md) server, a web console and apps for Android, Windows and Linux. The server owner can set an expiry date and a data cap for each device, choose exits by domain and control connections between devices. To connect, you need your own server or an invitation from an administrator.

> Prepared by iotdev.dev, the developer of MSKVpn, on 26 December 2026. MSKVpn details were updated on 29 December. This comparison covers [release 2.0.76](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.76) and the project documentation linked below. It focuses on setup and administration. We did not benchmark performance or test security.

## Choose by task

| What you need | Start with | How MSKVpn handles it |
| --- | --- | --- |
| Manage WireGuard profiles in a browser | [wg-easy](#mskvpn-vs-wg-easy) | Users activate a subscription in the MSKVpn app |
| Distribute AmneziaWG configurations | [awg-easy](#mskvpn-vs-awg-easy) | A QR code activates the device. The console distributes signed updates |
| Share your server from the AmneziaVPN app | [AmneziaVPN](#mskvpn-vs-amneziavpn) | The server owner can choose exits by domain for each device |
| Manage multiple protocols on an Xray server | [3X-UI](#mskvpn-vs-3x-ui) | The installer sets up an AmneziaWG server for the MSKVpn apps |
| Keep keys from an existing Amnezia installation | [Lamnezia](#mskvpn-vs-lamnezia) | The administrator issues new invitations for each device on the new server |
| Link devices and restrict access by port | [NetBird](#mskvpn-vs-netbird) | The access matrix controls connections through the central server |

## MSKVpn vs wg-easy

[wg-easy](https://github.com/wg-easy/wg-easy) lets you create a WireGuard configuration or register a device's public key. When the panel manages the client's key, you can share the configuration by QR code. The panel also shows traffic statistics and lets you set an expiry date.

In MSKVpn, the QR code is an invitation to activate a subscription. For example, give a guest **10 minutes to activate** and their phone **30 days of access with a 30 GiB allowance**. Once the phone is linked, the QR code can expire without interrupting the connection. Uploads and downloads both count towards the quota. Create a separate subscription for the next device.

[![The demo-phone subscription with separate fields for access dates, traffic quota and QR validity](invite.en.png)](invite.en.png)

[Issue an invitation](guide.en.md#2-create-a-subscription) · [Revoke access or transfer a subscription](guide.en.md#7-change-or-end-access)

## MSKVpn vs awg-easy

This section covers [ne0x/awg-easy](https://github.com/ne0x/awg-easy). It pairs AmneziaWG with a web UI where you can display a QR code or download a configuration. Traffic statistics and client expiry are optional settings.

With MSKVpn, the administrator issues an invitation for the [MSKVpn app](clients.en.md). Android users can scan a QR code or select an image. Windows and Linux users can open the original PNG. To distribute updates from the console, the administrator [publishes signed ZIP bundles for each platform](clients.en.md#publish-updates-in-the-console).

**Before switching**, try activating one test device. Sharing the AmneziaWG protocol does not guarantee that the two apps accept the same QR codes or profiles.

## MSKVpn vs AmneziaVPN

[AmneziaVPN](https://docs.amnezia.org/documentation/instructions/share-connection/) lets you share guest or full access to your server. [Split tunneling](https://docs.amnezia.org/documentation/instructions/vpn-split-tunneling/) lets you choose which addresses or apps use the VPN. The available options depend on the platform.

In MSKVpn, you can choose exits on the server for a single laptop. For example, send traffic for a portal through the central server and video calls on another domain through a regional node. Other devices keep their own routes.

- For a **region**, choose a primary exit and a backup.
- If you pin a rule to a **specific node** and that node goes offline, the gateway blocks traffic matching the rule.
- Open **Activity** for the subscription, reload the site on the laptop and check the **Exit** column.

[![Domain rules and a regional exit in the MSKVpn console](routes.en.png)](routes.en.png)

[Set up and verify a route for one device](guide.en.md#5-choose-an-exit-for-a-website) · [Compare exits for a website](route-tester.en.md)

## MSKVpn vs 3X-UI

[3X-UI](https://github.com/MHSanaei/3x-ui/blob/main/README.md) manages Xray-core and supports multiple protocols, including VLESS, Trojan and AmneziaWG. It offers quotas, expiry dates and traffic statistics per client. If you need to keep existing Xray connections, check their types and settings in 3X-UI first.

MSKVpn ships its own [Debian and Ubuntu server installer](install.en.md) and client apps. In the console you can assign a route to a subscription, verify the actual exit and grant access to a private network. Plan for a separate setup when switching. The documentation for this release does not describe an Xray configuration import.

## MSKVpn vs Lamnezia

[Lamnezia](https://github.com/AGLamake/Lamnezia) documents how to import an existing AmneziaWG server along with its keys from an Amnezia installation. The panel offers traffic limits and a user portal. Consider this option if keeping existing connections is important.

The documented MSKVpn setup starts with a [dedicated server](install.en.md#preparation). Create a subscription, activate one device and verify its route before moving any other devices. [Transfer QR](guide.en.md#7-change-or-end-access) moves an existing MSKVpn subscription to another device. Confirming the transfer immediately unlinks the old device, even before the new one is activated.

## MSKVpn vs NetBird

[NetBird](https://github.com/netbirdio/netbird) builds a private network with direct peer-to-peer connections. Its [access policies](https://docs.netbird.io/manage/access-control/manage-network-access) specify source and destination groups, direction, protocol and ports.

Here is how to set up access **through the central server** in MSKVpn. Laptop `atlas` needs HTTPS access to the home portal `docs`. In the permissions matrix, select row `atlas` and column `docs`, allow TCP port 443 and apply the rule. Replies can travel back to the laptop. A new connection in the reverse direction needs its own permission.

[![MSKVpn access matrix allowing laptop atlas to reach portal docs on TCP port 443](matrix.en.png)](matrix.en.png)

Check for overlapping groups and review the destination device's firewall. An explicit deny in a shared network takes precedence. [Allow access to one service](guide.en.md#6-allow-access-to-one-service-on-a-private-network).

## Before installing MSKVpn

- **Platforms.** This release includes Android, Windows, Linux Desktop, [headless Linux](console.en.md) and [UCG Fiber and UCG Ultra](ucg.en.md). There are no MSKVpn apps for iOS or macOS in this release.
- **Server.** You need Linux with IPv4, systemd, TUN and nftables support. A domain is optional. You can reach the local console over SSH.
- **Terms.** MSKVpn's proprietary components are closed source. Free use is limited to [non-commercial purposes](../LICENSE.en.md). Commercial use requires separate permission from the rights holder.

[Explore 16 console screens](gallery.en.md) · [Install the server](install.en.md) · [Choose a client](clients.en.md) · [Download the release](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.76)
