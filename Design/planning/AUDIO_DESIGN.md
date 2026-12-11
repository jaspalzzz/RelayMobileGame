# Relay Audio v0.1

Sep 21, 2026

Sound is part of the core loop, not decoration. The chain is a rising musical phrase that resets every level, every hit is the primary sound, and the screen stays dark while the audio stays bright. This tab is the contract: names, timings, the chain algorithm, and the integration so assets drop in without code changes.

## Identity and rules

Relay sounds like light, energy, anticipation, and release. Bright, futuristic, playful, premium. Soft synth, glassy plucks, tiny electrical textures. Never dark, ominous, cyberpunk, or aggressive, even though the canvas is dark.

1. The hit is the primary sound. Everything else sits under it.
2. The chain is a rising musical phrase. It resets on every level start.
3. No continuous loud sound under the pulse. A 12-hit cascade must stay clean.
4. Results are short. Complete is under 1.5 seconds, fail is a soft two-note fall, never a buzzer.
5. Every event confirms itself three ways: visual, sound, haptic. Same moment, same intensity.
6. Gameplay logic never touches audio. It raises events. Audio listens.

## Asset contract

Files live under Assets/Relay/Resources/Audio in the folders below, exact names, no suffixes. WAV 44.1 kHz 16-bit mono for SFX, OGG for music. Trim to the first transient, no leading silence, peak at -3 dBFS. Any file that is missing falls back to a synthesized placeholder, so a partial delivery still plays.

| Folder and file | Length | Tuning and character |
| --- | --- | --- |
| UI/ui\_tap | 60 to 100 ms | clean tactile click, no pitch |
| UI/ui\_back | 100 to 150 ms | softer click with a slight downward tick |
| UI/ui\_button | 80 to 120 ms | bright confirm click, primary buttons |
| UI/ui\_hint | 300 to 500 ms | small positive chime, two rising notes |
| Gameplay/tile\_tap | 60 to 90 ms | short bright ping, unpitched or C5 |
| Gameplay/pulse\_launch | 120 to 200 ms | tiny rising energy sweep |
| Gameplay/pulse\_travel\_loop | 500 ms seamless loop | airy electric movement, very quiet, no low end |
| Gameplay/hit\_01 to hit\_04 | 250 to 400 ms | glassy pluck recorded at C5 523.25 Hz, same tuning on all four, different timbre or attack |
| Gameplay/tile\_remove\_01 to 03 | 120 to 200 ms | soft crystalline pop, unpitched |
| Gameplay/chain\_milestone | 300 to 500 ms | sparkle or shimmer, unpitched, sits above the plucks |
| Results/level\_complete | 800 to 1500 ms | resolved bright chord plus a sparkle tail, in C major |
| Results/star\_reveal | 200 to 350 ms | pop plus shimmer, recorded at C5 |
| Results/level\_fail | 500 to 800 ms | soft descending two notes, E5 to C5, gentle |
| Music/menu\_loop | 30 to 60 s loop | light, curious, optimistic, sparse |
| Music/gameplay\_loop | 30 to 60 s loop | subtle ambient bed, no melody that fights the chain |

**Upper octave set.** Gameplay/hit\_hi\_01 to hit\_hi\_04, same character as the hits but recorded at C6 1046.5 Hz, 350 to 500 ms. Notes from C6 upward play from this set, so no sample is ever pitched more than one octave. Without it, a C5 sample shifted two octaves becomes a quarter of its length and the top of the climb turns thin. Verified on the rendered preview: with the C6 set, every note from hit 1 to 12 keeps its body.

The hit and star files must be recorded at C5, because the engine pitches them up the scale. A file recorded at a different note will play the whole scale in the wrong key.

## Event map

Volumes are linear gains on the SFX channel before the user's SFX setting. Haptics are Android one-shot vibrations, duration in milliseconds with amplitude 1 to 255.

