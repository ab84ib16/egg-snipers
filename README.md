# Egg Snipers – Android Web Prototype

This is a first playable single-player prototype for Chrome on Android.

## Files
- `index.html` – complete game (Three.js is loaded from jsDelivr CDN)
- `README.md` – setup and publishing instructions

## Easiest free publishing route: GitHub Pages
1. Create/sign into GitHub.
2. Create a public repository named `egg-snipers`.
3. Upload `index.html` to the repository root.
4. Open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
6. Wait for the Pages URL to appear. Open it in Chrome on the tablet.
7. In Chrome, use menu ⋮ → Add to Home screen if you want an app-like shortcut.

## Controls
- Rotate to landscape.
- Left joystick moves.
- Drag the right side of the screen to look.
- Collect picks up an egg within range (maximum 3).
- Bank Eggs works near either coloured vault.
- Scope toggles zoom.
- Fire can stun a bot if the crosshair is on it.
- Reload restores five rounds.
- Reset clears local coin and banked-egg totals.

## Prototype scope and limitations
- Single-player only; no online multiplayer.
- Bots are simple moving targets, not full AI.
- Tagging stuns bots; stealing eggs from bots is not implemented yet.
- Coins and banked egg totals are stored in this browser on this device.
- No cloud save, account system, matchmaking or anti-cheat.
- The rifle and arena are procedural low-poly models.
- Internet access is required to load Three.js from the CDN.
- This is an early prototype and should be tested on the target tablet. Performance depends on its browser and graphics hardware.
