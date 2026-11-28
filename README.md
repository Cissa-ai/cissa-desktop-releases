# Cissa Desktop Releases

Official release installers and auto-update feeds for **Cissa Desktop** (Electron + Cissa PWA + Corvidae local indexer) and the standalone **Headless Corvidae CLI** (`cissa-corvidae`).

## Downloads

Grab the latest installers and `SHA256SUMS.txt` from [Releases](https://github.com/Cissa-ai/cissa-desktop-releases/releases/latest):

- **macOS (Apple Silicon / arm64):** `Cissa-<version>-mac-arm64.dmg` (or `.zip`)
- **Windows (x64):** `Cissa-Setup-<version>-win-x64.exe`
- **Linux (x64):** `Cissa-<version>-linux-x86_64.AppImage`, `cissa-desktop-<version>-linux-amd64.deb`
- **Headless CLI (`cissa-corvidae`):** `.tar.gz`, `.deb`, and `.zip` bundles

## Auto-Update Feed

Cissa Desktop checks for updates automatically against:

```
https://github.com/Cissa-ai/cissa-desktop-releases/releases/latest/download
```

Updates download silently in the background and install only when you click **Update** in the top bar, system tray, or **Settings → This computer**. System-package installs (`.deb`, Arch `pacman`) disable in-app self-updates in favor of your package manager.
