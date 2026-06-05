# claude-statusline

A four-line status line for [Claude Code](https://claude.com/claude-code),
rendered by a single self-contained Python script (`statusline`).

It shows the session name and working directory, the model / cost / context
line, a rich git/hg line, and a status / rate-limit line — each justified to
the full terminal width and colored with [`blessed`](https://pypi.org/project/blessed/).

```
mysession                                          ~/repos/dgc/misc/claude-statusline
[claude-opus-4-8] [00:01:12ᴬ // 00:03:40ᵂ | $0.42 | +120-8]      [128k | 12.3%]
git main @1e39fba →origin/main ……………………………………………………… +1 ♺1 ?1 ↑1 ↓1
                                            [5h: 15% 00:59:59 | 7d:  8% 138:53:19]
```

## The four lines

1. **Session + cwd** — session name (bold yellow, flush-left) and the current
   directory (dirname dim-cyan, basename underlined white, flush-right). The
   path is truncated dirname-first so the basename always survives.
2. **Model / cost / context** — three bracketed groups justified across the
   width: `[model.id]`, `[api-duration ᴬ // wall-duration ᵂ | $cost | +added-removed]`,
   and `[tokens | context%]`. The context percentage is colored by a gradient
   that turns red well before the window is full.
3. **Version control** — `label branch @sha (tag) →upstream` on the left,
   state markers on the right, with the gap filled by dim ellipses. Markers,
   most-urgent first: in-progress operation (`REBASE 2/5`, `MERGE`, …),
   `✖`conflicts, `+`staged, `♺`modified, `?`untracked, `↑`/`↓` ahead/behind,
   `⚑`stash. Supports git and hg. Shows `[no repository …]` outside a repo.
4. **Status / rate limits** — `compaction recommended` (flush-left) once the
   context window crosses the redline, and the Pro/Max usage windows
   (flush-right) as `[5h: NN% HH:MM:SS | 7d: NN% HHH:MM:SS]`. When the event
   carries no rate-limit data the span is filled with an `unlimited plan`
   notice of the exact same width, so the line never reflows between plans.

## Design

### Daemon architecture

Claude Code spawns the status-line command on **every** render (keystrokes,
resizes, token ticks). Querying git/hg and importing `blessed` on each of those
would be far too slow, so the script runs as a tiny **client** that talks to a
long-lived **daemon** over a per-session Unix socket
(`~/.claude/sockets/status/<session-id>`):

- The first invocation `fork()`s the daemon (after `bind()`+`listen()`, so the
  parent's `connect()` can't race the child's `accept()`), then drops the
  listening fd and acts as a client.
- The daemon caches expensive VCS state across renders and answers one request
  per connection for the life of the session.
- The client ships its **entire live environment** (`COLUMNS`, `LINES`, `TERM`,
  …) with each request, because the daemon's own environment is frozen at spawn
  and can't observe terminal resizes. The daemon adopts it before rendering.
- **Self-update:** the daemon records the script's mtime at birth and exits
  after serving a request once the file changes on disk. The next render
  respawns it with the new code — so editing the script "just works" with no
  manual restart. (`__file__` is resolved with `realpath`, so this holds even
  when the installed path is a symlink — see Installation.)
- **Apoptosis:** the daemon's `accept()` blocks at most `IDLE_TIMEOUT` (default
  3 hours). If a whole window passes with no render — the session was closed or
  abandoned — it deletes its socket and exits rather than lingering. A session
  that's still alive simply respawns a fresh daemon on its next render.

### VCS cost gating

Running `git`/`hg` is the expensive part, so it's gated behind a cheap
**fingerprint**: the mtimes of repo metadata (`HEAD`, `index`, refs, stash log,
…) plus the maximum mtime of every working-tree entry (files *and* dirs,
skipping `.git`/`.hg` and pruning nested repos). File mtimes catch in-place
edits; directory mtimes catch add/remove/rename. The subprocess fires only when
the fingerprint changes.

The inline-vs-background decision is based on the **walk** time (paid every
render): if scanning the tree exceeds `VCS_BUDGET` the repo flips to background
mode, where renders return the cached value instantly and a worker thread
refreshes a frame later. Trees larger than `VCS_ENTRY_CAP` entries drop the
walk entirely and fall back to metadata-only detection.

### Layout primitives

`_justify(groups, width)` takes `(plain, styled)` tuples and distributes slack
so the first group is flush-left and the last flush-right — measuring with the
plain strings (which exclude ANSI codes) and emitting the styled ones. The VCS
line uses `_ellipsis_justify`, a variant that fills the gap with dim `…`.
`fit()` truncates paths dirname-first. `RESERVE` keeps clear of the ~2-column
margin Claude pads each side of the row.

## Installation

The script is a [PEP 723](https://peps.python.org/pep-0723/) single-file script;
its dependencies (`psutil`, `blessed`) are declared inline and resolved by
[`uv`](https://docs.astral.sh/uv/) via the shebang `#!/usr/bin/env -S uv run --script`.
You need `uv` on your `PATH`; nothing else to install.

1. Clone/keep this repo somewhere stable (for example: ~/repos/statusline).
2. Point Claude Code at the script. In `~/.claude/settings.json`:

   ```json
   {
     "statusLine": {
       "type": "command",
       "command": "~/repos/statusline/statusline"
     }
   }
   ```

That's it. The daemon respawns itself whenever the script changes, so a
`git pull` here updates the live status line on the next render.

### Alternatively, via `/statusline`

You can also let Claude Code wire it up for you. From inside a session, run:

```
/statusline use ~/repos/statusline/statusline
```

This edits `~/.claude/settings.json` to the same `statusLine.command` shown
above (substituting your actual path). Use whichever you prefer — the result is
identical.

## Testing

The script reads one JSON event on stdin and writes the rendered lines to
stdout. To exercise it without touching your live session's daemon, give it a
throwaway session id:

```sh
echo '{"session_name":"demo","cwd":"'"$PWD"'","model":{"id":"claude-opus-4-8"},
       "context_window":{"total_input_tokens":128000,"context_window_size":1000000},
       "cost":{"total_cost_usd":0.42},"env":{"COLUMNS":"100","TERM":"xterm-256color"}}' \
  | CLAUDE_CODE_SESSION_ID=test ~/.claude/bin/statusline
```

Each request also dumps the received event (minus `env`) and the daemon's
environment to `/tmp/claude-statusline.json` for debugging.
