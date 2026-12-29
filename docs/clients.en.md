[Русский](clients.md) · **English** | [MSKVpn](../README.en.md) · [Server setup](install.en.md) · [Manage subscriptions](guide.en.md)

# Install clients and publish updates

Ask your administrator for a separate QR code for each device. The code expires if you do not activate it in time. Once you link the device, the subscription dates and data allowance determine how long it can connect. Anyone with the original PNG can use a valid invitation. Keep it private and leave it out of issue reports.

[Client release history](#versions) · [Install Linux Console](console.en.md) · [Install on UniFi](ucg.en.md)

## Choose and verify a download

Download the installer for your system from [release v2.0.75](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.75). Administrators who distribute updates through the console need the [signed ZIP bundles](#publish-updates-in-the-console).

| Device | Installer |
| --- | --- |
| Android 8.0 or later, ARM64 or x86-64 | [APK 0.6.34 · build 43](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-0.6.34.apk) |
| Windows 10 or later, x64 or ARM64 | [Universal EXE 0.1.23](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-Desktop-0.1.23-Windows-Setup.exe) |
| Debian or Ubuntu, x64 | [DEB 0.1.23 · amd64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-desktop_0.1.23_amd64.deb) |
| Debian or Ubuntu, ARM64 | [DEB 0.1.23 · arm64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-desktop_0.1.23_arm64.deb) |
| [Linux Console 0.1.23](console.en.md) · systemd, TUN | [DEB x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-console_0.1.23_amd64.deb) · [DEB ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-console_0.1.23_arm64.deb) |
| [UniFi UCG WAN 1.2.8 · Fiber / Ultra](ucg.en.md) | [Install](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Install-RU.zip) · [From 1.2.4](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/MSKVpn-UCG-WAN-1.2.8-Upgrade-from-1.2.4-RU.zip) |

**Choose a client.** Use Desktop on a graphical Linux system or Console on a dedicated headless host. The packages conflict. For a fresh UCG WAN 1.2.8 installation, use [Install-RU](ucg.en.md#p2). If you have 1.2.4, follow the [upgrade guide](ucg.en.md#p6). Testing covered only UCG Fiber and UCG Ultra A678 running UniFi OS 6.0.19 and Network 11.1.65.

Save [SHA256SUMS.txt](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/SHA256SUMS.txt) in the same folder. Check the complete SHA-256 digest before installation. If it differs, stop and download the file again. A checksum from the same release helps detect a corrupted download. To verify the origin independently, obtain the digest from a trusted source.

On Windows, open PowerShell in the download folder. Compare `Hash` with the entry for your file. If you downloaded the Android APK on your computer, substitute its filename for the EXE.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\MSKVpn-Desktop-0.1.23-Windows-Setup.exe
~~~

On Linux, run the following command in the download folder. Look for `OK` next to each file you plan to use. The `--ignore-missing` option skips files you did not download.

~~~sh
LC_ALL=C sha256sum --check --ignore-missing SHA256SUMS.txt
~~~

## Choose the app language

**Automatic** uses Russian for Russian locales and English for all others. The installer, web console and each client have separate language settings.

- **Android.** Open **Settings → App → Language**. Choose Automatic, Russian or English.
- **Windows and Linux Desktop.** Open **Settings → Application → Language**.
- **Linux Console.** Open **Settings → Language** in the local panel.

## Android 0.6.34

1. Open the APK on your phone and confirm installation.
2. In the app, go to **QR activation → Scan QR code**. If the image is on your phone, tap **Select QR image** and choose the original PNG.
3. Allow Android to create a VPN connection. Tap **Connect VPN** if the tunnel is still off.

Build 43 uses a signing certificate named `CN=AWG Access Test`. If Android reports an incompatible signature during an update, ask your administrator how to keep your access before uninstalling the app. You may need to link the device again.

## Windows 10 or later

1. Check the SHA-256 digest. The EXE has no embedded Authenticode signature.
2. Run the installer, approve the administrator prompt and choose the setup language. The installer selects the x64 or ARM64 files for your system and installs Wintun.
3. Open MSKVpn from the Start menu. Under **Add a subscription**, click **Select PNG or JSON**. Choose the original PNG your administrator saved using **Download QR**.
4. Click **Connect VPN**. Open **Details** to check the subscription name, expiration date and data allowance.

## Debian and Ubuntu

Run `dpkg --print-architecture` to identify your system. In the download folder, run just the command for your architecture.

For `amd64`

~~~sh
sudo apt install ./mskvpn-desktop_0.1.23_amd64.deb
~~~

For `arm64`

~~~sh
sudo apt install ./mskvpn-desktop_0.1.23_arm64.deb
~~~

Launch MSKVpn from the applications menu as a regular user. Approve the Polkit prompt to start the network service. Click **Select PNG or JSON**, choose the original QR image and click **Connect VPN**.

## Closing the desktop window

In Desktop 0.1.23 for Windows and Linux, clicking **×** minimizes the app to the system tray by default. An active VPN connection stays up.

- To restore the window, select **Open MSKVpn** from the tray menu. You can also launch MSKVpn again from Start or the applications menu. This helps on Linux desktops without a visible tray.
- To quit the app and disconnect the VPN, select **Quit MSKVpn** from the tray menu or the app settings.
- To make **×** disconnect the VPN and quit the app, open **Settings → When closing the window** and turn off **Minimize to the system tray**. The app remembers your choice after a restart.

## After connecting

Open the website or internal service you need. For private networks, the administrator must allow the required direction and port. If the service is unreachable, see [Troubleshoot a connection](guide.en.md#troubleshoot-a-connection).

In Desktop, open **Settings → VPN automation** to configure automatic launch and connection at startup. Kill Switch suspends direct routing exceptions. To restore direct access, explicitly disconnect the VPN or choose **Unblock network**.

If your administrator has published an update, connect to the VPN and click **Check for updates → Update to …** in Desktop. When the download finishes, click **Install …**. Once the installer starts, the app exits even if it usually minimizes to the tray.

## Publish updates in the console

[Upgrade the central server to 2.0.75](install.en.md#upgrade). For in-app updates, upload the original ZIP files containing the manifest and both signatures. Keep each archive intact.

For UCG, follow the [initial setup guide](ucg.en.md#p2). For Linux Console, download the [separate DEB](console.en.md). The screenshots show Android 0.6.33 and Desktop 0.1.22 from [release 2.0.73](#versions). Use the ZIP files in the table below for a new deployment.

| Channel | Update bundle |
| --- | --- |
| Android | [0.6.34 · build 43](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-0.6.34-android.zip) |
| Windows | [0.1.23 · x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-0.1.23-windows-amd64.zip) · [0.1.23 · ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-0.1.23-windows-arm64.zip) |
| Linux | [0.1.23 · x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-0.1.23-linux-amd64.zip) · [0.1.23 · ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.75/mskvpn-0.1.23-linux-arm64.zip) |

**Clients → Android releases.** Click **Select ZIP → Upload release**. Check that the version code is **43**. Click **Publish** if the release is not active yet.

[![Publish an Android update](android.en.png)](android.en.png)

**Clients → Windows and Linux.** Click **Select package → Verify and publish**. Repeat for each architecture you support. Both Windows channels use the same EXE, but the manifests for x64 and ARM64 differ.

[![Separate update channels for Windows and Linux](desktop.en.png)](desktop.en.png)

The in-app updater verifies the manifest with Ed25519 and ML-DSA-65. Installing an APK, EXE or DEB manually skips this manifest check.

<a id="versions"></a>

## Client releases on GitHub

Each row lists the client packages attached to that release. A dash means the release has no package for that platform. Verify each download against `SHA256SUMS.txt` from the same release.

| GitHub release | Android · build | Desktop · Windows and Linux | Linux Console | UniFi UCG WAN |
| --- | --- | --- | --- | --- |
| [2.0.75](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.75) | 0.6.34 · 43 | 0.1.23 | 0.1.23 | 1.2.8 |
| [2.0.74](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.74) | 0.6.34 · 43 | 0.1.23 | 0.1.23 | 1.2.4 |
| [2.0.73](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.73) | 0.6.33 · 42 | 0.1.22 | — | — |
| [2.0.72](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.72) | 0.6.32 · 41 | 0.1.20 | — | — |

[Client components](client-components.en.md) · [Server components](components.en.md) · [Terms of use](../LICENSE.en.md) · [Third-party notices](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.74/THIRD-PARTY-NOTICES.zip)
