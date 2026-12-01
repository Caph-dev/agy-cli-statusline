# agy-cli-statusline

A customizable status line and live-preview terminal editor for Antigravity CLI (`agy`).

![Node.js >= 22](https://img.shields.io/badge/node-%3E%3D22-339933?style=flat-square&logo=node.js&logoColor=white)
![macOS | Linux](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-555555?style=flat-square)
![Zero Dependencies](https://img.shields.io/badge/dependencies-0-blue?style=flat-square)

**English** · [简体中文](https://github.com/Caph-dev/agy-cli-statusline/blob/main/README.zh-CN.md)

## Preview

![Multi-row status line with context ring, cache hit, Git diff stats, quota pace bars, daily spend, and subagent tree](https://raw.githubusercontent.com/Caph-dev/agy-cli-statusline/main/assets/preview-full-en.jpg)
*Full layout with context ring, cache hit ratio, Git diff stats, worktree, TPS, 5h/7d quota pace bars, session & daily spend, and aligned subagent tree.*

![Live agy session wrapping status line rows in a narrower terminal](https://raw.githubusercontent.com/Caph-dev/agy-cli-statusline/main/assets/preview-live.png)
*Live `agy` session automatically wrapping overflowing rows onto additional lines at full fidelity.*

![Interactive TUI studio showing the 14-preset gallery and live preview bar](https://raw.githubusercontent.com/Caph-dev/agy-cli-statusline/main/assets/editor-en.jpg)
*Interactive TUI studio with the 14-preset card gallery, tag filters, `Author` preset, and real-time width-aware preview bar.*

## Features

- **Tabbed live-preview TUI studio**: bilingual (English / 简体中文), inspired by CCometixLine with **Presets** card gallery (live card previews, `✓ in use` badges, tag filters, partial layout/style apply, and custom saved presets), **Layout** editor, **Style** panel, and an interactive **Live Preview** bar with scenario switcher, width ruler, and simulated color depth / glyphs.
- **Rich telemetry**: 18 built-in segments covering model, context ring/bar, prompt cache, Git diff stats, 5h/7d quota pace, TPS, session & daily spend, and an aligned subagent tree.
- **Presets & themes**: 14 presets (8 from CCometixLine + 6 built-in, including the author's setup `author`) plus custom user presets, 18 color palettes, Nerd / Unicode / ASCII icons, and hybrid multi-row layouts with full-fidelity per-row narrow-terminal wrapping.
- **Safe & standalone**: zero runtime dependencies; registers into `~/.gemini/antigravity-cli/settings.json` with automatic backup if replacing an existing status line.

## Quick Start

Requires **Node.js 22+** and **Antigravity CLI** on **macOS** or **Linux**.

### Interactive editor (recommended)

```sh
npx agy-cli-statusline
# Or from a local checkout:
node bin/agy-cli-statusline.mjs
```

Choose **English** or **简体中文**, customize your preset, theme, and segments with live preview, then press `Ctrl+S` and start a new `agy` session. First launch registers the footer automatically (prompting and backing up `settings.json` if another `statusLine` is already configured).

### Configure inside `agy` (plugin)

```sh
agy plugin install https://github.com/Caph-dev/agy-cli-statusline
# Or from a local checkout:
agy plugin install .
```

In `agy`, type `/agy-cli-statusline-setup`, press `Tab` to complete to `/agy-cli-statusline:agy-cli-statusline-setup` (required in agy 1.5.18), and describe the preset or segments you want. Restart `agy` if the footer does not refresh immediately.

### Scriptable CLI

```sh
agy-cli-statusline configure --show
agy-cli-statusline configure --preset author
agy-cli-statusline configure --preset dashboard --color-depth 256
agy-cli-statusline configure --preset studio --segments "model,dir,git / context,cache,cost"
agy-cli-statusline configure --preset studio --layout 3,2 --segments "model,dir,git,context,cost"
agy-cli-statusline preview --preset cometix
```

Use `/` inside `--segments` for forced line breaks (and optional `|` for left/right alignment within a row), or pass `--layout flat | preset | L[:R],L[:R]...`. Run `agy-cli-statusline --help` for all options, and add `--replace` when replacing an existing custom status line.

> Preferences and a self-contained renderer copy live in `~/.gemini/antigravity-cli/agy-cli-statusline/`, so the footer keeps working even if npm's cache is cleared or the plugin is uninstalled. Switch `icons` to `unicode` or `ascii` if your terminal does not use a Nerd Font.

> **Recommended `agy` setting:** For multi-line layouts (especially with dynamic wrapping or the `subagents` tree), open `/config` in `agy` and set **Rendering Mode** to **`no flickering (altscreen)`** (or add `"altScreenMode": "always"` to `~/.gemini/antigravity-cli/settings.json`). This keeps the status line anchored to the bottom of the terminal without flicker or trailing blank lines left by inline-mode redraws.

## Segments

| Segment | Description |
| :--- | :--- |
| `model` | Active model display name, ID, and reasoning effort (automatically tracks Orchestrator Planner/Executor switches with selectable format presets). |
| `dir` | Current workspace directory (`auto`, `name`, `parent`, `tilde`, `short`, or `full`). |
| `git` | Branch, short HEAD SHA, dirty / ahead / behind markers, and optional changed-file & `+added -deleted` diff stats. |
| `worktree` | Linked Git worktree name. |
| `vcs` | Version-control system type (when reported by `agy`). |
| `context` | Context window usage; defaults to a dynamic proportional ring (`gauge`, turning yellow ≥70% and red ≥90%) and also supports `bar` / `text` widgets and token counts (`% · used/total`). |
| `cache` | Prompt cache warm/cold TTL countdown, session hit ratio (`{hit}% hit`), misses, miss cause, and estimated rewarm cost; supports `text` / `bar` / `gauge` widgets. |
| `tps` | Latest call generation speed (`tok/s`), with optional TTFT and per-model median. |
| `quota` | Summary of reported quota buckets and soonest reset countdown. |
| `quota.5h` | 5-hour quota window with pace delta (`⇡` / `⇣`), reset countdown, and `pace` / `bar` / `gauge` / `text` widgets. |
| `quota.7d` | 7-day (weekly) quota window with pace delta (`⇡` / `⇣`), reset countdown, and `pace` / `bar` / `gauge` / `text` widgets. |
| `quota.eta` | Estimated time until quota runs out at the current burn rate. |
| `cost` | Current session cost (falls back to estimated spend from local conversation DB when omitted by `agy`). |
| `cost.today` | Estimated API-list spend since local midnight, plus call / conversation counts. |
| `state` | Current agent state, shown in uppercase without underscores (e.g. `WORKING`, `TOOL USE`, `IDLE`). |
| `subagents` | Active and recent subagents as an aligned multi-line `tree` (up to 4 rows with model, context, cache, cost, and live status; completed rows collapse after 10s) or single-line `inline` summary. |
| `cycle` | Agent cycle mode. |
| `sandbox` | Sandbox status (`on` / `off`). |

- Live `agy` sessions hide segments without data; the editor uses sample data so you can preview every metric.
- When `agy` omits fields, `model` (Orchestrator phase), `cache`, `tps`, `cost.today`, `cost`, and `subagents` read `~/.gemini/antigravity-cli/conversations/*.db` (read-only via `node:sqlite`).

## Customization & Shortcuts

- **Presets**: CCometixLine (`cometix`, `minimal`, `dashboard`, `budget`, `cache-aware`, `focus`, `zen`, `powerline`) and built-in (`author` — author's 3-row Catppuccin Mocha setup, `studio`, `signal`, `compact`, `bracket`, `focus-legacy`).
- **Themes & appearance**: 13 CCometixLine palettes + 5 built-in themes (`dusk`, `ink`, `paper`, `signal`, `mono`); skins (`powerline`, `plain`, `compact`, `bracket`, `pill`); color depth (`auto`, `truecolor`, `256`, `16`, `none`).
- **Multi-row + auto-wrap layouts**: switch `layout` between single-row auto-wrap, preset multi-row, and custom multi-row (any preset can define forced line breaks and left/right alignment, while each logical row still wraps independently on narrow terminals).
- **Per-segment editing**: customize each enabled segment's widget, Nerd Font icon preset or custom glyph, and `{field}` / `[...]` format template directly in the layout editor.

| Key | Action |
| :--- | :--- |
| `←` / `→` (on tabs) | Switch between **Presets**, **Layout**, and **Style** (`↓` enters page, `Esc` / `↑` returns to tabs) |
| **Presets**: `←→↑↓` / `Tab` | Browse preset cards & cycle tag filters (`all`, `mine`, `minimal`, `multi-line`, `powerline`, `quota`, `cache`, `context`) |
| **Presets**: `Enter` / `L` / `S` | Apply full preset / apply layout only / apply style only |
| **Presets**: `N` / `W` / `E` / `X` | Save current setup as a custom preset / replace / rename / delete user preset |
| **Layout**: `↑↓` / `Space` / `Enter` | Select segment / toggle on-off / pick up & drop to reorder (`Esc` cancels move) |
| **Layout**: `b` / `a` / `m` / `e` / `r` | Break/merge row (`b`), flip left/right (`a`), cycle mode (`m`), edit widget/icon/format (`e`), reset (`r`) |
| **Style**: `↑↓` / `←→` | Select theme (with color swatches), skin, icons, color depth, context, quota pace, dir style, or layout mode |
| **Preview**: `[` `]` / `-` `+` / `{` `}` | Cycle sample scenarios, adjust preview width & ruler, simulate color depth (`{`) and glyphs (`}`) |
| Global: `^Z` `^Y` / `^P` / `?` / `^S` / `q` | Undo/redo / command palette / help / save / quit |

## Acknowledgments

- [CCometixLine](https://github.com/Haleclipse/CCometixLine) by Haleclipse — presets, color palettes, ANSI color conversion, and prompt-cache metric design.
- [agy-zh-pack](https://github.com/ncdeng/agy-zh-pack) by ncdeng — local SQLite/protobuf telemetry reader, pricing table, TPS & daily cost estimation, cache-miss detection, and the aligned multi-line subagent tree component.

See [THIRD_PARTY_NOTICES.md](https://github.com/Caph-dev/agy-cli-statusline/blob/main/THIRD_PARTY_NOTICES.md) for upstream source commits and MIT license texts.
