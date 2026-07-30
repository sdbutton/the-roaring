# PROGRESS LOG — THE ROARING

**Project:** THE ROARING — turn-based boss fight, 1 player, ~5 min
**Builder:** Oliver
**Log started:** 2026-07-29

---

## 2026-07-30 — Heart-chasing restricted to HARD

`carFollow` set to 0 on EASY and NORMAL. Only HARD's Carousel hunts the soul now.

### Caught a regression while doing it
When chasing was added, the residual wander was cut from 30%/27% of the arena to 10%/9% — correct while chasing, because the chase itself supplies the movement. But setting `carFollow: 0` doesn't restore the old behaviour: it leaves the assembly with *only* the small wander, so it would have sat nearly still in the middle of the arena. That would have silently undone the earlier "Carousel goes everywhere" work on EASY and NORMAL.

Wander amplitude is now conditional on whether the ring is chasing:

```
const ax = f ? .10 : .30, ay = f ? .09 : .27;
```

Re-measured to confirm EASY and NORMAL match their previously verified numbers:

| | greedy | idle |
|---|---|---|
| NORMAL | 2.33 | 6.7 |
| EASY | 1.00 | 4.0 |

NORMAL's 2.33 matches the figure recorded before chasing was introduced. No drift.

This also clears the earlier caveat that EASY and NORMAL follow strengths were extrapolated and unverified — they no longer chase at all, so there is nothing left unmeasured there.

**Still outstanding:** HARD's `carDmg: 2` remains an automatic party wipe (384 damage per Carousel vs 355 party HP). Unchanged from the previous entry — awaiting a decision.

---

## 2026-07-30 — Gallery ×2, rings hunt the heart, faster needle, ×2 Carousel damage

### Gallery doubled on HARD
Baseline measured at **2.06** greedy-dodger hits. Swept 72 configs for something landing near 4.12.

Chosen: gap .185 → **.16** (59 → 51px), warning 19 → **14f**, walls on screen 2.4 → **3.0**, dual walls 35% → **55%**. Measured **4.08 hits = 1.98×**. Wall speed left alone, so the reachability guarantees still hold unchanged.

### Carousel rings now hunt the heart
The ring assembly's centre eases toward the soul each frame instead of wandering blindly, with a small residual wander so it never settles into a perfect lock. New `carFollow` field.

**This one nearly went in backwards.** First values tried were .012 / .020 / .034 — and measured hit rates *dropped to zero*:

| carFollow | greedy hits |
|---|---|
| 0 (no chase) | 2.00 |
| .012 | **0.00** |
| .020 | **0.00** |
| .034 | 1.00 |
| .055 | 2.00 |
| .09 | **4.00** |

**Chasing the player creates a safe eye at the centre.** The innermost ring sits ~42px out vertically — wider than the 18px soul — so once the assembly centres on you, standing still is *safer* than before. A weak chase is strictly easier than no chase at all.

Values moved above that trough: EASY .05, NORMAL .07, **HARD .11**.

⚠️ Only HARD was measured. EASY and NORMAL follow strengths are extrapolated and unverified.

### Needle faster on HARD
`needle` 3.6 → **4.3** (+19%).

Raising the base needle would have silently undone the earlier SMASH fix, since SMASH multiplies the same value. Compensated by dropping `smash` 1.05 → **.88**, holding SMASH at 3.78/frame exactly where it was.

| | needle/frame | frames in PERFECT band |
|---|---|---|
| HARD FIGHT before | 3.60 | 1.33 |
| HARD FIGHT now | 4.30 | **1.12** |
| HARD SMASH | 3.78 | 0.82 *(unchanged)* |

**FIGHT is now at 1.12 frames — close to the 1.0 floor.** Any further needle increase on HARD makes normal attacks as unreliable as SMASH already is. This is effectively the ceiling.

### Carousel damage doubled on HARD
New `dmgMult`, set per pattern before the dodge phase begins (1 for Sword Fling and Gallery, `carDmg` for Carousel). HARD `carDmg: 2`, so Carousel hits deal **64 instead of 32**.

## 🚨 The Carousel is now an automatic party wipe on HARD

Not an exaggeration — arithmetic:

| | |
|---|---|
| measured hits, skilled player | 6.00 |
| damage per hit | 32 → **64** |
| total per Carousel phase | **384** |
| entire party HP | **355** |

**384 > 355.** A single Carousel phase now deals more damage than the whole party has health, to a player dodging well. The Carousel runs every other round past half health. HARD is unwinnable as configured.

This was implemented exactly as asked, and it is recorded here as broken on purpose so the decision is visible. Options, cheapest first:

1. **`carDmg: 1.4`** instead of 2 — ~269 damage, brutal but survivable with HEAL.
2. **Undo the Carousel pattern work** (`carSpin` back to 1, `carExtra` to 1) and keep ×2 damage — fewer hits, each devastating.
3. **Raise party HP** on HARD to ~600 so the numbers absorb it.
4. **Leave it** if HARD is meant as a joke difficulty nobody is expected to clear.

