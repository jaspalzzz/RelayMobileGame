# Puzzle Prototype R&D Plan

Sep 20, 2026

Three small prototypes, each built to answer one hypothesis, tested on the same protocol, and killed or promoted on measured behavior rather than opinion. Nothing goes past 10 levels until it survives a creative test.

## Hypotheses

Each prototype exists to answer one question. If the question is answered no, the prototype is killed regardless of how much we like it.

| Prototype | Hypothesis | What it tests | Kill signal |
| --- | --- | --- | --- |
| A. Spatial | Simple placement plus one twist creates deep replay | Friction, replayability | Tutorial-free understanding under 70%, or median session under 3 levels |
| B. Directional chain | Predicting consequences drives voluntary retry | Puzzle satisfaction, viral visual | Retry-after-fail under 50%, or no watchable 5-second clip |
| C. Deterministic magnet | Physical cause and effect makes a simple rule feel fresh | Intuitiveness, content efficiency | First-level completion under 60%, or a good level costs over 45 minutes to make |

## Shared test protocol

All three prototypes run the same schedule so results are comparable. The creative test comes before the level expansion, so weak mechanics die at day 10, not day 30.

```mermaid
flowchart LR
  A[Days 1-7<br/>Core rule + 5-10 levels] --> B[Days 8-10<br/>5-second clips + click test]
  B -->|weak clip or confusion| K[Kill]
  B -->|passes| C[Days 11-17<br/>30-50 levels + curve]
  C --> D[Days 18-24<br/>Polish + analytics + ads]
  D --> E[Days 25-30<br/>External test, 50-200 players]
  E --> F[Gate review]
```

Each stage has one output and one gate.

| Stage | Days | Output | Gate to continue |
| --- | --- | --- | --- |
| Core | 1 to 7 | Playable rule, 5 to 10 levels, placeholder art | 5 of 5 internal testers understand the rule with no text |
| Creative test | 8 to 10 | Three 5-second clips per prototype, one low-cost region click test | Stage A: materially above the other two. Stage B: above 1.5% absolute. Both required |
| Expansion | 11 to 17 | 30 to 50 levels with a measured difficulty curve, cost per level logged | Median cost per good level under 45 minutes |
| Polish | 18 to 24 | Juice on the core interaction, analytics events, rewarded ad stubs | Event schema complete, no crashes in 30-minute soak |
| External | 25 to 30 | 50 to 200 players from a low-cost region, or a Play internal test track | Decision gates below |

Only one prototype needs to go the full 30 days. The plan assumes at least one dies at day 10.

## Decision gates

Seven measures, each read against a benchmark and the acquisition source, never as an absolute pass or fail. A prototype is promoted when it leads on at least five of seven and fails none of the three hard kills marked below.

| # | Measure | How we capture it | Read as | Hard kill |
| --- | --- | --- | --- | --- |
| 1 | First 30 seconds | Percent of players who complete level 1 with zero tutorial text, plus time to first valid move | Below 70% completion or over 15 seconds to first move means the rule is not self-evident | Yes |
| 2 | First 10 levels | Retry rate after a failed level, and quit rate on the level where a fail first happens | Voluntary retry above 60% is strong, under 40% means failure feels unfair | No |
| 3 | Session flow | Percent who start the next level within 5 seconds of a win, median levels per session | Under 70% next-level within 5 seconds means the loop does not pull | No |
| 4 | Content economics | Minutes to design, test, and approve one level, logged per level from level 11 onward | Under 30 minutes is excellent, 30 to 45 workable, over 60 means the mechanic needs a generator or dies | Yes |
| 5 | Creative | Click-through on three 5-second clips with no explanatory text, one low-cost region | Two stages. Stage A, relative: does one prototype materially outperform the other two. Stage B, absolute: is it above a 1.5% floor, so we do not pick a winner only because the other two clips are bad | Yes |
| 6 | Retention | D1, D3, D7 from the external test, split by organic and paid | Judge against GameAnalytics 2026 puzzle medians for the region, roughly 22% D1 median, 31 to 38% top decile, and do not compare organic against paid | No |
| 7 | Monetization | Percent of players who take an offered rewarded ad at a natural decision point, such as an extra move or a hint | Above 25% opt-in means the ad reads as useful, under 10% means it reads as an interruption | No |

Two rules on reading the numbers. A sample under 50 players produces noise, so no gate is read before 50 external players. Retention from paid installs in a low-cost region will run lower than the global median, so the paid cohort is compared to the paid benchmark for that region, not the global figure.

