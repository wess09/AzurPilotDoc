---
title: Update, Repair & Uninstall
description: Launcher updates, environment repair, log export, uninstall, and the current main-branch tray and in-app context menus.
updated: 2026-12-03
---

# Update, Repair & Uninstall

**Launcher binaries, Git/ADB components and the AzurPilot core update independently.** A launcher self-update does not reinstall the core.

## Updates and settings

Select the **Stable** (default) or **Canary** update channel in Settings. Download source priority can be Auto, Official, GitHub, Cloudflare CDN, CNB or GitCode, with fallback and integrity verification. Settings also control component/Python/PyPI mirrors, background music (off by default), reduced motion, sleep prevention and autostart. The background video pauses when the window is hidden; preventing system sleep does not require keeping the screen on.

## MirrorChyan update sources

On Launcher 3.1.3 or newer, open **Settings → Update download source**, choose **MirrorChyan (stable)** and enter your existing MirrorChyan CDK. This applies to stable launcher self-updates, not Canary. The launcher still checks the version and SHA-256 against its official manifest and tries other sources if the CDK is invalid, the quota is exhausted or the mirror lacks a matching package.

**Core source updates and launcher self-updates are separate settings.** The desktop core can use MirrorChyan Git Pack on `master`. Enable **Use MirrorChyan for source updates** in Launcher Settings, or enable `Deploy.Git.UseMirrorChyan` and fill in `Deploy.Git.MirrorChyanCdk` in the core deployment settings. If the mirror cannot be used, updates fall back to the configured Git path. This does not apply to `dev`. Keep your CDK out of public logs, screenshots and repositories.

## Repair versus deploy

| Action | Effect |
| --- | --- |
| Deploy | Installs Git/ADB and deploy scripts |
| Start | Sets up Python, core and WebUI, then starts the backend |
| Repair | Redownloads runtime tools and rebuilds `.venv`; retains source, `config/` and `log/` |
| Launcher update | Replaces the launcher executable, not user configuration |

Do not wipe the installation directory or run destructive Git commands just to recover from a failed download. Stop the backend first and use **Repair**. The launcher can export a ZIP of diagnostic logs in the background. Include the log ZIP and reproduction details in bug reports instead of screenshots alone; review logs for sensitive information before sharing.

On macOS, newer builds use `AzurPilot.app/Contents/AzurPilot` for application data and attempt to migrate older layouts. Back up `config/` and statistics before moving machines or uninstalling.

See [First Run](/en/launcher/user/first-run) and [Update Pipeline](/en/launcher/developer/update).

## Node.js runtime sources (stable 3.0.6)

Stable **3.0.6** restores automatic Node.js installation when the required runtime is missing. Node.js has an **independent download-source setting**, separate from Git, Python and PyPI mirrors: Auto, Taobao mirror, Nanjing University mirror or official source. On failure, alternative sources can be tried; packages are checked against official SHA-256 values. For a failed first run, change the Node.js source in Settings and retry **Start** or **Repair** without deleting `config/` or logs. The source template version `0.0.0` is not the published release version.


## 3.0.7: standalone connection-error window and tray recovery

Launcher **3.0.7 (2026-11-08)** moves backend connection failures to a separate system window:

- When the backend cannot be reached, the window shows the reason and offers **Quit** and **Retry connection**.
- After a successful retry, the launcher returns to the WebUI automatically.
- If the backend is still unavailable when the error window closes, the main window moves to the system tray. An unexpected backend exit also triggers a system notification.
- On Windows, use the notification or double-click the tray icon to restore the main window.
- Confirmation, error and settings dialogs now share the WinUI 3 style.

Read the reported reason and try **Retry connection** first. Do not delete the workspace or reinstall the environment just because the WebUI is not visible.

## 3.1.4: tray and in-app context menus

These controls are available in 3.1.4. Since 3.1.1, the tray can also list backend instances and start or stop their schedulers.

### System tray

- **Windows**: right-click the tray icon to open a Fluent custom menu with **Launcher Home**, **Show / Hide** and **Quit**. It opens beside the pointer and closes on focus loss, Esc or a quick second right-click.
- **macOS**: keeps the native system menu, opened by clicking the menu-bar icon.
- **Linux**: the current source does not create a tray icon.
- **Windows left-click / double-click**: opens WebUI while the backend is running; otherwise returns to the launcher home.

### In-app context menu

The launcher main window replaces the WebView's default browser menu with a theme-aware Fluent menu:

- Refresh is always available.
- Copy is enabled only when text is selected.
- Paste and Select All are enabled only when an input or text area is focused.
- Esc, clicking outside the menu or window focus loss closes it.
- Paste requires WebView clipboard-read permission. If permission is denied or reading fails, the action is skipped.

Keyboard focus has a visible rainbow outline. Reduced-motion settings disable the menu entrance animation.

## Find the failing layer before repairing

Check About for the launcher version and the WebUI Updater for the core commit. If the WebUI never opens, read the launcher log to distinguish launcher self-update, Git/ADB, Python/Node.js and backend startup failures. If the WebUI opens and only the core fetch fails, inspect its update log. Changing a MirrorChyan CDK or download source does not rebuild the environment. Stop the backend and back up `config/` before environment repair; for an ordinary mirror timeout, retry or switch the source for that layer rather than uninstalling.
