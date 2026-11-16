# Mah - Mahjong Solitaire

A self-contained single-file remake of the classic tile-matching puzzle game *Shanghai* (1986) and the open-source [Mah](https://github.com/ffalt/mah). All 84 built-in layouts, the seeded random board generator, seven daily challenge modes, 3D-styled SVG tilesets, themes, backgrounds, Web Audio sound effects, and interactive tutorial are bundled into one standalone `index.html` with zero external assets.

## Play

**Live:** <https://opivankristovi.github.io/Claude_Code_Games/MahJong/>

**Locally:** the game is a single `index.html`, so there is nothing to build or install. From the root of the repository run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/MahJong/>. Opening `MahJong/index.html` directly from disk also works offline.

## How it works

Select pairs of identical **open** tiles to clear the board. A tile is open if no tile rests on top of it and either its left or right edge is free. Any two **Flowers** match each other, and any two **Seasons** match each other.

- **84 built-in layouts** across Animals, Architecture, Plants, Shapes and Symbols, plus a **seeded random board generator** with horizontal/vertical symmetry controls.
- **Board fill algorithms:** *Solvable* (guaranteed solvable deal) or *Random*.
- **Three game modes:** *Easy* (Hint, Undo, Shuffle up to 3× anytime, and matching tile highlights), *Standard* (Hint, Undo, Shuffle when stuck), and *Expert* (no helpers).
- **Daily Challenge & 7 Challenge Modes:** one deterministic daily board and rule set per day with streak tracking, a monthly calendar, and best scores per challenge type.
- **Visual customization:** 5 tilesets (*Modern*, *Classic*, *Minimal*, *Cyber Neon*, *Imperial Jade*), light and dark tiles, 3D depth, drop shadows, 14 color themes, procedural backgrounds/patterns, Zen mode, pan & zoom, portrait auto-rotation, and an interactive 5-step tutorial.
- **Bilingual (Dutch default / English):** instant `NL` / `EN` toggle switch in the top bar (shortcut `L`) and Settings.
- **Auto-save:** in-progress boards, best times, settings, and daily streaks are stored locally in `localStorage`.

### Daily Challenge Modes

| Challenge | Objective |
| --- | --- |
| **Midas Match** | Find and match the gold-marked buried tile. Hints and undo are allowed. |
| **Sparkstone** | Clear the board before time runs out; matching the sparkstone adds +20 s and moves the mark. |
| **Match Rush** | Make 30 matches within 3:00; the board does not have to be cleared. |
| **Fortune Hunt** | Reach 5,000 points in 4:00 by chaining fast matches for combo multipliers. |
| **Running Sand** | Start with 45 s; every match adds time up to a 60 s reserve while clearing the board. |
| **The Purge** | Remove every tile of the green-marked suit before time runs out. |
| **Blackout** | Only free tiles show their face; covered tiles stay blank and undo is disabled. |

## Controls

| Action | Mouse / keyboard | Touch |
| --- | --- | --- |
| Select / match tile | Click tile, or arrows + `Enter` / `Space` | Tap tile |
| Zoom & pan board | Mouse wheel + drag | Pinch + drag |
| Hint | `T` | Hint button |
| Undo | `U` | Undo button |
| Shuffle | `M` | Shuffle button |
| Pause / continue | `P` / `Space` | Pause button |
| New game / Daily challenge | `N` / `D` | New Game / Daily buttons |
| Settings / Tiles info / Help / Zen | `S` / `I` / `H` / `Z` | Bottom bar buttons |
| Switch language (Dutch / English) | `L` | `NL` / `EN` switch |

## Requirements

- Any modern browser. No WebGL, no internet connection and no gamepad needed.

---

[← Back to all games](../README.md)