## Stress test results

All three rule sets were implemented as headless simulators and run against thousands of generated boards on 2026-09-20. All three survive, and each needs one rule or generator change before week 1 starts. The exact figures are below. The simulators are small Python scripts and become the unit tests for the C# rule classes.

| Prototype | Test | Result | Verdict |
| --- | --- | --- | --- |
| Relay | Random boards, 1 to 3 tap solvable | 5x5 with 6 tiles: 3.4% solvable in 3 taps or fewer. 7x7 with 12 tiles: 0% | Random generation is useless, a constructive generator is mandatory |
| Relay | Resolution order, breadth-first vs depth-first firing | 0 differences in 30,000 taps | Rule is order-independent, no ambiguity |
| Relay | Simple chain generator, exploit check | 88 to 96% of levels solvable by the trick "tap the tile no arrow points at" | Shallow. Simple chains are a tutorial format only |
| Relay | Vanishing-tile generator, same exploit | Trick correct on 12% at 5x5, 0% at 6x6 and above. Unique winner on 81 to 94% of levels | Depth restored. Generator must route pulses through cells whose tiles already fired |
| Push Fit | Overlap variant: place on top to push | 100% of levels solvable without ever pushing | The twist is a no-op. Variant killed |
| Push Fit | Touch variant: neighbours pushed on contact | 5x5 with 3 pieces: 28% of partitions solvable, 20% require a push. 4 pieces: 8% solvable, all require a push | Twist is real, generation density is low but filterable |
| Push Fit | Touch variant: does the last piece disturb the fill | In 72% of solutions the last placement pushes something and the board still ends correct | Solutions rely on pieces being blocked by the edge or another piece. Must be taught explicitly |
| Push Fit | Push direction tie, neighbour on an exact diagonal | 5% of touching pairs | Rule must define the tie, and the generator must avoid ties in the first 20 levels |
| Pole | Random drop ejects a magnet | 34 to 42% of drops across grid sizes | Very punishing. Fail must be fast and readable, and a preview matters more than expected |
| Pole | Resolution order, nearest-first vs farthest-first | 0 differences in 5,000 drops | Rule is order-independent, no ambiguity |
| Pole | Random boards solvable | 23 to 41% with tray equal to sockets, 75% with one spare magnet | Generator by filtering works. A spare magnet is the difficulty dial |
| Pole | Trivial solutions, drop straight onto the socket | 58% of solvable 5x5 two-socket levels, 17% of three-socket levels | Generator must reject any level solvable without a reaction |

**Relay.** The mechanic is sound and unambiguous, but the obvious generator produces puzzles a player can solve by scanning for the one tile nobody points at. The fix is in the generator, not the rule: build chains where a pulse crosses a cell whose tile fired earlier in the same chain, so the answer depends on order and cannot be read statically. With that change the exploit rate drops to zero at 6x6. This also makes bend and splitter tiles optional rather than necessary for depth, which shortens the progression plan.

**Push Fit.** The version where a piece placed on top pushes what it covers is dead, because every level can be solved by placing pieces directly in their final cells. The version where a placed piece pushes touching neighbours works, but with a consequence the spec did not state: the final piece almost always pushes something, so solutions depend on pieces being pinned against the grid edge or another piece. That is a good puzzle idea and a bad surprise, so level 2 must teach pinning explicitly. Two spec changes: the push direction for a neighbour on an exact diagonal is defined as horizontal, and the generator excludes diagonal contacts until level 20. Generation density is 8 to 28% of random partitions, so the generator will need to run a few hundred candidates per approved level, which is minutes of compute and not a cost concern.

**Pole.** The cleanest of the three. Reaction order never changes the outcome, so the animate-one-slide-at-a-time plan is a presentation choice and not a correctness fix. Two findings change the design. First, roughly four in ten random drops eject a magnet, so the fail state will fire constantly during learning and it must be instant, readable, and one tap from retry. Second, a large share of random levels can be solved by dropping magnets straight onto sockets with no reasoning, so the generator must reject any level that a no-reaction solver clears. The tray size is a clean difficulty dial: one spare magnet roughly triples solvability, which gives an easy way to make early levels forgiving.

**What this changes in the plan.** Nothing in the schedule. Each generator now has a named exploit filter to implement in week 1, and each simulator already exists as the reference for its C# port. Relay remains the recommended first build.

## Prototype A: Spatial, working name Push Fit

