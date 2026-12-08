# Reawaken (respawn)

A redesign of the respawn screen (SELECT REAWAKENING LOCATION). It is set up to scale from today's two spawn points to many.

## What changed from the game's panel
- **Modes.** Public Spawn and Solo Spawn become two types of spawn point: **Crèche** ("Awaken in a Crèche, among others.") and **Wilderness** ("Awaken alone. High variance in local conditions.").
- **Shell and Assembly.** Each type comes with what you awaken as: a shell and an Assembly, shown together under its description as two small framed thumbnails with their names. They are part of the option, not a separate choice. Crèche gives a Blank shell and **Root**, Wilderness a Blank shell and **Carver**, so you see both before you choose. The thumbnails are placeholders (`SHELL` and `SHIPS` in `index.html`) until the real renders are in; each type names its own shell in `TYPES`, so the shells can differ per type later.
- **Removed.** The module and cargo lists, the Crèche III / Wrecked Vessel tabs and the Public / Solo tabs.
- **Language.** Everything is in-universe, as the player is inside the simulation here. The Insertion screen's layout patterns are reused (title with one-line description, amber header rules, a square reticle, the red bracketed action), but not its Assembly Foundation wording.

## How it scales
A spawn point is a place on the map with a type. The type sets the description, the shell and the Assembly.
- **List.** One group per type. Each lists its nearest three points (a Crèche by name and system, a Wilderness site by system alone, each with its distance from where the vessel was lost) and "+ N more on the map". A new type, such as a Refuge, is one more entry in `TYPES` in `index.html`.
- **Map.** Every point is a marker: ◇ for a Crèche, ○ for Wilderness. Hovering one shows its name and a ghost reticle. Clicking one selects it. If it's further away than the listed three, it takes the last row of its group.
- **Selection.** The square reticle glides to the selected point, and a hairline joins it to its row. Points and groups of the other type dim.
- **Default.** The nearest Crèche is selected on open, so most players only need to hold Awaken.

## Controls
| | |
|---|---|
| Click a row or marker | select it |
| ↑ / ↓ | move through the listed rows |
| Hold Space, Enter or `[ AWAKEN ]` | awaken (1.1 s; letting go early drains the fill) |
| Tab, then Enter | pick the focused row |
| R | reset after awakening |
| `?n=few` / `some` / `many` | 2 points (today), 7, or 26. The buttons at the bottom left do the same |

The map is generated from a fixed seed. It is not real Frontier data.
