# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # install dependencies
npm run dev       # start dev server at http://localhost:3000 (auto-opens browser)
npm run build     # production build → build/
```

No test runner is configured in this project.

## Architecture

This is a single-page React + TypeScript game built with Vite. The entire game logic lives in [src/App.tsx](src/App.tsx).

**Game flow:**
- 3 treasure boxes are rendered; one is randomly assigned treasure on `initializeGame()`
- Clicking a closed box calls `openBox(boxId)`, which immutably updates `boxes` state, adjusts the score (+$100 treasure / -$50 skeleton), and checks end conditions
- Game ends when treasure is found or all boxes opened; `resetGame()` reinitializes state

**Core state in App.tsx:**
- `boxes: Box[]` — `{ id, isOpen, hasTreasure }`
- `score: number`
- `gameEnded: boolean`

**UI layer:**
- Animations via `motion/react` (Framer Motion) on chest open/hover/tap
- Styling via Tailwind CSS v4 (utility classes compiled into [src/index.css](src/index.css))
- shadcn/ui components in [src/components/ui/](src/components/ui/) — used for the `Button` only at present
- [src/components/figma/ImageWithFallback.tsx](src/components/figma/ImageWithFallback.tsx) — drop-in `<img>` with SVG placeholder on error

**Assets:**
- Images in [src/assets/](src/assets/): `treasure_closed.png`, `treasure_opened.png`, `treasure_opened_skeleton.png`, `key.png`
- Audio in [src/audios/](src/audios/): `chest_open.mp3`, `chest_open_with_evil_laugh.mp3`

**Path alias:** `@` resolves to `./src`.

**Build output:** `build/` (not `dist/`).
