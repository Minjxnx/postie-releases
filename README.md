# Postie — Modern Cross-Platform API Development Platform

> **Download Portal:** **[https://minjxnx.github.io/postie-releases/](https://minjxnx.github.io/postie-releases/)**  
> **Live Web App (Browser SPA):** **[https://minjxnx.github.io/postie-releases/app/](https://minjxnx.github.io/postie-releases/app/)**  
> **Active Release:** `1.0.0` (`v1.0.0`) · **Published:** `2026-12-13T16:58:31Z`

**Postie** is a fast, open, Postman-compatible API development workbench engineered for **Windows**, **macOS**, **Linux** (Desktop with native Node.js networking that bypasses browser CORS restrictions), and **Web** (instant browser edition hosted directly on GitHub Pages).

---

## Download Latest Desktop Installers (`1.0.0`)

| Operating System | Package Type | Size | Download Link | SHA-256 (Prefix) |
| :--- | :--- | :--- | :--- | :--- |
| **Windows** | NSIS Installer (.exe) | 77.6 MB | [`Postie-Windows-x64-Setup.exe`](https://github.com/Minjxnx/postie-releases/releases/download/v1.0.0/Postie-Windows-x64-Setup.exe) | `04fd3d23849b...` |
| **Linux** | Portable AppImage (x86_64) | 103.0 MB | [`Postie-Linux-x86_64.AppImage`](https://github.com/Minjxnx/postie-releases/releases/download/v1.0.0/Postie-Linux-x86_64.AppImage) | `98c4f92c96ac...` |
| **Linux** | Binary Archive (.tar.gz) | 97.8 MB | [`Postie-Linux-x86_64.tar.gz`](https://github.com/Minjxnx/postie-releases/releases/download/v1.0.0/Postie-Linux-x86_64.tar.gz) | `3c62b2b55912...` |
| **macOS** | Universal Disk Image (.dmg) | 171.3 MB | [`Postie-macOS-Universal.dmg`](https://github.com/Minjxnx/postie-releases/releases/download/v1.0.0/Postie-macOS-Universal.dmg) | `ec2bab1b73a6...` |
| **Web Browser Edition** | Live Hosted SPA | — | [**Launch Postie Web App**](https://minjxnx.github.io/postie-releases/app/) | Instant access |
| **Integrity & Updates** | Checksums + JSON Manifest | — | [`SHA256SUMS.txt`](https://minjxnx.github.io/postie-releases/SHA256SUMS.txt) · [`latest.json`](https://minjxnx.github.io/postie-releases/latest.json) | Full hashes inside |

Or open the **OS-Auto-Detecting Download Webpage** at **[https://minjxnx.github.io/postie-releases/](https://minjxnx.github.io/postie-releases/)**.

---

## Product Capabilities

- **Desktop (Zero-CORS) & Live Web Parity**
  - **Desktop App (Electron + Native Fetch IPC)**: Sends requests from Node.js/Chromium's native network stack via Electron IPC, bypassing browser CORS restrictions while supporting custom headers, local `localhost` APIs, and all HTTP body modes (`raw JSON`, `GraphQL`, `x-www-form-urlencoded`, `multipart/form-data`, `XML`, `HTML`, `Text`).
  - **Web Edition**: 95%+ shared codebase accessible immediately in any modern browser at [`https://minjxnx.github.io/postie-releases/app/`](https://minjxnx.github.io/postie-releases/app/).
- **Complete Postman Ecosystem Compatibility**
  - **Postman Collection v2.0 / v2.1 Import & Export**: Imports collections, nested folders, collection-level auth inheritance (`Bearer`, `Basic`, `API Key`), path variables (`:id`), and environment JSON files (`postman_environment.json`). Exports standard Postman v2.1.0 collections ready for Postman or Newman CLI.
  - **cURL Import & Code Generation**: Paste any `curl` command directly into a new tab and generate client code in cURL, JavaScript Fetch, Axios, Python `requests`, and Go `net/http`.
- **Folders, Drag-and-Drop & Smart Workbench**
  - Chrome-style draggable request tabs, dirty change indicators, side-by-side vs. stacked resizable panes, nested folder grouping (`+ Add Folder`, sub-folders, drag-and-drop request organization), and auto-populated default headers (`User-Agent`, `Accept`, `Accept-Encoding`, `Connection`, and automatic `Content-Type`).
- **Variables, Environments & `pm.*` Test Sandbox**
  - Mustache `{var}` interpolation across URLs, headers, query parameters, bodies, and auth fields, plus dynamic generators (`{$guid}`, `{$timestamp}`, `{$isoTimestamp}`, `{$randomEmail}`, `{$randomInt}`).
  - Pre-request scripts & post-response assertions compatible with `pm.test()`, `pm.expect()`, `pm.response.to.have.status()`, and `pm.environment.set()`.
- **Hybrid Organizations & RBAC**
  - Multi-tenant Organizations (`Owner`, `Admin`, `Editor`, read-only `Viewer` with 1-click personal fork) and selectable Local, Git-Backed (GitHub/GitLab/self-hosted Git), or Cloud sync modes.

---

## First-Launch & Checksum Verification

### Verify Download Integrity
```bash
curl -fsSLO https://minjxnx.github.io/postie-releases/SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt
```
On Windows PowerShell:
```powershell
Get-FileHash .\Postie-Windows-x64-Setup.exe -Algorithm SHA256
```

### OS-Specific Setup Notes
- **Windows**: Choose `Postie-Windows-x64-Setup.exe` (installer) or `Postie-Windows-x64-Portable.exe` (zero-install portable binary). Standard SmartScreen notices appear on unsigned builds (*More info -> Run anyway*).
- **macOS (Apple Silicon & Intel Universal)**: Open `Postie-macOS-Universal.dmg`, drag **Postie** into `/Applications`, and clear unsigned Gatekeeper quarantine once before first launch:
  ```bash
  xattr -cr /Applications/Postie.app
  ```
- **Linux (`x86_64`)**: Built on `ubuntu-22.04` for wide distro compatibility:
  ```bash
  # AppImage:
  chmod +x Postie-Linux-x86_64.AppImage && ./Postie-Linux-x86_64.AppImage
  # Debian / Ubuntu:
  sudo apt install ./Postie-Linux-amd64.deb
  ```

---

## Release Channels & Automation

Every release tag (`v*.*.*`) and primary branch push automatically updates:
- [`https://minjxnx.github.io/postie-releases/`](https://minjxnx.github.io/postie-releases/) — Auto-updating download portal webpage
- [`https://minjxnx.github.io/postie-releases/app/`](https://minjxnx.github.io/postie-releases/app/) — Hosted Postie Web Application
- [`https://minjxnx.github.io/postie-releases/latest.json`](https://minjxnx.github.io/postie-releases/latest.json) — In-app update check manifest
- [`https://minjxnx.github.io/postie-releases/channels.json`](https://minjxnx.github.io/postie-releases/channels.json) — Channel index (`stable` & `nightly`)
- [`https://minjxnx.github.io/postie-releases/SHA256SUMS.txt`](https://minjxnx.github.io/postie-releases/SHA256SUMS.txt) — SHA-256 verification checksums
