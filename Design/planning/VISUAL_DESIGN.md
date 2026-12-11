# Relay Design v1.0

Sep 21, 2026

The frozen visual design for the v1.0 release: Sheet A screens on the painted dark neon world we already have, with a pause menu, a mascot, world-named level pages, and a daily level. Every screen below is specified to the point where it can be built without another design round, and every new graphic has a prompt.

**Built and verified on the emulator, 2026-09-21.** All 23 generated assets keyed in. Every screen in this tab is implemented: welcome with Play, Levels, Daily and the gear; level select as swipeable world pages with locks, star pips, a pulsing current level and page dots; gameplay with the level pill, pause, the three-star meter that dims on spare taps, the taps chip and the Retry, Hint, Skip bar with count badges; pause card; success and fail cards with the mascot, stat chips and crown, extra tap offer; hint and skip offer cards; settings with toggles, How to Play, Remove Ads, Support, Privacy, Terms, Restore Purchases and a confirmed reset; How to Play with live illustrations; Remove Ads with the badge and a stub purchase; the Daily level from the date. Four layout bugs were caught on device and fixed: the pointer over the pause card, stat chips under the Next button, the subtitle under the extra tap button, and overlays opening behind settings. The three legal URLs are placeholders in SettingsView.cs and must be replaced before the store listing.

**Presentation rework, 2026-09-21, later.** The first build of these screens looked like a debug prototype: elements placed independently, dead space, a heavy bottom bar, a grid of level buttons in an empty panel, and popups with no spacing system. Reworked with the same assets and no domain changes. Canvas is now width-locked so compositions hold on any aspect ratio, all UI sits under a safe-area root, and a spacing system replaces ad hoc numbers. Home is composed proportionally with PLAY dominant. Level select became a vertical world journey of glossy nodes on a zigzag energy path with inline world headers, the current level pulsing. Gameplay has a compact glass HUD, a small taps pill, the board filling the band between HUD and controls at up to 90 percent width, and a floating control group at 70 percent width. Popups share one card builder with a header band, fixed padding and spacing, and equal buttons, so pause, offers, settings, how to play, remove ads, and both result cards match. Hints dim every tile except the target and show the hand. Screens fade through the background. The dev console is hidden. The NullReferenceException in the screenshots was a second CanvasGroup being added to tiles once hint dimming had added one; fixed at the source, plus guards on every coroutine that can outlive its object. Verified on the emulator with zero Unity errors through hint, fail, retry, win, pause, and rapid retry during a chain.

**V1 complete journey, 2026-09-21, evening.** Audit first: the coordinator, card builder, spacing, safe area, fader, audio, haptics, analytics and progression already existed and were extended, not duplicated. Added: a data-driven world catalog of 20-level worlds; a progression model with per-level stars, best taps, best chain, hint and skip inventory, tutorial flag, and daily streaks; a splash with logo fade and orbit charge; a first-launch tutorial on level 1 that plays the real solution at a third speed with the hand and mascot, skippable, then YOUR TURN; the world map rebuilt with pooled nodes per world, a bead path that starts under the header and stops at node rims, controlled current-level glow, and a compact world selector; a world-complete celebration with real counts that unlocks the next world; a daily screen with streak, best and solved counts; an About card; rewarded flows with a confirmation card, placeholder video, reward toast, and an unavailable message; Home reading CONTINUE with the level; Android back leaving the level instead of pausing. Verified on the emulator: first launch through tutorial to level 2, map to level 2 to pause to settings, level 20 to world complete to world 2, daily with hint refill through the ad flow, all three toggles persisting across restart, and 16:9 plus 19.5:9 layouts. Zero Unity errors across the run. Release APK confirmed with no dev button or watermark. Tests 31 of 31.

## Decision and design rules

Sheet A is the base for every screen. From Sheet B we keep the painted landscapes, world names on the level pages, and a one-line goal on the HUD. The saga map and the shop, themes, achievements, and stats navigation are deferred.