---

## 2026-07-30 — HARD Carousel pushed to the survivable limit

Built the Carousel simulator that timed out previously (`carsim2.py`), which finally cleared the outstanding verification debt — then used it to tune rather than guess.

### First finding: HARD's Carousel was easier than NORMAL's
Measured hits for a greedy dodger: **NORMAL 2.33, HARD 1.80.** The attack was *backwards*. Extra rings on HARD had made the pattern more structured and therefore more readable, not harder. Nobody would have caught this by playing it a few times.

### The lever nobody was using
Difficulty had only ever been pushed via block count and the secondary rings. But the **primary rings only moved 4–7 px/frame** — far below the 22.9 px/frame tunneling ceiling established earlier. They had 3× of headroom sitting unused.

New `carSpin` field multiplies the four primary ring speeds. HARD = 3.3×, EASY/NORMAL = 1.

### Tuning
Swept block density, pulse, wander amplitude, and primary spin, rejecting anything that tunnels:

| lever | result |
|---|---|
| `carExtra` 1→2 (33→40 blocks) | 1.80 → 3.40 hits |
| `carExtra` 2→3 (47 blocks) | 3.40 hits — **no gain**, rejected |
| bigger `carPulse` (.24/.34) | *easier* — wide openings appear periodically |
| bigger wander amplitude | *easier* — assembly spends longer off-arena |
| **primary spin 3.3×** | **3.40 → 6.00 hits** |

Two counter-intuitive results worth keeping: raising the pulse and widening the wander both made the attack *easier*. More motion is not more difficulty when the extra motion creates predictable gaps.

### Final HARD Carousel
| | value |
|---|---|
| blocks | 40 |
| fastest hazard | 22.5 px/frame |
| collision samples in window | 1.42 *(≥1.40 = no tunneling)* |
| greedy dodger | **6.00 hits** (was 1.80) |
| idle player | 13.0 hits |

Stopped at 3.3× because 3.4× pushes the outer ring to 23.2 px/frame and samples to 1.38 — under threshold, blocks start passing through the player. **This is the hardest the Carousel can be without breaking collision.**

### ⚠️ Damage warning
6 hits × 32 damage = **192 damage in a single Carousel phase**, against a party total of 355 HP. Over half the party's health in one attack, and the Carousel repeats every other round after half health. Expect to lose a character most times it runs.

That is what "as hard as possible" costs. If it plays as a guaranteed wipe rather than a challenge, the fix is lowering HARD's `hit` from 32 rather than undoing the pattern work — the pattern is dodgeable, the damage per hit is what makes it lethal.

---

## 2026-07-30 — Carousel second ring pair + harder Sword Fling

### Second pair of spinning boxes (HARD only)
New `carPair` difficulty field. HARD adds two extra counter-rotating rings, phase-offset by π/4 and π/3 so their gaps don't stay aligned with the original four. Six rings, 33 blocks total on HARD. EASY and NORMAL unchanged at four.

### Sword Fling harder
| | warning | blades per burst | spawn interval |
|---|---|---|---|
| EASY | 28 → 26f | 1 | 24 → 20f |
| NORMAL | 20 → 18f | 1 → **2** | 16 → 15f |
| HARD | 11 → **9f** | 2 → **3** | 9 → **8f** |

HARD now throws ~22.5 blades/sec. Verified with a greedy-dodger simulation (analytic time-to-collision, 25 seeds per difficulty):

| | greedy before | greedy after | idle |
|---|---|---|---|
| EASY | 0.12 | 0.28 | 0.4 |
| NORMAL | 0.28 | 0.72 | 1.3 |
| HARD | 1.76 | **2.76** | 4.4 |

Harder, still clearly beatable by an attentive player.

---

## 2026-07-30 — Secondary rotation speed: 6× attempted, settled at 3×

Request was 500% faster on the secondary rings. Applied 6×, then measured it — **6× broke the attack mechanically**, not merely made it hard.

### Why 6× failed
Collision is a single per-frame AABB test. The overlap window is 32px (20px block + 12px effective player hitbox). At 6× the secondary rings travelled **42–53 px/frame — wider than the window itself**, so sampled positions could straddle it entirely.

| | px/frame | samples in window | missed passes |
|---|---|---|---|
| secondary A @6× | 42.2 | 0.76 | **24%** |
| secondary B @6× | 52.6 | 0.61 | **39%** |

Roughly a third of direct hits registered nothing — the block visibly passes through the player. Reaction time also collapsed to 2.4 frames per 100px (~40ms, below human reaction), and a full orbit took 0.48s, which strobes rather than reads as rotation.

