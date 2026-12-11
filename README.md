# Relay v0.1 — prototype

One-tap chain-reaction puzzle. R&D prototype, not the production game. Its only job is to answer:
is the one-tap predictive chain reaction fun enough to justify further R&D?

## Layout

```
Assets/Relay/
  Domain/         Pure C# simulation. No UnityEngine reference (asmdef noEngineReferences).
  Tests/Domain/   NUnit tests for the domain. Run in Unity Test Runner (EditMode) or with dotnet (see below).
  Presentation/   Views, input, animation, analytics abstraction, dev-only debug panel.
  Editor/         Project setup (scene + player settings), level validator menu, Android build menu.
  Resources/Levels/  level_001.txt … level_100.txt (human-readable, see format below).
  Resources/Art/  Drop delivered art here (see "Art contract"). Missing files fall back to placeholders.
  Scenes/Relay.unity  Generated on first editor load by Relay/Apply Project Setup.
Tools/DomainVerify/  dotnet test project that compiles Domain + Tests without Unity.
Tools/LevelGen/      dotnet console tool that regenerates campaign levels 21 to 100 and validates every level file.
```

## Open in Unity

1. Install Unity 6 (6000.0.x) with the Android Build Support module (IL2CPP, SDK/NDK/OpenJDK).
2. Open this folder in Unity Hub. On first load the editor creates `Assets/Relay/Scenes/Relay.unity`,
   adds it to Build Settings, and sets portrait, Android IL2CPP/ARM64, min SDK 24, and legacy Input Manager.
   If the scene does not appear, run **Relay → Apply Project Setup**.
3. Press Play. The level select shows 10 levels. The `dev` button at the bottom opens the debug panel
   (editor and development builds only).

Menus: **Relay → Validate All Levels** prints a report per level. **Relay → Build Android APK (development)**.

## Verify the rules without Unity

```
cd Tools/DomainVerify && dotnet test
```

21 tests: the ten required by the brief, plus format round-trip, progression, and validator checks.

## Level format

```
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

`.` empty, `^ v < >` a tile facing that way, `#` wall, `/` and `\` bends, `+` splitter, and an arrow followed by a digit is a lock needing that many hits (`^2`, one cell). The parser accepts 2 to 9; the validator accepts only the two shipped variants, normal `2` and reinforced `3`. Row 0 is the top, `x,y` counts from the top-left.
`solution` is the author's intended taps and is checked by the validator.

## Rules (frozen for v0.1)

Tap a tile: it is removed and emits a pulse in its direction. The pulse advances one cell at a time until it
leaves the board (lost) or enters a cell with a tile (hit): that tile fires the same way and the pulse ends.
Fires are processed FIFO. A tile fires at most once. Win when no clearable tiles remain (walls are terrain); fail when tiles remain and
the tap budget is spent. No timers, no physics, integer grid only.

World tiles, one rule each: a wall stops and loses a pulse; a bend mirrors it 90 degrees and is removed; a lock loses one hit per
pulse and fires on its last; a splitter sends two pulses sideways, left queued first. Bends, walls and splitters cannot be tapped.

## Art pipeline

Art is generated from prompts (see the "Art generation prompts" tab of the R&D doc), saved with the contract
file names into one folder, and installed with:

```
python3 Tools/ArtIntake/intake.py <folder>
```

Solid objects are generated on flat magenta and chroma-keyed; light objects (pulse, trail, ring, core) are
generated on pure black and drawn additively, so they need no alpha. The script trims, resizes to the
contract sizes, and writes into Resources/Art and Icon. Rebuild after running it.

## Art contract

Put PNGs under `Assets/Relay/Resources/Art/` with these exact names (import as Sprite, 2D). Each file replaces
its procedural placeholder automatically. 9-sliced files need the border set in the sprite importer.

| Path | Size | Notes |
| --- | --- | --- |
| Background/background | 1080x1920 | fully opaque, no board panel painted in; the board and menu are drawn over it |
| Board/board_cell | 256x256, border 48 | empty cell |
| Board/board_frame | 9-sliced, border 48 | optional frame behind the grid |
| Tiles/tile_body | 256x256, border 48 | drawn facing UP; rotated in code |
| Tiles/tile_arrow | 256x256 | direction mark facing UP; rotated in code |
| Tiles/tile_core | 128x128 | light core; flashes white on activation |
| Effects/pulse | 128x128 | the travelling charge |
| Effects/pulse_trail | 128x128 | soft glow left behind the pulse |
| Effects/activate_ring | 256x256 | expanding ring on hit |
| UI/button, UI/panel | 9-sliced, border 48 | button must be blank: the label is drawn in code and the same sprite serves every button |
| UI/star_on, UI/star_off | 128x128 | |

When a custom sprite is present it is drawn untinted (white). Import settings (sprite type, 9-slice border, no mipmaps) are applied automatically by `Editor/ArtImportSettings.cs`. The app icon goes at `Assets/Relay/Icon/relay_app_icon.png` (1024x1024) and is applied to player settings by `Editor/ProjectSetup.cs`. Timings live in `Presentation/Theme.cs`.

