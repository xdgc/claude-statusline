# CLAUDE.md — working notes for `claude-statusline`

Read this before editing `statusline`. It captures the non-obvious stuff that
isn't visible from a quick skim.

## What this is

A single script, `statusline`, that Claude Code runs on every status-line
render. It's a PEP 723 script (`#!/usr/bin/env -S uv run --script`) with inline
deps `psutil` and `blessed`, resolved by `uv`. See `README.md` for the
user-facing design overview.

## Where it lives / how it's wired

- Canonical source: this repo, `~/repos/dgc/misc/claude-statusline/statusline`.
- Installed at `~/.claude/bin/statusline`, which is a **symlink** to the repo
  file. Note `~/.claude` is itself a symlink to `~/Sync/home/.claude-extrahop`,
  so the real installed path is `~/Sync/home/.claude-extrahop/bin/statusline`.
  Editing the repo file == editing the live status line.
- Configured via `~/.claude/settings.json` → `statusLine.command`.
- **Edit the file in this repo, then commit.** Don't hand-edit the installed
  copy expecting it to differ — it's the same inode via the symlink.

## The architecture in one breath

Client/daemon over a per-session Unix socket
(`~/.claude/sockets/status/<CLAUDE_CODE_SESSION_ID>`). First invocation forks a
daemon; subsequent renders are thin clients. The daemon caches VCS state and is
the only thing that imports `blessed` / shells out to git. The client forwards
its whole environment each render (`adopt_env`) because the daemon's env is
frozen at spawn and that's the only way it learns the current `COLUMNS`/`TERM`.

### Self-respawn — this is the key gotcha

`SCRIPT = os.path.realpath(__file__)`. The daemon records `os.stat(SCRIPT).st_mtime`
at birth (`born`) and, after serving each request, `os._exit(0)`s if the mtime
changed, deleting the socket so the next client respawns it. Consequences:

- **You do not need to restart anything after an edit.** Save the file; the
  next render (e.g. hit a key in Claude Code) respawns the daemon with new code.
- `realpath` means this works through the symlink — it resolves to the repo
  file, so committing/editing here trips the respawn.
- If you ever see *stale* behavior, the daemon is alive on old code: touch the
  file or just trigger a render. To kill manually:
  `rm ~/.claude/sockets/status/*` and/or `pkill -f 'uv run.*statusline'`.

### Apoptosis (idle timeout)

`serve()` sets `listener.settimeout(IDLE_TIMEOUT)` (default `3 * 3600` s) before
the accept loop, so `accept()` raises `socket.timeout` after a whole window with
no request — meaning the session is gone — and the daemon retires. Both retire
paths (script changed, idle timeout) funnel through `_retire()`, which unlinks
the socket and `os._exit(0)`s; the next live client respawns a fresh daemon.
Note `socket.timeout` is an `OSError` subclass, so it's caught **before** the
generic `except OSError: continue` in the loop. The timeout is per-`accept()`,
so it measures idle time since the last request completed — there's no separate
last-activity bookkeeping.

## Rendering model — conventions to preserve

- Everything is built as `(plain, styled)` pairs. **Measure with `plain`**
  (no ANSI), **emit `styled`**. `len()` on a styled string is wrong.
- `_justify(groups, width)`: flush-left first group, flush-right last, slack as
  spaces between. `_ellipsis_justify`: same but fills slack with dim `…` and is
  used **only** by the VCS line. If you add a line, decide which filler it uses.
- `width = COLUMNS - RESERVE` (`RESERVE = 4`). Claude pads ~2 cols each side and
  truncates a row that fills the full `COLUMNS`; stay inside `width`.
