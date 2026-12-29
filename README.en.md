[Русский](README.md) · **English** · [Changelog](CHANGELOG.en.md) · [Documentation](docs/README.en.md) · [Compare VPNs](docs/compare.en.md) · [Privacy](PRIVACY.en.md) · [Download offline guides RU + EN](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-Docs-2.0.75-RU-EN.zip)

![MSKVpn for Android, Windows and Linux](docs/cover.en.png)

# MSKVpn — a self-hosted VPN server with AmneziaWG and a web UI

**[Download 2.0.75](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.75)** · [Install the server](docs/install.en.md) · [Connect a device](docs/clients.en.md) · [UniFi](docs/ucg.en.md) · [Gallery](docs/gallery.en.md) · [Download the English demo](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.73/MSKVpn-Demo-2.0.73-EN.html)

Run MSKVpn on your own Debian or Ubuntu VPS. Set an expiry date and traffic quota for each device in the web console, then send a QR invitation. Connect Android, Windows, Linux or a UniFi Cloud Gateway.

Start with one server and let a laptop reach your home portal on TCP port 443. Add regional nodes when you want to route selected sites through different exits by domain or IP address.

**[Privacy and access](PRIVACY.en.md)** · Installing MSKVpn does not give the developer access to your network. Our targeted review of the 2.0.73 source code found no evidence of backdoors, hidden remote control or automatic reporting of telemetry, logs or usage statistics to the developer or other organizations. [What administrators see](PRIVACY.en.md#what-the-vpn-administrator-can-see) · [External requests](PRIVACY.en.md#when-mskvpn-contacts-external-services) · [Review scope](PRIVACY.en.md#what-we-checked)

**[What changed in 2.0.75](CHANGELOG.en.md)** · The controller can [refresh website IP addresses in the background](docs/guide.en.md#dns) and rechecks DNS answers after you reorder routes. [Upgrade UniFi gateways from 1.2.4 to 1.2.8](docs/ucg.en.md#p6) without activating them again.

[![MSKVpn web console showing server locations, latency and connected devices](docs/overview.en.png)](docs/gallery.en.md)

*MSKVpn Server 2.0.73 with sample data. Download the [offline tour](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.73/MSKVpn-Demo-2.0.73-EN.html) and open the HTML file in a browser to explore 16 screens without a running server.*

## Downloads

| Component | Platform | Installer |
| --- | --- | --- |
| **Server 2.0.75 Standard** | Debian 12/13 or Ubuntu 24.04 · x64 and ARM64 | [Universal .run](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-Server-2.0.75.run) |
| **Android 0.6.34** | Android 8.0 or later · ARM64 and x86-64 | [APK](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-0.6.34.apk) |
| **Desktop 0.1.23** | Windows 10 or later · x64 and ARM64 | [EXE installer](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-Desktop-0.1.23-Windows-Setup.exe) |
| **Desktop 0.1.23** | Debian and Ubuntu | [DEB x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-desktop_0.1.23_amd64.deb) · [DEB ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-desktop_0.1.23_arm64.deb) |
| **[Linux Console 0.1.23](docs/console.en.md)** | Headless Debian and Ubuntu | [DEB x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-console_0.1.23_amd64.deb) · [DEB ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-console_0.1.23_arm64.deb) |
| **[UCG WAN 1.2.8](docs/ucg.en.md)** | UCG Fiber · UCG Ultra (A678) | [Install](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Install-RU.zip) · [Upgrade from 1.2.4](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip) |

**UniFi.** This guide covers UCG Fiber and UCG Ultra A678 with UniFi OS 6.0.19 and Network 11.1.65. Use `setup.sh` and a QR code for a fresh installation. For an upgrade from 1.2.4, use `upgrade.sh` from the separate upgrade ZIP. [English PDF guide](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-1.2.8-EN.pdf).

Check the [SHA-256 sums](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/SHA256SUMS.txt) before running a package. The [client guide](docs/clients.en.md) covers signatures, supported platforms and signed ZIP bundles for administrators. To connect, you need your own server or an invitation from a network administrator.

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

**[Install MSKVpn Server in 10 steps](docs/install.en.md)** · [Upgrade from 2.0.74](docs/install.en.md#upgrade)

[![Choose the installer language. Press 2 for English.](docs/install-language.png)](docs/install.en.md#installation)

1. [Check requirements and ports](docs/install.en.md#preparation), [download and verify the package](docs/install.en.md#download) and [start setup](docs/install.en.md#installation).
2. Press **2** and **Enter** for English. At the domain prompt, press **Enter** for local access over SSH or enter a domain for HTTPS. Save the entire console URL and the initial administrator password. The password appears only once.
3. [Sign in](docs/install.en.md#first-sign-in), [verify both services](docs/install.en.md#verification) and open **Subscriptions → Issue QR**. Create a separate invitation for each device.
4. Scan the QR code on Android or select the saved PNG on Windows or Linux. Select **Connect VPN**, load a website and check that the console shows **Online** and the traffic counter increases.

[Administrator guide and troubleshooting](docs/guide.en.md) · [Third-party projects on GitHub](docs/components.en.md)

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

[Third-party components](docs/components.en.md) retain their own licenses. [Download notices](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/THIRD-PARTY-NOTICES.zip).

Copyright © 2026 iotdev.dev · MSKVpn
