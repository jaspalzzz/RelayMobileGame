# Relay — creative test, round 1

Three 5-second variants cut from **real release-build gameplay** (no dev overlay, no mock-ups, nothing that the
game does not actually do). 1080×1920, H.264, silent, under 1 MB each.

| File | Hook | Source | Length |
|---|---|---|---|
| `relay_creative_A_question.mp4` | "CAN YOU FIND THE FIRST TILE?" → chain → "CLEARED IN ONE TAP" | Level 40, 12 tiles | 5.2 s |
| `relay_creative_B_rule.mp4` | "ONE TAP." → "ONE CHAIN." → chain → "EVERY TILE." | Level 100, 16 tiles, every mechanic | 5.7 s |
| `relay_creative_C_silent.mp4` | No words at all: tap, cascade, clear | Level 100 | 5.3 s |

Each asks a different question:

- **A** tests whether the *puzzle* is the hook — does a stranger want to solve it?
- **B** tests whether the *rule* is the hook — is "one tap clears the board" enough to stop a scroll?
- **C** tests whether the *spectacle* is the hook — does the cascade alone hold attention with no explanation?

## Deliberate choices

- **Silent.** Feeds autoplay muted, and the real sound files do not exist yet. Adding music later is a separate variable;
  mixing it in now would confound the result.
- **Ends on the cleared board, not the win card.** The card dims the board and is the wrong last frame for an ad.
- **No call to action, no logo, no store badge.** This round measures the hook only. Add branding once a hook wins.
- **The bottom controls are cropped out** so the frame is puzzle and landscape, not UI.

## What to measure

Run all three against the same audience and budget, same placement. Rank by, in order:

1. **Hook rate** — % still watching at 3 s. This is the real number: it answers whether strangers care about the first
   seconds, which is the gate we set and skipped.
2. **Click-through rate.**
3. Cost per install, if the test runs long enough to install.

**Read it honestly.** If all three have a weak hook rate, the problem is the proposition, not the edit — do not
immediately cut six more variants. If one clearly wins, the next round varies *only* that hook: different level,
different first line, sound on versus off.

## Regenerating

`python3 make_creatives.py <folder-with-c40.mp4-and-c100.mp4>` rebuilds all three. Source footage is recorded with
`adb shell screenrecord` from the **release** APK; the development build stamps a watermark and a dev chip on screen.
