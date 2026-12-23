<div align="center">
  <a href="https://snippy.apxcode.io/"><img src="assets/snippy-wordmark.png" width="340" alt="Snippy"></a>

  <p><strong>Right-click, drag, snip. Done.</strong></p>
  <p>A Windows screen capture utility developed by <strong>APxCode</strong>.</p>

  <a href="https://github.com/APXCodeIO/Snippy/releases/latest/download/SnippySetup-latest.msi"><img alt="Download MSI" src="https://img.shields.io/badge/Download_MSI-f0522d?style=for-the-badge"></a>
  <a href="https://snippy.apxcode.io/"><img alt="Visit Snippy's website" src="https://img.shields.io/badge/Visit_website-24232b?style=for-the-badge"></a>

  <p>Windows 10 or later · x64 · Free proprietary software</p>
  <img src="assets/snippy-mascot.png" width="260" alt="Crabby Carl holding scissors">
</div>

## Take a snip

1. **Right-click and hold.**
2. **Drag to select a region.** Press Escape to cancel.
3. **Release to copy.** Paste the capture wherever you need it.

Snippy lives in the Windows tray. Open Settings to turn on auto-save, change capture feedback, require a modifier key, or exclude apps that already use right-drag. Check **Settings → About** for updates.

## Install and verify

Get the MSI, release notes, and SHA-256 fingerprint from [GitHub Releases](https://github.com/APXCodeIO/Snippy/releases). Review the license agreement in Setup.

**Version 1.0.41 is unsigned** while APXCODE LLC publisher validation is pending. Windows may warn when you open it.

<details>
<summary>How to check the download fingerprint</summary>

Run this in PowerShell from the folder containing the MSI:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\SnippySetup-latest.msi
```

Compare the result with `SnippySetup-latest.msi.sha256` attached to the same release. The fingerprint verifies that the file matches the release asset. Publisher identity is verified separately through code signing.

</details>

---

Developed by **APxCode** · [snippy.apxcode.io](https://snippy.apxcode.io/)
