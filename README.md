# girlog

> Render `script(1)`-recorded TUI logs as a live screen.

If you have ever tried to `tail -F` a log file produced by `script(1)` — or any other PTY recorder — you have probably seen this:

```
[H[2J[1;1H[7m...[0m
[?25l[1;1H[31mError:[0m something
[2;1H[K[2;1H[32mok[0m
```

That is the raw cursor-movement stream. `script(1)` does not record what you saw on the screen, it records every byte the program sent to the terminal: clear-screen escapes, absolute cursor positions, color codes. A static `tail -F` shows the bytes literally and the result is unreadable garbage.

`girlog` fixes this. It is a small terminal emulator that replays the byte stream into a virtual screen and shows you the reconstructed image — colors, cursor, redraws and all. As if you were sitting in the program's TUI live.

**Zero dependencies. Pure Python 3 standard library. Single file.**

## Why it exists

I run several long-lived [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) agents as macOS LaunchAgents. They record themselves with `script(1)` so I can look in later. `tail -F` on those logs is useless — the agent's TUI redraws constantly and the relative cursor moves only make sense in the context of previous moves. I wanted `tail -F` for TUI logs. This is that.

`girlog` is not Claude-Code-specific. It works on any raw PTY log file. Point it at any output of `script(1)`, `asciinema rec --raw`, or similar.

## Install

`girlog` is a single Python 3 script with no dependencies. Put it on your `PATH`:

```bash
curl -O https://raw.githubusercontent.com/<OWNER>/girlog/main/girlog
chmod +x girlog
mv girlog /usr/local/bin/
```

Or clone the repo and symlink:

```bash
git clone https://github.com/<OWNER>/girlog.git
ln -s "$PWD/girlog/girlog" /usr/local/bin/girlog
```

Python 3.8+ is enough.

## Use

```
girlog                     list daemons and their logs
girlog <name>              follow a daemon's screen live (Ctrl-C quits)
girlog <name> -s           render the current screen once and exit
girlog <name> -p           snapshot, ANSI stripped (pipe/grep friendly)
girlog <name> --full       replay the whole log, not just the recent tail
girlog <name> --fill       fill the live render to your terminal size
girlog /path/to/file.log   works on any raw log path
girlog --rows N --cols N   override geometry (default 80x24, the PTY size)
```

### Examples

List the Claude Code daemons on this host and which ones are running:

```
$ girlog
DAEMON      STATE        SIZE   LAST WRITE   LOG
assistant   up 3421     4.1MB    8m ago      ~/Library/Logs/claude-assistant.log
build       up 3422     1.7MB    1m ago      ~/Library/Logs/claude-assistant-build.log
docs        stopped       890KB   2h ago     ~/Library/Logs/claude-assistant-docs.log

Watch one live:  girlog <daemon>      Snapshot:  girlog <daemon> -s
```

Follow one live, filling your terminal:

```
girlog build --fill
```

Snapshot once for a screenshot:

```
girlog build -s > screen.ansi
```

Strip the colors and grep:

```
girlog build -p | grep -i error
```

Replay the whole log (slower but complete):

```
girlog build --full -s
```

Watch any other PTY recording, not just Claude Code:

```
script -q raw.log -- ./my-tui-program     # record
girlog raw.log --fill                     # watch the same screen later
```

## How it works

`girlog` is a small VT100/xterm-style terminal emulator (around 300 lines of code, the rest is CLI plumbing). It tracks a fixed cell grid, a cursor, and an SGR (graphic-rendition) state. As bytes arrive it dispatches:

- **CSI sequences** (`ESC [ ... <final>`) — cursor movement (`A`/`B`/`C`/`D`/`H`/`f`), erase (`J`/`K`/`X`), insert/delete lines and chars (`L`/`M`/`P`/`@`), scroll (`S`/`T`), scroll-region (`r`), save/restore (`s`/`u`), and SGR colors/styles (`m`)
- **OSC sequences** (`ESC ] ... BEL` or `ESC ] ... ST`) — title-set and similar; consumed and ignored
- **C0 controls** — `\r`, `\n`, `\b`, `\t`, `\x07`, plus regular printable characters
- **`ESC 7`/`ESC 8` and `ESC M`** — DEC cursor save/restore and reverse-index

Each cell stores `[style, char]` — the SGR prefix in effect when the char was written. The renderer concatenates cells, emitting style changes only where they differ. That keeps the live output to a manageable size for terminals.

To resync after a long log, the live mode does not replay the entire file. It seeks to the last 512 KB, finds the most recent clear-screen anchor (`ESC [ 2 J`, `ESC [ H`, `ESC [ 1 ; 1 H`), and replays from there. Use `--full` to replay everything from the top.

There are entire production terminal emulators that handle every quirk — DEC private modes, charsets G0/G1, mouse reporting, bracketed paste. `girlog` does not. It handles the subset that real TUIs produce in practice, which is enough for `tail -F`-style observability and not so much that it stops being a single readable file.

## License

MIT. See `LICENSE`.
