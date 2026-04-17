# CheezyFox

> Clipboard history + local AI transformations — all offline, all in your menubar.

CheezyFox is a macOS menubar app that keeps a searchable history of everything you copy and lets you transform any text — rephrase, shorten, make professional, or run custom AI instructions — without the text ever leaving your machine. The AI runs fully offline using a bundled local model.

---

## Install

**Option 1 — Paste this in Terminal:**

```bash
curl -fsSL https://raw.githubusercontent.com/0xprinc/cheezyfox-releases/main/install.command | bash
```

**Option 2 — Download and double-click:**

Download [`install.command`](https://github.com/0xprinc/cheezyfox-releases/releases/latest/download/install.command), double-click it, and click **Open** when macOS asks. Terminal will open and install the app automatically.

> Both options install CheezyFox directly to `/Applications` without going through the App Store.

---

## System Requirements

- macOS 13 (Ventura) or later
- ~3 GB free disk space (for the local AI model, downloaded on first run)
- Internet connection for first-time setup only

---

## What It Does

**Clipboard History**
Every piece of text you copy is saved and searchable. Open the popover with `⌃⌥C` or click the menubar icon, type to fuzzy-search, and press Enter to paste.

**Local AI — No Cloud, No API Keys**
AI features run on-device using [Ollama](https://ollama.com) + `qwen3:2.5b`. Nothing is sent to any server.

| Action | Hotkey | What it does |
|---|---|---|
| Rephrase | `⌃⌥R` | Rewrites for clarity without changing the meaning |
| Shorten | `⌃⌥S` | Cuts word count by half while keeping every key point |
| Professional | `⌃⌥F` | Converts to formal business tone |
| Execute | `⌃⌥E` | Treats the text as an instruction and produces what it asks for |

All hotkeys are remappable in Settings → Hotkeys. Three additional custom AI processes can be defined with your own prompts.

**Pro License**
AI features require a one-time Pro license ($4.99). Free features — clipboard history, search, paste — work without a license.

---

## First Launch

On first run, a setup wizard walks through:

1. Grant **Accessibility** permission — needed to read/write clipboard and simulate paste
2. Grant **Input Monitoring** permission — needed for global hotkeys
3. Download **Ollama** (~130 MB)
4. Download the **AI model** (~2.7 GB)

This takes a few minutes. After setup the app lives in your menubar with no Dock icon.

---

## Updates

CheezyFox checks for updates on every launch. When one is available, go to **Settings → Updates** and click **Update Now** — the app downloads and installs the update itself, then relaunches.

---

## Releases

| Version | Date | Notes |
|---|---|---|
| [v1.0.0](https://github.com/0xprinc/cheezyfox-releases/releases/tag/v1.0.0) | 2026-04-17 | Initial release |

Full changelogs are in each [release](https://github.com/0xprinc/cheezyfox-releases/releases).

---

## Permissions

| Permission | Why |
|---|---|
| Accessibility | Read/write clipboard, simulate Cmd+V paste |
| Input Monitoring | Intercept global keyboard events for hotkeys |

No data is collected. No telemetry. License validation uses [Dodo Payments](https://dodopayments.com) — only your license key and a device ID are sent, nothing else.

---

## Support

Open an issue in this repo for bug reports or questions.
