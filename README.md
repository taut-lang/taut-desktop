# taut-desktop

Verified native GUI + WebView hybrid desktop shell with typed JSON-RPC IPC and cross-platform C/ObjC shims.

[![Taut Package CI](https://github.com/taut-lang/taut-desktop/actions/workflows/ci.yml/badge.svg)](https://github.com/taut-lang/taut-desktop/actions/workflows/ci.yml)

> **Source of truth**: Exported and SHA-256 lockfile-verified from [`taut-lang/taut`](https://github.com/taut-lang/taut) (`packages/taut-desktop/`) via `taut pkg export-repo`.

## Highlights

- Bidirectional WebView + native UI session with `taut://` virtual asset hosting (`app_session.taut`)
- Typed JSON-RPC IPC bridge and verified UI state machine (`webview_bridge.taut`)
- Zero-Rust native WebView shims for macOS (`webview_macos.m`), Linux (`webview_linux.c`), and Windows (`webview_windows.c`)

## Usage

Add `taut_desktop` to your project's `taut.toml`:

```toml
[dependencies.taut_desktop]
git = "https://github.com/taut-lang/taut-desktop.git"
```

Then sync and verify lockfile integrity:

```bash
taut pkg sync
taut pkg verify .
```

## Verify & Test Locally

Install Taut (macOS / Linux via Homebrew):

```bash
brew install taut-lang/tap/taut
```

Run package integrity verification and formal tests:

```bash
taut pkg verify .
taut test .
```

## License

MIT — see [LICENSE](LICENSE).
