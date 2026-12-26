# Synapse Browser

A small, private web browser for Windows, written from scratch in its own programming language, Syn. It has no account, no ads and no telemetry.

**Download:** `Synapse-Setup-<version>.exe` from the [latest release](https://github.com/zynaps-site/SynapseBrowser-releases/releases/latest). It installs for you only and needs no administrator.

**Windows will warn you.** The installer has no code-signing certificate yet, so SmartScreen says it does not recognize it: choose *More info*, then *Run anyway*. Where Smart App Control is on, Windows blocks it. You can compare the file's SHA-256 with the one in the release notes:

```powershell
Get-FileHash .\Synapse-Setup-*.exe
```

## What it does

- **Websites** are shown by Microsoft's WebView2, which comes with Windows 11. The rest, from tabs to settings, is Synapse's own.
- **The shield** blocks ads and trackers and hides or refuses cookie popups, by the lists of uBlock Origin and EasyList. Click it to turn it off for one site.
- **Passwords,** cards and addresses are encrypted by Windows for your account on this PC, and filled in only when you choose them.
- **Spark** opens Google's AI Mode page beside the site you are on. What you ask goes to Google, as a search does.
- **Tabs** in groups, workspaces and side by side; import from other browsers; dark mode; Reader Mode.
- **Updates** are signed. Synapse looks for them on GitHub and installs one only when you say so.

## Coming from version 0.1.17 or older

That was a different program, built on Electron. The new Synapse installs beside it and does not take over its data. Uninstall the old one in Windows' settings when you no longer need it.

## Shortcuts

Ctrl+T new tab · Ctrl+Shift+T reopen a tab · Ctrl+Shift+N private window · Ctrl+H history · Ctrl+J downloads · Ctrl+D bookmark · Ctrl+F find · Ctrl+Shift+S screenshot · Ctrl+, settings

## Help and license

Email [support@zynaps.site](mailto:support@zynaps.site). Synapse is free to use and proprietary: see [LICENSE](LICENSE). This repository holds the installers and release notes, not the source.

The filter lists are not part of Synapse. It downloads them from their makers: uBlock Origin's are under the GNU General Public License 3, EasyList's under that or CC BY-SA 3.0.
