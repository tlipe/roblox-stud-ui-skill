<div align="center">

# Roblox Stud UI

**An agent skill that teaches your coding agent to build Roblox Studio menus in the classic stud look.**

White studded sheet. Thick black outlines. No title bar. Colour that burns instead of fading.

[![license: MIT](https://img.shields.io/badge/license-MIT-6b7280?style=flat-square)](LICENSE)
[![skills CLI](https://img.shields.io/badge/skills_CLI-npx-0a0a0a?style=flat-square)](https://github.com/vercel-labs/skills)
[![node](https://img.shields.io/badge/node-%E2%89%A522.20-3c873a?style=flat-square)](https://nodejs.org)
[![icon kit](https://img.shields.io/github/v/release/tlipe/roblox-stud-ui-skill?label=icon%20kit&style=flat-square)](https://github.com/tlipe/roblox-stud-ui-skill/releases/latest)
[![kit downloads](https://img.shields.io/github/downloads/tlipe/roblox-stud-ui-skill/total?label=kit%20downloads&style=flat-square)](https://github.com/tlipe/roblox-stud-ui-skill/releases)

</div>

---

Most agents build a Roblox menu and ship something flat, pastel and lifeless. This skill replaces
that guesswork with a measured style spec: exact stroke weights, tile sizes, transparency values and
layout rules, all taken from a real build that was corrected by eye until it looked right.

Install it once. After that, asking for a shop, a quest tab or a rebirth window produces the same
house style every time, and the agent knows what to do when you drop your own art into it.

---

## Two things, two places

| | What | Where |
|---|---|---|
| **Skill** | The style spec and workflow the agent reads | [`npx skills add`](#install-the-skill) below |
| **Icon kit** | The matching art pack, ready to use by hand or in Studio | [Releases](https://github.com/tlipe/roblox-stud-ui-skill/releases/latest) |

The skill works on its own. The kit is there when you want icons that already fit the style instead of
placeholder art.

---

## Install the skill

Requires Node.js 22.20 or newer, then one command from your project:

```bash
npx skills add tlipe/roblox-stud-ui-skill
```

Pick the agent you use and it lands in that agent's skills folder — Claude Code, Cursor, Codex,
OpenCode and the rest the CLI supports.

<details>
<summary><b>Useful variants</b></summary>

```bash
npx skills add tlipe/roblox-stud-ui-skill --skill folk-stud-ui   # name it explicitly
npx skills add tlipe/roblox-stud-ui-skill -g                     # global, every project
npx skills list                                                  # what is installed here
npx skills use tlipe/roblox-stud-ui-skill@folk-stud-ui           # one shot, no install
```

No Node? Clone the folder into your agent's skills directory instead, keeping `SKILL.md` and
`assets/` together:

```bash
git clone https://github.com/tlipe/roblox-stud-ui-skill .claude/skills/folk-stud-ui
```

</details>

Then ask normally:

> *"build me a stud-style shop and quest menu for my Roblox game"*

It triggers on stud UI, "steal a" style menus, simulator shops, crate and egg shops, quests,
backpack, index, settings, rebirth — and on *"fix the icons I just dropped in"*, even when you never
name the style.

---

## What the skill actually decides

Not a mood board. Concrete values an agent gets wrong by default.

| Rule | The number behind it |
|---|---|
| **Text outlines** | `UIStroke` of 3.7 on every label, `LineJoinMode` Bevel. Miter throws spikes off corners, Round closes the holes in O and 0. |
| **Studs** | Roblox texture `3014551673` — tiled 50 x 46 on the sheet at `ImageTransparency` 0.8, 48 x 48 on buttons and cards. Never on the X, never on a picture. |
| **The frame** | No title bar. Title letters centred on the top border line, icon hanging over the corner. That overhang is the signature. |
| **Colour** | The most burning tone of every hue. Pale and greyed versions read as stale; dark shades belong to outlines only. |
| **Motion** | Rays spin behind hero art, heroes float, tags wiggle, cards pop in one after another. A still shop looks unfinished. |
| **Two scales** | Screen-fit and open-pop live on separate `UIScale` objects, or the window comes back invisible at Play start. |
| **Depth** | Black outline and drop shadow on hero art, hard shadows under cards, a drop only under text of 30 px and up. |

It also covers the part every skill forgets: what to do *after* the build, when a developer swaps in
their own images and says "adjust them". Which sticker copies to re-point, when to rotate long thin
art about 40 degrees, why a translucent card over a photo turns gold into olive, and how far to blur a
background before it stops looking blurry and starts looking washed.

---

## The icon kit

Grab `assets.rar` from the [latest release](https://github.com/tlipe/roblox-stud-ui-skill/releases/latest)
— 293 files, about 3.3 MB. Unpack with WinRAR, 7-Zip or The Unarchiver.

| Folder | Contents |
|---|---|
| `Menu and Controls/` | Menu buttons, controls and cursors, arrows, backpacks, baskets, books, gear, medals, trophies, rebirth and gift icons, button bars. Mostly 256 px, with flat, outline, glossy and bold variants. |

Installing the skill through `npx` copies this folder to your machine as well, so the agent can pick an
icon by name without you opening the release. The menus still work without any of it — the look is built
from `Frame`, `UICorner` and `UIStroke` alone.

---

## Repository

| Path | Purpose |
|---|---|
| `SKILL.md` | The skill. Frontmatter, style rules, workflow, screen layouts. |
| `assets/` | The bundled icon subset plus `assets/README.txt`. |
| `LICENSE` | MIT, copyright 2026 \_Kolt. |

---

## Credits and origin

| | |
|---|---|
| **Icon art** | The Ultimate UI Icon Pack, catalogued by NoobIsCool0 at <https://noobiscool0.github.io/UI-Icon-Pack-Catalog/> — 1527 previews across 11 folders. `assets/` carries the menu and controls subset. |
| **Rank and keyboard art** | RhosGFX, free under CC0. |
| **Style spec and skill text** | \_Kolt. |

**Read this before shipping.** The catalog publishes no licence for most of its folders. Only the CC0
sets are cleared for commercial use without checking. Verify the catalog page before using these images
in a released game. MIT covers the skill text, not the third-party art.

Roblox is a trademark of Roblox Corporation. This project is not affiliated with or endorsed by Roblox.

---

<div align="center">

**Star it if it saved you an afternoon of nudging `UIScale` values.**

[Releases](https://github.com/tlipe/roblox-stud-ui-skill/releases) · [Skills CLI](https://github.com/vercel-labs/skills) · [Icon catalog](https://noobiscool0.github.io/UI-Icon-Pack-Catalog/)

</div>
