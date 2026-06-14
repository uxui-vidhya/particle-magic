# AR Hand Gesture Particle Controller

A 3D particle sphere you control with your hands, in real time, through your
webcam. Built with **Three.js** (rendering) and **MediaPipe Hands** (tracking).
Everything lives in a single `index.html` — no build step, no dependencies to
install.

![gestures](https://img.shields.io/badge/gestures-rotate%20%7C%20scale%20%7C%20blast-6366f1)

## Controls

| Gesture | Effect |
| --- | --- |
| Move your hand | Rotate the sphere |
| Spread / close fingers | Scale the sphere |
| 🙌 Two hands apart / together | Stretch the sphere |
| ✊✊ Both fists | 💥 Blast (red glow) then smooth reborn |
| 👍 Thumbs up | Particle burst |
| ✌️ Peace / Victory | Glows cyan |

The top-left chip shows tracking status; the bottom-center label shows the
current gesture; a mirrored webcam preview with the hand skeleton sits in the
bottom-right.

---

## Run it locally

> ⚠️ The webcam only works over **`http://localhost`** or **`https://`**.
> Opening the file directly (a `file://` path) will **not** get camera access.

Pick whichever you have installed — both serve the folder, then you open the URL
in **Chrome**.

### Option A — Node (npm)
```bash
npm run dev
```
…then open <http://localhost:8000>. (Uses `npx serve`; nothing to install.)

### Option B — Python (already on macOS/Linux)
```bash
python3 -m http.server 8000
```
…then open <http://localhost:8000>.

Stop the server any time with `Ctrl+C`.

---

## Run it with zero setup (GitHub Pages)

Host it for free over HTTPS so anyone can use it from a link — no terminal:

1. Push this repo to GitHub.
2. Repo → **Settings → Pages**.
3. **Source:** Deploy from a branch → **Branch:** `main` → **/(root)** → **Save**.
4. Wait ~1 minute, then visit `https://<your-username>.github.io/<repo-name>/`.

Camera works because Pages serves over HTTPS. ✅

---

## Notes
- Best experience in **Chrome** (MediaPipe Hands is most reliable there).
- Make sure no other app is using your webcam.
- Good lighting + hand held ~1–2 ft from the camera improves tracking.
