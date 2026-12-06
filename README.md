I build hooks and verification loops for coding agents, plus small self-hosted tools I use on my own machines.

I run the same task through Claude Code, Codex, and Kimi, then publish the runs that fail. Most of this work lives in the harness around the model: hooks that inject past decisions before a prompt runs, and graders with fresh context that review diffs blind to the chat history.

### Projects

**[tapedeck](https://github.com/toolcallsdev/tapedeck)** · Rust
Self-hosted music backend for Navidrome. Searches YouTube Music and Spotify, streams ad-free, and downloads tracks through a web UI, HTTP API, or MCP server with no Google or Spotify account.

**[clickwheel](https://github.com/toolcallsdev/clickwheel)** · Swift
Turns a 2016 iPhone SE back into an iPod: six words on the home screen and a music player backed by tapedeck.

**[fable-mode](https://github.com/toolcallsdev/fable-mode)** · Python
Claude Code playbook, verification hooks, and skills modeled on Fable 5's working style so Opus and Sonnet follow the same discipline. One clone, one install.

**[claude-recall](https://github.com/toolcallsdev/claude-recall)** · Python
Memory-recall hook that injects past decisions into Claude Code prompts. I built a vector-DB version, benchmarked both on my vault, and kept the tuned lexical search: one Python file, stdlib, no MCP, no API calls.

**[t3-mods](https://github.com/toolcallsdev/t3-mods)** · Shell
Brings Claude Code plugin UI (status lines, toasts, and the prompt band) into the T3 Code desktop app on macOS across app updates.

**[usage-deck](https://github.com/toolcallsdev/usage-deck)** · TypeScript
Claude Code mod displaying plan limits, context fill, and prompt-cache warmth above the prompt.

**[screenoff-mac](https://github.com/toolcallsdev/screenoff-mac)** · Swift
macOS menu bar app that puts your display to sleep in one click while the Mac keeps running.

**[swapclean](https://github.com/toolcallsdev/swapclean)** · Shell
Inspects what is filling macOS swap and reclaims the space. One bash file, safe defaults.

### Open-source contributions

- **SimpleX Chat:** [#8454](https://github.com/simplex-chat/simplex-chat/pull/8454), a fix keeping the iOS chat view updating under Xcode 27, plus a bug report on iOS notification and share extensions starting with stale network settings.
- **BitChat:** reported a bug where a timed-out Noise handshake resets the peer and drops the first direct message.
- **T3 Code:** reported three bugs, including new threads stuck on "Loading messages".

### How I work

I run every repo here on my own machines before I push it. When an agent run breaks, I log the failure and encode the fix as a hook or check the harness enforces.

[x.com/toolcalls](https://x.com/toolcalls)
