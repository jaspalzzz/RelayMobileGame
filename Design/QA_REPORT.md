# Relay — final QA pass (22 September 2026)

Run against the **release** build (`Builds/Android/Relay.apk`, 24.2 MB, IL2CPP arm64, minSdk 24, targetSdk 36)
on the Android emulator at four screen shapes: 20:9 (1080×2400), 19.5:9 (1080×2340), 16:9 (1080×1920) and 4:3 (1200×1600).

## Defects found and fixed in this pass

**1. Haptics never worked in any build.** The app calls `android.os.Vibrator` through JNI, which Unity cannot see, so
`android.permission.VIBRATE` was never added to the manifest and every vibration failed. The audio design says each
event confirms itself three ways — visual, sound, haptic — and the haptic third had been dead the whole time.
*Fixed*: `Editor/AndroidManifestPatch.cs` injects the permission into the generated manifest at build time; verified
present in the rebuilt APK.

**2. The failure was invisible.** `HapticService` caught every exception with an empty block, which is exactly why
nobody noticed for weeks. *Fixed*: the first failure is logged and haptics disable themselves instead of throwing on
every pulse.

**3. Cards were clipped off-screen at 4:3.** Settings and Store are taller than a 1200×1600 screen: the title and the
close button were cut off above the top edge, and Restore Purchases below the bottom. The screen was still escapable
with the Android back button, but there was no visible way out. *Fixed*: `CardBuilder.FitScale` shrinks any card that
exceeds the viewport, and all eight card screens now show through `CardBuilder.Show`. Verified at 4:3 and unchanged at 16:9.

## Verified working

| Check | Result |
|---|---|
| Dev UI absent from release | No dev chip, no watermark, on every screen |
| Home, settings, store, map, daily, gameplay, pause | Compose correctly at all four screen shapes |
| Android back | Overlay → close; level → map; map → home; home → quits the app |
| Fresh install | Clean home (no zero-progress capsule), tutorial runs, starting inventory 3 hints / 1 skip / 3 thunder |
| Save migration v2 → v4 on device | Unlocks, stars, hints, skips and daily streak all preserved; thunder granted at 3 |
| Corrupted save on device | Opens as a fresh game, no crash |
| Thunder gating | Absent in World 1, present from level 21, not offered on the daily |
| All 100 levels | Valid, solvable within budget, declared solutions win |
| Tests | 91 Unity EditMode, 56 headless .NET, all green |

## Not measurable here

**Frame rate and jank.** `dumpsys gfxinfo` reports nothing for this app because Unity renders to its own surface, and
the emulator's software GPU is not a valid performance target anyway. Frame timing needs a real device with a
development build and the Unity profiler attached. **This remains unverified.**

## Release blockers (decisions, not bugs)

1. ~~Application id~~ **Resolved 23 Sep**: `com.jaslabs.relay`, publisher JAS Labs, launcher name RELAY — set as
   constants in `ProjectSetup` and verified inside the built APK.
2. **The build is signed with Android's debug key.** Google Play will reject it. An upload keystore must be created and
   configured in Player Settings → Publishing Settings. The keystore file and its password belong with the account
   owner and must never be committed.
3. **Google Play requires an App Bundle for new apps**, not an APK. *Added in this pass*: `Relay/Build Android App
   Bundle (release)` produces `Builds/Android/Relay.aab` (24.1 MB) and warns when no upload keystore is set.
4. **No sound files.** 28 effects and 2 music loops are still synthesized placeholders; music is silent.
5. **No analytics backend.** 24 funnel events are instrumented but go only to the device log.
6. **No crash reporting.**
7. **Legal URLs are placeholders** in `SettingsView` (privacy, terms, support). Play's Data Safety form and Apple's
   privacy details both need real ones, and the disclosures must match whatever SDKs are added.
8. **Ads and IAP are stubs.** Both sit behind a single boundary each and grant rewards locally.
9. **arm64-v8a only.** Correct for modern Play requirements; it excludes old 32-bit-only devices. Deliberate, not a bug.

## Still outstanding from the agreed roadmap

- A human playing all 100 levels on a device.
- The creative test (assets are ready in `Design/creatives`).

---

# Relay — QA pass 2 (23 September 2026, evening)

Run against a **development** build (`Builds/Android/Relay-dev.apk`, IL2CPP arm64) on the Android emulator (1080×2400, API 36),
after a full read of the domain and presentation code. Method: fresh install, the tutorial and level 1 played by hand, levels 2 to
100 driven through the dev panel's Solve/Next (every chain replayed on the real board), then every screen and booster path by
hand. Logcat was checked for exceptions after each run.

