# Feather Utility

A lightweight Windows system utility: a tray app that idles at about 1.5 MB of memory, plus a dashboard of tools for speed, storage, hardware and repair. Every change is tried first and can be undone. Free, offline, no account.

## Download
**[Download the latest FeatherUtilitySetup.exe](https://github.com/tannishg01-coder/feather-utility-releases/releases/latest/download/FeatherUtilitySetup.exe)**. All versions and checksums: [Releases](https://github.com/tannishg01-coder/feather-utility-releases/releases).

Windows 10 (1809 or later) or Windows 11, 64-bit. Admin rights to install.

## Installing
1. Run `FeatherUtilitySetup.exe`.
2. This version isn't code-signed yet, so Windows may say **"Windows protected your PC"**. Choose **More info**, then **Run anyway**.
3. Approve the admin prompt. Feather installs to Program Files and appears in the system tray.

If **Smart App Control** is on, Windows blocks unsigned apps and offers no "Run anyway". Code signing is planned.

Check your download: run `Get-FileHash FeatherUtilitySetup.exe` in PowerShell and compare it with `SHA256SUMS.txt` on the release page.

## Privacy
No telemetry, no analytics, no account, no internet connections from the app. See [PRIVACY.txt](PRIVACY.txt).

## Licence
Free to use under the [licence agreement](EULA.txt). The source code is not public.

## Problems or ideas?
[Open an issue](https://github.com/tannishg01-coder/feather-utility-releases/issues/new). Please include:
- the Feather version (shown in the dashboard's title bar),
- your Windows version (Settings -> System -> About),
- what you did, what you expected, and what happened,
- the log, if relevant: `%LOCALAPPDATA%\FeatherUtility\logs` (it never contains passwords).

Before using repair, registry or recovery tools, create a Windows restore point.