### Settled at 3×
| ring | px/frame | samples | orbit | vs player |
|---|---|---|---|---|
| primary (4 rings) | 4.3 – 6.8 | 4.7 – 7.5 | 3.4 – 7.5s | 1.1 – 1.8× |
| secondary A | 21.1 | 1.52 | 0.96s | 5.4× |
| secondary B | 22.0 | 1.45 | 1.25s | 5.6× |

At 3×, ring B still sat at 1.22 samples — under the ≥1.4 threshold. Rather than slow the spin below what was asked, **shrank ring B's radius from 0.68 to 0.57.** Linear speed scales with radius at fixed angular velocity, so this pulled it to 1.45 samples while keeping the rotation at exactly 3×.

Secondary rings now sweep ~5.5× player speed against the primaries' ~1.5×, so they read as a distinctly faster inner mechanism. No tunneling anywhere in the pattern.

**Reusable rule for this codebase:** any hazard moving faster than ~22 px/frame will tunnel through the player. If something needs to move faster than that, collision has to be sub-stepped first.

### Still outstanding
The six-ring HARD Carousel has **not** been verified survivable end to end — the greedy-dodger simulation timed out before producing results and was never rerun. Tunneling is ruled out, but whether enough safe space remains with 33 blocks orbiting a wandering center is unmeasured. Needs either a lighter simulation or a real playtest past half health on HARD.

---

## 2026-07-29 — SMASH needle slowed on HARD

The SMASH speed boost was hardcoded at 1.25× the base needle speed for every difficulty. It's now a per-difficulty `smash` field: EASY and NORMAL keep 1.25, **HARD drops to 1.05**.

On HARD that's 4.50 → **3.78 units/frame**, a 16% reduction. It stays faster than a plain FIGHT strike (3.60), so SMASH is still the riskier move — just not a coin flip.

### While measuring this, found something worse
The needle sweeps a 0–100 track, and SMASH shrinks the PERFECT band to 65% of normal. Dividing band width by needle speed gives how many frames the needle actually spends inside the band:

| | needle/frame | PERFECT band | **frames inside** |
|---|---|---|---|
| EASY | 1.88 | 10.40u | 5.55 |
| NORMAL | 2.88 | 6.50u | 2.26 |
| HARD *(old)* | 4.50 | 3.12u | **0.69** |
| HARD *(new)* | 3.78 | 3.12u | **0.83** |

**Below 1.0 frames, the needle can skip the entire PERFECT band between two rendered frames.** On HARD, a SMASH PERFECT was not a timing challenge — on many attempts it was not hittable at all, and landing one was closer to luck than skill.

The slowdown improves it to 0.83, which is better but **still under one frame**. This change alone does not make SMASH PERFECT reliably achievable on HARD.

To actually fix it, the PERFECT band needs widening rather than the needle slowing further — slowing it enough (to ~2.4 u/f) would make SMASH *easier* to time than a normal attack, inverting the whole point of the move. Raising SMASH's band multiplier from 0.65 to ~0.9 on HARD would give ~1.15 frames while keeping the needle fast. **Not done — outside what was asked. Flagged for a decision.**

GOOD-hit timing is unaffected and healthy at 3.81 frames.

---

## 2026-07-29 — Random per-round targeting

Each round the Knight now picks one living party member at random. **That character takes every hit during the dodge phase**, instead of damage always landing on the front-most standing member.

### Why this matters more than it looks
DEFEND halves damage for one character. But since only the front member could ever be hit, DEFEND was **strictly useless on anyone else** — two of the three choices every round were dead options. Random targeting makes the whole menu live: you defend whoever got marked.

It also fixes a subtler problem. Damage used to concentrate on whoever was in front, so the party died in a fixed order and the back member was nearly irrelevant.

Measured over 400 simulated 8-round battles:

| | KRIS | SUSIE | RALSEI | avg survivors | first KO |
|---|---|---|---|---|---|
| front-only *(old)* | 37.5% | 43.8% | 18.8% | 1.00 | round 3.0 |
| **random *(new)*** | 34.5% | 37.8% | **27.7%** | **1.45** | **round 5.7** |

Damage spreads more evenly, the back member stops being a bystander, and fights last meaningfully longer before the first character drops — which gives HEAL and RALLY more room to matter.

### Implementation
- `pickTarget()` runs at battle start and at the top of every round, choosing uniformly from living members.
- `hurtFront()` renamed to `hurtTarget()`. If the marked character is already down when a hit lands, it falls back to whoever is still standing, so damage is never silently voided.
- Red **TARGET** badge on the marked card, plus the card border turns red (unless it's the card you're currently choosing for, which stays yellow — selection state wins).
- The round log names the target, and the DEFEND button's description changes to "*name* IS the target this round" when relevant.
- How-to card updated. Its previous line — "only the front standing party member takes the hit" — was now factually wrong.

---

## 2026-07-29 — EASY Gallery raised (and hit a ceiling)

EASY's Gallery was doing essentially nothing — a player who *never moved at all* took 0.4 hits per phase. Not an easy attack, just an absent one.