## Defects found and fixed

**1. Hints, Thunder and the dev solver claimed "no solution" on every lock level after the first hit** (World 4 and 5, 40 levels).
`LevelValidator.Validate` rejects a lock whose hit count is not 2 or 3 as invalid content, and the game reused it on the live
board, where a struck lock holds 1. The auto-run stalled on level 61 and exposed it. *Fixed*: `LevelValidator.SolveFrom(board)`
searches a live board with no content checks; hints, Thunder, the extra-tap check and the dev solver go through it.
`SolveFromTests` pins the case.

**2. Thunder left the board tappable between its steps.** `Resolve` hands input back after every non-final chain, so a tap during
the next reveal started a second chain over the first. *Fixed*: the block is re-armed before every reveal.

**3. Quitting from the pause menu never logged `level_quit`.** Pause borrowed the `Won` phase to block input, which the quit check
did not count as "in a level". *Fixed*: a `Paused` phase. Verified on device.

**4. A hint was charged even when the board could no longer be won.** *Fixed*: the pointer is computed first; with no solution the
player sees "No solution from here. Retry the level." and keeps the hint. Verified on device (count unchanged, no `hint_used`).

**5. "GET 1 EXTRA TAP" was offered even when one more tap could not win**, which sells a video that cannot help. *Fixed*: the offer
appears only when a single tap clears the board as it stands; otherwise the card says to retry.

**6. Thunder's video promised to solve the puzzle but only granted a token.** *Fixed*: the reward runs the solve.

**7. "DAILY ✓" and "COMPLETED ✓" rendered a blank**: neither Lilita One nor Nunito has U+2713. *Fixed*: "DAILY DONE", "SOLVED TODAY".

**8. The daily's win card showed a dead NEXT LEVEL button.** `Button.gameObject` is a child of the button holder, so deactivating
it left the visuals in the layout. *Fixed* here and in the new extra-tap case by hiding the holder.

**9. Timers from a finished level kept running after leaving it**: the delayed reward toast and the world-complete card could pop
over the map. *Fixed*: leaving a level stops the controller's coroutines.

**10. A crash between deleting the old save and renaming the new one lost the save.** *Fixed*: load falls back to the `.tmp`
file. Two `SaveRobustnessTests` cover it.

**11. Google's ad plugin threw `UnityWebRequest system is not yet available` 13 times per session**: the project manifest lacked
the built-in UnityWebRequest module the plugin's telemetry uses. *Fixed*: `com.unity.modules.unitywebrequest` added.

**12. A release build's store granted purchases for free** (the IAP stub). *Fixed*: outside the editor and development builds,
a price button toasts that purchases are not available yet and logs `iap_unavailable`. Nothing is granted until billing is wired.

## Polish

- Controls bar lays out whichever boosters exist: no hole where Thunder sits in World 1, no dead Skip on the daily.
- Reward toasts sit high on the screen instead of over the result card's stars; "+1 TAPS" is now "+1 TAP".
- The star meter drops to one star the moment Thunder is used, matching the result.
- After level 100 the home button reads "REPLAY · LEVEL 100" instead of "CONTINUE".
- The daily puzzle lives in `Domain/DailyPuzzle.cs`; a test walks every date for three years and proves each generates a valid
  arrows-only two-tap level (generation averages 0.2 ms, worst 23 ms).
- Analytics: `world_complete` and `level_complete` use the shared parameter constants.

## Verified working on device

| Check | Result |
|---|---|
| Fresh install | Home clean, tutorial plays on level 1, hand-tap wins with 3 stars |
| Levels 2 to 100 | Every chain replays on the real board; 5 world-complete cards; hint granted per world; 300/300 stars |
| Logcat | No exception from game code across the whole campaign |
| Daily | Card, hint pointer, win with +1 hint, streak 1, "SOLVED TODAY", "DAILY DONE" on home |
| Fail card | Shown with extra-tap offer on a recoverable board |
| Rewarded video | Google test ad plays, "Reward granted", +1 tap applied on close, `ad_accepted` and `extra_tap` logged |
| Thunder | Reveal, chain, 1-star result, counter 3→2, `thunder_used` logged |
| Pause → Exit | `level_quit` logged |
| Hint on a dead board | Refused, count unchanged |
| Settings, Store, How to Play, About | Compose; Android back closes each in turn |
| Tests | 106 Unity EditMode, 63 headless .NET, all green; all 100 levels valid |

## Still not measurable here

Frame timing (needs a real device), consent form (needs the AdMob console message), real purchases (no billing SDK).
