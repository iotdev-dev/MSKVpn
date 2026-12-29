[Русский](README.md) · **English** · [Home](../README.en.md) · [Changelog](../CHANGELOG.en.md) · [Download offline guides RU + EN](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-Docs-2.0.76-RU-EN.zip)

# Install and connect MSKVpn

**Have an invitation from an administrator?** Start with a client. Each device needs its own QR code. If you administer a new VPS, start with the server.

## Connect a device

| Device | Guide | Package |
| --- | --- | --- |
| Android phone or tablet | [Install the app and scan the QR](clients.en.md#android) | APK |
| Windows PC | [Install Desktop and choose the PNG](clients.en.md#windows) | EXE |
| Debian or Ubuntu with a desktop | [Install Desktop](clients.en.md#linux) | DEB for your architecture |
| Headless Debian or Ubuntu | [Install Linux Console and sign in over SSH](console.en.md) | Console DEB |
| UCG Fiber or UCG Ultra A678 with no client | [First installation and phone test](ucg.en.md#p2) | Install-RU |

If you already have a gateway QR code, check its expiry and upload the PNG when prompted. Otherwise request it at step 5. On a phone or PC, download the app first so you can use the code before it expires.

## Set up or upgrade a server

- [Install on a new VPS](install.en.md) → [issue a QR](guide.en.md#2-create-a-subscription) → [check traffic](guide.en.md#4-check-that-traffic-is-flowing).
- [Upgrade a running server from 2.0.75 Standard to 2.0.76](server-upgrade.en.md). Make a backup first.

## Update a client

- [UCG WAN 1.2.4 → 1.2.8](ucg.en.md#p6). Use **Upgrade-from-1.2.4-RU**. No new activation is required.
- [Distribute Android and Desktop updates through the console](clients.en.md#admin). This section is for administrators.
- [Compare GitHub release versions](clients.en.md#versions).

## Configuration and reference

| Task | Guide |
| --- | --- |
| Choose a self-hosted VPN | [MSKVpn vs six alternatives](compare.en.md) |
| Explore the console without installing a server | [Gallery and demo](gallery.en.md) |
| Check latency and availability through different exits | [Route tester, applying and undoing a rule](route-tester.en.md) |
| Refresh website addresses via DNS | [Controller settings and gateway answers](guide.en.md#dns) |
| Issue a QR invitation, choose routes and manage device permissions | [Administrator guide](guide.en.md) |
| Give a guest 30 days of access with a 30 GiB cap | [QR validity and data quotas](guide.en.md#2-create-a-subscription) |
| Route a website through another VPN server | [Domain rules for one device](guide.en.md#5-choose-an-exit-for-a-website) |
| Open a single port on a home server | [Access matrix and TCP port 443 example](guide.en.md#6-allow-access-to-one-service-on-a-private-network) |
| See what the administrator and external services receive | [Privacy and code review](../PRIVACY.en.md) |
| Look up third-party projects and licenses | [Server](components.en.md) · [Clients](client-components.en.md) |

[Releases](https://github.com/iotdev-dev/MSKVpn/releases) · [Terms of use](../LICENSE.en.md)