## Audio

Gameplay raises events on `Presentation/Audio/GameEvents.cs`; `AudioService` subscribes and routes them to SFX,
the adaptive chain (C major pentatonic climb from C5, reset per level), music, and Android haptics. Nothing in
gameplay calls an AudioSource. Sound files go under `Assets/Relay/Resources/Audio/{UI,Gameplay,Results,Music}/`
with the contract names in the R&D doc's "Relay Audio v0.1" tab; any missing file falls back to a synthesized
placeholder. Hit samples must be recorded at C5 (`hit_01..04`) and C6 (`hit_hi_01..04`).
**Relay > Render Chain Preview WAV** writes `Builds/chain_preview.wav` for auditioning without a device.

## Analytics

`AnalyticsService.Track(...)` with a replaceable `IAnalyticsSink`. Default sink logs to the console.
Events: level_start, first_input, level_fail, level_retry, level_quit, level_complete, next_level, session_end.
Every event carries prototype_id, level_id, attempt; first_input carries first_move_time; complete/fail carry chain_length and taps_used.

## V1 journey

Splash → Home (PLAY/CONTINUE, LEVELS, DAILY, settings) → first-launch tutorial on level 1 → gameplay (pause, retry,
hint, skip) → complete / out of taps (rewarded extra tap) → world complete every 20 levels → next world. Daily puzzle
from the date with streaks. Worlds come from `WorldCatalog` (20 per world, any level count). Progression, inventory,
tutorial flag and daily streaks live in `ProgressStore` (JSON, persistentDataPath). `AdStub` is the rewarded-ad
boundary: confirmation card, placeholder video, toast, unavailable message. Release builds (`Relay > Build Android
APK (release)`) contain no dev UI.

## v0.2 game loop

- Progress: `Presentation/ProgressStore.cs`, JSON at `Application.persistentDataPath/progress.json`; sequential unlocks, best stars.
- Levels: 1 to 20 handmade (World 1, arrows only), 21 to 100 generated by `Domain/LevelGenerator.cs` from the per-world
  tables in `SpecForLevel` (seeded, reproducible). Regenerate and validate with `Tools/LevelGen`:
  `cd Tools/LevelGen && dotnet run -- generate` then `dotnet run -- validate`; `dotnet run -- show 57` prints one level.
  The tool refuses to write below level 21. Tests assert every world's tiles are placed, used by the solution and never decorative.
  Handmade showcase levels live in `Design/handmade/level_NNN.txt` and win over the generator for that number (40, 60, 80, 100 today);
  `dotnet run -- check <file>` validates a draft and prints what every first tap does, `dotnet run -- report` prints pacing metrics
  (tappable tiles, dead and open starts, winning sequences, chain length) for the whole campaign.
- **Content freeze (22 September 2026):** levels 1 to 100 are locked. Change a level only for a defect found in QA, through the
  LevelGen tool, with the tests and `validate` green. Lock variants are a closed set: normal (2 hits, gold badge, taught at 61)
  and reinforced (3 hits, copper badge, taught at 78, showcased at 80). Introductions are the `WorldCatalog.Intros` table.
- Generator design notes: chains are walked constructively (bends turn the walk, splitters fork it, locks sit on the main
  chain and get their extra hits from a direct tap or a short feeder chain, one tap per extra hit). Walls are placed where
  they kill a shortcut or stop a decoy, and a level is rejected if any wall is never struck or the walls change nothing.
  Consequence: a level carries at most one load-bearing wall per tap (plus one per splitter branch), so wall worlds
  escalate through board size, tile count and decoys rather than wall count.
- Thunder: the premium booster. It solves the level in front of the player, highlighting each real tap before playing its
  chain, and awards exactly one star (`BoosterRules.ThunderStars`) so a video can never buy a three-star clear. Three to
  start, never earned by playing, one per rewarded video capped at two a day, and hidden until level
  `BoosterRules.ThunderFromLevel` so World 1 cannot be pressed past. Not offered on the daily, where clearing is the streak.
- Economy: `Presentation/BoosterRules.cs` holds the whole policy in one file (starting counts, earn rates, video rewards,
  daily caps); `ProgressStore` holds the counters and grants. Hints 3 to start, +1 per world cleared, +1 per daily solved;
  skips 1 to start, +1 per five three-star levels. Awards are paid by count, not by event, so a replay never pays twice.
  Rewarded videos give +3 hints, +1 skip or +1 tap, capped per local day at 3, 2 and 5; Remove Ads lifts the caps, which is
  its honest value in a game with no interstitials. Boosters are recovery only: a test asserts all 100 levels are solvable
  inside their tap budget without one.
