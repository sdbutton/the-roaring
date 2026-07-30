# THE ROARING

A turn-based boss fight. One player, about five minutes.

Play it: https://YOURUSERNAME.github.io/the-roaring/

## How to play

Each round you choose one action for each of three characters, then survive the
Knight's attack.

- **1 / 2 / 3** or click a card — choose FIGHT, DEFEND or SPECIAL
- **Backspace** — undo the last choice
- **Space** — stop the timing needle in the yellow band
- **Arrows or WASD** — move the heart during the Knight's attack
- **Esc** — pause &nbsp;·&nbsp; **M** — mute

Each round the Knight marks one character with a red **TARGET** badge. That
character takes every hit during the attack, so DEFEND them or use RALLY.

## Attacks

| | |
|---|---|
| **SWORD FLING** | Blades fly in from the edges. A red flash warns you first. |
| **THE GALLERY** | Walls sweep in with a single gap, marked in yellow. On higher difficulties they also drop from the top and rise from the bottom. |
| **THE CAROUSEL** | Rings of blocks orbit the arena. Appears once the Knight is wounded. |

## Difficulty

EASY, NORMAL and HARD change gap sizes, warning times, attack density and
damage. HARD adds paired blades, dual walls and a second set of rings that
hunts you.

## Files

| | |
|---|---|
| `index.html` | Redirect page — the entry point for GitHub Pages |
| `the-roaring.dc.html` | The game. Keep the `.dc.html` extension; the runtime needs it to boot |
| `support.js` | The runtime. Must sit beside the game file |
| `PROGRESS_LOG.md` | Development record |

Needs an internet connection — React loads from a CDN.

## Hosting on GitHub Pages

Push this folder to a **public** repo, then in the repo go to
Settings → Pages → Source: *Deploy from a branch* → `main` → `/ (root)`.
