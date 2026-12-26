![MSKVpn — VPN на своём сервере для Android, Windows и Linux](docs/cover.png)

# MSKVpn

**[Скачать первый релиз](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.72)** · [Пошаговая установка](docs/install.md) · [Подключение клиента](docs/clients.md) · [Галерея](docs/gallery.md) · [Скачать демо](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.72/MSKVpn-Demo-2.0.72.html)

MSKVpn позволяет развернуть VPN на своём Linux-сервере и управлять доступом из браузера. Создайте подписку для каждого устройства, задайте срок и лимит трафика, затем передайте пользователю QR-код. Для начала достаточно одного сервера. Региональные ноды можно добавить позже.

[![Обзор сети с картой серверов, задержками и числом подключённых устройств](docs/overview.png)](docs/gallery.md)

*Консоль версии 2.0.72. Серверы и показатели на снимках вымышлены. В [автономном демо](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.72/MSKVpn-Demo-2.0.72.html) можно переключать разделы без установки и подключения к серверу.*

## Скачать

| Компонент | Платформа | Установщик |
| --- | --- | --- |
| **Server 2.0.72** | Debian 12/13 или Ubuntu 24.04 · x64 и ARM64 | [Единый файл .run](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.72/MSKVpn-Server-2.0.72.run) |
| **Android 0.6.32** | Android 8.0 и новее · ARM64 и x86-64 | [APK](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.72/MSKVpn-0.6.32.apk) |
| **Desktop 0.1.20** | Windows 10 и новее · x64 и ARM64 | [Установщик EXE](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.72/MSKVpn-Desktop-0.1.20-Windows-Setup.exe) |
| **Desktop 0.1.20** | Debian и Ubuntu | [DEB x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.72/mskvpn-desktop_0.1.20_amd64.deb) · [DEB ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.72/mskvpn-desktop_0.1.20_arm64.deb) |

Перед запуском сверьте [SHA-256](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.72/SHA256SUMS.txt). [Сведения о подписях и ZIP для администраторов](docs/clients.md) помогут выбрать пакет обновления. Для подключения нужен свой сервер или приглашение от администратора сети.

## Что можно настроить

| [Доступ устройств](docs/guide.md) | [Частные сети](docs/matrix.png) |
| --- | --- |
| [![Список подписок и квоты](docs/subscriptions.png)](docs/subscriptions.png) | [![Матрица прав для отдельных служб](docs/matrix.png)](docs/matrix.png) |
| Отключайте потерянное устройство, меняйте квоту и переносите подписку. Срок действия и текущее подключение видны отдельно. | Разрешите ноутбуку `atlas` обращаться к серверу `docs` по TCP 443. Остальные порты и новые соединения в обратную сторону останутся закрыты, если их не разрешают другие правила. |

| [Маршрутизация](docs/routes.png) | [Мониторинг](docs/monitoring.png) |
| --- | --- |
| [![Правила по доменам и сетям](docs/routes.png)](docs/routes.png) | [![Ресурсы сервера и сетевой трафик](docs/monitoring.png)](docs/monitoring.png) |
| Задавайте выход через центр, регион или конкретную ноду по домену, IP, GeoIP или GeoSite. Проверьте маршрут для отдельной подписки перед применением общих правил. | Сравнивайте трафик и загрузку сервера за один интервал. В карточке ноды отдельно проверяйте канал AWG и доступ в интернет. |

## Установка и первое подключение

**[Как установить MSKVpn Server 2.0.72 — 10 шагов и 8 снимков терминала](docs/install.md)**

Для старта достаточно отдельного Linux-сервера с IPv4 и доступом по SSH. Домен понадобится, если хотите открыть панель по HTTPS. На снимке показаны вопросы мастера при выборе домена.

[![Мастер MSKVpn 2.0.72 проверяет DNS и запрашивает согласие на выпуск сертификата](docs/install-domain.png)](docs/install.md#вопросы-мастера)

1. Проверьте [систему и порты](docs/install.md#подготовка), [скачайте и проверьте пакет](docs/install.md#скачивание). Выберите [команду запуска](docs/install.md#запуск) для своего сервера.
2. Для локальной панели нажмите **Enter** на вопросе о домене. Для HTTPS укажите домен и пройдите проверку. Сохраните начальный пароль и полный адрес панели. Пароль показывается один раз.
3. [Войдите через SSH или HTTPS](docs/install.md#первый-вход), [проверьте службы](docs/install.md#проверка) и в **Подписки → Выдать QR** создайте приглашение для одного устройства.
4. На Android отсканируйте QR, на Windows или Linux выберите сохранённый PNG. Нажмите **Подключить VPN**, откройте сайт и проверьте статус **В сети** и рост счётчика трафика.

[Руководство администратора и диагностика](docs/guide.md) · [Документация](docs/README.md) · [Компоненты на GitHub](docs/components.md)

## Обратная связь

В [Issues](https://github.com/iotdev-dev/MSKVpn/issues) укажите версию, ОС, архитектуру, ожидаемое поведение и действия перед ошибкой. Не публикуйте QR-коды, профили, ключи, реальные адреса и полный URL консоли.

## Условия использования

MSKVpn доступен [только для некоммерческого использования](LICENSE.md). Исходный код собственных компонентов закрыт. В этом репозитории размещены документация и демонстрационные материалы. Установщики и клиентские обновления находятся в [Releases](https://github.com/iotdev-dev/MSKVpn/releases).

[Сторонние компоненты](docs/components.md) сохраняют свои лицензии. [Скачать уведомления авторов](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.72/THIRD-PARTY-NOTICES.zip).

Copyright © 2026 iotdev.dev · MSKVpn
