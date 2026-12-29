[Русский](README.md) · **English** · [Changelog](CHANGELOG.en.md) · [Documentation](docs/README.en.md) · [Compare VPNs](docs/compare.en.md) · [Privacy](PRIVACY.en.md) · [Download offline guides RU + EN](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-Docs-2.0.76-RU-EN.zip)

![MSKVpn for Android, Windows and Linux](docs/cover.en.png)

# MSKVpn — a self-hosted VPN server with AmneziaWG and a web UI

**[Download 2.0.76](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.76)** · [Start here](#start-here) · [Connect a device](docs/clients.en.md) · [UniFi](docs/ucg.en.md) · [Gallery](docs/gallery.en.md) · [Download the English demo](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.73/MSKVpn-Demo-2.0.73-EN.html)

Run MSKVpn on your own Debian or Ubuntu VPS. Set an expiry date and traffic quota for each device in the web console, then send a QR invitation. Connect Android, Windows, Linux or a UniFi Cloud Gateway.

Start with one server and let a laptop reach your home portal on TCP port 443. Add regional nodes when you want to route selected sites through different exits by domain or IP address.

## Start here

| Your situation | Next step |
| --- | --- |
| I have a QR invitation | Install the app for [Android](docs/clients.en.md#android), [Windows](docs/clients.en.md#windows), [Linux desktop](docs/clients.en.md#linux) or [headless Linux](docs/console.en.md). You do not need your own server. |
| I have a new VPS | [Install the server](docs/install.en.md), sign in and [issue a QR invitation](docs/guide.en.md#2-create-a-subscription) for the first device. |
| I have a UniFi gateway | [Set up a Fiber or Ultra](docs/ucg.en.md#p2) · [Upgrade from 1.2.4 without a new QR](docs/ucg.en.md#p6) |
| My server is already running | [Upgrade from 2.0.75 Standard](docs/server-upgrade.en.md) · [Distribute app updates](docs/clients.en.md#admin) |
| I want to test a website through different nodes | [Compare exits without changing routes](docs/route-tester.en.md) |

**[Privacy and access](PRIVACY.en.md)** · Installing MSKVpn does not give the developer access to your network. Our targeted review of the 2.0.73 source code found no evidence of backdoors, hidden remote control or automatic reporting of telemetry, logs or usage statistics to the developer or other organizations. [What administrators see](PRIVACY.en.md#what-the-vpn-administrator-can-see) · [External requests](PRIVACY.en.md#when-mskvpn-contacts-external-services) · [Review scope](PRIVACY.en.md#what-we-checked)

**[New in 2.0.76](CHANGELOG.en.md)** · [Compare up to three exits for a website](docs/route-tester.en.md) before changing your routes. Check which exit works most reliably and try a rule on one subscription. Only the server needs updating.

[![MSKVpn web console showing server locations, latency and connected devices](docs/overview.en.png)](docs/gallery.en.md)

*MSKVpn Server 2.0.73 with sample data. Download the [offline tour](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.73/MSKVpn-Demo-2.0.73-EN.html) and open the HTML file in a browser to explore 16 screens without a running server.*

## Downloads

| Component | Platform | Installer |
| --- | --- | --- |
| **[Server 2.0.76 Standard](docs/install.en.md)** | Debian 12/13 or Ubuntu 24.04 · x64 and ARM64 | [Universal .run](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-Server-2.0.76.run) |
| **[Android 0.6.34](docs/clients.en.md#android)** | Android 8.0 or later · ARM64 and x86-64 | [APK](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-0.6.34.apk) |
| **[Desktop 0.1.23](docs/clients.en.md#windows)** | Windows 10 or later · x64 and ARM64 | [EXE installer](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-Desktop-0.1.23-Windows-Setup.exe) |
| **[Desktop 0.1.23](docs/clients.en.md#linux)** | Debian and Ubuntu | [DEB x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-desktop_0.1.23_amd64.deb) · [DEB ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-desktop_0.1.23_arm64.deb) |
| **[Linux Console 0.1.23](docs/console.en.md)** | Headless Debian and Ubuntu | [DEB x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-console_0.1.23_amd64.deb) · [DEB ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-console_0.1.23_arm64.deb) |
| **[UCG WAN 1.2.8](docs/ucg.en.md)** | UCG Fiber · UCG Ultra (A678) | [Install](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-UCG-WAN-1.2.8-Install-RU.zip) · [Upgrade from 1.2.4](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip) |

**UniFi** · Use `setup.sh` and a QR invitation for initial setup. To upgrade from 1.2.4, use `upgrade.sh` from the separate ZIP. [First installation checklist](docs/MSKVpn-UCG-1.2.8-Quickstart-EN.pdf) · [Checks and recovery](docs/ucg.en.md#p7)

Check the [SHA-256 sums](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/SHA256SUMS.txt) before running a package. The [client guide](docs/clients.en.md#admin) covers signatures, supported platforms and signed ZIP bundles for administrators. To connect, you need your own server or an invitation from a network administrator.

## What you can manage

| [QR invitations and data caps](docs/guide.en.md#2-create-a-subscription) | [Private network access by port](docs/guide.en.md#6-allow-access-to-one-service-on-a-private-network) |
| --- | --- |
| [![Subscriptions and quotas](docs/subscriptions.en.png)](docs/subscriptions.en.png) | [![Access matrix by service](docs/matrix.en.png)](docs/matrix.en.png) |
| Disable a lost device, change a quota or transfer a subscription. See whether a device is online independently of its subscription status. | Allow laptop `atlas` to reach server `docs` on TCP 443. Other ports and new connections in the opposite direction stay closed unless another rule allows them. |

| [Domain and IP routing](docs/guide.en.md#5-choose-an-exit-for-a-website) | [Check connections and traffic](docs/guide.en.md#4-check-that-traffic-is-flowing) |
| --- | --- |
| [![Domain and network rules](docs/routes.en.png)](docs/routes.en.png) | [![Server resources and traffic](docs/monitoring.en.png)](docs/monitoring.en.png) |
| Choose an exit by domain, IP, GeoIP or GeoSite. Test a route on one subscription before applying it across the network. | Compare traffic with CPU usage over the same interval. Check the AWG link and internet connectivity separately for each node. |

## Install the VPN server on Debian or Ubuntu

For a fresh installation, use a dedicated Linux server with a public IPv4 and SSH access. You can start without a domain by opening the web console through an SSH tunnel.

[![Choose the installer language. Press 2 for English.](docs/install-language.png)](docs/install.en.md#installation)

[Fresh installation](docs/install.en.md) · [Back up and upgrade](docs/server-upgrade.en.md) · [Issue the first subscription](docs/guide.en.md#2-create-a-subscription)

## Choosing a self-hosted VPN

If you use [wg-easy](docs/compare.en.md#mskvpn-vs-wg-easy) or [AmneziaVPN](docs/compare.en.md#mskvpn-vs-amneziavpn), check how users receive access and where you manage routes. Our [comparison of MSKVpn and six alternatives](docs/compare.en.md) also covers awg-easy, 3X-UI, Lamnezia and NetBird.

### Can I use one QR code for a phone and a laptop?

Create a [separate subscription for each device](docs/guide.en.md#2-create-a-subscription). You can then revoke a lost phone while keeping the laptop connected. QR validity sets the time available for activation. For instance, the code can expire in 10 minutes while the subscription lasts 30 days with a 30 GiB data cap.

### How do I route just one website through another country?

Add a node in that country and [create a domain rule for the subscription](docs/guide.en.md#5-choose-an-exit-for-a-website). Select a region if you want a backup exit. If you pin the rule to one node and it goes offline, the gateway blocks traffic matching that rule.

### How do I restrict a device to one service on my home network?

In the [access matrix](docs/guide.en.md#6-allow-access-to-one-service-on-a-private-network), choose the source device, destination, protocol and port. For example, allow a laptop to use HTTPS on TCP port 443. Review permissions in other groups and check the destination firewall.

## Feedback

When reporting a problem in [Issues](https://github.com/iotdev-dev/MSKVpn/issues), include the version, OS, architecture, steps and expected result. Remove QR codes, profiles, keys, real addresses and the full console URL.

## Terms

MSKVpn is available [for non-commercial use only](LICENSE.en.md). Proprietary source code is closed. This repository contains documentation and demo images. Download installers and update bundles from [Releases](https://github.com/iotdev-dev/MSKVpn/releases).

[Third-party components](docs/components.en.md) retain their own licenses. [Download notices](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/THIRD-PARTY-NOTICES.zip).

Copyright © 2026 iotdev.dev · MSKVpn
