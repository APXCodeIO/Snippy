# Snippy

**Right-click, drag, snip. Done.**

Snippy is a Windows tray utility by **APxCode**. Hold the right mouse button, drag to select an area, then release to copy the capture to your clipboard. Optional auto-save, capture feedback, modifier keys, and app exclusions are available in Settings.

- [Official website](https://snippy.apxcode.io/)
- [Download Snippy for Windows 10 or later (x64)](https://github.com/APXCodeIO/Snippy/releases/latest)
- [Release notes and older downloads](https://github.com/APXCodeIO/Snippy/releases)

Download `SnippySetup-latest.msi` from the release and review the license in Setup. Snippy is free proprietary software. This repository hosts downloads and release notes.

## Verify your download

Each release includes a `SnippySetup-latest.msi.sha256` file. In PowerShell, from the folder containing your download, run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\SnippySetup-latest.msi
```

Compare the hash with the fingerprint attached to the same release. The fingerprint checks that the file matches the release asset. It does not verify the publisher.

**Signing status:** Version 1.0.41 is unsigned while APXCODE LLC publisher validation is pending. Windows may display a warning.
