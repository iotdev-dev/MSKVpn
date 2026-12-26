[Русский](CHANGELOG.md) · **English** · [Home](README.en.md)

# MSKVpn changelog

## [2.0.73](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.73) · December 26, 2026

**Server 2.0.73 · Android 0.6.33 (build 42) · Desktop 0.1.22**

### Language settings

- The server setup wizard now supports English and Russian. Press **2** for English, **1** for Russian or **Enter** to use the server locale. Automatic mode selects Russian for Russian locales and English for all other locales.
- Choose the language in the web console before signing in. The browser remembers your choice. Save any edits before switching languages because the page reloads. The public website has separate language settings.
- Choose a language on the Android home screen. On Windows and Linux, select a language when adding a subscription or in the app settings. The Windows installer also offers a language choice. The installer, console and apps remember their settings independently.

### Windows and Linux

- Closing the window with **×** now minimizes MSKVpn to the system tray by default. An active VPN connection stays up. Use the tray menu to reopen the window or quit.
- To quit when closing the window, turn off **Settings → When closing the window → Minimize to the system tray**. The app remembers this setting across restarts.
- If the icon is hidden, launch MSKVpn again from the applications menu to bring the window back. Starting the built-in update exits the client regardless of the tray setting.

### Upgrading from 2.0.72

1. [Back up and upgrade the central server](docs/install.en.md#upgrade) using the standard `MSKVpn-Server-2.0.73.run` installer. Check the version and both services.
2. To distribute updates through the console, [publish the five signed ZIP bundles](docs/clients.en.md#publish-updates-in-the-console). For manual installation, use the APK, EXE or DEB.
3. Connect a device, load a website and check its **Online** status and traffic counter in the console.

The [English documentation](docs/README.en.md) and [Russian documentation](docs/README.md) cover installation, QR invitations and package selection. Each language has its own [interactive tour](docs/gallery.en.md).

## [2.0.72](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.72) · December 26, 2026

First public release. The server and web console support QR activation, subscriptions, private networks and routing through regional nodes. Clients are available for Android, Windows and Linux.

