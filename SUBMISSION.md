# PortalTab — Submission

**Script Wars 2026 · Task 03 · Two-window cross-tab physics sandbox**
Single file, vanilla HTML + CSS + JS, zero dependencies, no physics engine.

---

## Quick start

| # | Step |
|---|------|
| 1 | Save `index.html` anywhere (Desktop is fine). |
| 2 | Double-click it — it opens in your default browser. Chrome, Edge, Firefox and Safari all work. |
| 3 | Snap this window to the **left half** of the screen. |
| 4 | Open the **same file** a second time (`Ctrl`/`Cmd` + `N`, then drag the file in — or just double-click it again). |
| 5 | Snap the second window to the **right half** so the two viewport edges touch (a gap of up to 56 px still counts). |
| 6 | Watch the edges: window A's **right** edge turns **orange** (EXIT), window B's **left** edge turns **blue** (ENTRANCE). The peer pill reads **Connected**. |
| 7 | Press on the sphere, drag **backwards**, release. The sphere flies the opposite way (slingshot). |
| 8 | Drive it into a glowing edge — it leaves A and appears in B at the same height, at the same speed, with the same angle. `Transfers` ticks up in both windows. |
| 9 | Close window B. Within ~1.4 s window A's orange edge collapses back to a solid wall and the pill flips to **Peer Lost**. |

Keyboard: `Space` resets the sphere · `R` toggles the reposition diagnostic.
If you need a same-origin server instead of `file://`, run `python3 -m http.server` in the folder and open `http://localhost:8000/index.html` twice.

---

## Requirement coverage

### Checkpoint 1 — Physics & peer discovery (100 pts)

