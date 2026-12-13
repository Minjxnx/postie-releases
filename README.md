# Postie — Modern Cross-Platform API Development Platform

> **Live Web App (Browser SPA):** **https://minjxnx.github.io/postie-releases/app/**  
> **Portal Home:** **https://minjxnx.github.io/postie-releases/**  
> **Latest Build (`1.0.0+54a12a6`):** Windows x64 (`Setup.exe` & `Portable.exe`), Linux x64 (`.AppImage`, `.deb`, `.tar.gz`), and macOS Universal (`.dmg`, `.zip`) built & verified on GitHub Actions.

### Sync Public Installers via GitHub Actions (~20s in GitHub Cloud)
All 7 desktop installers (~701 MB total across Electron builds) are built and published inside the private source repository `Minjxnx/postie` (`latest-build`). To let GitHub Actions automatically sync all installers, `latest.json`, `channels.json`, and this portal into `Minjxnx/postie-releases` on every push:

1. Create a Fine-Grained PAT scoped **only** to `Minjxnx/postie-releases` (`Contents: Read and write`).
2. Set the secret on `Minjxnx/postie`:
   ```bash
   gh secret set RELEASES_REPO_TOKEN --repo Minjxnx/postie
   gh run rerun 49119749950 --repo Minjxnx/postie
   ```
