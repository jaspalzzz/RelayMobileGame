# Art generation prompts

Sep 21, 2026

One prompt per asset, written so the output drops into the engine through one script with no hand cut-outs. Generate each at 1024 by 1024 unless the row says otherwise, save it with the exact file name in the first column, put all files in one folder, and run the intake script. It keys the backgrounds, trims, resizes, and writes into the project.

```bash
python3 Tools/ArtIntake/intake.py ~/Downloads/relay_generated
```

## The two background rules

Solid objects go on a flat magenta background so the script can key it out. Light objects go on pure black, because the game draws them additively and black adds nothing, so they need no transparency at all. Do not let the generator add a floor, a shadow on the ground, a vignette, or any second object.

**Style anchor, paste at the start of every prompt:** Glossy 3D casual mobile puzzle game asset, dark neon style, deep navy #0B132B and royal blue #1E3A8A body colours with electric cyan #00E5FF light, soft studio lighting from the top, smooth bevelled edges, subtle top highlight, clean crisp silhouette, single object centred, no text, no ground plane, no cast shadow, no vignette.

## Solid objects, on magenta

Append to each prompt: on a perfectly flat solid magenta #FF00FF background, nothing else in frame.

| File name | Prompt after the style anchor |
| --- | --- |
| tile\_body | A perfectly square puzzle tile with uniformly rounded corners, matte dark slate face with a faint inner panel line, a thin bevelled royal blue rim, no symbol on it, edges fill 92 percent of the frame |
| tile\_arrow | A bold solid filled upward pointing arrow with a wide stem and a large triangular head, electric cyan with a soft outer glow and a thin white inner highlight along the top edge, fills 80 percent of the frame, points straight up |
| tile\_wall | World 2 wall. A perfectly square solid block with uniformly rounded corners, the same size and corner radius as tile\_body, but carved from dark blue-grey stone or brushed gunmetal, matte, no glow, no cyan, a faint chiselled inner square line and a thin lighter bevel on the top edge only, reads as heavy and inert next to the glossy tiles, edges fill 92 percent of the frame |
| tile\_bend | World 3 bend, a mirror. One thick straight diagonal bar running exactly from the bottom-left corner to the top-right corner, at 45 degrees, rounded ends, glossy electric cyan with a bright thin white highlight along its upper-left edge and a soft cyan outer glow, like a polished mirror strip, bar thickness about 16 percent of the frame, nothing else, must be exactly diagonal because the engine flips it for the other orientation |
| tile\_split | World 5 splitter. A bold four-way cross, plus sign shape, with a small triangular arrowhead at each of the four ends pointing outward, glossy electric cyan with a soft outer glow and a thin white inner highlight along the top edges, a small brighter white-cyan dot at the centre, perfectly symmetric in both axes, fills 82 percent of the frame |
| lock\_badge | World 4 lock counter, sits on the tile's corner. A round glossy golden yellow badge like a coin, thin darker orange rim, bright top highlight, small warm glow, completely blank centre with no number or symbol because the engine draws the count on it, fills 85 percent of the frame |
| icon\_thunder | Thunder booster icon. A bold lightning bolt, the classic zigzag with a wide upper stroke and a pointed lower tip, glossy bright white with a faint pale-lilac core and a soft white glow, thin highlight along the upper-left edges, standing upright, fills 80 percent of the frame. It sits on a violet button and is drawn with no tint, so it must be white, not violet, or it disappears into the button. Must read instantly at 60 pixels: no thin strokes, no outline-only, no circle or badge behind it |
| board\_cell | A perfectly square empty board socket with uniformly rounded corners, slightly recessed dark navy face, thin subtle rim, very low contrast, no decoration, edges fill 92 percent of the frame |
| board\_frame | A square hollow frame with uniformly rounded corners, thick bevelled royal blue metal border about 12 percent of the frame width, small glowing cyan rivets only at the four corners, the centre completely magenta, edges fill 96 percent of the frame |
| button | A wide horizontal pill shaped button, 3.5 to 1 aspect, glossy royal blue with a bright top highlight and darker bottom rim, thin light rim, completely blank face with no text or icon |
| panel | A wide rounded rectangle card, 2 to 1 aspect, dark navy glass with a thin royal blue rim and a slightly lighter header band across the top fifth, blank face |
| star\_on | A chunky five pointed star, glossy golden yellow with an orange rim and a bright top highlight, small warm glow, fills 85 percent of the frame |
| star\_off | The same chunky five pointed star, matte desaturated slate blue, no glow, fills 85 percent of the frame |
| logo | The word RELAY in extra bold rounded capitals, white letters with a cyan neon rim light and a thin blue outline, a small glowing cyan orbit ring passing behind the letters, generate at 1536 by 512, wide |

## Light objects, on black

Append to each prompt: on a perfectly flat pure black #000000 background, nothing else in frame.

| File name | Prompt after the style anchor |
| --- | --- |
| pulse | A single bright energy orb, white hot centre fading to electric cyan, soft radial glow reaching the frame edge |
| pulse\_trail | A very soft round cyan glow, no hard centre, fading smoothly to black at the edges, dim |
| activate\_ring | A thin bright cyan ring with a soft glow on both sides, ring diameter 75 percent of the frame, centre black |
| tile\_core | A soft round electric cyan light with a small white centre, fading to black, fills 90 percent of the frame |

## Full images, no keying

| File name | Prompt |
| --- | --- |
| background | Painted night landscape for a mobile puzzle game, portrait 9 by 16, generate at 1080 by 1920. A calm lake reflecting a starry twilight sky, dark pine silhouettes and distant blue mountains low in the frame, a soft cyan and violet glow on the horizon, the upper two thirds a deep navy #0B132B sky with sparse small stars, no moon, no board, no rectangle, no panel, no UI, no text, low detail and low contrast in the middle of the image where the game board sits |
| relay\_app\_icon | Mobile app icon, 1024 by 1024, a glossy solid cyan arrow tile at a dynamic angle with a glowing orbit ring and a small light orb, on a deep navy rounded square, dark neon glossy 3D casual style, no text |

## Checks before sending

- The tile body, cell, frame, button, and panel must be plain shapes with uniform edges, because the engine stretches them by slicing. Decoration only in the corners.
- The arrow must point straight up. The engine rotates it.
- Nothing on magenta may contain magenta or hot pink, and nothing on black may have a floor or a vignette.
- Keep one consistent light direction, from the top, across every asset.
