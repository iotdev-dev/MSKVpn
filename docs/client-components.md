**Русский** · [English](client-components.en.md)

# Сторонние компоненты клиентов MSKVpn

[Главная](../README.md) · [Установка клиентов](clients.md) · [Компоненты сервера](components.md) · [Лицензии и уведомления (ZIP)](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/THIRD-PARTY-NOTICES.zip)

В выпуск MSKVpn Server 2.0.74 входят **Android 0.6.34** (код версии 43) и **Desktop 0.1.23** для Windows и Linux. В колонке «Версия» для отдельных сборок указан короткий идентификатор коммита. Ссылки ведут на страницы проектов, где текущий выпуск может быть новее.

## Linux Console и UniFi

[Linux Console](console.md) поставляется отдельным пакетом для Debian и Ubuntu. [UCG WAN 1.2.4](ucg.md) использует [AmneziaWG Go](https://github.com/amnezia-vpn/amneziawg-go), [gozxing](https://github.com/makiuchi-d/gozxing) и [miekg/dns](https://github.com/miekg/dns). В архиве Install-RU для UniFi сохранена папка `licenses` с уведомлениями сторонних авторов.

## Общие компоненты

| Проект | Версия | Назначение |
| --- | --- | --- |
| [AmneziaWG Go](https://github.com/amnezia-vpn/amneziawg-go) | 3.1.20261221 | Движок VPN |
| [Hysteria Core](https://github.com/HyNetworks/hysteria) | 2.14.0 | Резервный транспорт |
| [HyNetworks quic-go](https://github.com/HyNetworks/quic-go) · [QPACK](https://github.com/quic-go/qpack) | `2895f039137a` · 0.6.0 | QUIC и сжатие заголовков HTTP/3 |
| [miekg/dns](https://github.com/miekg/dns) · [Gorilla WebSocket](https://github.com/gorilla/websocket) | 1.1.73 · 1.5.3 | DNS и обмен данными по WebSocket |
| [CIRCL](https://github.com/cloudflare/circl) · [uTLS](https://github.com/refraction-networking/utls) | 1.6.5 · 1.8.2 | Криптографические операции и TLS |
| [Brotli](https://github.com/andybalholm/brotli) · [klauspost/compress](https://github.com/klauspost/compress) | 1.1.0 · 1.17.9 | Сжатие данных |
| [Go YAML](https://github.com/yaml/go-yaml) · [Objx](https://github.com/stretchr/objx) · [Testify](https://github.com/stretchr/testify) | 3.0.5 · 0.5.3 · 1.12.1 | Вспомогательные модули в составе сборок |

В метаданных сборки Hysteria и quic-go используют пути модулей `github.com/apernet/hysteria/core/v2` и `github.com/apernet/quic-go`. На GitHub эти проекты размещены в организации HyNetworks.

## Android

| Проект | Версия | Назначение |
| --- | --- | --- |
| [AmneziaWG Android](https://github.com/amnezia-vpn/amneziawg-android) | `5c16489e2cd9` | Выбранные Java-классы и слой связи с нативным движком |
| [ZXing Core](https://github.com/zxing/zxing) | 3.5.4 | Чтение QR-кодов |
| [gVisor](https://github.com/gvisor/gvisor) · [Google BTree](https://github.com/google/btree) | `1f7806d17489` · 1.1.3 | Сетевой стек и структуры данных |

При адаптации AmneziaWG Android для MSKVpn из Java-классов убраны зависимости от аннотаций. В Android API движка изменены запуск туннеля, подключение фильтра пакетов и освобождение ресурсов. Эти изменения относятся к сборке MSKVpn.

## Desktop

| Платформа | Проект | Версия | Назначение |
| --- | --- | --- | --- |
| Windows и Linux | [Gio](https://github.com/gioui/gio) · [Gio X](https://github.com/gioui/gio-x) · [Gio Shader](https://pkg.go.dev/gioui.org/shader) | 0.9.0 · 0.9.0 · 1.0.8 | Интерфейс и отрисовка |
| Windows и Linux | [Go Text](https://github.com/go-text/typesetting) · [Go Image](https://github.com/golang/image) | 0.3.0 · 0.26.0 | Вёрстка текста, изображения и шрифты Go |
| Windows и Linux | [gozxing](https://github.com/makiuchi-d/gozxing) | 0.1.1 | Чтение QR-кодов |
| Windows | [WireGuard for Windows](https://github.com/WireGuard/wireguard-windows) | 1.1.1 | Пакет `winipcfg` для настройки сетевых интерфейсов |
| Windows | [Wintun](https://github.com/WireGuard/wintun) · [Wintun Go](https://git.zx2c4.com/wintun-go/) | Go-модуль `0fa3db229ce2` | Виртуальный сетевой адаптер и доступ к нему из Go |
| Windows | [Tailscale WF](https://github.com/tailscale/wf) · [netipx](https://github.com/go4org/netipx) | `6fbb0a674ee6` · `7e7bdc8411bf` | Windows Filtering Platform и работа с IP-адресами |
| Windows | [NSIS](https://github.com/nsis-dev/nsis) | — | Установщик |
| Linux | [fyne.io/systray](https://github.com/fyne-io/systray) | 1.12.2 | Значок и меню в системном трее |
| Linux | [godbus/dbus](https://github.com/godbus/dbus) | 5.1.0 | Взаимодействие с D-Bus |

Для готовой библиотеки `wintun.dll` действуют [условия поставки Wintun](https://www.wintun.net/). Текст этих условий входит в установочный комплект Windows.

## Среда выполнения и модули Go

Нативные части клиентов собраны с помощью [Go](https://github.com/golang/go) 1.26.11. В них входят [x/crypto](https://github.com/golang/crypto) 0.54.0, [x/net](https://github.com/golang/net) 0.57.0, [x/sys](https://github.com/golang/sys) 0.47.0 и [x/text](https://github.com/golang/text) 0.40.0.

- Android использует [x/exp](https://github.com/golang/exp) `9bf2ced13842` и [x/time](https://github.com/golang/time) 0.15.0.
- Desktop использует [x/exp и x/exp/shiny](https://github.com/golang/exp) `7e4ce0ab07d0` и [x/xerrors](https://github.com/golang/xerrors) `5ec99f83aff1`.

[Условия MSKVpn](../LICENSE.md) распространяются на собственные компоненты проекта. Права на перечисленные сторонние проекты сохраняются за их авторами. Условия использования каждого компонента приведены в его лицензии и [сопроводительных уведомлениях](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/THIRD-PARTY-NOTICES.zip).
