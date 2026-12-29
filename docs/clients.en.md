[Русский](clients.md) · **English** | [MSKVpn](../README.en.md) · [Server setup](install.en.md) · [Manage subscriptions](guide.en.md)

<a id="install-clients-and-publish-updates"></a>

# Connect a device to MSKVpn

**Install the app for your device first.** When you are ready to activate it, ask your administrator for a **separate QR code**. If you run the controller, open [Subscriptions → Issue QR](guide.en.md#2-create-a-subscription), fill in the details and select **Create QR → Download QR**. A phone and a laptop need two different codes. Anyone with an unexpired invitation could activate it. Share the PNG only with its intended recipient.

<a id="choose-and-verify-a-download"></a>

## Choose your device

| Where do you need the VPN? | Instructions |
| --- | --- |
| Phone or tablet | [Android 8.0 or later](#android) |
| Windows PC | [Windows 10 or later](#windows) |
| Debian or Ubuntu with a graphical desktop | [Linux Desktop](#linux) |
| A dedicated Linux host without a desktop | [Linux Console over SSH](console.en.md) |
| UniFi UCG Fiber or Ultra A678 | [Install 1.2.8](ucg.en.md#p2) · [Upgrade from 1.2.4](ucg.en.md#p6) |

[Server setup](install.en.md) is for running your own controller. If you have an invitation, go straight to the instructions for your device. [Publish client updates](#admin) · [Release history](#versions)

All files on this page come from [release 2.0.76](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.76). Use [SHA256SUMS.txt](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/SHA256SUMS.txt) from that release. If a digest differs, stop and download the file again. To verify the origin independently, obtain the digest through a trusted channel.

<a id="android"></a>

## Android 0.6.34

**[Download the APK · build 43](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-0.6.34.apk)** · Android 8.0 or later · ARM64 or x86-64

<details>
<summary>Check the APK before installation</summary>

If your phone’s file manager shows SHA-256 digests, compare the APK digest with the value below. Alternatively, download the APK on a Windows PC, open PowerShell in the download folder and run this command. Compare all 64 characters, ignoring case, then transfer the verified file to your phone.

~~~powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\MSKVpn-0.6.34.apk).Hash
~~~

~~~text
bf1e4f85e6cee908f3298548c397da4a4752fec5464ee5ac7567de7913792bda
~~~

</details>

1. In Downloads on your phone, open the APK and tap **Install**. If Android prompts you to allow installation from this source, check that you opened the MSKVpn file you downloaded. Restore the previous setting after installation.
2. Open MSKVpn and find **QR activation**. For a code on another screen, tap **Scan QR code** and allow camera access. For a PNG on this phone, tap **Select QR image** and open the file.
3. If the tunnel is still off, tap **Connect VPN**. Allow Android to set up a VPN connection when prompted.
4. Open the website or service you need. To stop the connection, tap **Disconnect VPN**.

**Updating the APK.** The signing certificate for build 43 is named `CN=AWG Access Test`. If Android reports that the signatures are incompatible, check with your administrator about how to link the device again before uninstalling the app.

<a id="windows"></a>

## Windows 10 or later

**[Download Desktop 0.1.23](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/MSKVpn-Desktop-0.1.23-Windows-Setup.exe)** · One EXE for x64 and ARM64

The EXE has no embedded Authenticode signature. Open the download folder in File Explorer, type `powershell` in the address bar and press Enter. Run the command below. Compare the result with the digest below it. All 64 characters must match, ignoring case.

~~~powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath .\MSKVpn-Desktop-0.1.23-Windows-Setup.exe).Hash
~~~

~~~text
a43b401e1774d328e6dc8d7e3485c67a6fb58f224b71920dcae3d7ecaeadccda
~~~

If the digest matches, run the EXE, approve the administrator prompt and select a language. The installer selects the right architecture and installs Wintun. Open **Start → MSKVpn**.

1. On **Add a subscription**, click **Select PNG or JSON** and open the original PNG from your administrator. Wait for your subscription name to appear. If you already have a profile, skip the import.
2. Click **Connect VPN**. Check the name, expiration date and data allowance under **Details**. Open the site or service you were given access to.

<a id="linux"></a>

## Debian and Ubuntu

**Desktop 0.1.23** requires a graphical session. If you only use SSH, see [Linux Console](console.en.md). The two packages conflict.

**1. Open a terminal on this computer.** Check its architecture and whether TUN is available.

~~~sh
dpkg --print-architecture
test -c /dev/net/tun && echo 'TUN OK'
~~~

**2.** If you see `TUN OK`, download **one** DEB matching the first command’s output — [amd64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-desktop_0.1.23_amd64.deb) · [arm64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-desktop_0.1.23_arm64.deb). Save [SHA256SUMS.txt](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/SHA256SUMS.txt) alongside it. Stop if you have a different architecture or TUN is missing.

**3.** Open a terminal in the folder containing both files and run the check.

~~~sh
LC_ALL=C sha256sum --check --ignore-missing SHA256SUMS.txt
~~~

Look for `OK` next to your specific `mskvpn-desktop_0.1.23_…deb` file. If that line is missing or the check fails, stop. In the same terminal, run the command below. It selects your architecture automatically.

~~~sh
sudo apt install "./mskvpn-desktop_0.1.23_$(dpkg --print-architecture).deb"
~~~

**4.** Open **MSKVpn** from the applications menu as a regular user. Approve the Polkit prompt to start the network service.

**5.** On **Add a subscription**, click **Select PNG or JSON** and open the original PNG from your administrator. Wait for your subscription name to appear. If you already have a profile, skip the import.

**6.** Click **Connect VPN**. Check the name, expiration date and data allowance under **Details**. Open the site or service you were given access to.

## Closing the desktop window

On Windows and Linux Desktop, **×** normally minimizes the app to the system tray. The VPN stays connected. Select **Open MSKVpn** from the tray menu or start the app again to restore the window. To quit, select **Quit MSKVpn**. Change the behavior of **×** under **Settings → Application → Minimize to tray on close**.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Expired or used QR code | Ask your administrator to check the linked device and issue a valid invitation for this device. |
| Unreadable PNG | Use the original file from **Download QR**. Screenshots and compressed images may fail. |
| The app already shows a subscription name | If the name is correct, connect without importing again. Otherwise contact your administrator. |
| The VPN connects but a service is unreachable | Test a public website. Ask your administrator to check your expiration date, quota, route and allowed port. |

## After connecting

Open the website or internal service you need. For private networks, the administrator must allow the required direction and port. If the service is unreachable, see [Troubleshoot a connection](guide.en.md#troubleshoot-a-connection).

In Desktop, open **Settings → VPN automation** to configure automatic launch and connection at startup. Kill Switch suspends direct routing exceptions. To remove the block, explicitly disconnect the VPN.

If your administrator has published an update, connect to the VPN and click **Check for updates → Update to …** in Desktop. When the download finishes, click **Install …**. Once the installer starts, the app exits even if it usually minimizes to the tray.

## Choose the app language

**Automatic** uses Russian for Russian locales and English for all others. The installer, web console and each client have separate language settings.

- **Android.** Open **Settings → App → Language**. Choose Automatic, Russian or English.
- **Windows and Linux Desktop.** Open **Settings → Application → Language**.
- **Linux Console.** Open **Settings → Language** in the local panel.

---

<a id="admin"></a>

## Publish updates in the console

[Upgrade the central server to 2.0.76](server-upgrade.en.md). For in-app updates, upload the original ZIP files containing the manifest and both signatures. Keep each archive intact.

The screenshots show Android 0.6.33 and Desktop 0.1.22 from [release 2.0.73](#versions). Use the ZIP files in the table below for a new deployment.

| Channel | Update bundle |
| --- | --- |
| Android | [0.6.34 · build 43](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-0.6.34-android.zip) |
| Windows | [0.1.23 · x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-0.1.23-windows-amd64.zip) · [0.1.23 · ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-0.1.23-windows-arm64.zip) |
| Linux | [0.1.23 · x64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-0.1.23-linux-amd64.zip) · [0.1.23 · ARM64](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/mskvpn-0.1.23-linux-arm64.zip) |

**Clients → Android releases.** Click **Select ZIP → Upload release**. Check that the version code is **43**. Click **Publish** if the release is not active yet.

[![Publish an Android update](android.en.png)](android.en.png)

**Clients → Windows and Linux.** Click **Select package → Verify and publish**. Repeat for each architecture you support. Both Windows channels use the same EXE, but the manifests for x64 and ARM64 differ.

[![Separate update channels for Windows and Linux](desktop.en.png)](desktop.en.png)

The in-app updater verifies the manifest with Ed25519 and ML-DSA-65. Installing an APK, EXE or DEB manually skips this manifest check.

<a id="versions"></a>

## Client releases on GitHub

Each row lists the client packages attached to that release. A dash means the release has no package for that platform. Verify each download against `SHA256SUMS.txt` from the same release.

**Upgrading only the server from 2.0.75?** The client downloads are byte-for-byte identical. Keep the clients you already installed from that release.

| GitHub release | Android · build | Desktop · Windows and Linux | Linux Console | UniFi UCG WAN |
| --- | --- | --- | --- | --- |
| [2.0.76](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.76) | 0.6.34 · 43 | 0.1.23 | 0.1.23 | 1.2.8 |
| [2.0.75](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.75) | 0.6.34 · 43 | 0.1.23 | 0.1.23 | 1.2.8 |
| [2.0.74](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.74) | 0.6.34 · 43 | 0.1.23 | 0.1.23 | 1.2.4 |
| [2.0.73](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.73) | 0.6.33 · 42 | 0.1.22 | — | — |
| [2.0.72](https://github.com/iotdev-dev/MSKVpn/releases/tag/v2.0.72) | 0.6.32 · 41 | 0.1.20 | — | — |

[Client components](client-components.en.md) · [Server components](components.en.md) · [Terms of use](../LICENSE.en.md) · [Third-party notices](https://github.com/iotdev-dev/MSKVpn/releases/download/v2.0.76/THIRD-PARTY-NOTICES.zip)
