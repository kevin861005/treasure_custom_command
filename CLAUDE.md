# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Interactive Treasure Box Game — a React single-page app where players click on treasure chests to find hidden treasure. One of three chests contains treasure (+$100), the others contain skeletons (-$50). The game ends when the treasure is found or all chests are opened.

## Commands

- `npm install` — install dependencies
- `npm run dev` — start Vite dev server on port 3000 (auto-opens browser)
- `npm run build` — production build to `build/` directory

There are no test or lint scripts configured.

## Architecture

- **Vite + React 18 + TypeScript** with SWC for fast compilation
- **Single-component app**: all game logic lives in `src/App.tsx` (state management via React hooks, no router)
- **UI library**: shadcn/ui components in `src/components/ui/` built on Radix UI primitives
- **Styling**: Tailwind CSS (config is inlined in `src/index.css`), utility helper `cn()` in `src/components/ui/utils.ts`
- **Animations**: `motion` (Framer Motion) for chest open/reveal animations
- **Path alias**: `@` resolves to `./src` (configured in `vite.config.ts`)
- **Static assets**: images in `src/assets/`, audio files in `src/audios/`
- `src/components/figma/ImageWithFallback.tsx` — reusable image component with error fallback
