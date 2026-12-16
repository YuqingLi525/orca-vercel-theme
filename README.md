# Vercel Themes for Orca

**Vercel Light & Dark** UI, chat, syntax, and terminal themes for [Orca](https://github.com/stablyai/orca), ported from the `vercel` preset in [FeatherHunter/dsh-opencode-palette](https://github.com/FeatherHunter/dsh-opencode-palette) and the Vercel Geist design system.

## Included Themes

Each theme includes both an **App UI + Syntax + Chat theme** and a matching **Terminal theme**:

| Variant | Base | Canvas / Sidebar / Card | Accent & Syntax Style |
|---|---|---|---|
| **Vercel Dark** | Dark (OLED) | `#000000` / `#000000` / `#1A1A1A` | Pure black canvas, `#006AE7` primary, `#F75590` `#BF7AF0` `#63C46D` `#0AC7AC` `#52A8FF` `#F2A700` |
| **Vercel Dark (Soft)** | Dark (Charcoal) | `#0A0A0A` / `#111111` / `#1A1A1A` | Softer Geist near-black canvas for non-OLED displays with identical syntax & semantic accents |
| **Vercel Light** | Light | `#FFFFFF` / `#FAFAFA` / `#FAFAFA` | Crisp off-white canvas, `#EAEAEA` borders, `#006AE7` primary, `#E93D82` `#8E4EC6` `#388E3C` `#0E8A7B` `#B45309` |

## Installation

### Install from GitHub

```sh
orca plugin install https://github.com/<your-username>/orca-vercel-dark-theme.git
```

### Install from local folder

```sh
orca plugin install .
```

Then select **Vercel Dark**, **Vercel Dark (Soft)**, or **Vercel Light** in Orca **Settings -> Appearance** (for both UI Theme and Terminal Theme).

## Development & Validation

```sh
orca plugin validate .
orca plugin inspect .
orca plugin dev watch .
```
