**Русский** · [English](README.en.md) · [Список изменений](CHANGELOG.md) · [Документация](docs/README.md) · [Сравнение](docs/compare.md) · [Конфиденциальность](PRIVACY.md) · [Скачать документацию RU + EN](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-Docs-2.0.76-RU-EN.zip)

![MSKVpn — VPN на своём сервере для Android, Windows и Linux](docs/cover.png)

# MSKVpn — свой VPN-сервер с AmneziaWG и веб-панелью

**[Скачать 2.0.76](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.76)** · [С чего начать](#с-чего-начать) · [Подключение клиента](docs/clients.md) · [UniFi](docs/ucg.md) · [Галерея](docs/gallery.md) · [Скачать демо](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.73/MSKVpn-Demo-2.0.73.html)

Разверните MSKVpn на своём VPS с Debian или Ubuntu. В веб-панели задайте срок доступа и лимит трафика для каждого устройства, затем отправьте приглашение по QR-коду. Подключите Android, Windows, Linux или шлюз UniFi Cloud Gateway.

Для начала достаточно одного сервера. Можно открыть ноутбуку доступ к домашнему порталу по TCP 443, а позже добавить региональные ноды и выбирать выход для отдельных сайтов по домену или IP.

## С чего начать

| Ваша задача | Инструкция |
| --- | --- |
| Мне выдали QR-код | Установите клиент для [Android](docs/clients.md#android), [Windows](docs/clients.md#windows), [Linux с рабочим столом](docs/clients.md#linux) или [Linux без рабочего стола](docs/console.md). Свой сервер не нужен. |
| У меня пустой VPS | [Установите сервер](docs/install.md), войдите в веб-консоль и [выдайте QR-код](docs/guide.md#2-создайте-подписку) для первого устройства. |
| У меня шлюз UniFi | [Первая установка на Fiber или Ultra](docs/ucg.md#p2) · [Обновление с 1.2.4 без QR](docs/ucg.md#p6) |
| Мой сервер уже работает | [Обновление с 2.0.75 Standard](docs/server-upgrade.md) · [Раздача обновлений приложений](docs/clients.md#admin) |
| Хочу проверить доступ к сайту через разные ноды | [Сравнить выходы без изменения маршрутов](docs/route-tester.md) |

**[Конфиденциальность и доступ](PRIVACY.md)** · Установка MSKVpn не даёт разработчику доступа к вашей сети. При выборочной проверке кода выпуска 2.0.73 не обнаружены бэкдоры, скрытое управление или автоматическая отправка телеметрии, журналов и статистики разработчику либо сторонним организациям. [Что видит администратор](PRIVACY.md#что-видит-администратор-vpn) · [Запросы к внешним службам](PRIVACY.md#когда-mskvpn-обращается-к-внешним-службам) · [Границы проверки](PRIVACY.md#что-именно-проверено)

**[Новое в 2.0.76](CHANGELOG.md)** · [Сравните до трёх выходов для сайта](docs/route-tester.md) до изменения маршрутов. Посмотрите, через какой выход сайт отвечает стабильнее, и проверьте правило на одной подписке. Обновляется только сервер.

[![Обзор сети с картой серверов, задержками и числом подключённых устройств](docs/overview.png)](docs/gallery.md)

*Консоль версии 2.0.73. Серверы и показатели на снимках вымышлены. В [автономном демо](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.73/MSKVpn-Demo-2.0.73.html) можно переключать разделы без установки и подключения к серверу.*

## Скачать

| Компонент | Платформа | Установщик |
| --- | --- | --- |
| **[Server 2.0.76 Standard](docs/install.md)** | Debian 12/13 или Ubuntu 24.04 · x64 и ARM64 | [Единый файл .run](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-Server-2.0.76.run) |
| **[Android 0.6.34](docs/clients.md#android)** | Android 8.0 и новее · ARM64 и x86-64 | [APK](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-0.6.34.apk) |
| **[Desktop 0.1.23](docs/clients.md#windows)** | Windows 10 и новее · x64 и ARM64 | [Установщик EXE](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-Desktop-0.1.23-Windows-Setup.exe) |
| **[Desktop 0.1.23](docs/clients.md#linux)** | Debian и Ubuntu | [DEB x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-desktop_0.1.23_amd64.deb) · [DEB ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-desktop_0.1.23_arm64.deb) |
| **[Linux Console 0.1.23](docs/console.md)** | Debian и Ubuntu без рабочего стола | [DEB x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-console_0.1.23_amd64.deb) · [DEB ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-console_0.1.23_arm64.deb) |
| **[UCG WAN 1.2.8](docs/ucg.md)** | UCG Fiber · UCG Ultra (A678) | [Установка](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-UCG-WAN-1.2.8-Install-RU.zip) · [Обновление с 1.2.4](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip) |

**UniFi** · Для первой установки нужен `setup.sh` и QR-код. Для перехода с 1.2.4 используйте `upgrade.sh` из отдельного ZIP. [Памятка для первой установки](docs/MSKVpn-UCG-1.2.8-Quickstart-RU.pdf) · [Проверка и восстановление](docs/ucg.md#p7)

Перед запуском сверьте [SHA-256](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/SHA256SUMS.txt). [Сведения о подписях и ZIP для администраторов](docs/clients.md#admin) помогут выбрать пакет обновления. Для подключения нужен свой сервер или приглашение от администратора сети.

## Что можно настроить

| [QR-коды и лимиты трафика](docs/guide.md#2-создайте-подписку) | [Доступ по портам в частной сети](docs/guide.md#6-разрешите-доступ-к-одной-службе-в-частной-сети) |
| --- | --- |
| [![Список подписок и квоты](docs/subscriptions.png)](docs/subscriptions.png) | [![Матрица прав для отдельных служб](docs/matrix.png)](docs/matrix.png) |
| Отключайте потерянное устройство, меняйте квоту и переносите подписку. Срок действия и текущее подключение видны отдельно. | Разрешите ноутбуку `atlas` обращаться к серверу `docs` по TCP 443. Остальные порты и новые соединения в обратную сторону останутся закрыты, если их не разрешают другие правила. |

| [Маршрутизация по доменам и IP](docs/guide.md#5-выберите-выход-для-сайта) | [Проверка подключений и трафика](docs/guide.md#4-убедитесь-что-трафик-проходит) |
| --- | --- |
| [![Правила по доменам и сетям](docs/routes.png)](docs/routes.png) | [![Ресурсы сервера и сетевой трафик](docs/monitoring.png)](docs/monitoring.png) |
| Задавайте выход через центр, регион или конкретную ноду по домену, IP, GeoIP или GeoSite. Проверьте маршрут для отдельной подписки перед применением общих правил. | Сравнивайте трафик и загрузку сервера за один интервал. В карточке ноды отдельно проверяйте канал AWG и доступ в интернет. |

## Установка VPN-сервера на Debian или Ubuntu

Для новой установки нужен отдельный Linux-сервер с публичным IPv4 и доступом по SSH. Начать можно без домена. В этом случае веб-консоль открывается через SSH-туннель.

[![Выбор языка мастера установки 2.0.73](docs/install-language.png)](docs/install.md#запуск)

[Установка с нуля](docs/install.md) · [Обновление с резервной копией](docs/server-upgrade.md) · [Выдача первой подписки](docs/guide.md#2-создайте-подписку)

## Как выбрать VPN для своего сервера

Если вы уже используете [wg-easy](docs/compare.md#mskvpn-и-wg-easy) или [AmneziaVPN](docs/compare.md#mskvpn-и-amneziavpn), проверьте, как пользователи получают доступ и где задаются маршруты. В [сравнении MSKVpn с шестью проектами](docs/compare.md) также разобраны awg-easy, 3X-UI, Lamnezia и NetBird.

### Можно ли использовать один QR-код на телефоне и ноутбуке?

Создайте [отдельную подписку для каждого устройства](docs/guide.md#2-создайте-подписку). Так вы сможете отключить потерянный телефон, сохранив доступ на ноутбуке. Срок QR ограничивает время на активацию. Например, код можно выдать на 10 минут, а доступ к VPN на 30 дней с лимитом 30 ГиБ.

### Как направить только один сайт через другую страну?

Добавьте ноду в нужной стране и [задайте правило для домена в маршрутах подписки](docs/guide.md#5-выберите-выход-для-сайта). Выберите регион, если нужен резервный выход. Если выбрать конкретную ноду, при её отказе трафик по правилу будет заблокирован.

### Как открыть доступ только к одной службе в домашней сети?

В [матрице прав](docs/guide.md#6-разрешите-доступ-к-одной-службе-в-частной-сети) укажите устройство-источник, получателя, протокол и порт. Например, разрешите ноутбуку HTTPS по TCP 443. Проверьте права в других группах и сетевой экран получателя.

## Обратная связь

В [Issues](https://github.com/iotdev-dev/MSKVpn/issues) укажите версию, ОС, архитектуру, ожидаемое поведение и действия перед ошибкой. Не публикуйте QR-коды, профили, ключи, реальные адреса и полный URL консоли.

## Условия использования

MSKVpn доступен [только для некоммерческого использования](LICENSE.md). Исходный код собственных компонентов закрыт. В этом репозитории размещены документация и демонстрационные материалы. Установщики и клиентские обновления находятся в [Releases](https://github.com/iotdev-dev/MSKVpn/releases).

[Сторонние компоненты](docs/components.md) сохраняют свои лицензии. [Скачать уведомления авторов](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/THIRD-PARTY-NOTICES.zip).

Copyright © 2026 iotdev.dev · MSKVpn