1. **Dark canvas, bright light.** Backgrounds are painted night landscapes. Everything interactive is glossy blue glass with cyan light. Text is white or gold, never grey on dark.
2. **Every tile is an arrow.** There are no source or target orbs. The goal is always to clear the board. Design and copy never say connect, source, or target.
3. **One primary action per screen**, always green, always the biggest button, always where the thumb rests. Secondary actions are blue pills. Destructive or dismiss actions are the red round cross.
4. **Corner controls are round icon buttons.** No text pills in corners. Left corner is always back or home, right corner is always pause or settings.
5. **Stars are the currency of feeling.** They appear on the HUD as a meter, on the success card as the reward, and on the level list as the record. Same star sprite everywhere.
6. **The mascot is the pulse.** A round cyan light orb with a simple face carries emotion on fail and success. It never appears during play, so the board stays clean.
7. **Typography.** Lilita One for titles, buttons, numbers, and labels. Nunito for small explanatory text only. Titles use the white to gold gradient with a navy outline.

## Screens

Positions are in the 1080 by 1920 reference canvas, y from the top. Safe area padding of 60 is applied on notched phones.

**1. Welcome.** Background painted lake. Logo centred at y 170 to 590. Primary green PLAY, 520 by 130, at y 640, label reads PLAY LEVEL N. Below it two blue pills at 460 by 100: LEVELS and DAILY. Total stars line under them in gold. Settings gear round button top right. Sound and music quick toggles are not on this screen, they live in settings. The level list is not on this screen anymore, it has its own screen.

**2. Level select.** Back round button top left, title WORLD N and its name centred, total stars top right in gold. One page per world, ten levels per page in a 5 by 2 grid inside the glass panel, swipe left and right between worlds, page dots under the panel. Locked levels show the lock glyph and are dimmed to 55 percent, tapping one shakes it. Cleared levels show one to three star pips. The current level has a pulsing cyan rim. World names, in order: Bright Beginnings, Crystal Peaks, Still Water, Aurora Ridge, Ember Pines, Glass Falls, Night Harbour, Silver Mist, Deep Current, Zenith.

**3. Gameplay.** Top row: level pill LEVEL N at left, pause round button at right. Under it a star meter of three stars, all lit at level start, and one dims each time a tap beyond the shortest solution is spent, so the player sees the stakes. Under the meter the taps pill, TAPS LEFT N, in a dark glass chip. Board centred with the cap on tile size. Bottom bar of three round buttons: RETRY at left, HINT in gold at centre with a count badge, SKIP at right with a count badge. Both counts refill through the rewarded stub. The onboarding pointer appears on levels 1 to 3 only.

**4. Pause.** Overlay dims the board. Card with title PAUSED, red cross top right. Buttons top to bottom: green RESUME, blue RESTART, blue SETTINGS, blue LEVEL SELECT. Back button also resumes.

**5. Fail.** Overlay. Mascot in its sad state above the card, slightly overlapping the card top. Title OUT OF TAPS, subtitle You're so close! Remaining tiles shown as N small dark tile chips in a row, max five, then a plus count. Buttons: green +1 TAP with a small play icon at the left, blue RETRY, blue LEVEL SELECT. Red cross top right.

**6. Success.** Overlay with confetti on three stars. Mascot in its happy state above the card. Stars land one by one. Title LEVEL COMPLETE!, subtitle Amazing chain! for a chain of eight or more, Nice! otherwise. Two stat chips side by side: CHAIN LENGTH N and TAPS USED N with a small crown when it equals the shortest solution. Buttons: green NEXT LEVEL with a chevron, blue REPLAY, blue LEVEL SELECT. Red cross top right.

**7. Hint and skip offers.** Small card, not full screen. Title USE HINT? or SKIP LEVEL?, one line of copy, green WATCH AD with the ad icon, blue CANCEL. Appears only when the count is zero, otherwise the action is immediate.

**8. Settings.** Card with rows: SOUND EFFECTS, MUSIC, VIBRATION, each with a green on and grey off toggle. Below them RESET PROGRESS as a blue pill that asks ARE YOU SURE? with a red YES, RESET. Version number in small Nunito at the bottom. Red cross top right.

**9. Daily.** A level generated from the date, 7 by 7, two taps, shown with the title DAILY and the date instead of a level number. Completing it shows the success card with no next level, and the welcome DAILY pill shows a tick until midnight.

