# RELAY — Levels 101–200 plan (content update)

**Status: plan only. Decided 6 October 2026: build after the first launch, once soft-launch data is in.**
Levels 1–100 stay frozen. This is the spec for the first content update, to be **built after
soft-launch data** shows players reaching the late worlds. If players are leaving in Worlds 1–2 instead, fixing that
comes first and this plan waits.

## Ground rules carried over from levels 1–100

- **One new rule per world**, introduced on that world's first level with the rule-line pointer, then combined with
  everything before it. Every world ends on a handmade showcase.
- **Boards stay at most 7×7, at most 4 taps.** On a typical 1080p phone (420 dpi) a 7×7 tile is about 44 dp, already
  just under Android's 48 dp touch-target guideline; 8×8 would be about 38 dp. Difficulty must come from rules,
  hidden starts and decoys — never from smaller tiles.
- **Every level is generated or hand-built against the validator**, and passes the same pacing report as today: open
  starts, winning first taps, win percentage, chain length.
- **The visual language holds:** stone tiles are things the pulse hits; glossy blue tiles are things you tap. All five
  new elements are stone-family, because none of them can be tapped.
- **Boosters stay optional.** The existing test that all levels are solvable without a booster extends to 200.

## The five new rules

| World | Levels | Name | New rule | What it does | Removed when hit? | Counts for clearing? |
|---|---|---|---|---|---|---|
| 6 | 101–120 | **Warp** | **Portal pair** | A pulse entering one portal leaves the paired portal, travelling the same direction | No | No |
| 7 | 121–140 | **Reflect** | **Reflector** | A permanent mirror: turns *every* pulse 90°, never used up | No | No |
| 8 | 141–160 | **Gate** | **One-way gate** | A pulse passes only in the gate's direction; from any other side it stops dead, like a wall | No | No |
| 9 | 161–180 | **Burst** | **Burst tile** | When hit, fires four pulses — up, down, left, right — and is removed | Yes | Yes |
| 10 | 181–200 | **Loop** | **Wrap edges** (a board rule, not a tile) | A pulse leaving one edge comes back in from the opposite edge | — | — |

Why these five: each is **one sentence a player learns in one level**, each is **deterministic**, and each changes
*how you read the board* rather than adding a reflex or a timer.
- **Warp** breaks the assumption that a chain stays local.
- **Reflect** is the first tile that can be used twice — a direct contrast with the bend, which is used up.
- **Gate** makes the *direction of approach* matter, not just position.
- **Burst** is the payoff world: the biggest chains in the game.
- **Loop** removes the board edge as an ending, and is the finale.

### Rules that need defining before any code

1. **Loop protection.** Reflectors, portals and wrap edges can send a pulse in circles. Proposed rule: *a pulse that
   enters a cell it has already crossed, travelling the same direction, is lost.* It needs a test of its own, like
   the existing infinite-chain test.
2. **Portal colours.** A board can hold up to two portal pairs, told apart by colour: cyan pair and gold pair.
3. **Wrap is per level,** declared in the level file header (`wrap: true`), and shown on the board frame so the player
   can see it before the first tap.
4. **A gate blocks exactly like a wall** — the pulse is lost, and the gate stays.

## Inside each world (same 20-level arc as worlds 2–5)

| Levels | Board | Taps | Purpose |
|---|---|---|---|
| 1 | 5×5 | 1 | Introduction: one new element, an obvious start, the rule-line pointer |
| 2–4 | 5×5 – 6×6 | 1 | Simple uses; the start is still allowed to be obvious |
| 5–10 | 6×6 | 1 | Hidden starts (at least 3 plausible first taps), 2–3 decoys |
| 11–15 | 6×6 – 7×7 | 2 | Combined with one earlier rule |
| 16–19 | 7×7 | 2–4 | Mastery: combined with two or more earlier rules |
| 20 | 7×7 | 1–3 | Handmade showcase |

**Combinations by world**
- **World 6 Warp** — portals with walls (block an exit) and bends (turn after warping).
- **World 7 Reflect** — reflectors with portals and locks (one reflector feeding a lock twice).
- **World 8 Gate** — gates with reflectors and splitters (two branches, only one gets through).
- **World 9 Burst** — bursts with gates and locks; 3–4 tap levels arrive here.
- **World 10 Loop** — wrap edges with everything, one rule added back at a time, as World 5 did.

## The five showcases

| Level | Idea |
|---|---|
| **120** | One tap, a chain that jumps across the board through both portal pairs |
| **140** | A ring of reflectors that sends one pulse around the whole perimeter, clearing it |
| **160** | A gate maze where only one approach direction works |
| **180** | One tap, one burst, and the board empties in all four directions — the longest chain in the game |
| **200** | The finale: wrap edges plus every rule, cleared with a single tap |

## What it takes to build

Based on how the first four rules went:

| Part | Work |
|---|---|
| Domain rules + tests for 5 elements + loop protection | 2–3 days |
| Level format additions (portal pairs, gates, burst, `wrap:` header) | ½ day |
| **Generator** — portals and wrap edges change the path walk; the hard part | 4–5 days |
| Validator checks: every new element must actually be used by the solution | ½ day |
| 100 levels generated, pacing pass, 5 showcases by hand | 2–3 days |
| Art: 5 prompts for you (portal ×2 colours, reflector, gate, burst) plus the wrap indicator on the board frame | your time + ½ day keying in |
| Rule-line pointers on levels 101, 121, 141, 161, 181 | data table, ½ day |
| Sound: 5 new effect keys added to AUDIO_PROMPTS.md | your time + 1 hour |
| Map: Worlds 6–10 already supported (the map builds from the level count) | none |

**Roughly 2–3 weeks of build time**, plus your art and sound.

## When to build it — the gate

Build after **at least 2–4 weeks of soft-launch data**, and only if:
1. **D7 retention is healthy** for the genre, *and*
2. **A meaningful share of players reach World 4–5** — the analytics already record `world_start` for every world.

If players instead stop in Worlds 1–2, the update is the wrong investment; the fix is earlier pacing or onboarding.

Ship it as **"Worlds 6–10"** in an update. A content update is also a reason to message lapsed players and to request
store featuring — something that is lost if the 200 levels ship at launch.

## Bonus once it exists

The **daily puzzle** can start using the five new elements, keeping it fresh for players who have finished the campaign.
