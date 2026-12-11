# Blender scenes

Renders any Relay level's solution in 3D as a vertical 1080x1920 clip, for Reels, Shorts and store videos.

```
Tools/BlenderScenes/render_level.sh 1
```

Output goes to `Builds/Blender/level_NNN/`:

| File | What it is |
| --- | --- |
| `relay_NNN.mp4` | the finished clip, H.264 |
| `relay_NNN_alpha.mov` | with `--transparent`: ProRes 4444 with alpha, to lay over other footage |
| `scene.blend` | the built scene; open it to add characters, move the camera or restyle |
| `frames/` | the rendered PNG frames |
| `chain.json` | the level and its solution as the game plays it |

Options: `--transparent`, `--preview` (half resolution), `--cell-frames N` (pulse speed; default 5 frames per cell),
`--fps N` (default 30).

## How it stays true to the game

The rules are never re-implemented in Blender. `Tools/LevelGen` (`dotnet run -- chain N`) runs the level's solution through
the game's own `ChainResolver` and writes every pulse in firing order: its source, path, target and what the hit did.
`relay_board.py` only stages that record. A clip therefore cannot show a chain the game would not produce, and a
challenge Reel's answer is always the real answer.

Timing is presentation, not rules: the game plays a pulse at 0.045 s per cell, which is too fast to follow in a video, so
clips default to about 0.17 s per cell.

## Requirements

Blender 5.2 LTS or later, the .NET 8 SDK and ffmpeg. Set `BLENDER` if Blender is not at
`/Applications/Blender.app/Contents/MacOS/Blender`. Level 1 renders in a few minutes on an Apple M1.
