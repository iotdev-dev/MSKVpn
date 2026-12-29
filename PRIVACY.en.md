[Русский](PRIVACY.md) · **English** · [Home](README.en.md) · [Documentation](docs/README.en.md)

# MSKVpn privacy and access statement

**iotdev.dev · 26 December 2026**

The source code review covered [public release 2.0.73](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.73) · Android 0.6.33 · Desktop 0.1.22 for Windows and Linux.

## What the developer receives

**Installing MSKVpn on your own infrastructure does not give iotdev.dev access to your server, administration console or devices.** The standard distribution has no developer account. Your server generates the initial administrator password. The apps contact your network's server to activate subscriptions and retrieve client updates.

**MSKVpn does not send the developer reports about your network.** We reviewed selected parts of the source code that handle access and data exchange.

- **Remote access.** We found no evidence of backdoors, a universal password or a hidden remote control channel for the developer or any other organization in the code we reviewed.
- **Telemetry.** We found no evidence of automatic reporting of connection statistics, usage, logs or crashes to the developer or other organizations.
- **Traffic and credentials.** We found no evidence of covertly sharing copies of traffic, browsing history, keys, passwords or configurations with the developer or third parties.

Posts in GitHub Issues are public. If you send information to support, the recipient can see it. Keep QR codes, profiles, keys, the console URL and full logs out of reports. [How to report a problem](README.en.md#feedback).

## What the VPN administrator can see

If someone else gave you a QR code, **the operator of that network controls the server**. Ask the operator who can access the console and backups and how long they keep logs.

| Data | How the network uses it |
| --- | --- |
| Subscription and device | The server stores the subscription name, expiry date, device association, quota and traffic counters. Clients report their version and supported features to this server for compatibility and updates. |
| Connections | The [Activity view](docs/guide.en.md#4-check-that-traffic-is-flowing) shows destination IP addresses, ports, protocols, exits, traffic volume and timestamps. It can sometimes identify the domain or service. The view covers the last 45 seconds of activity. Other records may persist beyond that window. |
| Network operations | The server keeps an administration log and operational metrics. On private networks, the controller also receives link status, latency, counters and information about active flows, including ports. |
| Server management | An authenticated administrator can change network rules, revoke access, manage nodes, use the built-in terminal and [publish client updates](docs/clients.en.md#publish-updates-in-the-console). |

## When MSKVpn contacts external services

An external service may see the source IP address, the time of the request and the data needed for that operation. Depending on the route, the IP address may belong to the device, server or exit node. Each provider sets its own terms for processing those requests.

### Automatic requests

| Function | Recipient and data |
| --- | --- |
| Finding the VPN server by name | Android may ask Cloudflare, Google or Yandex to resolve the VPN server's domain name. During a protected reconnect, Desktop may use Quad9 or Cloudflare. |
| DNS inside the VPN | The primary or backup DNS resolver receives the requested domain names. The installation template specifies Quad9 (`9.9.9.9`). The administrator can select another resolver. |
| Routing data updates | The server checks GitHub for GeoIP and GeoSite updates on a schedule and downloads the files it needs. Requests identify the resource and can include the name MSKVpn. |
| Internet connectivity checks | Depending on the configuration and node availability, the server may send test requests to its own address, Cloudflare or Google. Speed tests transfer test data. |

### Installation and actions by users or administrators

| Action | Recipient and data |
| --- | --- |
| Installing packages and setting up HTTPS | APT mirrors receive package requests. When issuing a certificate through Let's Encrypt, the server submits the domain name and the contact email if supplied. If you connect HE DNS, the provider processes requests to manage DNS records. |
| [Comparing exits](docs/route-tester.en.md) in 2.0.76 | At the administrator’s request, the controller contacts the specified destination through the selected exits. A DNS resolver may receive the hostname and the destination sees the exit IP. HTTPS checks request only the site root, omitting the path and query from the URL. |
| Zooming in on the map or looking up an address | The browser requests map tiles from OpenStreetMap. While you type, your server may send the search text to Photon before you save the location. |
| Looking up an IP address | RIPE services and the relevant regional internet registry may receive the selected public destination IP address. Refreshing cached results may repeat the request automatically. |
| Searching for an Android app to use in a rule | Google Play or RuStore may receive the search terms or package name. |
| Selecting a location for Android automation | The system geocoder may use an external provider to look up an address or coordinates. |

The sites you visit, your operating system, your hosting provider and services you connect process data according to their own settings and policies. Consider these when choosing a server and DNS provider.

## What we checked

On 26 December 2026, we reviewed selected source code for the installer, server, web console and clients. We traced console and terminal access, subscription activation, updates, traffic counters, diagnostics and requests to external services.

- We checked reports from two server test runs. Each recorded **148 passed, 53 skipped and 0 failed tests**. Completed tests included console sign-in, terminal access, sign-out and updates. Some scenarios require an isolated test environment.
- We compared five local files with the SHA-256 digests published in GitHub Releases. The server installer, APK, EXE and both DEB packages matched. You can use the [SHA-256 list](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.73/SHA256SUMS.txt) to check that your download matches the published file.

**Scope and limitations.** This was a targeted internal review. It did not include an independent audit, a complete assessment of [server](docs/components.en.md) and [client](docs/client-components.en.md) dependencies, comprehensive traffic capture or reproducible builds of every package. The findings apply to the versions listed above and the standard configuration with the features described here. This review cannot rule out every hidden mechanism under all conditions.

Copyright © 2026 iotdev.dev · MSKVpn
