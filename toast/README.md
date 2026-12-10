# HUD toast: fold / unfold

A notification toast for the in-flight HUD and how it opens and closes. It is based on the refinery **READY** toast in the reference screenshot (`ref.webp`).

## Run
Serve the repo root (for example `python3 -m http.server 8000`) and open http://localhost:8000/toast/, or open `index.html` directly.

## Variants
Pick the variant in the panel, or open the page with `?v=ready`, `?v=module`, `?v=holo`, `?v=components` or `?v=invalid`. All five share the motion and timing tables. READY, module, holo and components also share the frame.

| Variant | |
|---|---|
| `ready` | The refinery **READY** toast, centred in the HUD. It unfolds outward both ways from its centre |
| `module` | **MODULE READY TO PRINT**, a redesign of the left-docked toast in the second reference shot. It unfolds rightward from its left edge |
| `holo` | **MODULE READY TO PRINT** with a holographic 3D model of the module, projected out past the right rail |
| `components` | **COMPONENT(S) READY TO PRINT**, the module toast for one or several components: the first one's icon leads, the rest sit in a tray under its name |
| `invalid` | **TARGET INVALID**, an alert centred above the reticle. It's a simplified take on the NETWORK DIAGNOSTICS / OFFLINE alert in the third reference shot |

### Full screen
Tick **Full screen** in the panel, press F, or add `&full` to the URL. Every variant then plays on one whole game screen (`screen.webp`), at its real position and size: READY above the reticle, the module toast under the Objectives panel, and TARGET INVALID above the reticle at the other shots' scale. The zoom slider still zooms in on the toast from there. Press D to hide the panel and strip for an unobstructed view.

`screen.webp` is the first reference shot with these removed: the window title bar (character name), the INSIDER dev menu, the EARLY DEVELOPMENT BUILD watermark, the chat tabs and message, the original READY toast and the red annotation. Everything else on it is the game's HUD as captured.

### Module ready to print
The original was an opaque black card with an orange bar down its left edge. The redesign keeps that card's content and puts it in the READY toast's frame, with its docked side marked by a bracket:
- **Position.** The panel lines up with the Objectives card above it (x 33 to 262). The left bracket then falls on the Objectives header's edge (x 22.6), where the original orange bar was.
- **Frame.** On the left, a `[` bracket replaces the crosses. Its upright is the left rail, 10.4 px outside the panel, the mirror of the right rail. It reaches 6 px past the panel's top and bottom, and its 1 px arms sit on the same line as the right crosses' horizontal arms. The arms stop on the column where a left cross would be centred, 6 px outside the panel. On the right, the crosses and rail are as on READY. Neither rail has a tick.
- **Panel.** 229 × 65, with the same 44 % black fill and dot grid as READY. It grows to the right for longer text.
- **Content.** Everything is left-aligned. The 20 px printer icon sits 12 px from the panel's left edge. The title in Disket Mono (11 px, 7.1 px advance) and the item name in mono (9.4 px) start 44 px in. The key hint sits below them.
- **Motion.** It uses the READY timings, anchored at the docked edge. A single + appears there and runs rightward, drawing the scan line. It then splits into the right-hand corner crosses as the panel opens, and the bracket fades in with the vertical opening. The dot grid fills in from left to right, and the item name decodes just behind the title. The fold reverses all of this, and the + runs back to the docked edge before it blinks off.

### Module ready, with hologram
The module toast, unchanged, with a turning holographic model of the module beside it.
- **Placement.** The model floats past the right rail, centred 58 px out from it and level with the panel's middle. The panel keeps its size, so it still lines up with the Objectives card. It isn't drawn as a literal projection: there's no emitter or beam, the model simply resolves beside the toast.
- **Model.** A point cloud, drawn in the page (SVG, no libraries), so it stays crisp at any zoom. Points run along the module's edges, a sparser scatter covers its faces, and a few faint strays drift around it. It's seen slightly from above (22°), with a touch of perspective, and turns once every 12 s. Points on the far side, and those on the faces, are dimmer than the near edges. A few points shimmer at any moment, and now and then the whole cloud dims to about half for a tenth of a second. There are no lines, scan lines or circles. The shape is a placeholder (`MODEL` in `index.html`) until the real module geometry is in.
- **Colour.** The HUD's ivory by default. Tick **Cyan hologram** in the panel to compare a cyan tint, which would be a new colour for this HUD.
- **Motion.** Once the panel is open (480–900 ms), the points resolve one by one in random order, each bright for a moment as it arrives. This stretches this variant's unfold to 900 ms. On the fold the cloud dissolves the same way in reverse (0–60 ms), and is gone before the panel starts to collapse at 70 ms. The model keeps turning while it holds, and stops when the prototype is paused. With reduced motion it doesn't turn or shimmer: it fades in and out with the rest of the toast.

