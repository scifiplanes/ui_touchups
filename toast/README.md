# HUD toast: fold / unfold

A notification toast for the in-flight HUD and how it opens and closes. It is based on the refinery **READY** toast in the reference screenshot (`ref.webp`).

## Run
Serve the repo root (for example `python3 -m http.server 8000`) and open http://localhost:8000/toast/, or open `index.html` directly.

## Variants
Pick the variant in the panel, or open the page with `?v=ready` or `?v=module`. Both use the same frame, motion and timing tables.

| Variant | |
|---|---|
| `ready` | The refinery **READY** toast, centred in the HUD. It unfolds outward both ways from its centre |
| `module` | **MODULE READY TO PRINT**, a redesign of the left-docked toast in the second reference shot. It unfolds rightward from its left edge |

### Module ready to print
The original was an opaque black card with an orange bar down its left edge. The redesign keeps that card's content and puts it in the READY toast's frame, with its docked side marked by a bracket:
- **Position.** The panel lines up with the Objectives card above it (x 33 to 262). The left bracket then falls on the Objectives header's edge (x 22.6), where the original orange bar was.
- **Frame.** On the left, a `[` bracket replaces the crosses. Its upright is the left rail, 10.4 px outside the panel, the mirror of the right rail. It reaches 6 px past the panel's top and bottom, and its 1 px arms sit on the same line as the right crosses' horizontal arms. The arms stop on the column where a left cross would be centred, 6 px outside the panel. On the right, the crosses and rail are as on READY. Neither rail has a tick.
- **Panel.** 229 × 65, with the same 44 % black fill and dot grid as READY. It grows to the right for longer text.
- **Content.** Everything is left-aligned. The 20 px printer icon sits 12 px from the panel's left edge. The title in Disket Mono (11 px, 7.1 px advance) and the item name in mono (9.4 px) start 44 px in. The key hint sits below them.
- **Motion.** It uses the READY timings, anchored at the docked edge. A single + appears there and runs rightward, drawing the scan line. It then splits into the right-hand corner crosses as the panel opens, and the bracket fades in with the vertical opening. The dot grid fills in from left to right, and the item name decodes just behind the title. The fold reverses all of this, and the + runs back to the docked edge before it blinks off.

## Anatomy (ready)
All sizes are in reference-screenshot pixels. The screenshot was 2000 px wide, and the backgrounds here are a 960 × 480 crop of it at the same scale.

| Part | Spec |
|---|---|
| Panel | 195.4 × 59, black at 44 %. Grows to fit long text, keeping at least 20 px of padding on each side |
| Dot grid | 1 px dots on a 20.9 px pitch, 3 rows, centred, 20 % ivory |
| Corner crosses | 11 px plus signs, centred 6 px outside each panel corner |
| Side rails | 1 px lines 10.4 px outside the panel, full panel height, with a 9 px tick pointing outward at mid-height |
| Title row | 18 px icon, an 8.6 px gap, then the title in Disket Mono at 12 px (8 px advance), centred 6.5 px above the panel's middle |
| Hint | Mono at 9.4 px (5.3 px advance), with the key in a 1 px outlined keycap, centred 19 px below the panel's middle |

## Motion
**Unfold, 760 ms.** It starts as a single + that blinks on at the anchor. The + splits into two that spread sideways, drawing a bright 1 px scan line between them (ease-out quint). Each + then splits again: the line becomes top and bottom edges that open the panel vertically, carrying the crosses out to the corners, and the side rails fade in as it opens. Once the panel is nearly open, the rails' mid-height ticks extend outward. After that, the dot grid fills in from the centre outward, the icon flickers on, the title decodes left to right and the hint types on behind a block cursor.

**Fold, 420 ms.** This is the unfold in reverse, and faster. The content flickers off and the rail ticks retract. The panel collapses to a line (ease-in cubic), the line shrinks to a point (ease-in-out cubic) as the crosses merge back into a single +, and the + blinks off.

| Unfold | ms | Easing |
|---|---|---|
| Single + blips on | 0–90 | stepped flicker |
| Spreads horizontally | 40–300 | outQuint |
| Opens vertically | 230–450 | outQuint |
| Scan edges glow, then fade | 40–520 | 60 ms in, 120 ms out |
| Rail ticks extend | 440–540 | outCubic |
| Dot grid | 360–560 | centre-out, flicker on arrival |
| Icon | 400–520 | stepped flicker |
| Title decodes | 420–700 | 3 scrambled glyphs run ahead of the lock |
| Hint types on | 500–760 | linear |

| Fold | ms | Easing |
|---|---|---|
| Content flickers off | 0–100 | stepped flicker |
| Rail ticks retract | 0–70 | inCubic |
| Collapses to a line | 70–230 | inCubic |
| Line shrinks to a point | 200–360 | inOutCubic |
| Point blips off | 340–420 | stepped flicker |

**Interruptions.** The fold and the unfold trace the same shape path, so either one can take over from the other at any moment. It starts from the point on its own timeline that matches the current shape, so nothing jumps.

**Reduced motion.** A 150 ms fade, with no geometry animation.

The `UNF` and `FLD` tables at the top of the script in `index.html` drive both the animation and the timing strip at the bottom of the page. To change the timing, edit those tables.

## Controls
| Key | |
|---|---|
| Space | unfold / fold (manual, interruptible) |
| R | replay the scripted take (unfold, hold, fold) |
| P | pause |
| ← / → | step one frame, or 100 ms with Shift |
| 1–4 | speed 1×, ½×, ¼×, ⅒× |
| C (hold) | hide the prototype to compare with the screenshot |
| D | hide the UI |

The panel also has tempo multipliers for the unfold and the fold, the hold time, zoom, the background (the cleaned screenshot, the original screenshot or a flat haze) and editable message text.

## Files
| File | |
|---|---|
| `index.html` | The whole prototype |
| `fonts.css` | Disket Mono, embedded |
| `ref.webp` | Crop of the reference screenshot around the toast, including the original toast and the red annotation |
| `ref-clean.webp` | The same crop with the toast and annotation painted out, used as the default background |
| `module-ref.webp`, `module-ref-clean.webp` | The same pair for the module toast: a 720 × 480 crop around it, taken from the second reference shot |
