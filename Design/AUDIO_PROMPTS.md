# Relay — sound effect prompts

Everything the game asks for, with a prompt you can paste into a generator. 28 sound effects + 2 music loops.

**Status: 0 of 30 delivered.** Every missing file plays a synthesized placeholder, so partial deliveries are fine — send what you have, run the intake, repeat.

---

## Which tool

| Job | Tool | Why |
|---|---|---|
| **All one-shot effects** (22 of them) | **ElevenLabs Sound Effects** | Best text-to-SFX available. Set duration explicitly, and push *Prompt influence* to ~0.6–0.8 so it obeys the words instead of getting creative. Generate 4 takes per sound, keep the cleanest. |
| **The 8 pitched hit samples** | **Do not generate these** — see the warning below | A generator cannot hit an exact musical pitch, and these must be exactly C5 / C6 or the whole chain plays out of tune. |
| **2 music loops** | **ElevenLabs Music**, or Suno / Udio | Any of the three is fine. The hard part is looping, not composing — see the music section. |

**Adobe Firefly**: its sound-effects feature is built around timing effects to video, and it is weaker than ElevenLabs for short abstract UI/game sounds. Use Firefly only if you are already in it; otherwise ElevenLabs.

### Settings for every effect
- Duration: as stated per sound. If the tool overshoots, trim the tail — never the attack.
- **No reverb tail longer than the stated length.** Long tails smear the chain; a 12-hit cascade turns to mush.
- **No low end** on anything except `wall_block`. The phone speaker cannot reproduce it and it muddies the mix.
- Mono is fine (the intake converts anyway). Peaks get normalised to −3 dBFS by the intake, so don't worry about matching levels.

### Style line — paste at the start of every effect prompt
> Bright, futuristic, playful, premium mobile game sound. Clean synthetic texture, glassy and light, no voice, no music, no reverb tail, no background noise, starts immediately with no silence at the beginning.

---

## ⚠️ The eight pitched samples — let me generate these

`hit_01`–`hit_04` and `hit_hi_01`–`hit_hi_04` are the melody of the chain. The engine pitch-shifts them up a pentatonic scale, so they must be recorded at **exactly C5 (523.25 Hz)** and **C6 (1046.5 Hz)**. A text-to-SFX tool will give you something close-but-wrong, and every level will sound slightly sour.

Two good options, both better than generating them:
1. **Let me render them** from the project's synth, tuned exactly, with four timbre variations each. Say the word and they're done in one step — no cost, no tuning work.
2. **Record a real instrument** (glockenspiel, marimba, plucked string, music box) playing C5 and C6, four takes each with different attack.

Either way: **skip these eight in your generation batch.**

---

## UI — 5 sounds

| File | Length | Prompt |
|---|---|---|
| `ui_tap` | 80 ms | *(style line)* A single crisp UI tap. Tight plastic click with a tiny glassy high sparkle. Dry, no pitch, no tail. |
| `ui_button` | 100 ms | *(style line)* A confident UI button confirm. Bright short click with a small upward energy blip on the end. Satisfying, premium, dry. |
| `ui_back` | 120 ms | *(style line)* A soft UI back or cancel click, slightly duller than a confirm, with a small downward tick at the end. Gentle, unimportant. |
| `ui_hint` | 400 ms | *(style line)* A small friendly chime of two rising glassy notes, like a helpful idea appearing. Light, sparkling, encouraging. |
| `ui_denied` | 100 ms | *(style line)* A soft low click meaning "that does nothing", polite and quiet. Muted thump with no pitch, no buzzer, not harsh, not a negative error sound. |

## Gameplay — the chain — 6 sounds (+ the 8 pitched ones above)