- Line order is set in `event()`: `line1` (session+cwd), `model_line`,
  `vcs_line`, `usage_line`. (Despite the name, `line1` is just "the first
  line"; the others aren't numbered.)
- Colors come from `blessed`; compound styles join with underscores, e.g.
  `t.underline_bold_white`, `t.italic_bright_black`. `dim = t.bright_black` is
  the house "muted" color used for brackets/separators/fills.

## Per-section notes

- **`vcs_line` / `git_info` / `hg_info`** share one info dict (schema commented
  above `git_info`); absent fields default to `0`/`None`. Most of the git data
  is parsed for free from a single `git status --porcelain=v2 --branch`; only
  `git describe` (nearest tag) is an extra subprocess. hg gets its tag from the
  `hg log` template (no extra call). In-progress op + stash count are cheap
  `stat()`s of files under the gitdir/`.hg` — no subprocess. The metadata
  fingerprint (`_meta_fp`) includes `refs/tags` and `logs/refs/stash` so new
  tags/stashes actually trigger a refresh.
- **`usage_line`**: the rate span is a fixed `RATE_SPAN_WIDTH` (38) — the 7d
  window's hours can hit 3 digits (~167h), so `hms`/`_reset_hms` take an
  `hwidth` and the 7d call passes `hwidth=3` to keep the field 9 wide. The
  percentage is fixed at two cells (`{pct:2.0f}%`). No `rate_limits` in the
  event ⇒ `_rl_unlimited` fills the same 38 cols with a centered notice.
  > There is NO test/fake data injected anymore. An earlier version hardcoded
  > fake Pro/Max rate limits in `__call__`; that was removed. Don't reintroduce
  > placeholder data into the live path.
- **`model_line`**: api/wall durations use `hms`; tokens via `human()`; context
  % colored via `CTX_GRADIENT` (downshifted so red starts at 65%, matching
  `CTX_REDLINE` which drives the "compaction recommended" message on line 4).
- **`line1` path shortening** (`_display_path` / `_shorten_home_link`): the cwd
  shown on line 1 collapses the longest prefix that a `$HOME` symlink points at
  to `~/<name>`. It walks each successive prefix of the path and, for each,
  checks whether `~/<basename-of-prefix>` is a **symlink** whose `realpath`
  equals the prefix's `realpath` (both sides resolved, so intermediate symlinks
  are handled); the **deepest** match wins. E.g. with `~/repos` →
  `/Volumes/dgc/Sync/repos`, the path renders as `~/repos/…`. No match ⇒ path
  shown verbatim. The `islink` guard means a *real* dir of the same name in
  `$HOME` won't match. This does real `stat()`/`readlink` work, so it's
  **memoized in `_path_map` keyed by the raw cwd** — recomputed only when the
  event's cwd actually changes, never on a plain re-render. Only `line1` gets
  the shortened path; `vcs_line` still receives the real cwd so `find_repo`
  works. `$HOME` comes from the adopted client env (see `adopt_env`).

## Testing

No automated tests. Two ways to exercise it:

1. **Quick, isolated** — feed a JSON event on stdin with a throwaway session id
   so you don't disturb the live daemon (see `README.md` for a ready command):
   `… | CLAUDE_CODE_SESSION_ID=test ~/.claude/bin/statusline`.
2. **Unit-level** — import the class without running the `__main__` tail and
   call methods directly. Because `blessed`/`psutil` may be awkward outside
   `uv`, stub them: register fake `psutil`/`blessed` modules in `sys.modules`
   (a `Terminal` whose `__getattr__` returns an identity `lambda s: s` gives
   plain, measurable output), then
   `exec(open('statusline').read().split('agent = BackgroundAgent()')[0], ns)`.
   This is how the layout/width math was verified (e.g. asserting a rendered
   line's `len()` equals the target width).

`/tmp/claude-statusline.json` holds the last event (minus `env`) plus the
daemon's environment — handy for seeing exactly what Claude Code sends.

## Gotchas / landmines

- Don't `len()` styled strings; don't forget the `RESERVE` margin.
- Anything expensive belongs behind the fingerprint, not in the per-render
  path — renders happen constantly.
- The daemon catches render exceptions and returns `statusline error: …` as the
  line, so a bug shows up *in the status line* rather than crashing Claude Code.
  Watch for that string.
- `find_repo` handles git worktrees/submodules (`.git` as a file containing
  `gitdir:`); `metadir` is the real gitdir, `root` is the worktree.