**10. How to Play.** Reached from settings and shown once automatically after level 3. Back round button, title HOW TO PLAY. Three rows, each a numbered cyan circle, a bold line, one line of copy, and an illustration at the right built from the game's own sprites: 1 Tap a tile, Tap any tile to fire its pulse, with a tile and the hand pointer. 2 Watch it travel, The pulse flies in the arrow's direction and fires the next tile it hits, with three tiles and a pulse. 3 Clear the board, Clear every tile in as few taps as you can to earn three stars, with three stars. A gold star quote card at the bottom reads Longer chains, brighter nights.

**11. Remove Ads.** Reached from the settings row and from a small NO ADS pill on the fail card after the second ad in a session. Back round button, title GO AD-FREE, subtitle More fun. No interruptions. The crown asset above three honest rows: Remove all ads, Keep every hint and extra tap, Support the game. One gold primary button REMOVE ADS with the price the store returns, and Restore Purchases in small text below. One product, one time, no subscription.

**Settings, additions.** Below the three toggles, a second group of rows with a chevron: How to Play, Support, Privacy Policy, Terms of Service. A third group: Restore Purchases, and Reset Progress in coral. Version number at the bottom.

## Component library

| Component | Size | Look | Where |
| --- | --- | --- | --- |
| Primary button | 520 by 130, or 580 by 118 on cards | green glossy pill from button\_green, white Lilita label 44 to 52 | Play, Resume, +1 Tap, Next Level, Watch Ad |
| Secondary button | 580 by 118 | blue glossy pill from button, white Lilita label 44 | Retry, Replay, Level Select, Levels, Daily, Cancel |
| Round icon button | 112, or 132 for the bottom bar | round blue glass with a white glyph, gold body for Hint | corners and bottom bar |
| Dismiss button | 96 | round red with a white cross | top right of every card |
| Card | 860 wide, height by content | dark navy glass, thin cyan rim, top sheen, drop shadow | pause, fail, success, settings, offers |
| Chip | 300 by 66 | dark translucent rounded pill, Lilita 34 | level pill, taps pill, stat chips |
| Toggle | 120 by 60 | green track with white knob on, grey off | settings |
| Level tile | 132 | the tile body with a Lilita number, star pips at the bottom, lock glyph when locked | level select |
| Star | 108 and 132 | star\_on and star\_off | HUD meter, success, level tiles |
| Mascot | 260 | round cyan light orb with a simple face, three states | fail, success |
| Title | 72 to 86 | Lilita, white to gold gradient, navy outline, glow | every card |
| Body text | 26 to 36 | Nunito or Lilita, pale blue | subtitles, notes |

Colours: navy #0B132B, royal #1E3A8A, cyan #00E5FF, green #3ED17A, gold #FFD166, coral #FF6B6B, text white #FFFFFF, pale blue #CCE6FF.

## Assets

**Already delivered and in the build:** background, logo, tile\_body, tile\_arrow, board\_cell, board\_frame, button, panel, star\_on, star\_off, pulse, pulse\_trail, activate\_ring, app icon.

**To generate, 21 files.** Same style anchor as before, saved with these exact names into one folder, then the intake script. Icons are white glyphs so the code can place them on any button colour.

