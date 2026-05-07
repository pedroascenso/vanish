# Vanish - Installation Guide

## 1. System Requirements

- Windows 10 or later (64-bit)
- User-level permissions — no administrator account required for normal operation
- Network access required for license activation (internet connection)
- Access to `%APPDATA%` for settings, license, and log storage

## 2. Download

Download the latest installer from the releases page of the official repository:

1. Navigate to the [Releases](https://github.com/pedroascenso/vanish/releases) page.
2. Locate the latest release entry.
3. Under **Assets**, download `Vanish-<version>-Setup.msi`.

Save the file to a known location (e.g., your Downloads folder) before proceeding.

## 3. Installation

1. Double-click `Vanish-<version>-Setup.msi` to launch the installer.
2. If a Windows SmartScreen prompt appears, click **More info** then **Run anyway**.
3. Follow the installer dialogs to complete setup.
4. Click **Finish** when the installer completes.

The installer performs the following actions:

- installs application files to the selected directory
- registers an uninstall entry in Windows Apps & Features
- writes an install hint consumed by the application on first launch
- optionally registers the application for automatic startup (configurable after install)

No reboot is required.

## 4. First Launch

After installation, launch Vanish from the Start Menu or desktop shortcut.

Startup sequence:

1. Application starts and loads settings.
2. On the very first launch, a language picker may appear — select your preferred language and confirm.
3. The main window opens.
4. A tray icon appears in the system tray notification area.

If the main window does not open, check the system tray — Vanish may be running minimized to tray.

## 5. Initial Setup

After first launch:

1. Open the **General** page.
2. Add at least one application to the hide list using **Add Process**.
3. Open the **Triggers** page to configure cursor-zone triggers (optional).
4. Open the **Shortcuts** page to assign keyboard shortcuts (optional).
5. Click **Start Vanishing** when ready.

A 7-day free trial begins automatically. License activation is available on the **About** page.

## 6. Troubleshooting

### 6.1 Installer Blocked by SmartScreen

Windows may block unsigned or newly published installers.

Resolution:

1. Click **More info** on the SmartScreen dialog.
2. Click **Run anyway**.

If the option is not available, right-click the `.msi` file, select **Properties**, check **Unblock** under the General tab, and retry.

### 6.2 Installer Fails to Launch

If the `.msi` file does not open:

- Verify the download is complete and the file is not corrupted (re-download if necessary).
- Ensure Windows Installer service is running: open **Services** (`services.msc`) and confirm **Windows Installer** status is Running.

### 6.3 Application Does Not Launch After Install

- Check the system tray — the application may be running minimized.
- Check `%APPDATA%\Vanish\logs` for startup error entries.
- Re-run the installer and select **Repair** if the option is presented.

### 6.4 Activation Fails

- Verify network connectivity before activating.
- Confirm the license key was entered correctly.
- Retry activation — transient network errors resolve automatically on retry.

## 7. Uninstall

To remove Vanish:

1. Open **Settings** → **Apps** → **Installed apps** (Windows 11) or **Control Panel** → **Programs and Features** (Windows 10).
2. Locate **Vanish** in the list.
3. Select **Uninstall** and follow the prompts.

Uninstall behavior:

- removes application files and the uninstall entry
- runs cleanup actions for install hint and user data paths under defined conditions
- does not require a reboot

To manually remove remaining user data after uninstall, delete the `%APPDATA%\Vanish` folder.
