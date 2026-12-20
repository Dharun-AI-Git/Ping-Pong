# PortalTab Pong

A **two-PC networked Pong** for Script Wars 2026 (Task 03 follow-up). Host vs guest, first to 7, the ball crosses the centre seam through a latched, acknowledged handoff.

Two browsers talk directly over **WebRTC** — no server, no signalling service, no libraries. The two players swap a pair of short codes by chat to connect.

## Play

1. Open `portaltab-pong.html` in a browser on each PC (double-click works, or serve it statically).
2. **Host**: click `HOST`, copy the offer code, send it over.
3. **Guest**: click `JOIN`, paste the offer code, click `CONNECT`, send the answer code back.
4. **Host**: paste the answer code, click `CONNECT`. First to 7.

Host moves with `W` / `S`, guest with `↑` / `↓` (or drag on touch). `R` or **REMATCH** starts a new match.

## Docs

Everything — handshake walkthrough, the seam-frame trace, verification log, limitations — is in **[SUBMISSION.md](SUBMISSION.md)**.

Single file. Zero dependencies. Vanilla HTML + CSS + JS.
