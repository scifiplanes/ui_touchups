# Holo card

A card version of the MODULE READY TO PRINT notification, and of COMPONENTS READY TO PRINT, based on the storyboard's booting card and the *Defragmentation* boot animation. The card boots, then ends on a turning point-cloud hologram of the module. The storyboard's manufacturer logo beat has been cut: the halo goes straight into the hologram.

## Run
Serve the repo root and open http://localhost:8000/holo-card/ (see the repo README). Add `?v=components` for a batch of components (see below).

## Sequence (unfold, 3300 ms)
| ms | |
|---|---|
| 0–460 | The frame opens the way the HUD toasts do: a single + blinks on, spreads into a line, and the line opens vertically into the card |
| 380–560 | As the card finishes opening, the 3 × 3 grid flickers on (380–560) and the tab slides in on the top-right corner (420–520) |
| 480–700 | BOOTING types on, its dots cycling. The progress bar appears and fills in uneven steps until 2450, then goes |
| 540–780 | Four orange dots blink where the diamonds will be, then four solid diamonds pop, with two darker copies sliding out beneath each one |
| 920–1520 | **Defragmentation.** The diamonds break into a lattice of small diamond dots in halftone bands, with small stacked blocks on their axes, and dim a little |
| 1520–1960 | The lattice converges into one larger, dim diamond halo |
| 1900–2450 | A small solid diamond pops at the centre, and a wave runs out through the halo |
| 2500–3300 | **Hologram.** The halo's dots lift off and fly into the module's point cloud, changing from orange to cream as they arrive. The core fades as they go |
| 2620–3080 | BOOTING decodes to the module's name (LEAP). MODULE READY TO PRINT types in where the bar was, and the key (F5) appears on the tab |

It then holds for 2.6 s with the hologram turning, once every 12 s. From 3080 the key blinks once a second until the fold: F5 is at full opacity for 600 ms, then cuts to 30 % for 400 ms, with no fade, glow or change of size. At the fold it flickers off from whichever state it is in. The blink is off under reduced motion.

**Fold, 530 ms.** The point cloud dissolves in reverse order of arrival (0–180) and the text flickers off (0–120). The grid, dots and tab go (80–180), the card closes to a line (160–330), the line shrinks to a + (300–470), and the + blinks off.

## Components
The same card, boot and timing, for components. Where the module's hologram would be, each component's icon resolves out of the halo as points, the outline solid and the body on a checker dither, and turns gently about its own upright.

- **Grid.** One kind fills the space (104 px). Two sit side by side (76 px), three in a row (58 px), four in a 2 × 2 grid (62 px). Past four kinds, the last cell becomes +N.
- **Counts.** With several kinds, each icon with more than one unit gets ×n at its lower right; a single kind carries its count in the label instead. Counts and +N flicker on with the caption.
- **Text.** One kind: its name and count as the label (THRUSTER ×4) under COMPONENT READY TO PRINT. Several: the total as the label (8 PARTS) under COMPONENTS READY TO PRINT. Both are guesses.
- **Icons.** Placeholders on a 24 grid (`PARTS` in `index.html`), the toast's set. Swap in the real ones there.
- **Content.** Pick it in the bar, or with `?v=one`, `stack`, `two`, `four` or `seven` (`?v=components` is four, `?v=module` the module card).

## Look
- **Card.** 300 × 300 at the 2000 px reference scale, docked on the left under the Objectives panel and lined up with its card (x 33, y 236), near black at 86 %. Cream frame (238, 220, 176) with full top and bottom edges and short side drops, as in the storyboard, plus a faint dark halo so it holds on bright sky. A faint 3 × 3 grid over a subtle dot grid (1 px cream dots at 13 %, on the toasts' 20.9 px pitch, filling in from the centre out with the grid), and a solid cream tab on the top-right corner that carries the key. The tab sits flush with the outer edge of the frame line and runs into the top line.
- **Boot icon.** EVE orange. Diamonds, dots and blocks are all diamonds, and the solid ones carry two darker stacked copies, as in the video.
- **Hologram.** A point cloud only: points along the module's edges, a sparse scatter on its faces and a few strays. No lines, beams, scan lines or circles. Seen slightly from above, with far-side points dimmer and a light shimmer. The shape is a placeholder (`MODEL` in `index.html`).
- **Type.** Disket Mono. The label is 15 px, the key 14 px, the caption 8.5 px.

## Controls
| | |
|---|---|
| R | replay |
| P or Space | pause |
| ← / → | step a frame, or 100 ms with Shift |
| Z | close-up on the card, or the whole screen |
| D | hide the controls |
| `?bg=screen` | play it over the game screen (`../toast/screen.webp`) instead of the dark background |
| `?full` | start with the whole screen instead of the close-up |

The bar at the bottom also has the content (module or components), a scrubber, speeds, loop and the background.

Everything is a function of the take time, so scrubbing shows any frame. The hologram's turn and shimmer run on their own clock, which stops when paused.
