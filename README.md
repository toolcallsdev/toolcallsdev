<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="toolcalls" src="./assets/header-dark.svg" width="100%">
</picture>

I build small, local-first software that I run on my own machines: self-hosted media tools, native macOS and iOS apps, and utilities for coding agents.

### Apps & Self-Hosted

| Project | Stack | What it does |
| :--- | :--- | :--- |
| **[tapedeck](https://github.com/toolcallsdev/tapedeck)** | `Rust` `Python` | Self-hosted music app for YouTube Music and Navidrome. Play without ads or accounts, listen together with friends, and keep your history encrypted. |
| **[clickwheel](https://github.com/toolcallsdev/clickwheel)** | `Swift` | Turns a 2016 iPhone SE back into an iPod: six words on the home screen and a native player backed by tapedeck. |
| **[screenoff-mac](https://github.com/toolcallsdev/screenoff-mac)** | `Swift` | macOS menu bar app to sleep your display in one click and control monitor brightness while the Mac keeps running. |
| **[swapclean](https://github.com/toolcallsdev/swapclean)** | `Shell` | Shows what is filling macOS swap and reclaims the space. Single bash script, safe defaults. |
| **[backrooms-desktop](https://github.com/toolcallsdev/backrooms-desktop)** | `macOS` | Desktop releases for [thebackrooms.app](https://thebackrooms.app) (plus [backrooms-status](https://github.com/toolcallsdev/backrooms-status)). |

### Developer Tools

| Project | Stack | What it does |
| :--- | :--- | :--- |
| **[fable-mode](https://github.com/toolcallsdev/fable-mode)** | `Python` | Playbook and skills for Claude Code built around disciplined planning and independent verification. |
| **[usage-deck](https://github.com/toolcallsdev/usage-deck)** | `TypeScript` | Displays plan limits, context fill, and prompt-cache warmth above the Claude Code prompt. |
| **[t3-mods](https://github.com/toolcallsdev/t3-mods)** | `Shell` | Brings Claude Code plugin UI (status lines, toasts, prompt band) into the T3 Code desktop app on macOS. |
| **[claude-recall](https://github.com/toolcallsdev/claude-recall)** | `Python` | Single-file lexical memory recall for Claude Code. Standard library only, no vector DB or MCP server. |

### Open Source

- **SimpleX Chat:** [#8454](https://github.com/simplex-chat/simplex-chat/pull/8454), fixed iOS chat view updates under Xcode 27, plus a bug report on iOS extensions reusing stale network settings.
- **BitChat:** reported a Noise handshake timeout bug that resets the peer and drops the first direct message.
- **T3 Code:** filed three bug reports, including new threads stalling on "Loading messages".

---

[x.com/toolcalls](https://x.com/toolcalls) · [thebackrooms.app](https://thebackrooms.app)