| File | Length | Prompt |
|---|---|---|
| `tile_tap` | 80 ms | *(style line)* A short bright ping as a glowing tile is touched and activates. Crisp glassy attack, tiny electric sparkle, dry. |
| `pulse_launch` | 160 ms | *(style line)* A tiny rising energy sweep as a small ball of light shoots away. Quick upward whoosh, synthetic, airy, no low end. |
| `pulse_travel_loop` | 500 ms, **seamless loop** | *(style line)* A very quiet airy electric hum for a small light travelling. Steady, no rhythm, no melody, no beginning or end — must loop seamlessly. Extremely subtle background texture. |
| `tile_remove_01` | 150 ms | *(style line)* A soft crystalline pop as a glowing tile dissolves into sparks. Unpitched, delicate, short. |
| `tile_remove_02` | 170 ms | *(style line)* A soft crystalline pop as a glowing tile dissolves, slightly softer and rounder than a sharp pop. Unpitched, delicate. |
| `tile_remove_03` | 130 ms | *(style line)* A soft crystalline pop as a glowing tile dissolves, slightly brighter and tighter. Unpitched, delicate. |
| `chain_milestone` | 400 ms | *(style line)* A rising sparkle shimmer that layers on top of a melody without competing with it. Glittering, airy, unpitched, high frequencies only. |

## Gameplay — the four world rules — 5 sounds

These are the newest and most important: each tells the player *what the rule just did* to the pulse.

| File | Length | Prompt |
|---|---|---|
| `wall_block` | 200 ms | *(style line — but this one may have low end)* A pulse of energy slamming into solid stone and dying instantly. Dull damped thud, dead stop, no ring, no pitch, no bounce. The sound of something being absorbed. |
| `bend_turn` | 110 ms | *(style line)* A fast airy whip as a beam of light is snapped around a ninety degree corner by a mirror. Very short swish, unpitched, quiet and light. |
| `split_fork` | 280 ms | *(style line)* One glassy tone splitting into two as a beam of light divides into two beams. A doubling, two voices separating, shimmering, bright, clean. |
| `lock_hit` | 160 ms | *(style line — a metallic sound, not glassy)* A blow landing on a thick metal lock that holds. Low metallic clank, dense and unresolved, like it needs to be hit again. No ring-out, no bell tone. |
| `lock_break` | 500 ms | *(style line)* A heavy metal lock finally shattering and releasing energy. Bright metallic break followed by a short golden shimmer. Triumphant but small — a release, not a fanfare. |

## Results — 3 sounds

| File | Length | Prompt |
|---|---|---|
| `level_complete` | 1.2 s | *(style line)* A short happy success sting for completing a puzzle. A resolved bright major chord with a sparkle tail. Warm, premium, celebratory, over quickly. No drums, no fanfare brass, no voice. |
| `star_reveal` | 300 ms | *(style line)* A bright pop with a sparkle as a golden star lands on screen. Rewarding, light, quick. *(Pitched: if possible, tune to C5 — the engine plays this three times at three pitches.)* |
| `level_fail` | 700 ms | *(style line)* A gentle two note downward fall meaning "not quite". Soft, sympathetic, never harsh, never a buzzer or a losing horn. Encouraging rather than punishing. |

## Music — 2 loops

Both must **loop seamlessly**. AI music tools almost never produce a clean loop — plan to trim to a bar boundary and crossfade the last ~0.5 s over the start in Audacity or any DAW.

| File | Length | Prompt |
|---|---|---|
| `menu_loop` | 30–60 s loop | Light, curious, optimistic ambient electronic music for a calm puzzle game menu. Sparse glassy synth arpeggios, soft pads, gentle pulse, no drums, no vocals, no build, no drop. Night-time, starry, peaceful. Must loop seamlessly. |
| `gameplay_loop` | 30–60 s loop | A subtle ambient bed for playing a quiet thinking puzzle. Almost no melody — soft evolving pads and occasional distant glassy tones, very low energy, nothing that competes with short musical sound effects played on top. No drums, no vocals. Must loop seamlessly. |

---

## Delivering

1. Name each file exactly as the key (`wall_block.wav`, `ui_denied.mp3`, …). Any of wav / mp3 / ogg / aiff / m4a / flac.
2. Put them all in one folder, e.g. `~/Downloads/relay_audio`.
3. Run:

```bash
python3 Tools/AudioIntake/intake.py ~/Downloads/relay_audio
```

It converts to the engine format, normalises levels, files each one in the right folder, and prints exactly what is still missing. Then rebuild.

Audition without a phone: **Relay → Render Chain Preview WAV** and **Relay → Render World Rules Preview WAV** in the Unity menu write `Builds/chain_preview.wav` and `Builds/rules_preview.wav` using the real clips and the real pitches.
