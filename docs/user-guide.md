# Vanish - User Guide

## 1. Overview

Vanish hides and restores selected application windows on Windows using configurable triggers and shortcuts. This guide explains installation, setup, daily use, troubleshooting, and operational constraints.

## 2. System Requirements

- Windows 10 or later (64-bit)
- Installed Vanish package
- user-level access to `%APPDATA%` and HKCU registry for preferences/startup settings

## 3. Installation

1. Launch `Vanish-<version>-Setup.msi`.
2. Complete installer dialogs.
3. Start Vanish after installation.

Installer notes:

- installer enforces Windows version/architecture prerequisites
- installer may write language hint consumed on first app launch

## 4. First Launch

Startup sequence (user-visible):

1. app starts
2. settings and theme are applied
3. language is resolved
4. language picker may appear on first run
5. main window opens

## 5. Main Window Navigation

Pages:

- General
- Triggers
- Shortcuts
- About

## 6. Configure Excluded Apps (Hide List)

1. Open General page.
2. Select Add Process.
3. In Process Selector, choose target windows.
4. Confirm selection.

Tips:

- selector lists visible top-level windows
- use search to filter quickly
- remove entries using row remove action

## 7. Start and Stop Vanishing

### 7.1 Start

- click Start Vanishing in General page or tray menu.

Start prerequisites:

- at least one hide-list entry
- active trial/license
- system not already active

### 7.2 Stop

- click Stop Vanishing in General page or tray menu.

Stop behavior:

- disables trigger handling
- restores currently hidden windows

## 8. Configure Triggers

Open Triggers page.

### 8.1 Zone Assignment

1. click current vanish or restore zone marker
2. click new zone
3. value persists automatically

Rule:

- vanish and restore zones cannot overlap

### 8.2 Debounce

- adjust debounce milliseconds through provided controls
- invalid text input shows validation message

## 9. Configure Shortcuts

Open Shortcuts page.

Supported shortcut roles:

- Start/Stop toggle
- Vanish/Restore toggle
- Toggle App Visibility

Assignment flow:

1. begin capture for target role
2. press desired key combination
3. assignment is saved

## 10. Tray Usage

Tray menu actions:

- Start/Stop Vanishing
- Add Processes
- Hide Me
- Exit

Behavior details:

- Hide Me toggles app window/tray visibility behavior
- Exit restores hidden windows before shutdown

## 11. About Page Settings

### 11.1 Start with Windows

- toggle to enable/disable startup registration

### 11.2 Language

- select preferred language from supported options
- changes apply at runtime

### 11.3 Theme

- choose Light or Dark
- persists to settings and applies globally

### 11.4 License Activation

- view current trial/license state
- enter key and activate
- read localized activation feedback

## 12. Licensing and Trial Behavior

- trial length: 7 days
- activation requires network access
- after activation, local verification supports offline startup licensing checks

## 13. Data Locations

- settings: `%APPDATA%\Vanish\settings.json`
- license: `%APPDATA%\Vanish\license.dat`
- logs: `%APPDATA%\Vanish\logs`
- startup key: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`

## 14. Important Constraints

1. hide list resets on every launch by design.
2. vanishing active flag resets on launch by design.
3. hidden windows are tracked in memory only.
4. app crash while windows are hidden does not have automatic recovery.

## 15. Troubleshooting

### 15.1 Start Vanishing Unavailable

Check:

- hide list contains at least one entry
- trial/license is active

### 15.2 Shortcut Not Triggering

Check:

- system is active
- shortcut assignment exists
- no conflicting assumptions about shortcut string format

### 15.3 Zone Trigger Not Firing

Check:

- configured zones are correct
- debounce value is not too high
- cursor reaches edge/corner tolerance area

### 15.4 Audio Not Muted/Restored as Expected

Check:

- audio toggles in General page
- target process has active audio session
- logs for session-related warnings

### 15.5 App Does Not Auto-Start

Check:

- Start with Windows toggle enabled
- HKCU Run entry exists

### 15.6 Activation Fails

- network error: retry with connectivity
- activation failure: verify license key and try again

## 16. Safe Exit and Uninstall

### 16.1 Safe Exit

- use tray Exit or close dialog Close option
- hidden windows are restored before process termination

### 16.2 Uninstall

1. uninstall through Windows app management
2. installer cleanup actions remove hint and user data paths per uninstall conditions

## 17. Operational Best Practices

- keep hide-list setup short and explicit per session
- test triggers after any shortcut/zone changes
- check logs first when diagnosing runtime issues
- keep release version updated when reporting issues