The twist is one sentence: **a placed piece pushes its neighbours one cell away.** Placement changes the board, so every level becomes a sequencing puzzle on top of a packing puzzle. Nothing else is added.

**Core rule.** A rectangular grid of 5x5 to 8x8 with a target outline drawn on it. The player has a tray of 3 to 7 polyomino pieces. When a piece is placed, every already-placed piece touching it is shoved one cell directly away from the new piece's centre, if the cell behind it is free. Pushes resolve outward in order of distance and never cascade more than once per placement.

**Player action.** Drag a piece from the tray onto the grid. Pieces cannot rotate in the first 10 levels. Rotation unlocks as a progression element, not a base rule.

**Failure condition.** A piece is pushed off the grid, or the tray is empty and the target outline is not filled exactly. Fail is instant and visible: the pushed piece falls off with a sound, and the level offers retry.

**Progression.** Levels add one thing at a time in this order: more pieces, larger grids, anchored pieces that do not move when pushed, wall cells that block pushes, rotation, and finally a move limit for star ratings.

**Level generation.** Fully deterministic state space, so levels come from search. Take a target outline, pick a piece set, and run a breadth-first search over placement orders. Keep only levels whose solution requires at least one push, and rank difficulty by the number of solutions and the depth of the first forced move. Estimated setup cost is 2 to 3 days for the generator, after which a candidate level costs minutes plus human review.

**Ad opportunities.** Rewarded ad for an undo of the last placement after a fail, and for one free anchor to lock a piece in place. Interstitial only after every third completed level, never after a fail.

**IAP opportunities.** Remove ads. Hint bundles that highlight the correct next placement. Cosmetic piece and board themes. No paid level unlocks in the prototype.

**Ten sample levels.**

| Level | Grid | Pieces | Target | Teaches |
| --- | --- | --- | --- | --- |
| 1 | 4x4 | 2 | 2x4 bar | Drag to place, no push needed |
| 2 | 4x4 | 2 | L shape | Push is discovered: second piece shoves first into place |
| 3 | 5x5 | 3 | 3x3 square | Push order matters |
| 4 | 5x5 | 3 | Diagonal stair | A wrong first piece gets pushed off the grid |
| 5 | 5x5 | 4 | Plus sign | Two pushes in one placement |
| 6 | 6x6 | 4 | Hollow square | One anchored piece introduced |
| 7 | 6x6 | 4 | Zigzag | Wall cell blocks a push |
| 8 | 6x6 | 5 | Two separate shapes | Push a piece across a gap |
| 9 | 7x7 | 5 | Spiral | Combines anchor and wall |
| 10 | 7x7 | 6 | Full board minus corners | First level with a 3-star move limit |

**Five-second ad concept.** A single hand drags a fat piece into a crowded board. Every neighbour lurches outward and clicks into the outline with a satisfying snap. The outline fills and glows. No text, no logo until the last half second.

## Prototype B: Directional chain, working name Relay

The rule in one sentence: **tap a tile to fire a pulse in its arrow direction; any tile the pulse hits fires too, then vanishes.** The player is choosing the one tap that sets off the longest chain. The skill is prediction.

**Identity.** Relay is a one-tap chain-reaction puzzle, not an arrow-clearing game. The visual language is energy transmission: each tile is a receiver with a light core and a small direction mark, the pulse is a visible travelling charge, and a hit reads as activation, not removal. Arrows describe signal direction and are never the collectible. This distinction has to be visible in the first five seconds with no text, because that is exactly what the creative test measures.

**Core rule.** A grid of 5x5 to 8x8 holds arrow tiles pointing up, down, left, or right. Tapping a tile sends a pulse that travels in a straight line until it leaves the grid or hits another tile. A hit tile fires its own pulse in its own direction and is removed. A pulse that leaves the grid is lost. Everything is deterministic and resolves in a visible cascade.

**Player action.** Tap one tile. That is the whole interaction. Levels give a tap budget of 1 to 4.

**Failure condition.** The tap budget is spent and tiles remain. The remaining tiles shake and dim, and the level offers retry. There is no timer.

**Progression.** Added in this order: larger grids, tighter tap budgets, bend tiles that turn a pulse 90 degrees without vanishing, splitter tiles that send pulses two ways, wall cells, and locked tiles that need two hits.

**Level generation.** This is the cheapest of the three to generate. Start from a full board and simulate every tap; keep boards where exactly one tap, or a specific short sequence, clears everything. Difficulty is measured by chain length, the number of winning taps, and how tempting the wrong taps look. Generator cost is 1 to 2 days. Every candidate is automatically verified solvable, so human review is only for feel.

