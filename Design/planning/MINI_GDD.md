# Relay v0.1 Mini-GDD

Sep 20, 2026

Relay v0.1 is a tap-only chain-reaction puzzle with ten handcrafted levels, no monetization, and no content beyond what the creative test needs. This tab is the implementation contract: the rules, the data model, the level format, and the project layout are fixed here so coding can start without further decisions.

## Frozen rules

The v0.1 mechanic is exactly this and changes only by editing this section. Bend, splitter, wall, and locked tiles are out of scope.

1. The board is a rectangular grid of width W and height H. Origin is top-left, x grows right, y grows down.
2. A cell is empty or holds one tile. A tile has one direction: Up, Down, Left, or Right.
3. The player taps one tile. Tapping an empty cell does nothing and costs nothing.
4. The tapped tile fires: it is removed from the board and a pulse leaves its cell in its direction.
5. A pulse advances one cell at a time. If it leaves the board it is lost. If it enters a cell holding a tile, that tile fires as in rule 4 and the pulse ends.
6. Firing is processed as a queue. A tile fires once. A pulse reaching a cell whose tile already fired passes through it, because the cell is empty.
7. The chain ends when the queue is empty. The board is then settled.
8. Win: the settled board has no tiles. Fail: tiles remain and the tap budget is zero. Otherwise the player may tap again.
9. Every level in v0.1 has a tap budget of 1, so any tap that does not clear the board is a fail.
10. Retry restores the level exactly. There is no undo, hint, timer, or score in v0.1.

**Edge cases, decided.** Resolution order does not affect the outcome, verified over 30,000 taps, so the queue is first-in first-out purely for animation. A pulse never wraps. Two pulses cannot exist at once, because each fire produces one pulse and the pulse ends on hit, so there is no collision case. A tile whose direction points at the board edge fires and its pulse is lost immediately, which is a legal and intended decoy.

## Board state model

Pure C#, no UnityEngine reference, immutable inputs, deterministic output. The resolver returns the whole story of a tap so the view can animate it step by step without re-running logic.

| Type | Kind | Fields | Notes |
| --- | --- | --- | --- |
| Direction | enum | Up, Down, Left, Right | Extension method Delta() returns the (dx, dy) step |
| GridPos | readonly struct | int X, int Y | Value equality, used as dictionary key |
| Tile | readonly struct | GridPos Pos, Direction Dir | No identity beyond position |
| BoardState | immutable class | int Width, int Height, IReadOnlyDictionary\<GridPos, Tile> Tiles, int TapsLeft | WithoutTiles(set) and WithTapsLeft(n) return new instances |
| PulseStep | readonly struct | GridPos From, GridPos To, bool Hit, bool Lost | One cell of travel, for animation |
| FireEvent | readonly struct | Tile Source, IReadOnlyList\<PulseStep> Path, GridPos? Target | One tile firing and where its pulse went |
| ChainResult | class | IReadOnlyList\<FireEvent> Fires, IReadOnlyList\<GridPos> Removed, BoardState Final, Outcome Outcome | Outcome is Win, Fail, or Continue |
| LevelDefinition | class | string Id, int Width, int Height, int Taps, IReadOnlyList\<Tile> Tiles, IReadOnlyList\<GridPos> Solution | Loaded from JSON |
| ChainResolver | static class | ChainResult Resolve(BoardState board, GridPos tap) | The only place rules 4 to 8 live |
| LevelValidator | static class | ValidationReport Validate(LevelDefinition level) | See below |

**Resolver contract.** Given a board and a tap on a tile, Resolve returns the ordered fires, the full pulse path of each, the set of removed positions, the final board with TapsLeft decremented, and the outcome. Tapping an empty cell returns an empty result with the same board and Outcome Continue. Resolve never throws on legal input and never mutates its arguments.

**Validator contract.** For every tile, run Resolve and record whether it wins. A level is valid when: at least one tile wins, the declared Solution wins, every tile position is inside the board, no two tiles share a cell, and, for levels marked unique, exactly one tile wins. The report also returns the number of near-clear starts, defined as taps that remove all but one tile, which is the decoy count used in level design.

**Tests that ship with the model.** One test per frozen rule, plus a fixture test that loads all ten levels and asserts each validates with its declared solution and decoy count. The Python simulator used in the stress test is the reference: the ten fixtures were produced by it.

## Level format and the ten levels

Levels are plain text, one file per level, under Resources/Levels. The grid is drawn as it looks, which is faster to edit than JSON and needs no parser library.

```markdown
id: relay_006
name: Level 6
purpose: two-stage solution
taps: 2
solution: 4,0 3,1
grid:
.v..<
...v.
..><.
.....
.v...
```

Symbols: dot for empty, and ^ v < > for a tile facing that way. Row 0 is the top and cells count x,y from the top-left. The solution line is the author's intended taps and the validator checks it.

All ten levels were generated by the stress-test simulator to the brief's sizes and budgets, then validated by the C# validator. Winning starts counts first taps from which a win is still reachable. Near-clear starts counts decoy taps that leave at most one tile.

