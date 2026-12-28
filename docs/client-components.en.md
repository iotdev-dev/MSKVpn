[Русский](client-components.md) · **English**

# Third-party components in MSKVpn clients

[Home](../README.en.md) · [Client setup](clients.en.md) · [Server components](components.en.md) · [Licences and notices (ZIP)](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/THIRD-PARTY-NOTICES.zip)

The MSKVpn Server 2.0.74 release includes **Android 0.6.34** (version code 43) and **Desktop 0.1.23** for Windows and Linux. For some builds the Version column shows a short commit ID. The linked project pages may show a newer release.

## Linux Console and UniFi

[Linux Console](console.en.md) ships as a separate Debian and Ubuntu package. [UCG WAN 1.2.4](ucg.en.md) uses [AmneziaWG Go](https://github.com/amnezia-vpn/amneziawg-go), [gozxing](https://github.com/makiuchi-d/gozxing) and [miekg/dns](https://github.com/miekg/dns). The UniFi Install-RU ZIP includes the `licenses` directory with third-party notices.

## Shared components

| Project | Version | Purpose |
| --- | --- | --- |
| [AmneziaWG Go](https://github.com/amnezia-vpn/amneziawg-go) | 3.1.20261221 | VPN engine |
| [Hysteria Core](https://github.com/HyNetworks/hysteria) | 2.14.0 | Fallback transport |
| [HyNetworks quic-go](https://github.com/HyNetworks/quic-go) · [QPACK](https://github.com/quic-go/qpack) | `2895f039137a` · 0.6.0 | QUIC and HTTP/3 header compression |
| [miekg/dns](https://github.com/miekg/dns) · [Gorilla WebSocket](https://github.com/gorilla/websocket) | 1.1.73 · 1.5.3 | DNS and WebSocket communication |
| [CIRCL](https://github.com/cloudflare/circl) · [uTLS](https://github.com/refraction-networking/utls) | 1.6.5 · 1.8.2 | Cryptographic operations and TLS |
| [Brotli](https://github.com/andybalholm/brotli) · [klauspost/compress](https://github.com/klauspost/compress) | 1.1.0 · 1.17.9 | Data compression |
| [Go YAML](https://github.com/yaml/go-yaml) · [Objx](https://github.com/stretchr/objx) · [Testify](https://github.com/stretchr/testify) | 3.0.5 · 0.5.3 · 1.12.1 | Supporting modules included in the builds |

The Hysteria and quic-go modules appear in build metadata as `github.com/apernet/hysteria/core/v2` and `github.com/apernet/quic-go`. HyNetworks hosts both projects on GitHub.

## Android

| Project | Version | Purpose |
| --- | --- | --- |
| [AmneziaWG Android](https://github.com/amnezia-vpn/amneziawg-android) | `5c16489e2cd9` | Selected Java classes and the interface to the native engine |
| [ZXing Core](https://github.com/zxing/zxing) | 3.5.4 | QR code scanning |
| [gVisor](https://github.com/gvisor/gvisor) · [Google BTree](https://github.com/google/btree) | `1f7806d17489` · 1.1.3 | Network stack and data structures |

The MSKVpn adaptation of AmneziaWG Android removes annotation dependencies from the selected Java classes. It also changes how the engine’s Android API starts a tunnel, attaches the packet filter and releases resources. These changes apply to the MSKVpn build.

## Desktop

| Platform | Project | Version | Purpose |
| --- | --- | --- | --- |
| Windows and Linux | [Gio](https://github.com/gioui/gio) · [Gio X](https://github.com/gioui/gio-x) · [Gio Shader](https://pkg.go.dev/gioui.org/shader) | 0.9.0 · 0.9.0 · 1.0.8 | User interface and rendering |
| Windows and Linux | [Go Text](https://github.com/go-text/typesetting) · [Go Image](https://github.com/golang/image) | 0.3.0 · 0.26.0 | Text layout, images and Go fonts |
| Windows and Linux | [gozxing](https://github.com/makiuchi-d/gozxing) | 0.1.1 | QR code scanning |
| Windows | [WireGuard for Windows](https://github.com/WireGuard/wireguard-windows) | 1.1.1 | The `winipcfg` package for configuring network interfaces |
| Windows | [Wintun](https://github.com/WireGuard/wintun) · [Wintun Go](https://git.zx2c4.com/wintun-go/) | Go module `0fa3db229ce2` | Virtual network adapter and its Go bindings |
| Windows | [Tailscale WF](https://github.com/tailscale/wf) · [netipx](https://github.com/go4org/netipx) | `6fbb0a674ee6` · `7e7bdc8411bf` | Windows Filtering Platform and IP address handling |
| Windows | [NSIS](https://github.com/nsis-dev/nsis) | — | Installer |
| Linux | [fyne.io/systray](https://github.com/fyne-io/systray) | 1.12.2 | System tray icon and menu |
| Linux | [godbus/dbus](https://github.com/godbus/dbus) | 5.1.0 | D-Bus communication |

The prebuilt `wintun.dll` is subject to the [Wintun distribution terms](https://www.wintun.net/). The Windows installation package includes a copy of those terms.

## Go runtime and modules

The native client components use [Go](https://github.com/golang/go) 1.26.11, [x/crypto](https://github.com/golang/crypto) 0.54.0, [x/net](https://github.com/golang/net) 0.57.0, [x/sys](https://github.com/golang/sys) 0.47.0 and [x/text](https://github.com/golang/text) 0.40.0.

- Android uses [x/exp](https://github.com/golang/exp) `9bf2ced13842` and [x/time](https://github.com/golang/time) 0.15.0.
- Desktop uses [x/exp and x/exp/shiny](https://github.com/golang/exp) `7e4ce0ab07d0` and [x/xerrors](https://github.com/golang/xerrors) `5ec99f83aff1`.

The [MSKVpn licence](../LICENSE.en.md) covers the project’s own components. The authors of the listed third-party projects retain their rights. See each component’s licence and [accompanying notices](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/THIRD-PARTY-NOTICES.zip) for its terms of use.