**Ad opportunities.** The primary rewarded placement is Preview: after a fail, the player can watch an ad to see the full path from a chosen tile drawn on the board for two seconds. It is tied directly to the core promise, can you predict the chain, and it is more natural than a coin reward. Secondary placement is one extra tap after a near miss, defined as two or fewer tiles left. Interstitial after every third completed level, never after a fail.

**IAP opportunities.** Remove ads. Preview bundles. Cosmetic pulse trails and tile skins. A daily challenge pass in a later version, not the prototype.

**Ten sample levels.**

Difficulty comes from prediction, not from tile count. Every level after 6 has several starting taps that look promising and exactly one that clears the board. The stress test showed that misleading starts only exist when a pulse crosses a cell whose tile fired earlier in the same chain, so levels 7 onward must come from the vanishing-tile generator, not the simple chain generator.

| Level | Grid | Tiles | Taps | Promising starts | Teaches |
| --- | --- | --- | --- | --- | --- |
| 1 | 3x3 | 2 | 1 | 1 | One tap, one reaction |
| 2 | 4x4 | 3 | 1 | 1 | One tap, one reaction, longer line |
| 3 | 4x4 | 3 | 1 | 1 | Direction matters, one tile points off the board |
| 4 | 5x5 | 4 | 1 | 1 | First chain of three |
| 5 | 5x5 | 5 | 1 | 2 | Two starts look right, one succeeds |
| 6 | 5x5 | 5 | 1 | 2 | A chain that doubles back |
| 7 | 5x5 | 6 | 1 | 3 | Misleading starts, the answer depends on a tile vanishing first |
| 8 | 5x5 | 7 | 1 | 3 | Misleading starts, longer |
| 9 | 6x6 | 8 | 1 | 3 | First bend tile |
| 10 | 6x6 | 12 | 1 | 5 or more | Signature level: one correct tap clears all 12 |

**Five-second ad concept.** Portrait, 1080x1920, no narrator, no tutorial, no UI beyond the board.

| Time | On screen |
| --- | --- |
| 0.0 to 0.8 s | Full board, tiles idle with a faint core glow |
| 0.8 to 1.0 s | A finger taps one tile, which flares |
| 1.0 to 3.8 s | The charge travels visibly, each hit fires the next instantly, the board collapses in a cascade |
| 3.8 to 4.5 s | Last tile activates, the board is empty |
| 4.5 to 5.0 s | Two words, ONE TAP, then the logo |

This is the strongest natural clip of the three and the one to test first.

## Prototype C: Deterministic magnet, working name Pole

The rule in one sentence: **opposites pull, likes push, straight lines only.** No physics engine. Every magnet is a tile on a grid, and every reaction is a slide along a row or column that the player can predict exactly before touching anything.

**Core rule.** A grid of 5x5 to 7x7 holds red and blue magnet tiles and matching sockets. The player drops one magnet from a tray onto an empty cell. Every magnet in the same row or column with a clear line to it reacts once: an opposite colour slides toward it until blocked, a same colour slides away until blocked. Reactions resolve nearest first, then the board settles. A magnet that reaches its socket locks and stops reacting.

**Player action.** Drag a magnet from the tray to a cell. The tray gives 2 to 5 magnets per level. Placed magnets cannot be moved again by hand, only by other magnets.

**Failure condition.** A magnet slides off the grid, or the tray is empty with a socket still open. The escaping magnet flies off with a sound. Retry is one tap.

**Progression.** Added in this order: more sockets, mixed colours in one line, wall cells that stop slides, iron tiles that are pulled by both colours, and a two-step chain where a slid magnet triggers a second slide.

**Level generation.** The state space is small and every rule is a table lookup, so the generator is a reverse search from a solved board. Cost is 2 to 3 days including the reaction resolver, which is also the game logic, so nothing is built twice. The risk is not generation cost. The risk is that simultaneous reactions may feel arbitrary, which is why reactions resolve nearest first and the resolver animates one slide at a time.

**Ad opportunities.** Rewarded ad for one extra magnet after a fail, and for a ghost preview of where everything will slide. Interstitial after every third completed level.

**IAP opportunities.** Remove ads. Preview bundles. Cosmetic magnet and board themes. Nothing else in the prototype.

**Ten sample levels.**