**New EASY values:** gap 109→91px, warning 42→34f, walls on screen 1.3→2.1, drift 0→0.45, vertical walls 0→22%.

Result: idle damage roughly tripled (0.4 → 1.3/1.5), and vertical walls mean EASY players now actually learn the mechanic instead of meeting it for the first time on NORMAL.

### The interesting part: EASY has a ceiling
Ran a 72-config parameter sweep optimizing for "punishes idling, still forgiving to a player who tries." **Every top-scoring config broke the difficulty ordering** — the best ones wanted a 64px gap, tighter than NORMAL's 88px. Technically satisfies "harder," obviously wrong as a design.

Re-ran constrained so EASY stays genuinely easier than NORMAL on all three of gap width, effective wall speed, and measured hit rate. Five candidates tested; only one passed:

| | gap | eff. speed | greedy | idle | verdict |
|---|---|---|---|---|---|
| NORMAL *(baseline)* | 88px | 3.30 | 0.12 | 2.0 | — |
| old EASY | 109px | 2.57 | 0.00 | 0.4 | too soft |
| **A — chosen** | **91px** | **2.57** | **0.09** | **1.4** | ✅ easier than NORMAL |
| B +speed | 91px | 3.09 | 0.16 | 1.6 | ❌ greedy exceeds NORMAL |
| C +speed +dense | 90px | 3.22 | 0.31 | 2.1 | ❌ |
| D push | 88px | 3.35 | 0.41 | 2.4 | ❌ gap matches NORMAL |

**EASY can't go much further without overtaking NORMAL.** If the whole game should be harder, the fix is to raise NORMAL and HARD to make headroom — not to keep pushing EASY up into NORMAL's range.

Final measured table across all difficulties:

| | phase | greedy | idle |
|---|---|---|---|
| EASY | early / late | 0.07 / 0.15 | 1.3 / 1.5 |
| NORMAL | early / late | 0.05 / 0.17 | 1.5 / 2.5 |
| HARD | early / late | 1.58 / 2.30 | 5.3 / 7.8 |

Note EASY and NORMAL now overlap closely on the greedy metric. That's expected — both are meant to be beatable by an attentive player, and the difference between them lives in how much slack you get when you're *not* attentive, which is the idle column.

---

## 2026-07-29 — Faster Gallery, wandering Carousel, keyboard-only, no corner traps

### Gallery is faster
Wall travel speed up ~30% (2.5→3.3 early, 3.1→4.1 late, before difficulty multipliers). Because `period` is derived from crossing time rather than being a fixed frame count, **density stays constant** — the same number of walls are on screen, they just all move faster. Speed changed, difficulty curve shape didn't.

### Carousel goes everywhere
Was three rings orbiting a fixed center, so the corners and edges were permanently safe.

- **Fourth ring added** at 1.06 scale, counter-rotating.
- **Radii widened** — 0.30 / 0.55 / 0.80 / 1.06 (was 0.34 / 0.62 / 0.90).
- **The whole assembly wanders.** Center drifts on two out-of-phase sinusoids (0.0041 and 0.0057 rad/frame across 30% / 27% of the arena). Deliberately incommensurate frequencies, so the path doesn't repeat on a short cycle and no region stays safe.

### Drag controls removed
Stripped `pointerdown` / `pointermove` / `pointerup` and the `place()` helper from the dodge harness. All hint text, the how-to card, and the title footer updated to match. Zero residual references.

⚠️ **Consequence: the game is now keyboard-only.** Dragging was the only way to move the soul without a keyboard, so this drops touchscreen and tablet play entirely. Fine if it's always demoed on a laptop — worth knowing before demo day if anyone might try it on a phone.

### No more corner traps
Two guards, both inside `spawnWall`:

1. **Gaps can't sit flush against an edge.** A 26px inset on both ends of the travel span. Surviving an edge-flush gap meant pinning yourself in a corner with nowhere to go for the next wall.
2. **Reachability now applies to both axes.** Previously only vertical walls checked whether the gap was reachable; horizontal walls placed gaps anywhere. Now every gap is placed within 68% of theoretical max travel from wherever the player actually is, via `api.soul()`.
3. Drift room is measured against the **inset** bounds, so drift can't slide a gap into a corner either.

### Verified by simulating an actual player
Wrote `galsim.py` — replays the real dodge loop frame by frame (soul movement, spawn timing, drift, dual walls, collision AABB with padding, 40-frame invulnerability) with a greedy AI that steers toward the gap of whichever wall lands soonest. 60 runs per difficulty per phase.

| | phase | greedy player | idle player |
|---|---|---|---|
| EASY | early / late | 0.00 / 0.00 | 0.4 / 0.8 |
| NORMAL | early / late | 0.05 / 0.17 | 1.5 / 2.5 |
| HARD | early / late | 1.58 / 2.30 | 5.3 / 7.8 |

**No corner traps found** — the greedy player always had a route to a gap. The gap between greedy and idle also confirms the pattern is skill-responsive rather than dealing random unavoidable damage.

