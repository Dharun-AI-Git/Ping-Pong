# PortalTab

Two browser windows. One ball.

Two things live in this repo:

| | Link | What it is |
|---|---|---|
| **PortalTab** | [`/`](https://USERNAME.github.io/REPO/) | A physics sandbox that hands a sphere between two browser windows over `BroadcastChannel`. Put the windows side by side and the shared edge becomes a portal. |
| **PortalTab Pong** | [`/portaltab-pong.html`](https://USERNAME.github.io/REPO/portaltab-pong.html) | The same idea across two separate **machines**, over WebRTC. Two players, two codes, one court. |

![PortalTab](media/portaltab-hero.png)

---

## PortalTab — the sandbox

Open the page, then open it again in a second window. Drag the two windows side by side so their
viewport edges touch.

- Each window broadcasts its desktop geometry (`screenX`, `screenY`, `innerWidth`, `innerHeight`,
  plus a `chromeOffsetY` correction) over `BroadcastChannel('portaltab-sync')`.
- When the ball reaches the shared edge it hands off to the neighbour in **shared screen-space
  coordinates**, so it keeps its vertical position, its velocity and its angle.
- Active edges glow blue (entrance) or orange (exit). Close a window and a heartbeat timeout
  collapses the portal back into a solid wall in about 1.4 seconds.

Drag back from the sphere and release to launch it. `Space` resets it, `R` opens the geometry readout.

Vanilla HTML, CSS and JavaScript. One file, no dependencies, no physics engine.

## PortalTab Pong — two machines

Open `/portaltab-pong.html` on both computers.

1. Player 1 clicks **Host a game** and gets a `PT1-…` code.
2. Send that code to player 2 by chat.
3. Player 2 clicks **Join a game**, pastes it, clicks **Generate reply**, and sends the reply back.
4. Player 1 pastes the reply and clicks **Connect**.

That code exchange is the WebRTC signalling — after it the two browsers talk directly. No server,
no account, no install.

The host is the blue paddle, the guest the orange one. The host simulates the ball and sends 60
snapshots a second; the guest sends its paddle the same way. First to 7 wins.

> Works reliably on the same Wi-Fi. Across the internet it usually works, but a strict corporate or
> carrier NAT will block it — that needs a TURN relay, which this build doesn't include.

---

## Files

```
index.html              the sandbox (single file)
portaltab-pong.html     the two-machine pong (single file)
SUBMISSION.md           write-up: requirements, handoff explanation, verification log
media/                  screenshots and the demo video used above
.nojekyll               skip Jekyll processing on GitHub Pages
```

## Publish this on GitHub Pages

```bash
git init -b main
git add .
git commit -m "PortalTab"
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

Then either use the web UI — **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` →
Save** — or run:

```bash
gh api --method POST repos/USERNAME/REPO/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

The site goes live at `https://USERNAME.github.io/REPO/` after a minute or so.

Both pages need HTTPS for `BroadcastChannel` and the clipboard to behave, and GitHub Pages gives
you that for free.

## Local preview

```bash
python3 -m http.server 8000
# http://localhost:8000/                    the sandbox
# http://localhost:8000/portaltab-pong.html the pong
```

Opening the files directly with `file://` also works in Chrome, Edge and Firefox.
