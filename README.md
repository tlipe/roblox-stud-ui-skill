# Roblox Stud UI — agent skill

An agent skill that teaches a coding agent to build Roblox Studio menus in the classic stud look:
white studded sheet, thick black outlines, burning colours, spinning light rays, chunky animated
buttons. It ships the style spec plus a matching icon pack. For Roblox developers using an AI coding
agent. Repo: https://github.com/tlipe/roblox-stud-ui-skill (public, `main`, MIT).

## Install

Uses the open [agent-skills CLI](https://github.com/vercel-labs/skills). Requires Node.js 22.20 or later.

```bash
npx skills add tlipe/roblox-stud-ui-skill
```

Variants:

```bash
npx skills add tlipe/roblox-stud-ui-skill --skill folk-stud-ui  # name the skill explicitly
npx skills add tlipe/roblox-stud-ui-skill -g                    # global, all projects
npx skills list                                                 # what is installed here
npx skills use tlipe/roblox-stud-ui-skill@folk-stud-ui          # use once, no install
```

`SKILL.md` sits at the repo root, so the CLI discovers it automatically. The skill identifier is
`folk-stud-ui`. The CLI writes into the agent folders it detects (`.agents/skills/`, `.claude/skills/`,
`.cursor/skills/`, ...), records the install in `skills-lock.json`, and covers Claude Code, Cursor,
Codex, OpenCode and the other agents the CLI supports. `npx skills find` browses the wider ecosystem.

### Manual install

Clone or copy this folder into your agent's skills directory, keeping `SKILL.md` and `assets/` together:

```bash
git clone https://github.com/tlipe/roblox-stud-ui-skill .claude/skills/folk-stud-ui
```

### Use it

Ask normally: "build me a stud-style shop and quest menu for my Roblox game". It triggers on stud UI,
"steal a" style menus, simulator shops, crate or egg shops, quests, backpack, index, settings and
rebirth — and on "fix the icons I dropped in", even when the style is never named.

## What it makes

The style measured, not guessed. Most of these are decisions an agent gets wrong by default:

- `UIStroke` of 3.7 on every text element with `LineJoinMode` Bevel — Miter throws spikes off
  corners, Round closes the holes in O and 0.
- Roblox stud texture `3014551673`, tiled 50 x 46 on the sheet at `ImageTransparency` 0.8, and
  48 x 48 on buttons and cards.
- No title bar. The title letters are centred on the top border line and break out of the frame.
  No studs on the X.
- Fit scale and pop scale kept on two separate `UIScale` objects, so a resize never fights the
  press animation.
- A left-rail HUD, then shop, quests, backpack, index, settings and rebirth windows, built in a
  fixed order.
- Rules for art the developer drops in later: colour, framing and background fixes so custom images
  stop looking pasted on.

## Icon pack (assets/)

`assets/Menu and Controls/` holds 293 images — 287 PNG and 6 JPG, 4.1 MB: menu buttons, controls and
cursors, arrows, backpacks, baskets, books, gear, medals, trophies, rebirth and gift icons, button
bars. Mostly 256 px, with flat, outline, glossy and bold variants. `assets/README.txt` says how to
hand the pack to an agent.

The menus work without it — the look is built from `Frame`, `UICorner` and `UIStroke` alone. Installing
through `npx` brings the icons with the skill, so the agent picks an icon by name and places it.

## Credits and origin

- Icon art: the "Ultimate UI Icon Pack", catalogued at
  https://noobiscool0.github.io/UI-Icon-Pack-Catalog/ by NoobIsCool0 — 1527 previews across 11
  folders (01 Currency 54, 02 Eggs 130, 03 Gamepasses 23, 04 Luck & Boosts 17, 05 Menu Buttons 47,
  06 Controls & Actions 11, 07 Items 37, 08 Frames & Backgrounds 13, 09 Rank Icons 363, 10 Emojis 224,
  11 Keyboard Keys 608). `assets/` here is the menu/controls subset, kept under its own folder names.
- Rank Icons and Keyboard Keys inside that pack: RhosGFX, free under CC0 (per `assets/README.txt`).
- Style spec, skill text and this repository: _Kolt.

Licence warning: the catalog page publishes no licence for most folders, so only the CC0 sets are
cleared for commercial use without checking. Verify the catalog before using these images in a
released game. The MIT licence below covers the skill text and any code, not the third-party images.

## License

MIT — see LICENSE, copyright (c) 2026 _Kolt. Third-party icon images are not covered; check their
sources before shipping them in a game. Roblox is a trademark of Roblox Corporation and this project
is not affiliated with or endorsed by Roblox.
