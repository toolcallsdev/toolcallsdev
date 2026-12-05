I write hooks and verification loops for coding agents, and I build small, self-hosted tools that I use every day.

Claude Code, Codex and Kimi each run the same task. I publish the runs that fail.

The tooling I build sits around the model rather than inside it. A hook fires before your prompt reaches the model and injects what you already decided. A grader with a fresh context reads the diff without ever seeing the conversation that produced it.

### Projects

**[tapedeck](https://github.com/codeclawd/tapedeck)** · Rust
A self-hosted music backend. Search YouTube Music and Spotify, stream without ads, and download straight into Navidrome. It has a web UI, an HTTP API and an MCP server, and needs no Google or Spotify account.

**[clickwheel](https://github.com/codeclawd/clickwheel)** · Swift
A 2016 iPhone SE turned back into an iPod: six words on the home screen and a music app that plays from tapedeck.

**[fable-mode](https://github.com/codeclawd/fable-mode)** · Python
Claude Code configuration that reproduces how Fable 5 works as an agent on Opus: a written playbook, verification hooks, and design and test skills. One clone, one install.

**[claude-recall](https://github.com/codeclawd/claude-recall)** · Python
A memory-recall hook that puts your past decisions into the prompt. I built the vector-database version first, measured both, and tuned lexical search won on my notes. So it is one file, standard library only, with no MCP and no API calls.

**[swapclean](https://github.com/codeclawd/swapclean)** · Shell
Shows what is filling your Mac's swap and gets the space back. One bash file, safe by default.

**[screenoff-mac](https://github.com/codeclawd/screenoff-mac)** · Swift
Turns off your Mac's screen from the menu bar in one click while the Mac keeps running.

**[usage-deck](https://github.com/codeclawd/usage-deck)** · TypeScript
A Claude Code mod that shows plan limits, context fill and prompt-cache warmth above the prompt.

### Open-source contributions

- **SimpleX Chat:** [#8454](https://github.com/simplex-chat/simplex-chat/pull/8454), a fix that keeps the iOS chat view updating when it builds with Xcode 27. Also reported a bug where the iOS notification and share extensions start with the previous network settings.
- **BitChat:** reported a bug where a timed-out Noise handshake message resets the peer and silently loses the first direct message.
- **T3 Code:** reported three bugs, including new threads that stay stuck on "Loading messages".

### How I work

Every repo here runs against my own work daily before it reaches you. When a run fails I write down what broke, then ship the fix as a rule the harness enforces. A note I promise to remember is not a fix.

[x.com/codeclawd](https://x.com/codeclawd)
