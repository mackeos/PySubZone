# Release log

All notable releases of the PySubZone packages (`pysubzone` / `subf2m` on PyPI,
tagged here as `v0.x.y`) and of the standalone **SubZone App** (tagged as
`app-vX.Y.Z`). Newest first.

## SubZone App 2.0.0 — 2026-12-07

The GUI milestone: the standalone app now opens a modern Qt desktop
interface (PySide6) instead of a console. Same functionality as the CLI and
TUI, in a minimal, zen, dark-first window with a navy accent that follows
the system light/dark preference — built for Hyprland/Wayland and tiling
desktops.

Assets (see [release app-v2.0.0](https://github.com/mackeos/PySubZone/releases/tag/app-v2.0.0)):

| Asset | For |
|---|---|
| `subzone-app-2.0.0-linux-x86_64.tar.gz` | Any x86_64 Linux — extract, `./subz` opens the GUI |
| `subzone-app-2.0.0-1-x86_64.pkg.tar.zst` | Arch Linux / pacman — app in `/opt/subzone`, `subz` on `PATH`, **desktop launcher entry + icon** included |
| `subzone-app-2.0.0-src.zip` | Full app source with build scripts |
| `subzone-app-2.0.0-SHA256SUMS.txt` | SHA-256 checksums of the three files |

Highlights:

- **Qt GUI** (`subz` with no arguments, or `subz gui`): Search, Title +
  versions with a download dialog and progress, folder **auto-match**,
  season-pack-first **bulk** mode with an interactive pack picker, the
  popular/latest **browser**, a **Core** update center and Settings.
  Appearance follows the system (dark first, navy accent) with a manual
  override; the window icon and Wayland app id are set, so tiling
  compositors handle it cleanly.
- `subz tui` and every CLI command are unchanged — the GUI is the default
  face, not a replacement.
- **Core hot-update, now with pip**: `subz core update` fetches the newest
  wheel from PyPI, verifies its SHA-256 and smoke-tests it; when a new core
  needs dependencies the build does not bundle, the **bundled pip** installs
  them into a sibling `core.site-lib` (which swaps and rolls back together
  with the core). `subz core install FILE.whl|.tar.gz` installs a manual
  download, `rollback` undoes everything, and the GUI's *Core* screen shows
  step-by-step instructions for the manual route.
- **App update checker**: the GUI watches GitHub releases for a newer
  `app-vX.Y.Z` and offers a link (cached 6h; `SUBZONE_NO_UPDATE_CHECK=1`
  disables both checkers).
- **Compatibility gate**: the GUI declares a minimum core (`0.5.2`) and the
  exact API surface it calls. A missing core is installed from inside the
  window, a too-old core is updated from inside — and a core that is
  genuinely **incompatible** (broken import, missing APIs) triggers a
  *GUI update required* blocker with rollback as the escape hatch, instead
  of half-working.
- Wayland/xcb platform plugins and the SVG icon engine ship inside the
  bundle; a `packaging/` folder in the portable archive explains how to
  register the launcher entry manually.

## SubZone App 1.0.0 — 2026-12-07

The first standalone build of PySubZone: the Python runtime, every dependency
and the full `subz` CLI / Textual interface in one download. **No Python, no
pip, no venv needed** — extract and run, or install the pacman package.

Assets (see [release app-v1.0.0](https://github.com/mackeos/PySubZone/releases/tag/app-v1.0.0)):

| Asset | For |
|---|---|
| `subzone-app-1.0.0-linux-x86_64.tar.gz` | Any x86_64 Linux — extract, `./subz tui` |
| `subzone-app-1.0.0-1-x86_64.pkg.tar.zst` | Arch Linux / pacman — `sudo pacman -U <file>` (installs to `/opt/subzone`, launcher `/usr/bin/subz`) |
| `subzone-app-1.0.0-src.zip` | Full app source with build scripts |
| `subzone-app-1.0.0-SHA256SUMS.txt` | SHA-256 checksums of the three files |

Highlights:

- Runs the real **pysubzone 0.5.2** core (bundled next to the executable).
- **Core hot-update**: `subz core update` downloads the newest `pysubzone`
  wheel from PyPI, verifies its SHA-256, smoke-tests it and swaps it in
  atomically — without replacing the app. `subz core install <wheel|.tar.gz>`
  installs a file you downloaded yourself (works offline), `subz core rollback`
  restores the previous core, `subz core check` / `version` / `path` report
  status.
- **Core update checker**: a cached background check on startup prints a
  one-line notice on stderr when a newer core exists
  (`SUBZONE_NO_UPDATE_CHECK=1` disables it).
- The pacman package serves the same app from `/opt/subzone` with a
  `/usr/bin/subz` symlink; core updates there need `sudo` or a
  `SUBZONE_CORE_DIR` pointed at a per-user directory.
- The Windows build script (`build/build-windows.ps1`) ships in the source
  zip; a prebuilt Windows package will follow in a later release.

## PySubZone 0.5.2 — 2026-11-25

- Specials are routed to their own site entry: a season-0 file
  (`Show S00E03 The Final Break ...`) or a named video in a `Specials` folder
  matches the special's dedicated page (e.g. *Prison Break: The Final Break*)
  instead of a numbered season; unknown specials fall back to the show search.
- The command palette is back on `Ctrl+P` (fixes a regression that broke the
  palette and the screenshot menu).

## PySubZone 0.5.1 — 2026-11-25

- Bulk and auto search now target each season's own site entry, so a
  `Season 2` folder reaches the *Show - Second Season* page even when another
  season is listed first in search.

## PySubZone 0.5.0 — 2026-11-24

- New `subz bulk` command and TUI bulk screen (`Ctrl+G`): season-pack first
  bulk mode for whole folders. Videos are grouped per show and season, every
  covering pack is listed ranked, the chosen pack is downloaded exactly once,
  and each episode still gets its own extracted, correctly named subtitle.
  Groups without a covering pack (and movies) fall back to the per-video best
  automatically.

## PySubZone 0.4.7 — 2026-11-24

- Pack members tagged in the `SxxEyy` "x" form are recognized during
  member-aware extraction.
- Videos are never dumped a whole pack anymore: a video whose pinned episode
  cannot be found inside the chosen pack fails with a clear per-video error
  instead of writing every member under the video's name.

## PySubZone 0.4.6 — 2026-11-24

- `--prefer-complete` lists every covering pack with its match score and, in
  an interactive terminal, lets you pick which one serves the folder
  (Enter = best, `0` = per-video best).

## PySubZone 0.4.5 — 2026-11-24

- Prefer-complete support in the TUI auto-match screen.

## PySubZone 0.4.4 — 2026-11-23

- Member-aware pack extraction: when the chosen upload is a pack whose member
  files carry their own episode tags, each video receives only the member
  matching its episode instead of numbered copies of everything.
- New opt-in `--prefer-complete` batch mode.

## PySubZone 0.4.3 — 2026-11-23

- Fixes for wrong-season downloads and multi-episode pack matching: versions
  whose season disagrees with the video (word forms count too) are rejected,
  explicit episode spans are respected.

## PySubZone 0.4.2 — 2026-11-23

- Fix TUI auto-match downloads, allow `Ctrl+A` from any screen (even while
  typing), show the running version in the TUI header.

## PySubZone 0.4.1 — 2026-11-23

- Language-page URLs are accepted by `subz url` and `download`.
- Stale uploads whose CDN file is gone (HTTP 404 / S3 `NoSuchKey`) are
  skipped with a warning in multi-version grabs instead of aborting the run.

## PySubZone 0.4.0 — 2026-11-23

- New `subz languages` and `subz title` commands, `--map-json` result maps,
  `AsyncSubZoneClient`, request rate limiting and page caching,
  tunable `ScoreWeights` for auto-match, `py.typed` markers.

## PySubZone 0.3.0 — 2026-11-23

- TOML config file (`subz config show/set/unset/path`), `--min-score` quality
  gate, `--parallel` workers for `subz auto`, and a full-featured TUI with
  download dialog, auto-match screen and remembered settings.

## PySubZone 0.2.0 — 2026-11-23

- A relative `-o/--out` folder now resolves **inside the videos folder**
  (previously against the current directory); `--out-cwd` restores the old
  behavior.

## PySubZone 0.1.1 — 2026-11-22

- Honor `-o/--out` when saving matched subtitles.
- First tagged release of the Python API, CLI and TUI for subzone.ir.
