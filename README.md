# UI touch-ups

Small interactive prototypes for EVE Frontier HUD and UI details. Each one lives in its own folder.

| Prototype | |
|---|---|
| [`toast/`](toast/) | HUD notification toasts and their fold / unfold animation: the centred refinery READY toast, the left-docked MODULE READY TO PRINT toast (`toast/?v=module`), the same toast with a holographic 3D model of the module (`toast/?v=holo`) and the TARGET INVALID alert (`toast/?v=invalid`) |
| [`holo-card/`](holo-card/) | A card version of MODULE READY TO PRINT, and of COMPONENTS READY TO PRINT (`holo-card/?v=components`, or `?v=one`, `stack`, `two`, `seven`): the card boots with the orange defragmentation animation, then its lattice reassembles into a turning point-cloud hologram of the module, or a grid of component icons |
| [`respawn/`](respawn/) | The Reawaken (respawn) screen: pick a Crèche or Wilderness spawn point straight on the map. `?n=few`, `some` or `many` sets how many points exist (2, 7 or 26), to show how it scales |

## Run locally
Serve the repo root and open a prototype's folder:
```bash
python3 -m http.server 8000
```
Then go to http://localhost:8000/toast/.

## Deploy (Vercel)
The site is static. Import the repo with the framework preset set to **Other**, no build command, and the repo root as the output directory. The root `index.html` lists the prototypes, and each folder is served at its own path (for example `/toast/`). `vercel.json` turns on trailing slashes so that `/toast` redirects to `/toast/` and the prototypes' relative asset paths resolve.
