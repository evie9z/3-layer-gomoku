# 3-Layer Gomoku · 三层五子棋

A two-player gomoku variant where stones stack up to three layers, from the reality show "The Devil's Plan". Single-file web game — no build step, no backend. English / 中文 toggle built in.

**Play modes:** hotseat (same device) · vs computer · online with a friend (peer-to-peer via a room code; uses the free PeerJS public broker, no server of your own).

## Files

- `index.html` — the entire game (React, PeerJS, and all assets inlined; ~270 KB)
- `3-Layer-Gomoku-Rules.md` — the written ruleset

## Host it free on GitHub Pages

1. Sign in at github.com → click **+** (top right) → **New repository**. Name it e.g. `3-layer-gomoku`, keep it **Public**, click **Create repository**.
2. On the new repo page, click **uploading an existing file**, drag in `index.html` (and this README if you like), click **Commit changes**.
3. Go to **Settings → Pages** (left sidebar). Under "Build and deployment": Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)**. Click **Save**.
4. Wait ~1 minute, refresh the Pages settings — your link appears at the top:
   `https://<your-username>.github.io/3-layer-gomoku/`

Share that link. For online play, one person clicks **Create a room** and sends the 5-letter code; the other opens the same link and joins with it.

To update the game later: repo page → click `index.html` → pencil icon (or re-upload) → commit. Pages redeploys automatically in about a minute.

## Notes

- Online play needs both players on the internet; moves flow browser-to-browser (WebRTC). The room only lives while the host's tab is open.
- The PeerJS public broker is free with no uptime guarantee — fine for casual play. If it's ever flaky, self-hosting the tiny PeerJS signaling server is a one-line change in the game.
