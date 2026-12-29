[Русский](components.md) · **English**

# Third-party components in MSKVpn

[Home](../README.en.md) · [Administrator guide](guide.en.md) · [Android, Windows and Linux clients](client-components.en.md) · [Licences and notices (ZIP)](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/THIRD-PARTY-NOTICES.zip)

The versions below apply to **MSKVpn Server 2.0.75**. Links lead to the authors’ repositories or the Go module directory. Short commit IDs identify builds without a release number. [Client applications](client-components.en.md) may use different versions of these libraries.

## Server and network protocols

| Component | Version | Purpose |
| --- | --- | --- |
| [AmneziaWG Go](https://github.com/amnezia-vpn/amneziawg-go) | 3.1.20261221 | VPN tunnel |
| [Hysteria Core](https://github.com/HyNetworks/hysteria) | 2.14.0 | Fallback transport |
| [HyNetworks quic-go](https://github.com/HyNetworks/quic-go) · [QPACK](https://github.com/quic-go/qpack) | `2895f039137a` · 0.6.0 | QUIC and HTTP/3 header compression |
| [Cloudflare CIRCL](https://github.com/cloudflare/circl) · [uTLS](https://github.com/refraction-networking/utls) | 1.6.5 · 1.8.2 | Cryptographic operations and TLS |
| [miekg/dns](https://github.com/miekg/dns) | 1.1.73 | DNS request handling |
| [SQLite for Go](https://pkg.go.dev/modernc.org/sqlite) | 1.62.0 | Local data storage |
| [Gorilla WebSocket](https://github.com/gorilla/websocket) · [PTY](https://github.com/creack/pty) | 1.5.3 · 1.1.24 | WebSocket connections and a pseudoterminal |
| [go-qrcode](https://github.com/skip2/go-qrcode) | `da1b6568686e` | QR codes for device invitations |
| [apkparser](https://github.com/avast/apkparser) · [apkverifier](https://github.com/avast/apkverifier) | `7294e274bf65` · `d0e1a791cd5a` | Android package parsing and verification |

## Web console and public website

| Component | Purpose |
| --- | --- |
| [xterm.js](https://github.com/xtermjs/xterm.js) and FitAddon | Browser terminal and automatic fitting to the available space |
| [Natural Earth](https://github.com/nvkelso/natural-earth-vector) 5.1.2 | Base map at a scale of 1 in 110 million |
| [React and React DOM](https://github.com/react/react) 19.2.6, Scheduler 0.27.0 | Public website and site editor |
| [Lucide React](https://github.com/lucide-icons/lucide) 1.31.0 | Interface icons |
| [Zod](https://github.com/colinhacks/zod) 3.25.76 | Website data validation |

## Other server dependencies

- **Runtime** — [Go](https://github.com/golang/go) 1.26.11 and the [x/crypto](https://github.com/golang/crypto), [x/net](https://github.com/golang/net), [x/sys](https://github.com/golang/sys), [x/text](https://github.com/golang/text) and [x/exp](https://github.com/golang/exp) modules.
- **Compression** — [Brotli](https://github.com/andybalholm/brotli) and [klauspost/compress](https://github.com/klauspost/compress).
- **Data handling** — [Go YAML](https://github.com/yaml/go-yaml), [Google UUID](https://github.com/google/uuid), [go-humanize](https://github.com/dustin/go-humanize), [bigfft](https://github.com/remyoudompheng/bigfft), [libc](https://pkg.go.dev/modernc.org/libc), [mathutil](https://pkg.go.dev/modernc.org/mathutil) and [memory](https://pkg.go.dev/modernc.org/memory).
- **Supporting libraries** — [Objx](https://github.com/stretchr/objx) and [Testify](https://github.com/stretchr/testify).

## Licences

The [MSKVpn licence](../LICENSE.en.md) covers the project’s own components. Third-party software, data and libraries retain their respective licences. Download [THIRD-PARTY-NOTICES.zip](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/THIRD-PARTY-NOTICES.zip) for the licence texts and copyright notices. The [client component list](client-components.en.md) describes changes to AmneziaWG Android.
