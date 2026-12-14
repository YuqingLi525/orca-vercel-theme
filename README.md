# Vercel Dark Theme for Orca

A true-black **Vercel Dark** UI, chat, syntax, and terminal theme plugin for [Orca](https://github.com/stablyai/orca), ported from the `vercel` preset in [FeatherHunter/dsh-opencode-palette](https://github.com/FeatherHunter/dsh-opencode-palette).

## Color Palette

| Role | Hex | Usage |
|---|---|---|
| Background / Sidebar | `#000000` | Main canvas, sidebars, tab bar, terminal background |
| Card / Bubble / Input | `#1A1A1A` | User chat bubbles, code blocks, cards, inputs |
| Elevated / Header | `#292929` | Active worktree row, hover accents, selection |
| Border / Active Border | `#1F1F1F` / `#727272` | Hairline borders & focused outlines |
| Primary / Link | `#006AE7` / `#52A8FF` | Primary actions, links, variables |
| Text / Muted | `#EDEDED` / `#AAAAAA` | Body foreground, muted metadata, comments |
| Syntax / Markdown Roles | `#F75590` `#BF7AF0` `#63C46D` `#0AC7AC` `#F2A700` | Keywords/bold, headings/functions, strings/inline code, types, numbers/italic |

## Installation

### Install from a Git repository (once pushed to GitHub)

```sh
orca plugin install https://github.com/<your-username>/orca-vercel-dark-theme.git
```

### Install from this local folder

```sh
orca plugin install .
```

Then select **Vercel Dark** in Orca **Settings -> Appearance** (UI theme and Terminal theme).

## Development & Validation

```sh
orca plugin validate .
orca plugin inspect .
orca plugin dev watch .
```