| Level | Grid | Tiles | Taps | Winning starts | Near-clear decoys | Max chain | Purpose |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 3x3 | 2 | 1 | 1 of 2 | 2 | 2 | single obvious hit |
| 2 | 4x4 | 3 | 1 | 1 of 3 | 2 | 3 | two-step chain |
| 3 | 4x4 | 4 | 1 | 1 of 4 | 2 | 4 | longer chain |
| 4 | 4x4 | 5 | 1 | 1 of 5 | 2 | 5 | wrong starting choice |
| 5 | 5x5 | 5 | 1 | 1 of 5 | 2 | 5 | longer prediction |
| 6 | 5x5 | 6 | 2 | 2 of 6 | 0 | 3 | two-stage solution |
| 7 | 6x6 | 7 | 1 | 1 of 7 | 3 | 7 | multiple apparently useful starts, one correct |
| 8 | 6x6 | 8 | 2 | 2 of 8 | 0 | 4 | more deceptive layout |
| 9 | 6x6 | 10 | 2 | 2 of 10 | 0 | 5 | complex chain planning |
| 10 | 7x7 | 12 | 1 | 1 of 12 | 4 | 12 | signature level, one tap clears all 12 |

The two-tap levels have no one-tap solution, verified, and exactly two winning first taps each.

## Unity project architecture

The project is at Documents/Unity/Relay. Four assemblies, one scene, no prefabs, no scene YAML written by hand: the editor setup script generates the scene with a single Bootstrap object, and Bootstrap builds every view in code.

| Assembly | Folder | References | Holds |
| --- | --- | --- | --- |
| Relay.Domain | Assets/Relay/Domain | none, engine references disabled | Direction, GridPos, Tile, BoardState, ChainResolver, SimulationResult, LevelDefinition, LevelTextFormat, LevelValidator |
| Relay.Domain.Tests | Assets/Relay/Tests/Domain | Domain, NUnit | 21 edit-mode tests, level fixtures loaded from Resources/Levels by path |
| Relay.Presentation | Assets/Relay/Presentation | Domain, uGUI | Bootstrap, GameController, BoardView, TileView, PulseView, HudView, ResultView, LevelSelectView, ArtAssets, SpriteFactory, UiFactory, Theme, Analytics, DebugPanel |
| Relay.Editor | Assets/Relay/Editor | Domain, Presentation | ProjectSetup, LevelValidatorWindow, AndroidBuild |

```mermaid
flowchart LR
  T[TileView tap] --> C[GameController]
  C -->|Simulate| R[ChainResolver]
  R -->|SimulationResult| C
  C -->|Play result| B[BoardView]
  B --> P[PulseView + TileView anims]
  C -->|phase| H[HudView / ResultView]
  C --> A[AnalyticsService]
```

The controller is the only thing that calls the resolver, and it swaps in the resulting board before the animation starts. The view replays the fire list in order and never reads game state. Taps during Resolving are dropped, which is the whole double-input defence.

**Art integration.** Every sprite is looked up by a fixed name under Resources/Art and falls back to a procedural placeholder when the file is missing. Delivered art therefore replaces placeholders with no code change, and it is drawn untinted so painted colours are preserved. The exact file list and sizes are in the project README.

**Verification without Unity.** Tools/DomainVerify is a dotnet test project that compiles the Domain folder and its tests. All 21 tests pass on this machine. Unity itself is not installed here, so the presentation layer, the Unity test runner, and the Android build are unverified until the project is opened in Unity 6 with Android support.

## Interaction and animation sequence

The chain plays at the speed the resolver reported it, one fire at a time, fast enough to read as a cascade. All timings are constants in Theme.cs so feel can be tuned without touching logic.

| Step | What the player sees | Duration |
| --- | --- | --- |
| Tap | Tapped tile punches to 112% and back | 0.08 s |
| Fire | Tile shrinks and fades while its pulse leaves the cell | 0.14 s, overlaps travel |
| Travel | Pulse slides cell to cell with a fading trail | 0.045 s per cell |
| Hit | Expanding ring on the target, its core flashes white and grows | 0.07 s |
| Chain | The hit tile fires immediately, no pause | 0 s |
| Lost | Pulse slides half a cell past the edge and vanishes | same per-cell speed |
| Settle | Short beat before the result card | 0.25 s |
| Result | Card pops in with alpha and scale | 0.18 s |

A 12-tile signature chain with average pulse runs of 3 cells plays in roughly 2.5 seconds, which fits the 1.0 to 3.8 second window of the creative. During resolution every tile's raycast is disabled and the controller drops taps, so nothing can interrupt the chain.

## Analytics for v0.1

A static service with a replaceable sink. The default sink writes to the console. Firebase or GameAnalytics plug in later by implementing one interface with Track and Flush. Every event carries prototype\_id, level\_id, and attempt.