- Ads: Google AdMob (Google Mobile Ads Unity plugin 11.5.0, imported from Google's GitHub release; Android libraries
  resolved by Gradle through the templates in `Assets/Plugins/Android`). IDs live only in `Presentation/AdsConfig.cs`;
  `ProjectSetup` writes the App ID into the plugin's settings on every build, and the plugin refuses to build without
  one. `AdStub` is still the UI boundary (confirm card, caps, toasts, analytics); `Ads/AdMobRewardedProvider.cs`
  supplies the video, one preloaded ad per booster. Editor and development builds serve **only Google's test ads**, so
  the account owner can never tap a live ad. Consent runs first through Google's UMP; ads are requested only when it
  allows. Settings shows Privacy Choices where Google requires it (EEA and UK). Gotcha: consent callbacks travel
  through the plugin's main-thread executor, which must be created (`MobileAdsEventExecutor.Initialize()`) before
  consent is requested, or the callback never runs and ads never start.
- Store: `Presentation/StoreView.cs` over `StoreCatalog.cs` (Remove Ads, hint packs, skip packs, bundle). No currency layer.
  `GameController.Buy` and `Presentation/AdStub.cs` are the two commerce boundaries: a real IAP layer replaces the body of
  `Buy` and a real SDK replaces `Offer`, both keeping their analytics events and grants.
- Settings: `Presentation/SettingsView.cs`; Android back handled in `GameController.Update`.
- Daily: `Domain/DailyPuzzle.cs` holds the spec, the seed (the UTC date) and the name, so the level and its label never disagree.
  `DailyPuzzleTests` walks three years of dates and asserts each generates a valid arrows-only two-tap level.
- Solving a live board (hints, Thunder, the extra-tap check, the dev Solve button) goes through `LevelValidator.SolveFrom(board)`,
  never `Validate`: the content validator rejects a lock mid-hit as unauthorable, which is correct for files and wrong for play.
- Phases: `Paused` is its own `GamePhase`, so quitting from the pause menu still counts as leaving the level for analytics.
- Purchases: `GameController.Buy` grants only in the editor and development builds. A release build toasts that purchases are
  unavailable and logs `iap_unavailable`, so nothing is given away until a billing SDK replaces the stub.
- The Google Mobile Ads plugin needs `com.unity.modules.unitywebrequest` (in `Packages/manifest.json`); without it the plugin's
  telemetry throws on every batch.
- Audio: 28 sound keys plus 2 music loops, all still synthesized placeholders (music falls back to silence, which is honest).
  `Design/AUDIO_PROMPTS.md` holds a generator prompt per sound; deliver into one folder and run
  `python3 Tools/AudioIntake/intake.py <folder>` to convert, normalise and file them. `AudioContractTests` prints the
  delivered count on every test run. Each world rule has its own sound (`wall_block`, `bend_turn`, `split_fork`,
  `lock_hit`, `lock_break`) and its own event on the bus; a lock that holds does not play a chain note, because the chain
  did not advance. Audition without a device: Relay → Render Chain Preview WAV and Render World Rules Preview WAV.
- Gameplay composition (visual pass 3): the board is the hero and sits above the centre of its band by
  `Theme.BoardOpticalLift`, because the sky above it is empty while the painted landscape below is content, and an exactly
  centred frame lands its bottom edge on the horizon. `Theme.BoardMaxSize` is the outer frame width, so the side margin is
  what the constant says. Empty sockets are tinted down (`Theme.EmptyCell`) so tiles carry the eye. The taps chip is placed
  against the board's top edge by `HudView.PlaceChipAbove`, and a world's rule line sits above that, clear of the grid.
- Level select (visual pass 4): node positions are a sampled sine (`LaneAmplitude`, `LanePeriod`), so the trail winds by
  rule instead of by hand-picked offsets. The header is an opaque band plus a gradient tail, with a matching fade above the
  selector, so nodes dissolve into the chrome rather than being sliced by the mask edge; `TopPad` is derived from the fade
  so the first node of a world is never half-dissolved. Locked nodes are faded back, the current node carries the only glow
  and a 1.1 scale, and star pips sit tight under the node.
- Home (visual pass 5): the vertical rhythm is four named constants in `WelcomeView` (`LogoY`, `PlayY`, `RowY`, `ChipY`)
  rather than numbers inline. The brand block and the action block are two groups with one deliberate gap; the previous
  numbers left a quarter of the screen empty between them. The star capsule hides at zero stars, so a first run is the
  logo and PLAY alone.
- Chain juice (visual pass 6): every rule has its own motion signature, because a chain that resolves in one cyan burst
  teaches nothing. A wall throws sparks back the way the pulse came; a bend throws them round the corner in the direction
  the pulse leaves; a splitter throws two fans along both branches; a lock's badge recoils and spits gold. `Fx.BurstDirected`
  is the shared primitive. Spark count and reach rise with the chain index, the win shake scales with chain length, and
  `Theme.WinHoldSeconds` holds a beat before the win flash so the climax lands. A tap on a tile that cannot start a chain
  shakes it (`BoardView.Deny`, `GameEvents.InvalidTap`) instead of doing nothing, which previously read as a dead control.

## Out of scope for v0.2

Bend, splitter, wall, locked tiles, timers, coins, shop, skins, daily challenge, leaderboards, real ads SDK, IAP,
login, backend.
