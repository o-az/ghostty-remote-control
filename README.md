# Ghostty Kitty-Compatible Remote Control

This project is intentionally kitty-inspired: it tries to make Ghostty usable in a `kitty @`-style workflow even though Ghostty does not yet expose kitty's native remote-control protocol.

The committed implementation lives entirely inside the skill bundle:

- [skills/ghostty-remote-control/scripts/ghostty-kitty](file:///Users/o/repos/applescripts/skills/ghostty-remote-control/scripts/ghostty-kitty): the kitty-style wrapper
- [skills/ghostty-remote-control/scripts/ghostty-remote.applescript](file:///Users/o/repos/applescripts/skills/ghostty-remote-control/scripts/ghostty-remote.applescript): the lower-level AppleScript transport

The bundle is portable within the repo: [skills/ghostty-remote-control/scripts/ghostty-kitty](file:///Users/o/repos/applescripts/skills/ghostty-remote-control/scripts/ghostty-kitty) resolves [skills/ghostty-remote-control/scripts/ghostty-remote.applescript](file:///Users/o/repos/applescripts/skills/ghostty-remote-control/scripts/ghostty-remote.applescript) relative to its own location, so the repo can be cloned anywhere.

The high-value capabilities are:

- inspect the focused terminal or the full window/tab/terminal tree
- get a one-shot JSON snapshot of terminal metadata plus text
- focus a terminal by its stable Ghostty terminal ID
- send text to a terminal
- launch a split, tab, or Ghostty window with a kitty-like command shape
- capture the visible screen or the best-effort scrollback from a terminal

## Requirements

- macOS
- Ghostty 1.3.0 or newer
- Automation permission allowing `osascript` or your caller to control Ghostty

## Kitty-Style Usage

Use the skill-bundled wrapper when you want the project to feel closer to `kitty @`:

```bash
./skills/ghostty-remote-control/scripts/ghostty-kitty @ ls
./skills/ghostty-remote-control/scripts/ghostty-kitty @ snapshot --match state:focused --extent screen
./skills/ghostty-remote-control/scripts/ghostty-kitty @ send-text --match state:focused "pwd"
./skills/ghostty-remote-control/scripts/ghostty-kitty @ get-text --match state:focused --extent screen
./skills/ghostty-remote-control/scripts/ghostty-kitty @ launch --type tab --keep-focus -- /bin/sh -lc 'printf hello-from-new-tab'
./skills/ghostty-remote-control/scripts/ghostty-kitty @ focus-window --match id:6C0DB8FC-EE70-4104-AB63-3A9BA322E4BA
```

The repo-root `ghostty-kitty` and `ghostty-kitty-compat.md` files are intentionally not part of the committed surface; the skill bundle is the supported wrapper entrypoint.

## Lower-Level Usage

Use the AppleScript helper directly when you want the raw transport:

```bash
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript ls
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript focused
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript tree
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript snapshot focused screen
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript launch kind=tab keep_focus=true command=/bin/true
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript send-line focused "pwd"
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript capture-screen focused
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript capture-scrollback focused
```

To target a specific terminal, first fetch the tree or current focus JSON, then reuse the terminal `id`:

```bash
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript focus 853183e91
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript send-line 853183e91 "git status -sb"
osascript ./skills/ghostty-remote-control/scripts/ghostty-remote.applescript capture-scrollback 853183e91
```

## Kitty Compatibility Model

The skill-bundled wrapper intentionally exposes a small, explicit subset instead of pretending to be full kitty compatibility:

- `kitty @ ls` -> `skills/ghostty-remote-control/scripts/ghostty-kitty @ ls`
- `kitty @ launch` -> `skills/ghostty-remote-control/scripts/ghostty-kitty @ launch`
- `kitty @ send-text` -> `skills/ghostty-remote-control/scripts/ghostty-kitty @ send-text`
- `kitty @ get-text` -> `skills/ghostty-remote-control/scripts/ghostty-kitty @ get-text`
- `kitty @ focus-window` -> `skills/ghostty-remote-control/scripts/ghostty-kitty @ focus-window`
- `snapshot` -> `skills/ghostty-remote-control/scripts/ghostty-kitty @ snapshot` as a project-specific convenience command

Supported match syntax is deliberately narrow:

- `--match state:focused`
- `--match id:<terminal-id>`
- `--match terminal_id:<terminal-id>`

Supported launch types are also intentionally narrow:

- `--type window` -> Ghostty `split:right`
- `--type tab` -> Ghostty `new tab`
- `--type os-window` -> Ghostty `new window`
- `--type vsplit` -> Ghostty `split:right`
- `--type hsplit` -> Ghostty `split:down`
- `--keep-focus` best-effort restores the previously frontmost macOS app after launch

## What It Does Under The Hood

Ghostty does not expose terminal text directly in its AppleScript dictionary, so the capture commands use Ghostty actions instead:

- `write_screen_file:copy`
- `write_scrollback_file:copy`

Ghostty writes a temp file, copies that temp file path to the clipboard, and the script reads the file contents, deletes the temp file, and restores the previous clipboard contents on a best-effort basis.

In practice, Ghostty may return either a temp-file path or the captured text directly on the clipboard, so the helper accepts both behaviors.

That means this project can approximate the most important `kitty @` workflows even though Ghostty still lacks a native remote-control socket and a direct `get-text` API.

## Notes

- Prefer [skills/ghostty-remote-control/scripts/ghostty-kitty](file:///Users/o/repos/applescripts/skills/ghostty-remote-control/scripts/ghostty-kitty) for kitty-style usage.
- Use [skills/ghostty-remote-control/scripts/ghostty-remote.applescript](file:///Users/o/repos/applescripts/skills/ghostty-remote-control/scripts/ghostty-remote.applescript) when you need the lower-level transport.
- `skills/ghostty-remote-control/scripts/ghostty-kitty @ snapshot` returns JSON with terminal metadata plus captured text.
- `skills/ghostty-remote-control/scripts/ghostty-kitty @ launch` returns JSON describing the created terminal.
- `skills/ghostty-remote-control/scripts/ghostty-kitty @ launch --keep-focus` now best-effort reactivates the previously frontmost macOS app after launch.
- `focused`, `tree`, `focus`, `send`, and `send-line` return JSON.
- `ls`, `snapshot`, and `launch` on the lower-level helper return JSON.
- `capture-screen` and `capture-scrollback` return raw terminal text.
- `capture-scrollback` is best-effort. Some alternate-screen or TUI terminals may not expose scrollback through Ghostty's current action surface; in those cases, use `capture-screen`.
- Focus restoration is best-effort. Ghostty still becomes frontmost briefly during creation, so OS-level features such as dictation may or may not survive that momentary interruption.
- For continuous tracking, poll `ls` or `tree` plus `get-text` or `capture-screen` from the caller.
