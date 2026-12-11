# Google Play listing — draft

Developer: **JAS Labs** · Application id: **`com.jaslabs.relay`** · Contact email (Play Console → Store settings):
**jaspal.apps@gmail.com** — the public support address, not the account-owner address. Fill the remaining bracketed items once the hosted URLs exist.

## Title (30 characters max)

```
Relay: One Tap Chain Puzzle
```
27 characters. Alternatives if that is taken: `Relay — Chain Reaction Puzzle` (29), `Relay Puzzle: Tap & Chain` (25).

## Short description (80 characters max)

```
One tap starts a chain reaction. Clear every tile. No timers, no lives.
```
71 characters. It states the mechanic, the goal, and the two things this game refuses to do.

## Full description (4000 characters max)

```
Tap one tile. Watch it fire.

Every tile in Relay points somewhere. Tap one and it sends a pulse in that direction. The pulse
travels until it reaches another tile — and that one fires too. One tap can clear an entire board,
if you pick the right tile.

There is no luck in Relay. No shuffling, no falling pieces, no random drops. Every board has an
answer, and the whole chain plays out exactly the way you worked it out in your head. When it lands,
you will know you earned it.

100 HAND-CHECKED PUZZLES
Five worlds of twenty levels. Every single one has been verified solvable, and the showcase levels
at the end of each world were built by hand.

FOUR RULES, ONE AT A TIME
Each world teaches exactly one new idea, then asks you to combine it with everything before it.
• Walls stop a pulse dead.
• Bends turn it ninety degrees.
• Locks need more than one hit before they fire.
• Splitters send two pulses instead of one.
By level 100 you are using all of them in a single tap.

A DAILY PUZZLE
A fresh board every day, with a streak to keep.

RESPECTS YOUR TIME
No lives. No energy. No timers. No coins or currency to juggle. Nothing stops you playing, and
nothing hurries you. Boosters exist to help you recover when you are stuck — never to let you buy
your way past a puzzle. Every level can be solved without spending anything.

PLAY IT ANYWHERE
Works offline. One hand. Five minutes or an hour.
```

~1,500 characters. Keep the line breaks: Play renders them.

## Category and tags

- Category: **Games → Puzzle**
- Tags: puzzle, brain, logic, casual, offline, chain reaction, one tap

## Graphic assets

| Asset | Size | State |
|---|---|---|
| App icon | 512×512 PNG | **Exists** (`Assets/Relay/Icon/relay_app_icon.png` at 1024×1024, downscale) |
| Feature graphic | 1024×500 | **Needed** — art prompt below |
| Phone screenshots | 1080×1920 | **Done**, 8 designed creatives in `creatives/` — upload these |
| Raw captures | 1080×1920 | **Kept** in `screenshots/`, 9 clean frames straight from the release build: no captions, no banner, no device frame. They are the input to the creatives and the starting point for any other tool or platform. |
| Promo video | YouTube link | Optional — `Design/creatives` clips can be the basis |

### Feature graphic prompt (generate at 1024×500)

> Wide banner for a mobile puzzle game, 1024 by 500. On the left, the word RELAY in extra bold rounded
> white capitals with a cyan neon rim light. On the right, a glowing cyan puzzle board tilted in
> perspective with a bright chain reaction of light arcing across it, sparks flying. Deep navy night
> background with a faint aurora and a calm lake horizon. Dark neon style, glossy 3D, premium mobile
> game art, no extra text, no logos, no borders.

## Screenshot captions, in upload order

Built by `make_store_creatives.py` from the raw captures. Structure follows what the top puzzle titles ship:
gameplay edge to edge, one short heavy caption on a curved banner. The first two are the ones a browsing player
actually sees, so they carry the hook and its proof.

| # | Caption | Shows |
|---|---|---|
| 1 | ONE TAP. WHOLE BOARD. | A chain mid-flight |
| 2 | 16 TILES, ONE MOVE. | The win card reading chain length 16, taps used 1 |
| 3 | NO LUCK. JUST LOGIC. | A full level 100 board |
| 4 | WALLS. BENDS. LOCKS. SPLITS. | The same board, naming the four mechanics on it |
| 5 | 100 LEVELS. 5 WORLDS. | The world map |
| 6 | STUCK? WATCH IT SOLVE ITSELF. | The Thunder confirm |
| 7 | A NEW PUZZLE EVERY DAY. | Daily with a live streak |
| 8 | NO LIVES. NO TIMERS. | Home, on a gold banner to break the run of blue |

Regenerate after any UI change: recapture into `screenshots/`, then `python3 make_store_creatives.py`.

Banner geometry lives in four constants at the top of that script — `APEX` (where the curve peaks), `CURVE`,
`PAD` (clear space the caption keeps from the curve above and the frame below) and `RIM`. The band is 19% of the
frame height; raising `APEX` makes it shorter still.

### Raw captures, for other platforms

`screenshots/` holds the unmodified frames. Use them wherever a caption would be wrong or applied elsewhere —
the App Store, a press kit, an ad network's own template, or a different creative tool. Each is 1080×1920 from
the release build with no development overlay.

| File | Shows |
|---|---|
| `01_home.png` | Home with progress |
| `02_gameplay.png` | A full board, two taps left |
| `03_chain.png` | A chain mid-flight |
| `04_complete.png` | Win card, chain 16 from one tap |
| `05_map.png` | World map |
| `06_daily.png` | Daily puzzle with a streak |
| `07_store.png` | Store |
| `08_thunder.png` | Thunder confirmation |
| `09_board100.png` | Level 100 board, all four mechanics |

## Data safety

**Google AdMob is integrated (23 Sep).** The built APK now declares these permissions, all added by Google's SDK:
`INTERNET`, `com.google.android.gms.permission.AD_ID`, `ACCESS_ADSERVICES_AD_ID`, `ACCESS_ADSERVICES_ATTRIBUTION`,
`ACCESS_ADSERVICES_TOPICS`, `WAKE_LOCK`, `FOREGROUND_SERVICE` — plus our own `VIBRATE` and `ACCESS_NETWORK_STATE`.

Fill the Data Safety form from Google's own disclosure for the Mobile Ads SDK rather than from memory: search
"Google Mobile Ads SDK data disclosure" on developers.google.com. It lists what the SDK collects (device and advertising
identifiers, approximate location, app interactions, diagnostics), why, and that it is shared with Google. In the
Console also answer **"Does your app use advertising ID?" → Yes, for advertising**. Play may ask about the foreground
service; it comes from Google's own libraries, not from RELAY's code.

Revisit the form when analytics, crash reporting or purchases are added.

## Content rating

Expect **Everyone / PEGI 3**: no violence, no user content, no chat. Declare in-app purchases and, if
ads are integrated by then, advertising.