| Event | Fired | Extra parameters |
| --- | --- | --- |
| level\_start | Level loads fresh |  |
| level\_retry | Level restarts after fail or by the retry button | attempt increments |
| first\_input | First valid tap in an attempt | first\_move\_time |
| level\_complete | Board cleared | taps\_used, chain\_length, seconds |
| level\_fail | Budget spent with tiles left | taps\_used, chain\_length, seconds |
| level\_quit | Player returns to level select mid-level | taps\_used, seconds |
| next\_level | Next button after a win | seconds |
| session\_end | App paused or quit | levels\_played, seconds |

chain\_length is the total tiles fired across the attempt, so a two-tap level reports the sum of both chains.

## Sprint 1 status and acceptance

Relay v0.1 is built, installed, and verified on an Android emulator as of 2026-09-21. Unity 6000.0.84f1 with Android Build Support was installed on this Mac, the project compiles with no errors, the Unity test runner passes 21 of 21, the in-editor validator marks all ten levels valid, and the development APK plays end to end.

| Day | Planned | Status |
| --- | --- | --- |
| 1 | Architecture and board model | Done |
| 2 | Pulse and chain resolver | Done, 21 tests pass in dotnet and in the Unity runner |
| 3 | Win, fail, retry | Done, verified on emulator |
| 4 | Visual interaction and animation | Done with procedural placeholders, verified on emulator |
| 5 to 6 | Levels 1 to 10 | Done, all valid in editor, level 10 clears 12 in one tap on device |
| 7 | Internal testing and bug fixing | Two bugs found and fixed on device, see below |
| 8 to 10 | Three creatives and click test | Waiting on delivered art |

**Acceptance criteria.** All fifteen are met. Compiles clean, Android APK builds at 26 MB, portrait on device, tap works, pulse and chain resolve correctly, deterministic, win, fail, and retry work, all ten levels play, all domain tests pass, validator confirms solvability, no advanced mechanics, level 10 produces the single-tap cascade, and the simulation assembly has no engine references.

**Bugs found on device and fixed.** Hiding the pulse deactivated its object, which killed trail coroutines and left faint ghost sprites after a lost pulse. Fixed by disabling the image instead. The result overlay covered the top bar, so the last level had no way back to the level list. Fixed with a Levels button on the card.

**Analytics verified on device.** The console stream for a fail then retry on level 4 read: level\_start attempt 1, first\_input, level\_fail with chain\_length 1, level\_retry attempt 2, first\_input, level\_complete with chain\_length 5. Level 10 reported level\_complete with chain\_length 12 and taps\_used 1.

**Art integrated on 2026-09-21.** The approved dark neon pack, 13 sprites plus the app icon, is in the project and verified on the emulator. Import settings and the icon are applied automatically by editor scripts. Two code changes came out of seeing the art in place: the idle tile now hides its core so the arrow reads cleanly and the core flashes on only at activation, and the menu no longer paints over the background. Two asset changes are requested: a blank button sprite, because the delivered one has PLAY baked in and the same sprite serves every button, and an opaque background without the painted board rectangle. The project copy of the background was flattened as a stopgap.

**Art replaced by generated images on 2026-09-21.** The exported vector packs were dropped. All fifteen assets were generated from the prompts in the Art generation prompts tab, screen by screen, and installed through the intake script, which keys magenta backgrounds for solid objects and keeps black backgrounds for light objects drawn additively. The presentation layer was rebuilt at the same time: additive glow, shadows, Nunito display font, code-drawn bevels as fallbacks, a capped tile size so small boards stay compact, and the app icon wired into player settings. The build on the emulator now matches the approved sheet.

**v0.2, end-to-end loop, 2026-09-21.** Scope was expanded to a complete game at the user's decision, ahead of the creative gate. Added and verified on the emulator: progress saved to JSON with sequential unlocks and best stars, a scrolling level list with locks and star pips and a Play button that continues, a C# level generator with tiered difficulty producing levels 11 to 100 behind the ten handmade ones with every level validated against its tier in the test suite, an onboarding pointer on the first three levels, a hint system with three starting hints and a rewarded-ad stub refill, a rewarded-ad stub for one extra tap on the fail card that restores the board, a settings card for sound, music, haptics and progress reset, and the Android back button. New analytics events: hint\_used, ad\_offered, ad\_accepted, extra\_tap, each carrying the placement. Test count is 31, all passing. Real ad SDK, sound files, and IAP remain open.

**Where things are.** Project at Documents/Unity/Relay. APK at Builds/Android/Relay-dev.apk. Editor at /Applications/Unity/Hub/Editor/6000.0.84f1. An Android emulator image named Medium\_Phone\_API\_36 is available for testing.

**Next actions.**

- [ ] Play levels 1 to 10 on a real phone and note what feels slow, fast, or unclear in the cascade
- [ ] Tune Theme timings and the frame brightness from those notes
- [ ] Capture the three 5-second creatives from level 10, level 4, and a fail-then-win on level 7
- [ ] Run the two-stage creative click test before any level expansion
