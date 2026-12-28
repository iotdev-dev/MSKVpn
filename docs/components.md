**Русский** · [English](components.en.md)

# Сторонние компоненты MSKVpn

[На главную](../README.md) · [Руководство](guide.md) · [Клиенты Android, Windows и Linux](client-components.md) · [Лицензии и уведомления (ZIP)](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/THIRD-PARTY-NOTICES.zip)

Версии относятся к **MSKVpn Server 2.0.74**. Ссылки ведут в репозитории авторов или каталог модулей Go. Для сборок без номера релиза указан короткий идентификатор коммита. Версии библиотек в [клиентах](client-components.md) могут отличаться.

## Сервер и сетевые протоколы

| Компонент | Версия | Задача |
| --- | --- | --- |
| [AmneziaWG Go](https://github.com/amnezia-vpn/amneziawg-go) | 3.1.20261221 | VPN-туннель |
| [Hysteria Core](https://github.com/HyNetworks/hysteria) | 2.14.0 | Резервный транспорт |
| [HyNetworks quic-go](https://github.com/HyNetworks/quic-go) · [QPACK](https://github.com/quic-go/qpack) | `2895f039137a` · 0.6.0 | QUIC и сжатие заголовков HTTP/3 |
| [Cloudflare CIRCL](https://github.com/cloudflare/circl) · [uTLS](https://github.com/refraction-networking/utls) | 1.6.5 · 1.8.2 | Криптографические операции и TLS |
| [miekg/dns](https://github.com/miekg/dns) | 1.1.73 | Обработка DNS-запросов |
| [SQLite для Go](https://pkg.go.dev/modernc.org/sqlite) | 1.62.0 | Локальное хранение данных |
| [Gorilla WebSocket](https://github.com/gorilla/websocket) · [PTY](https://github.com/creack/pty) | 1.5.3 · 1.1.24 | Веб-соединение и псевдотерминал |
| [go-qrcode](https://github.com/skip2/go-qrcode) | `da1b6568686e` | Генерация QR-кодов приглашений |
| [apkparser](https://github.com/avast/apkparser) · [apkverifier](https://github.com/avast/apkverifier) | `7294e274bf65` · `d0e1a791cd5a` | Чтение и проверка пакетов Android |

## Веб-консоль и публичная страница

| Компонент | Применение |
| --- | --- |
| [xterm.js](https://github.com/xtermjs/xterm.js) и FitAddon | Терминал в браузере и подгонка размера окна |
| [Natural Earth](https://github.com/nvkelso/natural-earth-vector) 5.1.2 | Основа карты мира, масштаб 1:110 млн |
| [React и React DOM](https://github.com/react/react) 19.2.6, Scheduler 0.27.0 | Страница сервера и её редактор |
| [Lucide React](https://github.com/lucide-icons/lucide) 1.31.0 | Значки интерфейса |
| [Zod](https://github.com/colinhacks/zod) 3.25.76 | Проверка структуры данных страницы |

## Другие зависимости сервера

- **Среда выполнения** — [Go](https://github.com/golang/go) 1.26.11 и модули [x/crypto](https://github.com/golang/crypto), [x/net](https://github.com/golang/net), [x/sys](https://github.com/golang/sys), [x/text](https://github.com/golang/text), [x/exp](https://github.com/golang/exp).
- **Сжатие** — [Brotli](https://github.com/andybalholm/brotli) и [klauspost/compress](https://github.com/klauspost/compress).
- **Работа с данными** — [Go YAML](https://github.com/yaml/go-yaml), [Google UUID](https://github.com/google/uuid), [go-humanize](https://github.com/dustin/go-humanize), [bigfft](https://github.com/remyoudompheng/bigfft), [libc](https://pkg.go.dev/modernc.org/libc), [mathutil](https://pkg.go.dev/modernc.org/mathutil) и [memory](https://pkg.go.dev/modernc.org/memory).
- **Вспомогательные библиотеки** — [Objx](https://github.com/stretchr/objx) и [Testify](https://github.com/stretchr/testify).

## Лицензии

[Условия MSKVpn](../LICENSE.md) распространяются на собственные компоненты проекта. У сторонних программ, данных и библиотек сохраняются их лицензии. Тексты лицензий и уведомления авторов доступны в архиве [THIRD-PARTY-NOTICES.zip](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/THIRD-PARTY-NOTICES.zip). Изменения в AmneziaWG Android перечислены в [описании клиентских компонентов](client-components.md).
