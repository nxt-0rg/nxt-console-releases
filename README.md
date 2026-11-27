# nxt-console-releases

Public release assets for **NXT Console** (macOS Apple Silicon):

- `nxt-console-<version>-macos-arm64.dmg` — installer
- `nxt-console-<version>-macos-arm64.app.tar.gz` — updater archive
- `nxt-console-<version>-macos-arm64.app.tar.gz.sig` — signature
- `latest.json` — Tauri updater manifest

Source code stays in the private [`nxt-0rg/nxt-platform`](https://github.com/nxt-0rg/nxt-platform) repository. Operators and the desktop updater only need this public feed:

`https://github.com/nxt-0rg/nxt-console-releases/releases/latest/download/latest.json`

Do not push source or signing private keys here. Assets are published by `deploy/release.sh` in `nxt-platform`.