Note the AI is *naive*: it tracks only the single soonest wall and ignores the second one during dual-wall spawns. A human tracking both should beat 2.30 on HARD, so treat that number as a pessimistic ceiling rather than the expected experience.

---

## 2026-07-29 — All sprites redrawn with curves

Same treatment the thrown blade got. Every sprite was built from straight line segments; all four are now bézier-based, with `stroke-linecap="round"` throughout so even the stroke ends stop looking cut.

- **Blue — the quiet one:** the cloak now falls in a continuous curve from shoulder to a wavy hem instead of a tapered box. Hood is a rounded cowl. The eye is a crescent rather than a parallelogram, and the sword got the same curved crossguard and barrel grip as the thrown blade.
- **Purple — the loud one:** hair spikes are quadratic curves, so they still come to points but with concave sides — reads like hair instead of a sawblade. The tattered hem is scalloped rather than zigzagged, shoulder plates are rounded caps, and the axe haft has a slight bow to it.
- **Green — the soft one:** the hat tip now leans, and the brim droops in a lens curve instead of sitting as a flat ellipse. Robe flares.
- **The Knight:** rounded pauldrons, a curved cape hem, a helm with a proper curved jawline, curved plate seams, and a greatsword matching the blade art. Eye slits got a corner radius.

### Tradeoff worth noting
Smoothing the Knight cost it a little menace. Flat, hard-edged plates read as *armor*; curves read as *organic*. The party reads better rounded, but the boss arguably wanted to stay angular. Easy to revert the Knight alone if it feels soft in motion — the old angular paths are in the git-less history of this log, and the shape language is simple enough to redo.

---

## 2026-07-29 — Gallery difficulty walked back

Overshot on the previous pass. The reason is worth writing down: **the bug fix roughly doubled the actual difficulty on its own.** Walls had been spawning at half height for their entire existence, so the numbers I was tuning against were measuring a broken attack. Tightening those numbers on top of a fix that already doubled wall coverage stacked two increases at once.

Backed off to roughly the midpoint. Final values:

| | EASY | NORMAL | HARD |
|---|---|---|---|
| Gap height | 109px | 88px | 59px |
| Warning lead | 42f | 33f | 19f |
| Walls on screen | 1.3 | 1.8 | 2.4 |
| Wall speed mult | 1.0 | 1.0 | 1.0 *(dropped 1.12)* |
| Dual walls | — | — | 35% |
| Vertical walls | — | 20% | 35% |

HARD's gap is now about 3.3 soul-widths instead of 2.5. Re-ran the reachability sim: 0 failures in 18,000 spawns.

**General lesson for tuning:** fix correctness bugs first, then re-baseline, *then* tune difficulty. Tuning against broken behavior means tuning against numbers that don't mean anything.

---

## 2026-07-29 — THE GALLERY: bug fix + walls from all sides

### 🐛 Found a real bug — the attack was half-missing
Wall segments are drawn oversized (520px overhang) so a drifting gap can't open a hole at the arena edge. But the off-screen culling rule tested the segment's **leading** coordinate: `b.y < -80`. The upper segment starts at roughly y = -400 by design, so **it was flagged as off-screen and deleted on its very first frame.**

Every Gallery wall since the pattern was written has only ever spawned its lower half. You could park above the gap and take zero damage.

**Fix:** cull on the trailing edge instead — `b.y + b.h < -80`. Verified by simulating the segment math at four gap positions before and after.

Lesson: this passed a syntax check, rendered without errors, and *looked* like it was working. Only checking the actual numbers caught it. Worth remembering that "it runs" and "it's correct" are different claims.

### Walls from all four sides
The pattern is now axis-agnostic. Walls slide in from a side (horizontal gap) **or** drop from the top / rise from the bottom (vertical gap you thread sideways). Frequency scales by difficulty — EASY never sees them, NORMAL 25%, HARD 45%.

Two fairness problems this created, and how they're handled:

1. **Vertical walls cross far less distance** (320px vs 960px), so at the same speed they'd land in a third of the time. Their speed is scaled by the arena's aspect ratio, landing ~30% quicker than a side wall rather than 3x.
2. **A vertical gap can be 900px away** — further than you can run before it arrives. So a vertical wall's gap is placed within reach of where the player actually is, using a new `api.soul()` accessor exposed from the dodge harness. 70% of theoretical max travel, so it's tight but always makes it.

### Tighter numbers
| | EASY | NORMAL | HARD |
|---|---|---|---|
| Gap height | 109px | 78px *(was 83)* | **46px** *(was 54)* |
| Warning lead | 42f | 28f *(was 30)* | **13f** *(was 17)* |
| Walls on screen | 1.5 | 2.2 *(was 2.0)* | **3.2** *(was 2.8)* |
| Wall speed mult | 1.0 | 1.0 | **1.12** |
| Dual walls | — | — | **50%** *(was 45)* |

