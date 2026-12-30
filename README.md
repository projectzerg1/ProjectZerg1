# ANIME VR — Final prototype

Static web app for GitHub Pages. Uses MediaPipe Hand Landmarker (21 landmarks per hand) and canvas effects anchored to tracked fingertips.

## Run locally
Serve this folder over HTTPS or localhost (camera access is blocked on ordinary HTTP):
- `python -m http.server 8000`
- Open `http://localhost:8000`

## Publish on GitHub Pages
1. Create a public GitHub repository named `anime-vr`.
2. Upload `index.html` and this README to the repository root.
3. Repository Settings → Pages → Deploy from a branch → `main` / `/(root)` → Save.
4. Open the Pages URL and allow camera access.

## Gesture mapping
- One raised finger: Gojo Blue
- Two raised fingers: Chidori
- Three raised fingers: Wind Style
- Open palm: Rasengan
- Fist: Gojo Red
- Two fists close together: Hollow Purple
- Two open palms close: Water Dragon
- Two V-signs close: Fire Style: Fireball
- Hand seal / pinch: Shadow Clone / Infinity

This is a working starter prototype, not a fully trained anime-jutsu classifier. Several moves share simple pose heuristics and should be calibrated with real recordings. Camera depth is estimated visually, not measured by a depth sensor. MediaPipe assets load from public CDNs, so internet is required.
