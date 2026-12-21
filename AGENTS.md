# Repository Guidelines

Herd is an unofficial [Tern](https://stencil.so) plugin (block `herd.herd`) that watches and steers
[herdr-core](https://herdr.dev) `hc` terminals and coding agents. Tern owns the view; herdr-core owns
the terminals — closing the console or an attach split never stops an agent. Read this before editing;
keep it true when how things work changes. `CLAUDE.md` is `@AGENTS.md`.

## Project Overview

- **Purpose**: render `hc ls --json --all` as a parent–child terminal tree (lead + builders in git
  worktrees) with filters, a selected-terminal card, logs on demand, activity inbox, toasts, status
  segment, and guarded Watch/Attach/Send/Interrupt/artifact actions.
- **Shape**: two Luau halves plus leaf modules, no dependencies, no build step. Host half polls and
  owns state; window half renders and owns splits/dialogs.
- **Current version**: `0.5.0` (`plugins/herd/plugin.toml`). Requirements: Tern 0.9.12+, `hc`
  0.1.18+; Linux tested, macOS untested.

## Architecture & Data Flow

```mermaid
flowchart LR
  hc["hc subprocess"] -->|"ls --json --all / get / read"| H["host.luau<br/>poll + state + render"]
  H -->|"inert surface metadata<br/>herd_requests / herd_selection / props"| W["window.luau<br/>palette, keys, splits"]
  W -->|"claim / ack / send / interrupt"| H
  H -->|"argv: send / interrupt"| hc
  H <-->|"shared bounded metadata"| A["activity.luau"]
  W <-->|"pane-id lease registry"| V["viewers.luau"]
  W -->|"relative specs + GNU find"| F["artifacts.luau"]
```

1. **Spawn** — `run_hc(args, timeout_ms, done)` builds an argv table from cached `hc_path` else
   `common.M.HC`, runs `tern.process.run(argv, {timeout_ms, env={NO_COLOR="1"}}, cb)`, and caches
   `KV_HC` on success.
2. **List** — `refresh(state)` → `ls --json --all` (+ `--label run=…`) → `parse` decodes
   `terminals`/`machines`/`hidden_finished` into `common.Term` (`common.luau`).
3. **Merge** — `apply` records `seen`/`observed`, calls `activity.observe`, then `present`,
   `announce`, `sync_activity`. `init` opens a first look on `OPEN_FILTER` (Needs you) unless a
   saved filter is restored; `present` rebuilds the rows.
4. **Render** — `view` returns `{main, dock}`; the root node carries **inert** props
   (`herd_requests`, `herd_generation`, `herd_selection`, `herd_cursor`, `herd_hc`, `herd_viewer`,
   `herd_viewer_owner`, `herd_artifacts`, `herd_summary`) — never URLs or open effects.
5. **Detail/logs** — `schedule_detail` debounces 200 ms → `hc get <addr> --json` (10 s age cap,
   `DETAIL_MAX_AGE_MS`); `read_logs` runs `hc read <addr> --lines 40`, one at a time.
6. **Window claim** — `poll_requests(cx)` sends `herd_claim=<json>` for unowned requests; the host
   grants only `owner == nil` and, for read mode, no other `viewer_owner`. On `owner == owner` the
   window sends `herd_ack` and dispatches.
7. **Confirmed act** — `dispatch` → `ask_send`/`ask_interrupt` confirm → `herd_send=`/
   `herd_interrupt=` → the host `on_action` **rechecks against the latest list** then `act` runs
   argv `{"send",address,text}` / `{"interrupt",address}`.
8. **Viewers** — `use_viewer` builds `hc attach` with `--observe --history 200` for read-only Watch,
   no flag for writable Attach; `viewers.record/find/state/prune/forget` hold a bounded 64-entry
   pane-id registry.

**Concurrency model**: one poll timer (`POLL_MS=2000`) and one state per live pane; `alive(state)`
requires `running[pane] == state` **and** pane membership, else `retire` cancels timers. Requests
carry `generation`/`selection`/`expires=+5000 ms`; a VM `nonce` makes ownership unique across
replicas, `completed[id]` suppresses replay, stale ids are swept. No locks — bounded maps and
idempotent callbacks.

## Key Directories

| Path | Purpose |
|---|---|
| `plugins/herd/` | The plugin: manifest, host half, window half, leaf modules, CSS |
| `plugins/herd/host.luau` | Poll/tree/detail/activity/announce/render/guarded actions |
| `plugins/herd/window.luau` | Palette commands, key bindings, splits, dialogs, status segment |
| `plugins/herd/common.luau` | `M.KIND`, `Term`/`WindowRequest` types, the single `M.HC` candidate list, `M.quote` |
| `plugins/herd/activity.luau` | Shared capped ledger, transition dedup/baselines, read state |
| `plugins/herd/viewers.luau` | Bounded pane-id registry, host/session/pane ownership, lease expiry |
| `plugins/herd/artifacts.luau` | Relative-spec validation and bounded actual-mtime GNU `find` |
| `plugins/herd/herd.css` | Scoped responsive restyle of Tern's native nodes |
| `test/` | `typecheck.sh`, `shoot.sh` harness, `actions.sh`/`actions-hook.sh`, fake `hc`, fixtures |
| `test/fixtures/` | Fictional `hc` replies + `expect` regexes, one dir per scenario |
| `docs/screenshots/` | Reviewed, metadata-stripped images used by the root README |
| `docs/specs/` | Written specs, published here because Issues are disabled on this fork |
| `.scratch/<feature>/issues/` | One file per ticket, numbered in dependency order |

## Development Commands

No package manager, no build. From the repo root:

```sh
# type-check (CI gate; downloads pinned luau-lsp 1.70.1 + tern.d.luau, verifies SHA-256)
./test/typecheck.sh
tern plugin types /tmp/tern-types && ./test/typecheck.sh --defs /tmp/tern-types/tern.d.luau

# install / develop against a live Tern
tern plugin install github.com/DarkoKuzmanovic/tern-herd/plugins/herd
tern plugin link plugins/herd      # links in place; every save hot-reloads
tern plugin list --json            # expect the manifest version, status "ready", problems []
tern plugin reload herd            # after editing a linked checkout
tern ctl plugins run plugin.herd.open

# screenshot harness (local only; needs a graphics Tern)
./test/shoot.sh demo empty error deep transitions degraded remote
./test/shoot.sh --size 472x1240 demo          # narrow layout
./test/shoot.sh --keys "l" demo               # key tokens: 2, Enter, dblclick:CSS, wait:MS, sleep:MS
./test/actions.sh                             # full action/viewer/scope/activity/artifact regression

shellcheck -S warning test/shoot.sh test/bin/hc test/typecheck.sh   # optional
```

`tern` is closed beta and account-gated; `luau-lsp` is fetched by the script, `shellcheck` optional.

## Code Conventions & Common Patterns

- **`--!strict` in every module** (`plugins/herd/*.luau:1`). Annotate locals and returns; export
  shared shapes as `export type` from `common.luau`.
- **Module shape**: leaf modules build `local M = {}`, expose `M.*`, and end with a module-level
  `return M` (`common.luau:80`, `activity.luau:425`, `viewers.luau:311`, `artifacts.luau:317`).
  `host.luau`/`window.luau` are entry points: no `M`, no return.
- **Naming**: `camelCase` functions/locals, `SCREAMING_SNAKE` constants (`POLL_MS`, `MAX_EVENTS`,
  `CAP`), `M.` prefix for module members, `herd_` prefix for surface/mailbox props.
- **Errors are returned, not thrown**: `(T, string?)` tuples (`viewers.find`, `artifacts.validate`,
  `artifacts.scan`); `pcall` only around foreign APIs (`tern.kv.*`, `tern.json.decode`,
  `tern.process.run`, `cx.git:open`). Host failures render as `Problem = {kind, text, detail?}`.
- **Async**: `tern.process.run(argv, opts, cb)`, `tern.timer(ms, cb)`. Every process callback starts
  with an `alive(state)` check; one state/timer per pane; no process starts in a render function.
- **Subprocess safety**: argv tables, never interpolated shell text; the only shell-shaped command
  uses `common.M.quote` (`common.luau:73-79`) for `hc attach`. `--force` never appears in code.
- **Action safety**: Watch is strictly `--observe`; send/interrupt require a confirm dialog, are
  rechecked against the latest list, and interrupt only non-`done`/`idle` live terminals
  (`host.luau:471-476`).
- **Path safety**: `artifacts.relative_path` rejects absolute paths, drive prefixes, `..`, multiple
  `*`, star outside the basename; `scan` uses `-P`, single root with `-prune`, `maxdepth`, re-stats
  parents, and 2 s / 64 KiB / 256-record bounds.
- **CSS**: every rule is scoped by `.sf-main[data-role='herd.console']` (or `.sf-dock[data-role=
  'herd.dock']`); no custom classes, no `@media`/`:root` — responsiveness is fluid flex. Colors use
  Tern's theme tokens (`--l1`/`--l2`, `--t1`…`--t4`, `--card`, `--tbl-head`, `--accent`,
  `--accent-ink`, `--warn`, `--bad`, `--mono`, `--code-bg`) and alpha forms such as
  `rgb(from var(--warn) r g b / 12%)`.
- **No dependencies**: only relative `require`s and `tern.*`/Luau stdlib; nothing bundled.

## Important Files

- `plugins/herd/plugin.toml` — manifest: `schema`, `id`, `name`, `version`, `description`, `icon`,
  `host`, `window`, `styles`, `[[blocks]]`. Block kind is `<id>.<blocks.id>` = `herd.herd`
  (`M.KIND`, `common.luau:6`); `palette = false` so the window half owns its palette entries.
- `plugins/herd/common.luau` — the **only** definition of `M.HC` (name, then `$HOME/.local/bin/hc`,
  `/usr/local/bin/hc`, `/usr/bin/hc`); never hardcode a user.
- `plugins/herd/host.luau` — `tern.block.define("herd", …)` with `init/title/view/key/event/save`.
- `plugins/herd/window.luau` — registers `plugin.herd.open|scope|next_needs|previous_needs|
  artifacts` and the `Ctrl+Alt+Shift+H/J/U` bindings.
- `plugins/herd/README.md` — full behavior and limits; `test/README.md` — harness scenarios.
- `.github/workflows/typecheck.yml` — the only CI job (push to `main`, PRs).

## Runtime/Tooling Preferences

- **Runtime is Luau on Tern**, not Node/Bun. No `package.json`/lockfile/makefile; all entry points are
  Bash.
- **Required**: `tern` 0.9.12+, herdr-core `hc` 0.1.18+, Bash, Git, `jq`, GNU tools. `luau-lsp` is
  downloaded pinned; `shellcheck` optional.
- **Never guess Tern APIs**: generate types with `tern plugin types DIR` and read `tern.d.luau`;
  host and window halves have different APIs. `test/typecheck.sh` verifies both SHA-256 pins.
- **Never edit a linked plugin dir in place** — it hot-reloads on every save; use a working copy and
  copy back a complete change.

## Testing & QA

- **Static gate**: `./test/typecheck.sh` runs `luau-lsp analyze --platform=standard
  --definitions=@tern=$DEFS` over every `plugins/herd/*.luau`; nonzero only on type errors (lint
  warnings pass). This is the sole CI job; screenshots stay local because Tern needs an account and a
  display.
- **Full local check set before committing**: `shellcheck -S warning test/shoot.sh test/bin/hc
  test/typecheck.sh` (when installed), `./test/typecheck.sh`, `./test/shoot.sh demo empty error deep
  transitions degraded remote`, `./test/actions.sh`, then `tern plugin reload herd` and
  `tern plugin list --json`. Expect Herd `ready` with no `problems`. `plugin list` checks the host
  half only, so a broken window entry may surface only as a missing palette command in Tern's log.
- **Keep executable resolution in one place**: `M.HC` is defined only in `common.luau`, which ends
  with a module-level `return M`; the harness inserts its fake candidate before that return. Resolve
  by name, `$HOME/.local/bin/hc`, `/usr/local/bin/hc`, `/usr/bin/hc`; never hardcode a user.
- **Harness**: `test/shoot.sh` copies the plugin, pins the fake `hc` as the first `M.HC` candidate,
  isolates `TERN_CONFIG_DIR`/`XDG_STATE_HOME`/`XDG_DATA_HOME`/`XDG_CACHE_HOME` and the daemon and
  control sockets, finds the run's private kv file and asserts its `hc_path` equals the pinned fake,
  drives a private control socket, and fails if any external opener is called. Scenario = directory under `test/fixtures/` containing `ls.json` (or `seq/NN.json`) and an
  optional `expect` regex; add one with `mkdir test/fixtures/mine && cp test/fixtures/demo/ls.json
  test/fixtures/mine/ && ./test/shoot.sh mine`.
- **Fake `hc` protocol** (`test/bin/hc`): `--json`, `ls [--all] [--json] [--label run=X]`, `get
  ADDR --json`, `read ADDR --lines N`, plus logged no-op `send/interrupt/attach`. Fixture files:
  `ls.json`/`ls-all.json`, `seq/NN.json`, `get/<addr>.json|.delay|.exit|.stderr`, `read/<addr>.txt`,
  `full.json` (root-only run discovery).
- **Rules**: never touch real `hc` terminals or send live `tern ctl key`/`tern send`; a fake on
  `PATH` alone is insufficient (split panes get the login environment). Ignore `test/shots/`.
- **UI changes** also need wide and narrow shots from sanitized fixtures; open the PNGs, keep shipped
  images <300 KB, metadata-stripped, and only those the README uses.
- **Privacy**: no real home paths, hostnames, sessions, project names, credentials or terminal output
  in code, fixtures, docs or screenshots. Fixtures use `/home/alex`, repo `shop`, builders
  `b1-cart`/`b2-checkout`, machine `build-box`. Grep before committing.
- **Changelog**: `CHANGELOG.md` follows Keep a Changelog + SemVer. Every user-visible change adds a
  line under `## [Unreleased]` (Added/Changed/Fixed/Removed) in the same commit; internal/test/doc
  changes need none. Releases are explicit and human-approved: bump `plugin.toml`, convert the
  section, update compare links, run checks, commit `Release vX.Y.Z`, then tag/push and publish.
  Never rewrite a pushed tag or force-push `main`; never add a compatibility alias for a renamed
  public interface — migrate callers and docs together.