For scale: the soul is 18px, so HARD's gap is about 2.5 soul-widths.

### Verification
Simulated 4,000 wall spawns per difficulty per phase (24,000 total), checking two invariants: the gap never drifts out of bounds, and the gap is always reachable from an arbitrary player position before the wall lands. **Zero failures on both.**

---

## 2026-07-29 — Custom backdrop editor — **built by Oliver**

Extended the six fixed themes with a seventh, `CUSTOM`, that opens a live editor panel on the title screen. Selecting any other theme hides the panel again.

### What it does
- **Two color pickers** — BASE and GLOW — plus a **scanline slider** (0–26). Live hex readouts next to each swatch, and the GLOW readout is tinted with the chosen color.
- **Four quick presets:** SUNSET, NEON, CANDY, PAPER. Each preset button is styled in its own palette, so the row previews itself.
- **RESET** returns to the VOID values.
- Choices **persist across reloads** via localStorage.

### Details worth keeping
- `hexA()` converts hex to rgba at a given alpha, handling both 3- and 6-digit hex, with a sane fallback on bad input. One glow color drives the bloom (.24), the panel drop-shadow (.34), and the kicker tint.
- `lum()` computes perceptual luminance and **flips the scanlines to black on light backgrounds**. This is what makes the PAPER preset work — white scanlines over a near-white background would have been invisible.
- `loadCustom()` regex-validates the stored hex and clamps the slider before trusting anything out of localStorage. Good instinct: never trust persisted state.
- All localStorage access is wrapped in try/catch, so it degrades quietly in environments where storage is blocked rather than throwing.
- Also gave the arena grid an id and made it follow the theme tint — a deliberate reversal of my earlier "leave the arena alone" call. It's correct: the grid is subtle enough that tinting it doesn't hurt readability, and it ties the arena to the backdrop.
- `CUSTOM` was added to the `startTheme` prop enum, so it's selectable as a default too.

### Merge status
Branched cleanly off the current build — the base copy in the zip was byte-identical to the working file, so there was no drift and no conflict. **This version is now the canonical `The Roaring.dc.html`**, and it carries all prior work (sprites, audio, HARD mode, blades) forward intact. Syntax-checked, all template handlers resolve, all referenced element ids exist.

---

## 2026-07-29 — Backdrop themes + real swords

### Customizable backdrop
Everything *outside* the game panel is now themeable. Six themes, picked on the title screen under "2. PICK A BACKDROP", with a `startTheme` prop to set the default.

| Theme | Feel |
|---|---|
| VOID | Purple bloom over near-black. The original. |
| EMBER | Warm dark, orange glow at the horizon. |
| FROST | Cold blue, sharp scanlines. |
| ROT | Sickly green, low and damp. |
| BONE | Pale grey wash, high contrast. |
| STATIC | Almost no color, heavy interference. |

Each theme sets four things: page base color, the radial bloom, scanline opacity and color, and the hard drop-shadow behind every panel. The title kicker text takes the theme tint too. Base color cross-fades over 0.45s.

Deliberately left alone: the arena floor, HP bars, party card colors and all UI text. Those carry readability during a fight, and a theme that made the timing bar hard to see would be a bad trade.

The theme buttons are generated as `onT{NAME}` handlers built dynamically in `renderVals`, so adding a seventh theme means one entry in `THEMES` and one button — no other wiring.

### Swords actually look like swords
The SWORD FLING hazards were plain white rectangles. They're now drawn as inline SVG blades: tapered point, fuller groove down the center, crossguard with angled quillons, wrapped grip, and a round pommel. Horizontal blades are the same art rotated -90° so the point leads.

**The hitbox did not change.** The art is drawn oversized around the original thin rectangle, so the sword looks bigger than it hits — which favors the player and feels better than the reverse.

**Redrawn with curves** — the first version was all straight line segments and read as blocky. Now: the blade edges are cubic béziers converging on the point, the crossguard is a curved bar with quillons sweeping toward the tip, the grip is barrel-shaped, and the pommel has an inset ring. A darker bevel path down the right edge gives it depth. Slimmed the fuller on a second pass; at full width it read as a hole punched through the blade rather than a groove.

---

## 2026-07-29 — Sprites filled in

The four sprite slots are no longer empty. All art is **inline SVG**, not image files — stays single-file, scales crisply, nothing to lose track of before demo day. `SPRITES` map still works if you ever want to override with real pixel art.

**Designs are original**, in the existing faceless shadow-silhouette style: dark fill, bone outline, character accent color for inner detail, glowing eyes. Deliberately not recreations of the Deltarune designs — a near-miss recreation reads as "off" in a way original art doesn't.

