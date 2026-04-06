# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install      # install dependencies
npm run dev      # dev server at http://localhost:3000 (auto-opens browser)
npm run build    # production build → build/
```

No lint or test scripts are configured.

## Architecture

All game logic lives in a single component: `src/App.tsx`. There is no router, no global state library, and no backend — this is a fully client-side React app.

**Game flow:**
- On mount, `initializeGame()` creates 3 `Box` objects, randomly assigning `hasTreasure: true` to one.
- `openBox(id)` updates score (+$100 treasure / −$50 skeleton) and sets `gameEnded` when the treasure is found or all boxes are opened.
- A "Play Again" button calls `resetGame()` → `initializeGame()`.

**UI layer:**
- Animations use `motion.div` from `motion/react` (Framer Motion).
- UI primitives are shadcn/ui components under `src/components/ui/` (Radix UI + Tailwind). Import them via the `@` alias: `@/components/ui/<name>`.
- Images (`src/assets/`) and audio files (`src/audios/`) are imported as ES modules.

**Path alias:** `@` resolves to `./src` (configured in `vite.config.ts`).

**Build output** goes to `build/` (not the default `dist/`).