### Components ready to print
The module toast, for components. It handles one component or a batch. Superseded by the holo card's components version (`holo-card/?v=components`); kept here for reference and left off the index.
- **Lead.** The first component's icon replaces the printer icon, at 34 px instead of 20, 12 px from the panel's left edge. The title and the lead component's name, with its count (Antenna ×2), start 58 px in. With one component the toast is the module toast's size, 65 px tall.
- **Tray.** Any other components in the batch sit in a row of 13 px icons under the lead's name, 5 px apart. After three icons the rest become +N, so the tray never holds more than four items. The tray adds its row to the panel's height (84 px in all). The panel keeps its top edge under the Objectives card and grows downward, and the hint moves down with it.
- **Icons.** Drawn in the style of the component icon set: a solid outline over a dithered body (a checker of small squares), with detail lines on top, in the HUD's cream. The seven in `PARTS` in `index.html` (Antenna, Booster, Cargo Container, Thruster, Hatch, Engine and Headlight) are placeholders to swap for the real icons.
- **Motion.** As the module toast, plus one segment: the tray's icons and the +N flicker on one after another, left to right (560–820). That stretches this variant's unfold to 820 ms. They go with the rest of the content on the fold.
- **Presets.** One component, one component ×4, four components and seven (three icons and +3). The title is a guess that mirrors the module toast, COMPONENT READY TO PRINT, plural for a batch. It can be edited in the panel.

### Target invalid
This variant follows the NETWORK DIAGNOSTICS / OFFLINE alert, simplified. Sizes are in the third reference shot's pixels, which are 1.67× the other two shots' pixels.
- **Kept.** The split `< >` chevrons: four solid strips with flat horizontal ends. Each half runs from the tip, 6.9 px off the midline, 52 px inward and 90.75 px out, and the tips sit ±172.5 px from the centre. Also kept: the two text lines either side of a 170 px rule.
- **Proportions.** The text keeps its size, but the rest of the frame is drawn at 0.6 of the reference's size: chevrons, the rule and the gaps. That way the text fills more of the frame (`FRAME` in `index.html`). The sizes in the bullet above are the reference's, before that scaling.
- **Simplified.** The strips are 14 px wide instead of 17, without the small labels and notches. All four × marks, their side lines, and the tick rows above and below are gone.
- **Type.** Disket Mono, like the other toasts, at 15 px. The first line is white. The status sits on a chip, widely letter-spaced.
- **Colour.** The HUD's warning colour is BSOD blue, rgb(23, 38, 199). As in the rest of the HUD it's a fill under light text, rgb(221, 225, 245), never a text colour, because blue text doesn't read on the dark rock. The chevron strips and the status chip use it, as does the × that seeds the motion. The rule and first line stay neutral.
- **Scrim.** A 55 % black scrim fills the space between the chevrons so the alert reads on bright sky. With white text it measures about 6:1 over the brightest sky in the reference. Its slanted sides run parallel to the strips and reach halfway under them, along their centre line. Its top and bottom are set in from the strips' ends by half a strip width, so the ends overlap it by half as well (`OVERLAP` in `index.html`). Across the gap between a chevron's two halves it has a short vertical edge rather than a point. It carries a padding grid at the other toasts' pitch, but made of tiny × marks (2.5 px across, about 1.5 px at the other toasts' scale) instead of dots. The middle row is left out along the rule, so no × sits on it. The grid fills in from the centre outward.
- **Fit.** If the text is wider than the reference, the rule grows to clear it by 10 px, and the chevron tips sit 36 px beyond the rule (60 px at the reference's size).
- **Motion.** It uses the same timing table, mapped to this shape. A single blue × blinks on at the centre. The rule draws outward from it, the × fades as the rule grows, and the chevron tips slide out from the centre. Each chevron half then draws along its diagonal from the tip, and the scrim opens with them. The × grid fills in, and the first line decodes. Then the status chip flickers on and the status types into it. Once typed, the status blinks twice: chip and text go off, on and off again in 60 ms steps (820–1000), then stay on. That stretches this variant's unfold to 1000 ms. The fold runs in reverse: the rule shrinks back to the ×, which blinks off. The strip relabels its rows for this variant and leaves out the icon and side-line rows, which this variant doesn't have.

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
| Scan edges glow, fade | 40–520 | 60 ms in, 120 ms out |
| Rail ticks extend | 440–540 | outCubic |
| Dot grid | 360–560 | centre-out, flicker on arrival |
| Icon | 400–520 | stepped flicker |
| Title decodes | 420–700 | 3 scrambled glyphs run ahead of the lock |
| Hint types on | 500–760 | linear |
| Status blinks twice (TARGET INVALID only) | 820–1000 | off, on, off, 60 ms each, then on |
| Hologram resolves (holo only) | 480–900 | point by point, in random order |
| Tray icons flicker on (components only) | 560–820 | stepped flicker, left to right |

| Fold | ms | Easing |
|---|---|---|
| Content flickers off | 0–100 | stepped flicker |
| Hologram dissolves (holo only) | 0–60 | point by point, reverse of the unfold |
| Rail ticks retract | 0–70 | inCubic |
| Collapses to a line | 70–230 | inCubic |
| Line shrinks to a point | 200–360 | inOutCubic |
| Single + blips off | 340–420 | stepped flicker |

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
| F | full screen: the toast in context on the whole game screen |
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
| `screen.webp` | The whole game screen used by the full-screen view (2000 × 985), with the dev-build details listed above painted out |
| `invalid-ref.webp`, `invalid-ref-clean.webp` | The same pair for the target-invalid alert, a 720 × 480 crop around the NETWORK DIAGNOSTICS alert, which is painted out of the clean version |