- **Blue — the quiet one:** hooded cloak with a wavy hem, angled glowing eye slit, sword held point-down with guard, grip and pommel.
- **Purple — the loud one:** jagged spiked hair, tattered hem, shoulder plates, angry angled eye slits, and a two-handed axe slung diagonally across the body.
- **Green — the soft one:** wide-brimmed pointed hat, scarf, staff with a glowing orb, two small eyes under the brim.
- **The Knight:** rebuilt with far more detail — cape, layered pauldrons, segmented breastplate with plate seams, greaves, horned helm with a crest spike, a crack running down the chest, and a planted greatsword. Kept `rr-eye1` / `rr-eye2` so the existing eye-wake logic in the intro still works.

### Reactions
- **Idle:** slow breathing loop on every party sprite (`rr-idle`).
- **Flinch:** sprite jerks and rotates when that character takes a hit, and on being healed. The Knight gets its own flinch — a hard 95ms brightness pop and recoil when struck.
- **Guarding:** sprite gains a colored drop-shadow glow.
- **Down:** sprite fades to 28%, desaturates, and slumps over 15 degrees.
- All of it respects the existing `screenShake` prop and `prefers-reduced-motion`.

### Process note
First pass, two of the four came out badly — rendered them to PNG and looked. The blue read as a traffic cone with a window pane, and the purple's axe was invisible behind the body with the eyes reading as a bandit mask. Both redrawn. **Worth repeating for any future art work: render and actually look at it, don't trust the path data.**

---

## 2026-07-29 — Music rewrite #2: fast and driving

**Reference:** Toby Fox's "Black Knife" (Deltarune Ch. 3 Knight battle theme). Not copied — used only for tempo and structural direction.

The ominous pass was wrong for this fight. It ran at roughly 60 BPM; the reference track's own metadata lists 295 BPM, i.e. written in double-time for an effective feel near 147. Creeping dread, when what a boss fight wants is relentless.

