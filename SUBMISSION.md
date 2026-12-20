# PortalTab Pong — SUBMISSION

**Script Wars 2026 · Task 03 follow-up**
Two-PC networked Pong. One file. Vanilla HTML + CSS + JS. Zero dependencies, zero build step, zero servers.

**Build stamp (visible in the bottom-left of the page):** `PORTALTAB PONG v1.0.0 · BUILD 2026-12-20 22:45 IST`

---

## 1. Quick start

### Two real machines (the intended way)

**On PC A (the host)**
1. Open `portaltab-pong.html` in Chrome, Edge, Firefox or Safari (file:// or any static host — it makes no requests of its own).
2. Click **HOST**. The page gathers ICE candidates (~1–3 s) and prints a **~600-character offer code** starting with `PTP1z`.
3. Click **COPY OFFER** and send it to PC B — WhatsApp, Slack, email, anything that preserves text.

**On PC B (the guest)**
4. Open the same file. Click **JOIN**.
5. Paste the offer code into *1 · OFFER CODE* and click **CONNECT**.
6. The page prints an **answer code** (`PTP1z…`, also ~600 characters). Click **COPY ANSWER** and send it back to PC A.

**Back on PC A**
7. Paste the answer code into *2 · ANSWER CODE* and click **CONNECT**.

Both screens flip to the court, the status pill reads **CONNECTED**, and the host serves. First to 7 wins.

**Controls**

| Role | Keyboard | Touch |
|---|---|---|
| HOST (left paddle) | `W` / `S`, or `↑` / `↓` | drag anywhere on the court |
| GUEST (right paddle) | `↑` / `↓`, or `W` / `S` | drag anywhere on the court |

`R` or the **REMATCH** button starts a new match. **MENU** tears the peer connection down and returns to the attract screen.

### Same machine (loopback, for testing)

Open the file in two windows — one normal, one incognito — and swap the codes exactly as above. Host and guest candidates resolve over the loopback interface, so no STUN is involved. This is the mode every automated check below was run in.

---

## 2. Requirement coverage

| Requirement | Where | Status |
|---|---|---|
| Host generates a compact, copy-pasteable offer code | `createOffer()` → `packSignal()` | Done — 596–621 chars measured |
| Guest pastes it, generates an answer code | `acceptOffer()` → `createAnswer()` | Done — 599–601 chars measured |
| Host pastes the answer, both show "Connected" | `acceptAnswer()` → `connectPeer()` → `markConnected()` | Done |
| No signalling server, no external libraries | `RTCPeerConnection` + `CompressionStream` only | Done |
| Public STUN + host/srflx candidates gathered before code generation | `newPeerConnection()`, `waitForIce()`, `sdpWithCandidates()` | Done |
| Compact code format documented | §4 below + comments above `packSignal` | Done |
| Graceful errors: invalid code, timeout, disconnected peer | `unpackSignal()` throws typed messages; 30 s handshake hint; `markDisconnected()` | Done |
| Canvas Pong, host = left paddle, guest = right | `render()`, `drawPaddles()` | Done |
| Ball bounces off top/bottom walls | `stepPhysics()` | Done |
| `W`/`S` for host, `↑`/`↓` + touch drag for guest, hints per role | `moveLocalPaddle()`, `applyRoleUi()`, pointer handlers | Done |
| Score to 7, winner banner, rematch | `applyPoint()`, `drawBanners()`, `requestRematch()` | Done |
| Frame-rate-independent motion (`rAF` + delta time) | `frame()`, dt clamped to 50 ms | Done |
| Ball crosses the seam via ownership-latch handoff | `trySeamHandoff()`, `sendHandoff()`, `onHandoff()`, `onAck()` | Done — see §5 |
| Unique handoff ID, ack timeout, latch, no duplicate balls | `game.latch`, `game.seenHandoffs` | Done — tested, §6 |
| Paddle Y sent at ~30–60 Hz with interpolation | `maybeSendPaddle()` (33 ms), `lerpRemotePaddle()` | Done |
| Heartbeat, seam reverts to a wall / game pauses on peer loss | `heartbeatTick()`, `markDisconnected()`, latch timeout branch | Done |
| `window.__pong` test hook | §7 | Done |
| Named functions `createOffer` … `resetGame` | all present, one definition each | Done |
| Single file, no assets, no fonts, no console errors | 60 KB, system monospace only | Done — zero console errors/warnings in every run |
| Responsive, mobile touch | `resizeCanvas()`, pointer events, HUD stacks < 560 px | Done — verified at 360×800 |
| Canvas `aria-label`, `aria-live` scoreboard, focus rings | markup + `applyRoleUi()` | Done |

**Deliberate deviation from the brief:** each player's screen renders *only their own half* of the shared court, not the whole court with the seam in the middle. That is what "each player's screen shows their half + the seam as a portal" asks for, and it makes the handoff visible: when the ball leaves through the portal, it disappears from your screen and a small green marker stays at the height it left through, until it comes back through the seam with a pixel scale-in.

---

## 3. How the serverless WebRTC handshake works

There is no signalling server, so **the two humans are the signalling channel**. The code string carries a complete session description, including ICE candidates, so nothing needs to trickle afterwards.

```
HOST                                             GUEST
createOffer()
  newPeerConnection()        -> RTCPeerConnection({iceServers:[stun:…]})
  createDataChannel("ctl")   -> reliable, ordered   (handoffs, acks, score, ping)
  createDataChannel("pad")   -> unordered, maxRetransmits:0 (paddle Y, 30 Hz)
  pc.createOffer()
  pc.setLocalDescription()
  waitForIce(pc, 2500)       -> resolves on iceGatheringState "complete" or timeout
  sdpWithCandidates(pc)      -> SDP + every a= candidate line
  packSignal({t:"offer"})    -> "PTP1z" + base64url(deflate-raw(json))
            ──── offer code (≈600 chars) ───▶  chat / email / anything
                                                 acceptOffer(code)
                                                   unpackSignal() -> {t,sdp}
                                                   setRemoteDescription(offer)
                                                 createAnswer()
                                                   createAnswer()/setLocalDescription()
                                                   waitForIce() + sdpWithCandidates()
                                                   packSignal({t:"answer"})
            ◀─── answer code (≈600 chars) ────
acceptAnswer(code)
  unpackSignal() -> {t:"answer"}
  setRemoteDescription(answer)
                                                 ondatachannel -> attachDataChannel()
pc.onconnectionstatechange === "connected"  ->  markConnected()  (both sides)
```

**Why the channels are created before the offer.** `createDataChannel()` has to run before `createOffer()` or the SCTP `m=application` line is not in the SDP at all and the guest never gets a channel.

**Why both sides wait for ICE gathering.** A code that is sent once cannot be followed by trickled candidates, so `waitForIce()` blocks until `iceGatheringState === "complete"`, with a 2.5 s cap so an unreachable STUN server can never hang the UI. Whatever was gathered goes into the code; host candidates alone are enough on a LAN.

**Why `sdpWithCandidates()` exists.** `localDescription.sdp` already grows as candidates arrive, but the `onicecandidate` event carries the same candidate with extra `ufrag …` and `network-cost …` suffixes, so a naive string comparison duplicates them — and a duplicated line after a blank line makes `setRemoteDescription` throw *"Invalid SDP line"*. This function dedupes by `foundation|protocol|ip|port`, drops blank lines, and re-emits a clean `\r\n`-terminated document. (This exact bug was hit and fixed during verification — see §6.)

**Errors, by case**

| Input | What the player sees |
|---|---|
| Empty box | `Paste a code first.` |
| Text that is not a code | `That is not a PortalTab Pong code — it must start with PTP1.` |
| Truncated / mangled code | `Code is corrupted or truncated — copy the whole code and try again.` |
| Offer pasted where an answer belongs (or vice versa) | `That is an OFFER code. Paste the ANSWER code from the guest.` |
| Nothing connects within 30 s | `STILL WAITING… SWAP CODES AGAIN, AND CHECK BOTH TABS ARE ON THE SAME NETWORK (OR STUN IS REACHABLE).` |
| Peer vanishes | Status pill flips to `DISCONNECTED`, court shows `PEER LOST · SEAM LOCKED`, ball freezes |

---

## 4. The code format, exactly

```
PTP1z<base64url(deflate-raw(utf8(JSON)))>      normal case
PTP1r<base64url(utf8(JSON))>                   fallback: no CompressionStream
```

The JSON payload is:

```json
{ "t": "offer" | "answer", "sdp": "<full SDP, candidate lines included>", "v": 1, "ts": 1734700000000 }
```

* `PTP1` — magic + version. Anything else is rejected before decoding.
* `z` / `r` — deflate-raw compressed, or raw. `packSignal()` silently falls back to `r` if `CompressionStream` is missing, and `unpackSignal()` reads whichever arrives.
* **base64url** (no `+`, `/`, `=`), because chat clients mangle those three characters and line-wrap the rest. `unpackSignal()` strips all whitespace before decoding, so a code that wrapped across five lines still works.
* Measured size: **596–621 characters** for an offer, **599–601** for an answer on Chrome 143, local network, two host candidates. That fits inside a single WhatsApp or Slack message.
* No SDP lines are stripped. Deflate already collapses the repetitive SDP skeleton (roughly 2.4 KB of SDP → ~450 bytes of payload); hand-stripping `a=extmap`/`a=fmtp` lines saves a few dozen characters and risks a session description a future browser refuses.

---

## 5. The frame the ball hits the seam

World model: the court is `2 × HALF_W` wide (`HALF_W = 640`), `COURT_H = 400` tall. The host owns `x ∈ [0, 640]` and sees exactly that slice; the guest owns `x ∈ [640, 1280]` and sees exactly that slice. The seam is the line `x = 640` for both. One ball object, one `owner` field.

Take the host's ball moving right at `vx = 430`, about to touch the seam.

**Frame N — the ball reaches the seam.** `stepPhysics(dt)` integrates `b.x += b.vx * dt`. The host's seam test fires:

```js
if (isHost) { if (b.vx > 0 && (b.x + r) >= HALF_W) { trySeamHandoff(); return; } }
```

**Inside `trySeamHandoff()` — four things happen, in this order, synchronously:**

1. **Guard.** `if (game.latch) return false;` — a handoff already in flight can never start a second one. This is the latch doing its main job.
2. **Park the ball.** `b.x = HALF_W - BALL_SIZE / 2`. The ball sits exactly against the portal, so the next frame has nothing to integrate even if the guard were somehow bypassed.
3. **Set the latch.** `game.latch = { id, since: now(), retries: 0 }`. From this instant `stepPhysics()` takes the `if (game.latch) { … return; }` branch on every frame: **no ball integration at all** until the latch clears. That is what "the sender stops simulating the ball immediately after sending" means in code — it is not a flag checked in five places, it is one early return before any ball maths.
4. **Send.** `sendHandoff(id)` puts `{ t:"handoff", id, x, y, vx, vy, angle, sp }` on the reliable, ordered `ctl` channel. The id is `H-<seq>-<base36 timestamp>` (or `G-…` from the guest), unique per handoff and per session.

**Frame N+1 onwards on the host.** `stepPhysics()` returns at the latch branch. The host renders the ball parked at the seam with a green rim. `drawBall()` would normally hide a ball it does not own, but the latch state keeps it visible as "in the portal".

**The message lands on the guest — `onDataChannelMessage()` → `onHandoff(msg)`:**

```js
if (game.seenHandoffs.has(msg.id)) { ackHandoff(msg.id); return; }   // stale retry: ack, ignore
if (b.owner === game.role)        { ackHandoff(msg.id); return; }   // already mine: ack, ignore
game.seenHandoffs.add(msg.id);
b.x = Math.max(msg.x, HALF_W + BALL_SIZE/2);   // nudged just inside my half
b.y = msg.y; b.vx = msg.vx; b.vy = msg.vy;     // speed, angle and height preserved
b.owner = game.role;                            // ownership flips here, nowhere else
seamFlash = 1; spawnPulse = 1;                  // portal flash + pixel scale-in
ackHandoff(msg.id);                             // { t:"ack", id }
```

**The ack lands on the host — `onAck(msg)`:**

```js
if (game.latch && game.latch.id === msg.id) { game.latch = null; game.ball.owner = "guest"; }
```

The latch clears only for the id it is actually waiting on, so a late ack from a previous handoff cannot release a newer latch.

**Why two balls can never exist on the same frame.** There is exactly one `owner` field, and only three places write it: `spawnServe()` (a serve), `onHandoff()` (the receiver adopting the ball), and `onAck()` (the sender giving it up).

During the flight the two machines *deliberately* hold different views. The sender still says `owner = "host"` but is latched, so `stepPhysics()` returns before touching the ball. The receiver has already said `owner = "guest"` and is integrating. **One simulator, always** — the disagreement is the mechanism, not a bug, and it lasts one round trip (2–20 ms on a LAN). The ack then rewrites the sender's view to `"guest"` and the two agree again.

So the invariant is not "both sides always agree"; it is "**at most one side integrates the ball in any frame**", which holds because ownership only ever moves *after* the sender has stopped, and the sender only ever stops by setting the latch first. The loopback harness proves it directly: over a 4.8 s live rally it samples both pages 48 times and asserts the non-owner's ball `x` never changes between samples (§6, check 21), and that the two peers agree on the owner in steady state (check 20).

**If the ack never comes.** `HANDOFF_TIMEOUT = 420 ms`. On expiry, if `retries < 2`, the host re-sends **the same id** and resets the timer. The guest, which probably did receive the first copy, recognises the id in `game.seenHandoffs`, re-acks, and applies nothing — so a lost ack costs one round trip and never a duplicate ball. After the second retry (≈1.26 s) the sender gives up:

```js
game.latch = null;  b.owner = game.role;
b.vx = (game.role === "host" ? -1 : 1) * Math.abs(b.vx);   // the seam is a wall
b.x  = game.role === "host" ? HALF_W - BALL_SIZE : HALF_W + BALL_SIZE;
```

The ball bounces back into the owner's half and the rally continues rather than vanishing. Verified: check 24 forces this exact path and gets `latch=null owner=host vx=-430.0`.

---

## 6. Verification log

Everything below was run in this sandbox: headless Chromium 143, two real browser pages, a real `RTCPeerConnection` between them, the real offer/answer codes pasted through the real DOM textareas. No mocks, no stubs of the network layer.

**Harness:** `loopback.js` (puppeteer-core, ~180 lines). It clicks `HOST`, reads `#offerOut`, types it into the guest's `#offerIn`, clicks `CONNECT`, reads `#answerOut`, types it into the host's `#answerIn`, clicks `CONNECT`, then drives `window.__pong`.

| # | Check | Result |
|---|---|---|
| 1 | `window.__pong` hook present | PASS |
| 2 | Offer code generated | PASS — 596 chars, `PTP1z` |
| 3 | Answer code generated | PASS — 600 chars |
| 4 | Both peers report `CONNECTED`, ctl+pad channels `open` | PASS |
| 5 | Roles assigned host/guest | PASS |
| 6 | Overlay hidden once connected | PASS |
| 7 | Opening state identical on both screens (0–0, host owns ball) | PASS |
| 8 | Paddle Y crosses the wire (host y=90 → guest sees 90.0) | PASS |
| 9 | Host→guest handoff moves ownership on both screens | PASS |
| 10 | Host latch cleared by the ack | PASS |
| 11 | Ball continues inside the guest's half (x=870.2) | PASS |
| 12 | Velocity preserved through the handoff (vx=430.0) | PASS |
| 13 | Guest→host handoff moves ownership back | PASS |
| 14 | Guest latch cleared by the ack | PASS |
| 15 | Handoff dedupe bookkeeping populated | PASS |
| 16 | Score broadcast (1–0 on both screens) | PASS |
| 17 | Conceder serves after the point | PASS |
| 18 | Guest-initiated rematch resets both scores | PASS |
| 19 | Winner at 7 on both screens | PASS |
| 20 | No split brain in steady state: 48 samples, both peers agree on the owner | PASS — 0 disagreements |
| 21 | Non-owner ball frozen: 0 frames of phantom motion | PASS |
| 22 | Ball stays inside the owner's half | PASS |
| 23 | Ownership actually crossed the seam during a 4.8 s live rally | PASS — 2 switches |
| 24 | Unacked handoff: retried, then reverted to a solid wall | PASS — `latch=null owner=host vx=-430.0` |
| 25 | Reduced motion (`prefers-reduced-motion: reduce`) keeps the loop running | PASS |
| 26 | Peer loss detected by heartbeat (guest page closed → host `DISCONNECTED` within 6 s) | PASS |
| 27 | Console errors and warnings across both pages, entire run | PASS — **none** |

**Handshake error paths**, driven through the real UI: empty box, non-code text, truncated `PTP1z…`, and an offer pasted into the answer slot — each produced the intended red message, the answer textarea stayed hidden, and no console errors were raised.

**Visual checks** (headless screenshots, inspected): attract screen at 1280×800; host handshake panel with a live 600-character code; host in-game view (paddle left, seam right, 3–2, ball with pixel trail); guest in-game view (seam left, paddle right — this caught a real bug, see below); `HOST WINS` banner; menu and error states at 360×800 portrait with touch enabled.

**Bugs found and fixed during verification** (each one was a genuine break, not a polish pass):

1. **`Invalid SDP line` on the guest.** `sdpWithCandidates()` appended a candidate that was already in the SDP (the ICE event adds `ufrag …`, so exact-string dedupe missed it) after a trailing blank line. Fixed by deduping on `foundation|protocol|ip|port` and dropping empty lines.
2. **The guest saw the host's paddle on its left.** The render transform never applied the guest's half offset. Fixed in `render()` with `halfOffset`.
3. **Winner banner and "PRESS R" text were drawn at the seam**, i.e. off the right edge of the host's screen. Fixed by centring on `HALF_W / 2`.
4. **The answer textarea was visible before it had an answer.** `.panel.hidden` existed but nothing generic hid a non-panel element. Fixed with a global `.hidden` rule.

### What is **not** verified

- **Two real machines.** No second machine exists in this sandbox, and its network is a proxy with no direct internet, so `stun:stun.l.google.com:19302` was unreachable here. Every connection in the tests used **host candidates over loopback**. The srflx path, real NAT traversal, and Wi-Fi-to-Wi-Fi latency are **untested**.
- **Cross-browser.** Only Chromium was available. Firefox and Safari (`CompressionStream` exists in both, but `deflate-raw` support and SDP shape differ) are **untested**.
- **Real phone touch.** The mobile layout and error states were checked at a 360×800 touch-enabled viewport in a desktop browser — that is not a real device. Multi-touch, iOS Safari's pointer-capture quirks, and real finger drag are **untested**.
- **Long-run stability.** The longest continuous run was about 30 s. A 30-minute session, a laptop sleeping mid-rally, or a Wi-Fi drop-and-recover (which `connectionState: "disconnected"` allows, unlike `"failed"`) are **untested**.
- **Audio.** There is none; the brief did not ask for it.

---

## 7. `window.__pong` test hook

```js
window.__pong.state()          // { role, status, score, ball, latch, peer, winner, paused, seenHandoffs }
window.__pong.ball             // { x, y, vx, vy, owner }
window.__pong.score            // { host, guest }
window.__pong.peer             // { connected, connectionState, ctl, pad, lastRxAgo }
window.__pong.latch            // { id, retries, age } | null
window.__pong.forceHandoff()   // park the ball on the seam and fire a real handoff now
window.__pong.setBall({x,y,vx,vy,owner})
window.__pong.setPaddle("host"|"guest", worldY)
window.__pong.step(dtSeconds)  // advance the physics by hand
window.__pong.awardPoint("host"|"guest")
window.__pong.reset(broadcast) // rematch reset; broadcast=true only from the host
window.__pong.rematch()
window.__pong._game, _paddles, _const
```

The hook is read-mostly by design: `forceHandoff()` calls the same `trySeamHandoff()` the game calls, so a test cannot bypass the latch.

---

## 8. Files

| File | What it is |
|---|---|
| `portaltab-pong.html` | The whole application — 60 KB, single file, no external anything |
| `SUBMISSION.md` | This document |

Open the HTML by double-clicking it. `file://` works; so does any static host. Nothing is fetched at runtime except STUN traffic.

---

## 9. Limitations, stated plainly

1. **STUN is not enough across the open internet.** Two machines on the same LAN connect directly. Two machines behind different NATs will often fail without a TURN relay, and there is no TURN server here because that would need a server. Symptom: both codes swap fine, the status pill stays `WAITING`, then the 30 s hint appears. Fix on the user's side: same Wi-Fi, or run `coturn` and add it to `RTC_CONFIG.iceServers`.
2. **The handshake is manual and single-use.** One offer, one answer, no renegotiation. Reload the page to start a new session. There is no "reconnect" — `PEER LOST` asks for a reload, which is honest about what the code can actually do.
3. **Codes are long-ish** (≈600 characters). They are as short as full SDP + deflate allows without hand-stripping SDP lines that browsers may one day require.
4. **A handoff costs one round trip of nothing.** While the latch is set (typically 2–20 ms on a LAN, up to 420 ms worst case) the ball is parked at the portal and neither side integrates it. On a bad link this reads as a very short hitch at the seam. That is the deliberate trade for never having two balls.
5. **The seam revert is per-rally, not permanent.** If a handoff goes unacknowledged, that ball bounces off the seam as a wall and play continues; the next ball attempts a handoff again. If the peer is really gone, the 4 s heartbeat pauses the game.
6. **The court is letterboxed on portrait phones.** The half-court is 640×400 world units and both peers must agree on it exactly, so it cannot be stretched to fit an arbitrary aspect ratio without desynchronising the physics. On a 360×800 phone the court is a centred band with a hint to rotate to landscape.
7. **Only the owner draws the ball.** While the ball is on the peer's screen you see a marker at the portal, not a live preview. Streaming the ball position would double the message rate to buy an effect the design does not need.
8. **`pad` messages are unreliable by design** (`maxRetransmits: 0`). A dropped paddle update is corrected by the next one 33 ms later, and interpolation hides it. The `ctl` channel — handoffs, acks, scores, resets — is reliable and ordered.