| Level | Grid | Tray | Sockets | Teaches |
| --- | --- | --- | --- | --- |
| 1 | 4x4 | 1 | 1 | Drop a magnet directly on its socket |
| 2 | 4x4 | 1 | 1 | Opposite colour pulls a magnet into its socket |
| 3 | 4x4 | 1 | 1 | Same colour pushes a magnet into its socket |
| 4 | 5x5 | 2 | 2 | Two reactions from one drop, one row and one column |
| 5 | 5x5 | 2 | 2 | A drop that pushes one magnet off the grid, the first fail |
| 6 | 5x5 | 2 | 2 | Wall cell stops a slide short |
| 7 | 5x5 | 3 | 3 | Order of drops matters |
| 8 | 6x6 | 3 | 3 | Iron tile pulled by either colour |
| 9 | 6x6 | 3 | 4 | A slid magnet triggers a second slide |
| 10 | 6x6 | 4 | 4 | Combines wall, iron, and a chain |

**Five-second ad concept.** A blue magnet is dropped into the middle of a board. Red magnets snap toward it from three directions and slam into sockets, a blue one shoots away into its own socket, and the board locks with a clunk. The satisfaction is in the snap and the clunk, so audio matters even in a muted feed and the animation must sell it visually.

## Shared tech and analytics

One engine, one project, three scenes. The three prototypes share a shell so that the measurements are comparable and none of the shell is built three times.

**Engine.** Unity 6 with C#, not native Android views. The deciding factor is ad mediation and analytics SDK maturity on Android, where Unity LevelPlay and AdMob mediation are turnkey and Godot still needs third-party plugins. All three rule sets are pure C# classes with no engine dependency, so they can be unit tested and driven by the level generators headlessly.

**Shared shell.** Level select, retry flow, star rating, rewarded ad stub, interstitial stub, settings, and the analytics layer. Built once in week 1 alongside the first prototype.

**Analytics.** Firebase Analytics for funnels and retention, GameAnalytics for the puzzle benchmarks it publishes. Every event carries prototype id, level id, attempt number, and acquisition source.

| Event | Fired when | Parameters | Feeds gate |
| --- | --- | --- | --- |
| level\_start | Level loads | level, attempt | 2, 3 |
| first\_input | First valid move of the session | seconds\_since\_start | 1 |
| level\_fail | Fail condition triggered | level, attempt, moves\_used, seconds | 2 |
| level\_retry | Player taps retry | level, attempt, seconds\_since\_fail | 2 |
| level\_quit | Player leaves mid-level | level, attempt, seconds | 2, 3 |
| level\_complete | Win | level, attempt, moves\_used, seconds, stars | 3 |
| next\_level | Next level starts after a win | seconds\_since\_win | 3 |
| ad\_offered | Rewarded ad prompt shown | placement, level | 7 |
| ad\_accepted | Player takes the rewarded ad | placement, level | 7 |
| session\_end | App backgrounded | levels\_played, seconds | 3, 6 |

**Content cost log.** A spreadsheet with one row per level from level 11 onward: prototype, level, minutes to design, minutes to test, approved yes or no, generator or hand. This is gate 4 and it is filled by whoever makes the level, on the day.

**Build pipeline.** One Android App Bundle per prototype on the Play internal test track, plus a shared Firebase project. Creative clips are captured from the editor at 1080x1920 with the placeholder art and a strong colour pass, nothing more.

**First build scope, Relay.** The week 1 build contains exactly this and nothing else: a 5x5 board, directional tiles, tap to fire, the chain resolver, win and fail states, retry, 10 handcrafted levels, the vanishing-tile level generator with its exploit filter, and event logging. No shop, skins, coins, login, home screen, IAP, or ad SDK. Ad placements are stubbed as buttons that log the event. Anything beyond this list waits for the creative gate.

The implementation contract for that build is in Relay v0.1 Mini-GDD.

## Open questions

- [ ] Team size and hours per week. The 30-day schedule assumes one full-time developer and one part-time designer or artist. Fewer than that stretches it to 45 days.
- [ ] Test region and budget for the creative test and the external test. A working assumption is one low-cost region and a budget under $300 total, enough for a click-through comparison, not for retention at scale.
- [ ] Which prototype starts first. The recommendation is B, because it has the cheapest generator and the strongest natural clip, so it gives the earliest read on the creative gate.
- [ ] Placeholder art direction. One shared colour palette and one tile style across all three, so the creative test compares mechanics, not art.
- [ ] Whether Unity is acceptable, or whether there is a reason to prefer Godot or native Kotlin. The decision affects week 1 and nothing after.