- **Tempo:** 250 → **102 ms/step** (≈147 BPM in sixteenths). Phase 2 drops to 92 ms.
- **Real drum kit** replaces the heartbeat — synthesized kick (sine 130→44 Hz plus a low noise thud), two-layer snare (lowpass body + highpass crack), and a highpassed hat. Phase 1 runs a hat on eighths; phase 2 goes to straight sixteenths and adds ghost kicks.
- **Bass** is now a driving root-octave alternation on every sixteenth with chromatic descents, short 0.11 s notes instead of long swells.
- **Lead** is a 32-step (two-bar) phrygian riff so it doesn't loop as obviously.
- **Phase 2 is a transposition, not a separate arrangement** — same note arrays with an `xp: 1.05946` multiplier, so it lifts a semitone. Cheap, and it works.
- Kept from the ominous pass: the drone (pulled back to 0.10 gain so it doesn't mud the low end) and the random dissonant shriek, now rarer and shorter.
- Music bus lowpass opened 1450 → **2700 Hz**. The murk that made the slow version work was killing the snare.

### Note on the reference
Deliberately did not reproduce the melody. Aside from the copyright problem for anything demoed publicly, an imitation would sound worse than something original built to the same spec.

---

## 2026-07-29 — HARD mode overhaul

Every attack now has per-difficulty knobs in the `DIFF` table instead of hardcoded numbers, so tuning is one place.

**SWORD FLING** — warning flash cut from 20 frames to 11, spawn interval 11 → 9, and HARD now throws blades in **pairs** (staggered 7 frames so you can still read them).

**THE GALLERY** — gap tightened 20% → 17% of arena height. The gap now **drifts vertically** while the wall crosses, so you have to track it rather than park in it. On top of that, 45% of walls are answered by a **second wall from the opposite side**.

**THE CAROUSEL** — one extra block on the inner two rings, two extra on the outer, and the ring radii now **breathe** (each at its own phase), so the safe lanes never stay put.

**Also raised on HARD:** needle speed 3.2 → 3.6, perfect window 3 → 2.4, hit damage 28 → 32, blade speed 1.28x → 1.4x, heal 22 → 20, phases run 1s longer.

### Two fairness guards, because "hard" should not mean "unwinnable"
- **Drift is clamped.** Before spawning, the wall computes its crossing time and caps drift at `room / crossTime`, so the gap can never slide out of the arena.
- **Dual walls share a corridor.** The second wall's gap is forced within half a gap-height of the first, guaranteeing an overlap you can hold.
- **Wall spacing is now derived from crossing time** (`period = crossTime / galWaves`) rather than a fixed frame count. This also *fixed a latent bug on NORMAL and EASY*, where walls could stack 5-deep on a wide screen. Waves on screen at once: EASY 1.5, NORMAL 2.0, HARD 2.8.

---

## 2026-07-29 — Music rewrite: ominous pass

The first music pass was too upbeat — read as chiptune adventure, not dread. Rebuilt it.

- **Continuous drone** under everything: two detuned sawtooths plus a sine an octave below, swelling on a 0.09 Hz LFO so it breathes instead of sitting flat. Root A1 in phase 1, up a semitone to Bb1 in phase 2 — the shift alone feels wrong on purpose.
- **Tempo slowed** 210 → 250 ms/step in phase 1. Phase 2 is 190 ms/step, so the tension increase is felt as a pulse quickening, not a genre change.
- **Phrygian mode instead of natural minor** — the flat-2nd gives the bass line its dread. Bass now moves A → Bb → A → Ab (chromatic descent) instead of walking a friendly minor scale.
- **Bass** is two detuned saws with a long 0.9 s decay, not short blips.
- **Lead** is a sparse, distant bell that only appears twice a bar, always shadowed by a second tone a semitone above it — it never resolves.
- **Drum replaced with a heartbeat**: two low filtered-noise thumps 145 ms apart rather than a snare. One per bar in phase 1; four per bar in phase 2.
- **Random creaks** — quiet high sawtooth sweeps falling to nothing, 3.5% chance per step in phase 1, 8% in phase 2.
- Whole music bus runs through a 1450 Hz lowpass so everything sounds like it's coming from under the water.

---

## 2026-07-29 — THE GALLERY + full audio

**Status:** in the build, needs playtesting.

### New attack pattern — THE GALLERY
- Third dodge pattern. Walls sweep in from alternating sides; each wall has exactly one gap.
- A yellow band telegraphs the gap position ~30 frames before the wall spawns, so it's readable, not a coin flip.
- Gap size scales with difficulty: 34% of arena height on EASY, 26% NORMAL, 20% HARD. Wall speed scales with `bspeed`.
- Runs faster and longer once the Knight is in phase 2.

**Attack rotation reworked.** Was: SWORD FLING every round until half HP, then CAROUSEL forever.
Now: SWORD FLING ↔ THE GALLERY before half HP, CAROUSEL ↔ THE GALLERY after. Tracked by `atkIx`.

### Audio (synthesized, no sound files)
- WebAudio engine: master → separate SFX and music buses. Lazily created, resumed on first click so autoplay policy doesn't block it.
- SFX: select, undo, swing, perfect / good / graze, heal, guard, hurt, party member down, telegraph, countdown beep, phase change, victory fanfare, defeat descent.
- Music: two-phase loop on a step sequencer. Music ducks out on victory/defeat and pauses with the game. **Rewritten same day to be more ominous** — see below.
- `SOUND ON/OFF` button in the battle bar, `M` key to toggle. New `music` and `sfx` props under a "Sound" section.

### Open items
- THE GALLERY on HARD is untested — 20% gap plus 1.28x wall speed may be unfair.
- Music loop is short (8 bass steps); may get repetitive over a long fight.
- Still no sprites.

---

## 2026-07-29 — UI overhaul (v4, "The Roaring.dc.html")

**Status:** shipped into the project. Replaces the single-file `the_roaring_3.html` prototype.

### What changed

**Architecture**
- Moved from a standalone HTML file to a `dc` component (`The Roaring.dc.html` + generated `support.js` React runtime).
- Game logic now lives in a `Component extends DCLogic` class with `componentDidMount` / `componentWillUnmount` lifecycle, instead of loose top-level script.
- Added tunable props exposed to the editor: `startDifficulty`, `showBossHp`, `typewriter`, `screenShake`.

**Screens: 3 → 5**
- Was: Title, Intro, Battle.
- Now: Title, How to Play, Intro, Battle, Result.
- Added a dedicated Result screen with Retry / Title paths.
- How to Play remembers the screen you came from and returns there.

**New gameplay systems**
- Difficulty select (EASY / NORMAL / HARD) with a full tuning table — needle speed, perfect/good window size, blade spawn rate, hit damage, dodge phase duration, heal amount, damage multiplier, blade speed.
- Undo on player actions.
- Pause toggle during the dodge phase.
- Restart mid-battle without returning to title.
- Party roster formalized: KRIS (RALLY), SUSIE (SMASH), RALSEI (HEAL) with per-character HP, color, and special description.
- Sprite slot system (`SPRITES` map) so pixel art can be dropped in for each character and the Knight without touching layout.

**Visual redesign**
- Palette: black + white Courier → deep near-black (`#07060a`) with purple bloom, yellow (`#ffe100`) accent, bone text.
- Typography: Courier New → Silkscreen (display) + IBM Plex Mono (body).
- Added hard offset drop shadows, 3px borders, radial purple gradient behind the stage, and a CRT scanline overlay.
- Reworked animations: blink, shake, breathe, loom, alarm, pop.

**Accessibility / polish**
- `prefers-reduced-motion` kills all animation, not just shake.
- Difficulty buttons carry `aria-pressed`.
- Screen shake and typewriter can both be turned off via props.
- Keyboard handler added for battle input.

### Notes / open items
- Sprite slots are wired but empty — art still needs to be dropped in for kris / susie / ralsei / knight.
- Difficulty tuning numbers are first-pass; HARD in particular needs playtesting (3px perfect window may be too tight).
- No audio yet.

---

<!-- Add new entries above this line, newest first. -->