| Event | Sound | Volume | Pitch | Haptic | Notes |
| --- | --- | --- | --- | --- | --- |
| LevelStarted | none |  |  | none | resets the chain index to 0 |
| TileTapped | tile\_tap | 0.6 | 1.0 | 10 ms, 60 | plays on the tap punch frame |
| PulseLaunched | pulse\_launch | 0.5 | 1.0 | none | starts the travel loop at 0.15 |
| PulseTravel | pulse\_travel\_loop | 0.15 | 1.0 | none | stops on hit or loss, 30 ms fade |
| TileHit | hit\_0x | 0.8 | chain note | 15 ms, 90; chain 3 and above 25 ms, 140 | the primary sound, on the activation flash frame |
| TileRemoved | tile\_remove\_0x | 0.35 | random 0.95 to 1.05 | none | 40 ms after the hit so the two read as separate |
| ChainAdvanced | chain\_milestone at 3, 5, 8 | 0.5, 0.55, 0.6 | 1.0, 1.19, 1.5 | none | layered over the hit, never replacing it |
| FinalHit | hit\_0x plus a fifth above | 0.95 and 0.5 | tonic of the current octave | 40 ms, 220 | the last tile of a winning chain |
| LevelCompleted | level\_complete | 0.9 | 1.0 | 30 ms then 60 ms, 180 | starts 150 ms after the final hit |
| StarRevealed | star\_reveal | 0.7 | C5, E5, G5 by star index | 20 ms, 120 | on the star landing frame |
| LevelFailed | level\_fail | 0.6 | 1.0 | 60 ms, 90 | one soft pulse, never repeated |
| LevelRetried | ui\_back | 0.4 | 0.9 | none |  |
| ButtonPressed | ui\_button or ui\_tap | 0.5 | 1.0 | 8 ms, 50 | primary buttons use ui\_button |
| BackPressed | ui\_back | 0.5 | 1.0 | 8 ms, 50 |  |
| HintUsed | ui\_hint | 0.6 | 1.0 | 20 ms, 100 | reserved, no hint in v0.1 |

A pulse that leaves the board plays nothing at the edge. Silence is the feedback, and the fail sound follows if that was the last tap.

## Adaptive chain algorithm

The chain plays a C major pentatonic scale rising from C5, one note per hit, reaching C6 on hit 6 and C7 on hit 11, then cycling inside the top octave so it never turns shrill. Pentatonic was chosen over the full scale because any two notes in it sound good together, which matters when the milestone layer stacks on the hit.

| Hit index | Note | Semitones above C5 |
| --- | --- | --- |
| 1 | C5 | 0 |
| 2 | D5 | 2 |
| 3 | E5 | 4 |
| 4 | G5 | 7 |
| 5 | A5 | 9 |
| 6 | C6 | 12 |
| 7 | D6 | 14 |
| 11 | C7 | 24 |
| 12 and above | drops to D6 and cycles within the C6 to C7 octave | 12 to 24 |

```latex
pitch = 2^{semitones / 12}
```

**Rules.**

- The index resets to 0 on LevelStarted, so every puzzle is a new phrase. It does not reset between taps on a two-tap level, so the second tap continues the climb.
- Sample variation: choose among hit\_01 to hit\_04 at random, never the same file twice in a row. Same for tile\_remove\_01 to 03.
- Milestones layer on top of the hit and never replace it: at hit 3 a sparkle at normal pitch, at hit 5 the sparkle a fourth up, at hit 8 and above the sparkle a fifth up plus a second hit sample one octave above at 0.4 volume.
- Final hit of a winning chain: the tonic of the current octave, plus the fifth above it at half volume, 15 percent louder than a normal hit. This is the resolution the whole phrase was heading for.
- A losing chain ends with the last hit as played, then silence, then the fail sound. No resolution note, because there was none.
- Time between hit sounds is whatever the pulse travel takes, so sound and light stay locked. The audio never sets tempo.

## Architecture

Gameplay raises events on a static bus. Audio and haptics subscribe. The domain assembly is untouched, and the presentation layer never calls an AudioSource directly.

