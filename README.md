# Carom

Carom is a neon top-down paddle duel built for the browser. Return the ball, shape shots with paddle motion, and use the two moving amber obstacles to find a bank-shot angle. It supports Solo against an AI and local Versus play.

## Run

```sh
npm install
npm run dev
```

For a static production bundle:

```sh
npm ci
npm run build
```

Serve the resulting `dist/` directory from any static file server.

## Controls

- Solo: `W`/`S` or `↑`/`↓` move the left paddle.
- Versus: Player 1 uses `W`/`S`; Player 2 uses `↑`/`↓`.
- `Enter`/`Space` selects menus and serves during countdown.
- `P`/`Escape` pauses during a match; `M` toggles mute.
- `` ` `` toggles the diagnostic overlay.

The game also exposes the deterministic automation and inspection API at `window.__carom` (version 1). See `specs/instrumentation.md` for the complete surface.