| File | Background | Prompt after the style anchor |
| --- | --- | --- |
| button\_green | magenta | The same wide glossy pill as the blue button, 3.5 to 1, but bright green #3ED17A with a lighter top highlight and darker bottom edge, thin light rim, blank face |
| toggle\_on | magenta | A rounded toggle switch, 2 to 1, green track with a white glossy round knob on the right, subtle inner shadow |
| toggle\_off | magenta | The same toggle switch, slate grey track, white knob on the left |
| mascot\_idle | magenta | A round glowing cyan energy orb character, soft white centre, two simple dark oval eyes and a small calm smile, gentle outer glow, no limbs, no body, centred, fills 80 percent |
| mascot\_happy | magenta | The same orb character, eyes closed in happy arcs, big open smile, small sparkles around it, brighter glow |
| mascot\_sad | magenta | The same orb character, worried eyebrows, wide sad eyes with a single tear, small frown, dimmer glow |
| icon\_back | magenta | A bold white left-pointing chevron glyph with a soft cyan glow, thick rounded stroke, fills 60 percent, single glyph |
| icon\_pause | magenta | Two bold white vertical rounded bars, pause symbol, soft cyan glow, fills 55 percent |
| icon\_play | magenta | A bold white right-pointing rounded triangle, soft cyan glow, fills 55 percent |
| icon\_retry | magenta | A bold white circular arrow, refresh symbol, thick rounded stroke, soft cyan glow, fills 60 percent |
| icon\_settings | magenta | A bold white gear with eight teeth and a round hole, soft cyan glow, fills 60 percent |
| icon\_home | magenta | A bold white simple house glyph, soft cyan glow, fills 58 percent |
| icon\_hint | magenta | A bold white light bulb glyph with three short rays, soft warm glow, fills 60 percent |
| icon\_skip | magenta | A bold white double right-pointing chevron, skip symbol, soft cyan glow, fills 60 percent |
| icon\_levels | magenta | A bold white 2 by 2 grid of rounded squares, soft cyan glow, fills 55 percent |
| icon\_close | magenta | A bold white X glyph with thick rounded strokes, soft glow, fills 55 percent |
| icon\_lock | magenta | A bold white padlock glyph, closed shackle, soft glow, fills 58 percent |
| icon\_ad | magenta | A bold white video play badge, a rounded rectangle with a small play triangle inside, soft glow, fills 60 percent |
| icon\_crown | magenta | A small bold gold crown glyph with three points, glossy, soft warm glow, fills 60 percent |
| icon\_sound | magenta | A bold white speaker glyph with two sound arcs, soft cyan glow, fills 60 percent |
| icon\_music | magenta | A bold white double music note glyph, soft cyan glow, fills 60 percent |

All icons at 512 by 512. Mascot at 1024. Buttons and toggles wide. Nothing on magenta may contain pink.

**Two more for screens 10 and 11, 23 files in total.**

| File | Background | Prompt after the style anchor |
| --- | --- | --- |
| icon\_hand | magenta | A simple white cartoon pointing hand seen from above, index finger extended, thick rounded outline, soft cyan glow, fills 60 percent |
| badge\_noads | magenta | A bold gold crown resting on a small navy rounded badge with a white NO ADS-style crossed circle in front of it, glossy, soft warm glow, fills 80 percent, no text |

## Motion and feel

- Every button squashes to 92 percent on press and springs back with overshoot.
- Cards bounce in at 0.38 seconds with overshoot, title punches in after, buttons slide up last with a stagger of 0.08.
- Tiles pop in one by one at level start, 0.035 apart. Fired tiles burst into sparks. Hits throw white sparks and a ring. The board shakes and flashes on the last hit.
- Stars slam down one by one from above with a flash and a burst, then float and sway. Three stars rain confetti.
- The HUD star meter dims a star with a short shrink and grey fade the moment a spare tap is spent.
- The mascot on the fail card bobs slowly. On the success card it bounces once when the last star lands.
- Screen transitions are a 0.2 second fade through the background, never a cut.
- Sound and haptics follow the Audio v0.1 event map. Visual, sound, and haptic always land on the same frame.

## Deferred to v1.1

- Saga map per world, Sheet B's best idea, once ten worlds of content exist and each has a painted map.
- Shop, themes, achievements, profile, and stats navigation, with the bottom navigation bar that points to them. Nothing sits behind them yet. Local achievements are the first of these to add, since the star and chain data already exists.
- Coins, power-ups, and the seven-day reward calendar. Each needs a currency design and balancing before any art, otherwise the screens pay out nothing.
- Lives and energy: rejected, not deferred. Relay's loop depends on free, instant retries, and Hypothesis B measures exactly that. Charging for retries would work against the mechanic.
- Monthly VIP subscription: replaced by the one-time Remove Ads purchase in v1.0. A subscription needs recurring value, and there is none yet.
- Level intro card with star thresholds. Relay levels have one shortest solution, so the star rule lives on the HUD meter instead.
- Notifications, language selection, and dark mode toggle. Nothing to notify, copy is not localised, and the game is already dark.
- Daily reward chest. The daily level is in v1.0, a reward economy is not.
