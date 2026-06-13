# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server on port 3000 (auto-opens browser)
npm run build     # Production build → /build
npm run lint      # ESLint
npm run preview   # Preview production build locally
```

## Architecture

**Stack:** React 18 + TypeScript, Vite, Tailwind CSS 4, Motion (animations), Radix UI primitives.

**Entry points:**
- `src/main.tsx` — React root mount
- `src/App.tsx` — All game logic and UI (single-file, ~200 lines)

**Game logic (App.tsx):**
- 3 treasure boxes; one randomly assigned treasure on init via `useState`
- Opening a box: +$100 for treasure, -$50 for skeleton
- Game ends when treasure is found or all boxes are opened
- "Play Again" resets state (no persistence)

**Assets:**
- `src/assets/` — chest images (`treasure_closed.png`, `treasure_opened.png`, `treasure_opened_skeleton.png`, `key.png` cursor)
- `src/audios/` — `chest_open.mp3`, `chest_open_with_evil_laugh.mp3`

**Component library:** `src/components/ui/` contains 50+ pre-built Radix UI wrappers (shadcn-style). Use these for any new UI rather than building from scratch.

**Path alias:** `@` resolves to `src/` (configured in `vite.config.ts`).

**Theming:** CSS variables in `src/styles/globals.css`; dark mode via `next-themes`.

## Planned extensions (from README)

- Audio effects on box open (assets already present in `src/audios/`)
- Custom cursor using `key.png` on hover over boxes
- User auth + score persistence via SQLite