| Requirement | Where | Notes |
|---|---|---|
| Ball on an HTML5 `<canvas>` bouncing off viewport walls | `stepPhysics(dt)` | Canvas `#chamber`, full viewport, DPR-aware. |
| Frame-rate-independent motion (`rAF` + delta time) | `frame(ts)`, `stepPhysics(dt)` | Velocities in px/**second**; `dt` from the rAF timestamp, clamped to 50 ms so a backgrounded tab cannot tunnel the sphere through a wall. |
| Click-and-flick launching (pointer drag → release) | `onPointerDown` / `onPointerMove` / `onPointerUp` → `flickLaunch(dx, dy)` | Tension band from the sphere to the pointer, orange launch-preview arrow, shockwave ring on release. Impulse `v = pull × 7`, capped at 2400 px/s. |
| Automatic peer discovery over `BroadcastChannel` | `onPeerMessage(ev)`, `touchPeer(msg)`, `boot()` | `new BroadcastChannel('portaltab-sync')`. A `hello` on boot is answered with an immediate `bounds` reply. |
| HUD with Window ID + connection status | `updateHud()`, `#winId`, `#pill` | Pill states: **Connected** (green, pulsing dot) / **Waiting** (grey) / **Peer Lost** (amber, blinking dot). |
| Periodic bounding-box broadcast on resize **and** on an interval | `broadcastBounds()`, `heartbeatTick()`, `onResizeDebounced()` | Broadcast every `HEARTBEAT_MS = 200` ms, on `resize` (debounced 60 ms), and on peer discovery. |
| Uses `screenX`, `screenY`, `innerWidth`, `innerHeight` | `getWindowBounds(id)` | Also carries `outerWidth`, `outerHeight`, `chromeOffsetY`, `ts`. |
| `crypto.randomUUID()` | `uuid()` | Used for the window id and every `handoffId`; RFC-4122 v4 fallback for contexts without `randomUUID`. |

### Checkpoint 2 — Horizontal portal handoff & heartbeat (100 pts)

| Requirement | Where | Notes |
|---|---|---|
| Side-by-side detection | `neighbourSide(me, peer)` | Both windows mapped into shared screen space; requires ≥ 48 px vertical overlap and ≤ 56 px horizontal gap. |
| Seamless transfer at the shared edge | `tryHandoff(dir)` → `receiveHandoff(msg)` | Only fires on the frame the sphere touches the edge. |
| Vertical position preserved across a `screenY` offset | `viewportTopScreenY()`, `receiveHandoff()` | See **Q1**. |
| Horizontal + vertical velocity preserved | `tryHandoff()` / `receiveHandoff()` | `vx` and `vy` are copied verbatim, so the angle is preserved by construction. |
| Active portal edges glow | `.edge .portal`, `.edge .shimmer`, `.edge .particles` | CSS transition from graphite wall → glowing gradient + travelling shimmer + drifting particles + vertical `ENTRANCE` / `EXIT` signage. |
| Heartbeat timeout 1–2 s, edge reverts, HUD updates | `heartbeatTick()`, `PEER_TIMEOUT_MS = 1400` | Measured **1444 ms** with no `bye` message (see verification log). |
| No duplicate handoffs / duplicate balls | `handoffPending` latch, `ball.active`, `seenHandoffs` Set | See **Q2**. |
| `BroadcastChannel('portaltab-sync')` | `CHANNEL_NAME` | Exact channel name required by the brief. |
| `getWindowBounds(id)` with the `chromeOffsetY` correction | `getWindowBounds(id)` | `chromeOffsetY = outerHeight − innerHeight`. |
| Coordinate translation via shared screen space | `viewportTopScreenY`, `viewportLeftScreenX`, `neighbourSide`, `tryHandoff`, `receiveHandoff` | No window ever assumes the other's local origin. |
| Clean up on `beforeunload` / `pagehide` | `cleanup()` | Posts `{type:'bye'}`, closes the channel, clears every timer, cancels the rAF, removes every listener. Peer reverts in **13 ms** on this path. |

### UI / motion / accessibility

| Requirement | Status |
|---|---|
| Enamel-white chamber, graphite accents, portal blue/orange, monospaced diagnostics | Done — exact design tokens from the brief are the CSS `:root` variables. |
| Top HUD banner + Window ID + status pill + live `screenX / screenY / W×H` readout | Done — updates at ~10 Hz. |
| Left/right edge portal strips with dim solid-wall state | Done. |
| Bottom control strip: flick hint, `Transfers` counter, Reset Sphere | Done. |
| Connection card ("Open a second window and place it beside this one") | Done — three states: waiting / peer not adjacent / hidden when live. |
| Sphere: white core, orange/blue energy ring by last traversal, fading motion trail | Done — `drawBall()`, `drawTrail()`. |
| Flick: tension line, spring release, shockwave ring | Done — `drawDrag()`, `flickLaunch()`. |
| Edge activation animates wall → glowing portal with shimmer + particles | Done — pure CSS keyframes on `data-active`. |
| Handoff flash on both edges, scale-in arrival | Done — `flashEdge(side)`, `ball.spawnT`. |
| Peer lost: glow collapses with a flicker, amber warning | Done — `flickerEdge(side)` + pill `data-status="lost"`. |
| Counter ticks, pill colour morphs smoothly | Done — CSS transitions on the pill; `.tick` flash on the counter. |
| Buttons: hover lift, active press, blue focus ring | Done — `.btn:hover/:active/:focus-visible`. |
| `prefers-reduced-motion` | Done — media query kills shimmer/particles/transitions; JS skips trail, shockwaves and scale-in. |
| 60 fps, no per-frame DOM thrash | Static chamber pre-rendered to an offscreen canvas and blitted; HUD writes are cached and diffed, throttled to 10 Hz. |
| `aria-live="polite"` status, `aria-label` on canvas, `Space` / `R`, focus-visible rings | Done. |

---

## Physics & handoff

### The coordinate model

Each window knows only its own canvas. To reason about the *other* window it needs one shared frame, so every window describes itself in **desktop screen space**:

```js
function getWindowBounds(id) {
  var innerW = window.innerWidth, innerH = window.innerHeight;
  var outerH = window.outerHeight || innerH;
  return {
    id: id || state.id,
    screenX: window.screenX,
    screenY: window.screenY,
    innerWidth: innerW,
    innerHeight: innerH,
    outerWidth: window.outerWidth || innerW,
    outerHeight: outerH,
    chromeOffsetY: Math.max(0, outerH - innerH),   // title bar + browser chrome
    ts: Date.now()
  };
}

function viewportTopScreenY(b)  { return b.screenY + b.chromeOffsetY; }
function viewportLeftScreenX(b) { return b.screenX; }
```

`window.screenY` is the top of the **outer** window, so the screen Y of `canvas y = 0` is `screenY + chromeOffsetY`. Everything else is built on those two helpers.

### Discovery

`boot()` opens `new BroadcastChannel('portaltab-sync')`, posts `{type:'hello'}`, posts a `bounds` frame, and starts `setInterval(heartbeatTick, 200)`.

`onPeerMessage(ev)` is the only message entry point and switches on `msg.type`:

| type | handler |
|---|---|
| `hello` | `touchPeer()` then reply with `broadcastBounds()` |
| `bounds` | `touchPeer()` — refresh geometry + `lastSeen` |
| `bye` | `dropPeer()` — instant revert |
| `handoff` | `receiveHandoff()` |
| `handoff-ack` | clears `handoffPending` for that `handoffId` |

`heartbeatTick()` re-broadcasts bounds every 200 ms, reaps any peer whose `lastSeen` is older than `PEER_TIMEOUT_MS = 1400`, and — because it runs at exactly 10 Hz — doubles as the HUD throttle.

### Adjacency

`refreshPortalState()` asks, for every known peer, `neighbourSide(me, peer)`:

```js
var overlap = Math.min(myBottom, pBottom) - Math.max(myTop, pTop);
if (overlap < MIN_OVERLAP_PX) return null;          // not side by side

if (Math.abs(myRight - pLeft) <= PORTAL_GAP_PX) return 'right';  // peer to my right
if (Math.abs(myLeft  - pRight) <= PORTAL_GAP_PX) return 'left';  // peer to my left
```

The result is stored in `portalSides = { left, right }` and pushed into the DOM by `applyEdgeState(side, active)`.

### The frame the sphere crosses

`stepPhysics(dt)` integrates, then tests the walls:

```js
if (ball.x + r > W) {
  if (!tryHandoff('right')) {          // portal? → hand off
    ball.x = W - r;                    // otherwise → bounce
    ball.vx = -Math.abs(ball.vx);
  }
}
```

`tryHandoff('right')` returns `true` when it has taken ownership of the crossing (so `stepPhysics` does not bounce) and `false` when the edge is just a wall.

---

## Q1 — Exact values sent over `BroadcastChannel` when the ball crosses

`tryHandoff(dir)` posts exactly one message per crossing:

```js
{
  type:      'handoff',
  handoffId: <crypto.randomUUID()>,     // unique per crossing
  from:      state.id,                  // sender's window id
  to:        peer.id,                   // recipient's window id
  dir:       'right',                   // which edge the sphere left through
  ball: {
    screenX:    viewportLeftScreenX(me) + ball.x,   // shared screen space
    screenY:    viewportTopScreenY(me)  + ball.y,   // shared screen space
    localX:     ball.x,                             // sender-local (fallback / debugging)
    localY:     ball.y,
    vx:         ball.vx,                            // px/s, unchanged
    vy:         ball.vy,                            // px/s, unchanged
    r:          ball.r,
    lastPortal: 'orange'                          // tints the receiving sphere's ring
  },
  fromBounds: <getWindowBounds(state.id)>,          // full sender geometry
  ts:         Date.now()
}
```

**Where `y` is adjusted** — `receiveHandoff(msg)`, on the receiving window:

```js
var me   = getWindowBounds(state.id);
var top  = viewportTopScreenY(me);          // = me.screenY + me.chromeOffsetY
var left = viewportLeftScreenX(me);         // = me.screenX

var localX = msg.ball.screenX - left;
var localY = msg.ball.screenY - top;        // <-- the vertical correction
```

The subtraction of two **screen** coordinates is the whole adjustment. Nothing is special-cased; a window that sits lower on the desktop automatically shifts the sphere up by exactly that difference.

### Worked example — Window B is 120 px lower than Window A

| | Window A (left) | Window B (right) |
|---|---|---|
| `screenX` | 0 | 1920 |
| `screenY` | 200 | **320** |
| `chromeOffsetY` | 40 | 40 |
| `viewportTopScreenY` | 240 | **360** |

1. The sphere is in A at `ball.y = 300`, `ball.x = 1919` (one pixel from A's right edge, `innerWidth = 1920`).
2. A computes `ball.screenY = 240 + 300 = 540` and `ball.screenX = 0 + 1919 = 1919`.
3. A posts that message and sets `ball.active = false`.
4. B receives it and computes:
   - `localX = 1919 − 1920 = −1` → clamped to `ball.r + 2 = 17`
   - `localY = 540 − 360 = 180`
5. The sphere appears in B at `y = 180`, i.e. **exactly 120 px higher** than its `y = 300` in A — the `screenY` difference — so it looks like one continuous object sliding across two monitors.
6. `ball.vx = 600`, `ball.vy = −140`, `ball.r = 15` and `lastPortal = 'orange'` are copied unchanged, so speed and angle are identical on both sides of the seam.

*Measured in the headless test with these exact offsets: `y 300 → 180`, `vx 600 → 600`.*

If the projected row would land outside the peer's viewport (`ballScreenY < peerTop + r` or `> peerBottom − r`), `tryHandoff` returns `false` and the edge behaves as a solid wall — you never post a sphere into a window that isn't actually there.

---

## Q2 — The exact frame the ball hits the portal edge

Frame N, window A. The sphere is at `x = 1906`, `r = 15`, `vx = 600`, `innerWidth = 1920`.

1. **`frame(ts)`** → `dt ≈ 0.0167`.
2. **`stepPhysics(dt)`** integrates: `ball.x += 600 × 0.0167 = 10.02` → `ball.x = 1916.02`.
3. `ball.x + r = 1931.02 > W (1920)` → the right-edge branch runs.
4. **`tryHandoff('right')`**:
   - `if (handoffPending) return true;` — false, continue.
   - `if (!ball.active) return true;` — false, continue.
   - `var peer = portalSides.right;` — a live peer, continue.
   - computes `ballScreenX` / `ballScreenY`, checks the row falls inside the peer's viewport.
   - `channel.postMessage({ type:'handoff', handoffId: uuid(), … })` — **the one and only message for this crossing.**
   - `handoffPending = true; pendingHandoffId = handoffId; ball.active = false;`
   - `state.transfers++`, `flashEdge('right')`, `handoffTimer = setTimeout(recoverHandoff, 700)`.
   - returns `true`.
5. Back in `stepPhysics`, the `if (!tryHandoff(...))` is false, so **no bounce happens** and the function returns. `ball.active === false` means every later frame returns at the top of `stepPhysics`, so the edge is never tested again.
6. `render(now)` draws the chamber, the trail and the shockwaves — but **not the sphere**, because `ball.active` is false. A's sphere is gone the instant ownership transfers. There is never a frame with two spheres.
7. **Frame N+1 in window B:** `receiveHandoff(msg)` runs from the channel's message event, re-projects `screenX/screenY` into B's local space, sets `ball.active = true`, and posts `{type:'handoff-ack', handoffId}`.
8. **Window A receives the ack**, matches `msg.handoffId === pendingHandoffId`, clears `handoffTimer` and releases the latch (`handoffPending = false`).

### The four independent guards against duplicates

| Guard | What it stops |
|---|---|
| `if (handoffPending) return true;` at the top of `tryHandoff` | A second `postMessage` for the same crossing, even if the physics runs again before the ball is gone. |
| `ball.active = false` | `stepPhysics` early-returns, so the edge test cannot fire again; `render` stops drawing the sphere. |
| `seenHandoffs` (a `Set` of `handoffId`) in `receiveHandoff` | A re-delivered or duplicated message materialising a **second** sphere. The duplicate is acked but ignored. |
| `pendingHandoffId` + `HANDOFF_ACK_MS = 700` | A permanent lock if the ack never arrives. `recoverHandoff()` reclaims the sphere locally with reversed `vx`, so a lost message costs a bounce, never the ball. |

Verified: five `forceHandoff('right')` calls in a single frame produce **one** message and **one** transfer; three `receiveHandoff()` calls with the same `handoffId` produce **one** transfer.

---

## Test hook — `window.__portaltab`

| Member | Returns / does |
|---|---|
| `getBounds()` | `getWindowBounds(state.id)` — this window's geometry |
| `getBall()` | `{ x, y, vx, vy, r, active, lastPortal }` |
| `setBall(o)` | partial update of the sphere (`x, y, vx, vy, r, active`) |
| `getPeerState()` | `{ selfId, status, peers[], sides{left,right}, handoffPending, transfers }` |
| `getEdges()` | `{ left: bool, right: bool }` — live portal strips |
| `forceHandoff(dir)` | runs `tryHandoff(dir)` on demand |
| `getTransfers()` | transfer counter |
| `reset()` | `resetSphere()` |
| `setBoundsOverride(o)` | fake `{screenX, screenY, innerWidth, innerHeight, chromeOffsetY}` (used by the headless harness, since headless Chromium cannot position two OS windows) |
| `_internals` | the named functions themselves: `getWindowBounds`, `broadcastBounds`, `onPeerMessage`, `stepPhysics`, `tryHandoff`, `receiveHandoff`, `heartbeatTick`, `cleanup`, `flickLaunch` |

---

## Verification log

Environment: headless Chromium (shell), 800×600 and 1100×720 viewports, two pages in one browser context sharing `BroadcastChannel`, loaded over `file://`. Window geometry forced with `setBoundsOverride` — **A** at `screenX 0 / screenY 0`, **B** at `screenX 800 / screenY 120` (both `chromeOffsetY 40`).

| # | Check | Result |
|---|---|---|
| 1 | Discovery + adjacency | A `status: connected`, `sides.right = <B id>`; B `sides.left = <A id>`; `edges` A `{right:true}`, B `{left:true}` ✅ |
| 2 | Natural crossing driven by `stepPhysics` | A sphere `active:false` at `x 789.98`; B sphere at `x 287`, **`y 180`** (was 300), `vx 600`, `vy 0`, `lastPortal: orange` ✅ |
| 3 | Vertical correction | `300 → 180` for a 120 px `screenY` offset — exact ✅ |
| 4 | Velocity / angle preserved | `vx 600`, `vy 0` unchanged across the seam ✅ |
| 5 | Transfers counter | A = 1, B = 1 after one crossing ✅ |
| 6 | Duplicate `tryHandoff` (5 calls, one frame) | returns `[true,true,true,true,true]`; B transfer delta = **1** ✅ |
| 7 | Duplicate `receiveHandoff` (same `handoffId` ×3) | transfer delta = **1** ✅ |
| 8 | `flickLaunch(150, 0)` | `vx = 1050` px/s (150 × 7) ✅ |
| 9 | `R` key | reposition readout toggles visible → hidden ✅ |
| 10 | `Space` key | sphere recentres to `(400, 308)` — the centre of the chamber between the HUDs ✅ |
| 11 | Peer lost via `bye` (`beforeunload`/`pagehide` → `cleanup`) | **13 ms**, `status: lost`, pill `Peer Lost`, both edges `false` ✅ |
| 12 | Peer lost via heartbeat timeout (silent peer, no `bye`) | **1444 ms** — inside the required 1–2 s; edge reverted, pill `Peer Lost` ✅ |
| 13 | Orphaned sphere | after the receiving window closes, the sphere respawns locally instead of vanishing ✅ |
| 14 | Solid-wall bounce with no peer | `vx 1200 → −1200`, sphere stays inside ✅ |
| 15 | DOM / a11y | `aria-live="polite"`, canvas `aria-label="PortalTab physics sandbox"`, HUD `PortalTab // Test Chamber 03`, window id and bounds readout populated ✅ |
| 16 | Console errors | **0** on both pages, across the whole run ✅ |
| 17 | Single file / zero dependencies | no `<link>`, no `src=`, no `http(s)://`, no `@import` in `index.html` ✅ |
| 18 | JS syntax | `node --check` on the extracted script: clean ✅ |
| 19 | Visual render | 1100×720 screenshots of a live two-window session: enamel chamber, grid, corner brackets, orange EXIT strip glowing on the right, blue entrance wall on the left, sphere with trail, HUD pill `Connected` ✅ |

---

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole application — markup, styles and script in one file. |
| `SUBMISSION.md` | This document. |

---

## Limitations

- **Horizontal handoff only.** Left/right adjacency is implemented, as specified. Two windows stacked vertically will be detected as a peer (the HUD says `Connected`) but no portal opens; the connection card tells you to place them side by side.
- **`BroadcastChannel` is same-origin.** `file://` works in Chrome, Edge and Firefox, but some browser/WM combinations isolate `file://` documents from each other. If the pill stays on `Waiting`, serve the folder over `python3 -m http.server` and open two tabs/windows of `http://localhost:8000/index.html`.
- **`window.screenX` / `screenY` are unreliable in some environments** — fullscreen, some Linux WMs, and some Safari versions report `0`. Portal detection then simply never activates (the sphere bounces); it cannot produce a wrong handoff.
- **Multi-monitor layouts with negative coordinates** work (all maths is signed), but a window that spans two physical displays will report the geometry of its outer bounds, not of each half.
- **The playable floor is inset between the two HUD banners**, so the sphere can never hide behind them. If the two windows have different HUD heights (e.g. one is narrow enough to wrap the banner), the arrival `y` is clamped into the receiving chamber and can shift by that difference.
- **One sphere per pair.** A third window will hand off to whichever adjacent peer replied most recently; there is no multi-ball or multi-peer routing.
- **No persistence.** Reloading a window creates a new `crypto.randomUUID()` identity and the sphere resets.
- **Not tested on real multi-monitor hardware.** Everything above was measured in headless Chromium with forced window geometry; the `screenX`/`screenY` path against real OS windows is the one thing this sandbox cannot exercise. Open two real windows side by side to confirm.