```mermaid
flowchart LR
  B[BoardView / GameController] -->|GameEvents| E[Event bus]
  E --> A[AudioService]
  E --> H[HapticService]
  A --> C[ChainAudioController]
  A --> S[SfxController]
  A --> M[MusicController]
  S --> L[AudioLibrary]
  L -->|missing file| Y[Synth placeholder]
```

| File | Responsibility |
| --- | --- |
| Audio/GameEvents.cs | the event bus: LevelStarted, TileTapped, PulseLaunched, PulseTravel, TileHit, TileRemoved, FinalHit, LevelCompleted, StarRevealed, LevelFailed, LevelRetried, ButtonPressed, BackPressed |
| Audio/IAudioService.cs, AudioService.cs | subscribes to the bus, routes to the controllers, owns the channel gains |
| Audio/AudioSettings.cs | Master, Music, SFX, UI, Haptics persisted in PlayerPrefs |
| Audio/AudioLibrary.cs | loads clips by contract name from Resources/Audio, falls back to Synth |
| Audio/SfxController.cs | pooled AudioSources per channel, no-repeat variation, one-shot with volume and pitch |
| Audio/ChainAudioController.cs | the scale, milestones, and final hit |
| Audio/MusicController.cs | menu and gameplay loops with crossfade, gameplay music off by default for the experiment |
| Audio/HapticService.cs | Android VibrationEffect one-shots, no-op elsewhere |
| Audio/Synth.cs | procedural pluck, sweep, pop, chord, and click clips for missing files |

**Channels.** Master, Music, SFX, UI as gains applied at play time. Unity cannot create an AudioMixer asset from script, so the prototype mixes in code. When the project grows a mixer, the four channel names map one to one onto mixer groups and nothing else changes.

## Placeholder synthesis and replacement

Every contract sound has a synthesized stand-in generated at startup, so the adaptive chain is audible before a single file is delivered: a Karplus-Strong pluck at C5 for the hits and stars, a short sine sweep for the launch, filtered noise for the travel loop and removes, a three-note chord with a shimmer tail for complete, a two-note fall for fail, and clicks for UI. They exist to prove timing and pitch, not to ship.

Replacement is by file name only. Drop a WAV with the contract name into the matching folder under Resources/Audio and it is used on the next build. Hit and star files must be recorded at C5. Prompts for an AI sound generator are in the asset table's character column, prefixed with the identity line: bright, futuristic, playful, premium, soft synth, glassy, no low end, no reverb tail longer than the stated length.

**Delivery, 22 September.** Nothing has been delivered yet: all 28 sound keys are still synthesized placeholders, and both music loops are silent, which is the honest fallback for music. Drop finished files in one folder, named exactly as the key, in any of wav, mp3, ogg, aiff, m4a or flac, and run `python3 Tools/AudioIntake/intake.py <folder>`. It converts to 44.1 kHz 16-bit, mono for effects and stereo for music, normalises peaks to -3 dBFS for effects and -6 for music, writes each file to the right folder, and prints what is still missing. A partial delivery is fine: every missing key keeps its placeholder. The test suite prints the delivered count on every run, so the gap stays visible instead of being discovered on a device.

The six rows above are new, added with the world rules. Writing them turned up a bug: a wall block raised no event at all, so the chain went silent at the exact moment the player most needed to hear why it stopped. A lock that absorbed a hit also played a chain note, which said the chain had advanced when it had not; it now has its own clank, pitched up when the next hit will break it, and the melody holds still.

**Preview render.** Relay, Render Chain Preview WAV in the editor menu writes Builds/chain\_preview.wav: a tap, a 12-hit winning chain with milestones and the resolved final hit, the complete sting, and three star reveals, through the same clips and pitch code the game uses. Use it to audition delivered assets without a device, and as the audio track for creative B.

## Creative test change

The creative gate now runs two versions of each clip: A, visual only, and B, visual plus the chain audio. Same footage, same cut, only the audio track differs. B is expected to win on replays and click-through, and if it does not, the audio identity is wrong and gets revisited before launch. Feeds often autoplay muted, so A is also the baseline for what most first impressions will be.
