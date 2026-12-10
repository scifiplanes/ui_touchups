# Reawaken (respawn)

A redesign of the respawn screen (SELECT REAWAKENING LOCATION). It is set up to scale from today's two spawn points to many.

## What changed from the game's panel
- **Modes.** Public Spawn and Solo Spawn become two types of spawn point: **Crèche** and **Wilderness**. The name carries the meaning, so there is no description line.
- **On the map, not in a panel.** There is no side list. Choices are callouts pinned to points on the map by leader lines, using the Insertion screen's diegetic callout pattern, so the choice reads as part of the space you are waking into.
- **Shell and Assembly.** Each callout shows what that point awakens you as: a shell and an Assembly, as small point clouds (points along the outlines and detail lines, a sparse scatter on the faces, as on the holograms) with the Assembly's name. Only the selected point's hologram is live, shimmering as a few points drop out and return; the other callouts' are dimmer stills. They are part of the option, not a separate choice. Crèche gives a Blank shell and **Root**, Wilderness a Blank shell and **Carver**. The silhouettes the clouds are sampled from are placeholders (`SHELL` and `SHIPS` in `index.html`) until the real renders are in; each type names its own shell in `TYPES`, so the shells can differ per type later.
- **Details, on demand.** The selected callout has a quiet DETAILS row above AWAKEN (or press I). It opens the callout wider, with a larger hologram of the shell and Assembly and what the Assembly wakes with: its modules and its cargo, in two columns. LESS closes it. It stays open as you move between points, so you can compare them, and the callout is placed again at its new size. The loadouts are placeholders (`modules` and `cargo` in `TYPES`).
- **Removed.** The always-on module and cargo lists (they now live behind Details), the Crèche III / Wrecked Vessel tabs and the Public / Solo tabs.
- **Language.** Everything is in-universe, as the player is inside the simulation here. The Insertion screen's patterns are reused (callouts, a square reticle, red for the selection), but not its Assembly Foundation wording.

## How it scales
A spawn point is a place on the map with a type. The type sets the shell and the Assembly. A new type, such as a Refuge, is one more entry in `TYPES` in `index.html`: its shell and Assembly, its mark (diamond, circle or square) and colour on the map, the key and the callout, whether its points are named, and how many there are at each prototype size. Tested with a third type: three callouts place cleanly for every selection at 1280×800 and 1600×900, and ← / → cycle through all three types.
- **Callouts.** One per type: on the selected point if it is that type, otherwise on that type's nearest point. Each shows the point's name (a Crèche) or its type (Wilderness), its system and distance in whole light years from where the vessel was lost, and its shell and Assembly. The selected callout has a red frame and carries AWAKEN. Callouts sit up-right of their point by default. They move to another corner, or out on a longer leader, to stay on screen, clear of each other, the "Vessel lost" mark and the route, and off as few other markers as they can.
- **Markers.** Every other point is a marker: ◇ for a Crèche, ○ for Wilderness. Hovering one shows its name and distance, a ghost reticle and a faint ghost route from where the vessel was lost, to compare against the selected route. Clicking one selects it and moves its type's callout to it. The counts per type are under the title.
- **What's clickable.** Callouts are framed and light up on hover; markers are bright on the map. AWAKEN is the one solid button. The shell and Assembly art and the leader lines have no frame.
- **Selection.** The square reticle glides to the selected point, and a dashed red route follows it from where the vessel was lost, so the distance reads on the map and not just as a number. A 20 LY scale bar sits bottom right; the map keeps one shape at every window size (`ASPECT` in `index.html`), so a light year is the same length in every direction and the bar holds for any route. The new callout's leader draws out from the point, then the callout fades in. The screen opens the same way, one callout after the other. Markers of the other types dim, except the ones with a callout.
- **Awakening.** The route's dashes drift slowly toward the selection, and speed up and brighten while AWAKEN is held, and the reticle closes in on the point. When the hold completes, everything but the route and the reticle fades, then the screen goes to black with the point and its Assembly. The drift, the shimmer and the leader draw are off under reduced motion.
- **Default.** The nearest Crèche is selected on open, so most players only need to hold Awaken.
- **Screen size.** Up to 1920×1080 the screen is drawn 1:1 and the map fills the window. Above that, the map, callouts, text and controls scale up together from a 1920×1080 layout (`UI_BASE` in `index.html`), so a 1440p or 4K screen shows the same layout, not small text on a larger map. The map is never stretched: on an ultrawide or a 4:3 screen it stays centred, and the extra space shows the systems around it (a second seeded field, so the map and its distances never change with the window). Callout placement and distance accuracy are checked for every point at 1280×800, 1366×768, 1600×900, 1600×1200, 1920×1080, 2560×1440 and 3440×1440.

## Controls
| | |
|---|---|
| Click a callout or marker | select it |
| ↑ / ↓ | move through every point, nearest first |
| ← / → | jump to the next type's nearest point |
| I, or DETAILS | open or close the selected point's details |
| Hold Space, Enter or AWAKEN | awaken (1.1 s; letting go early drains the fill) |
| Tab, then Enter or Space | Tab goes to DETAILS and AWAKEN, then the other callout; Enter or Space picks the callout and moves focus to its AWAKEN |
| R | reset after awakening |
| `?n=few` / `some` / `many` | 2 points (today), 7, or 26. The buttons at the bottom left do the same |

The map is generated from a fixed seed. It is not real Frontier data.
