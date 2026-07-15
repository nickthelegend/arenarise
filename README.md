# ArenaRise

> A retro, pixel-art frontend for a beast-battle game concept — create beasts, fight in the arena, and trade the imagined **$RISE** token.

## Overview

ArenaRise is a **Next.js frontend prototype** for a blockchain-style creature-battle game. Players generate unique beasts, manage an inventory, stake tokens, and fight turn-based PVE/PVP battles — all wrapped in an 8-bit pixel aesthetic built with custom "8bitcn" components and the Press Start 2P / VT323 fonts.

This repository is UI-first: the gameplay, balances, swaps, and battles currently run on **mock data and client-side logic**. There is no wallet connection or on-chain contract wired in yet, so it serves as a design and interaction prototype for the game rather than a playable on-chain product.

## Features

- **Beast generator** (`/create`) — rolls a random beast with a type, element, rarity, and rarity-scaled Attack / Defense / Speed / Health stats, with a displayed generation cost.
- **Inventory** (`/inventory`) — grid of owned beasts with a detail panel showing full stats, element, level, and rarity, plus battle/delete actions.
- **Battle arena** (`/battle`) — PVE and PVP modes with beast selection, enemy/opponent picking, and a matchmaking placeholder.
- **Turn-based combat** (`/battle/[id]/start` → `/arena`) — stake $RISE to enter, then a move-based fight (attack / defend / heal) with health bars, a live battle log, and win/lose resolution.
- **Token swap** (`/swap`) — a $RISE ↔ TON swap interface with balance display, MAX helper, live rate calc, and a recent-swaps list.
- **Pixel UI kit** — bespoke 8-bit styled `button`, `card`, `badge`, `tabs`, and `health-bar` components built on Radix primitives and Tailwind.
- Responsive layout with a sticky navbar, mobile navigation, dark theme, and Vercel Analytics.

## Tech Stack

- **Framework:** Next.js 16 (App Router, React 19)
- **Language:** TypeScript 5
- **Styling:** Tailwind CSS v4, `tailwindcss-animate`, custom pixel fonts (Press Start 2P, VT323)
- **UI:** Radix UI primitives, custom 8bitcn components, `lucide-react` icons
- **Forms & data:** `react-hook-form`, `zod`, `recharts`
- **Tooling:** pnpm, ESLint

## Getting Started

```bash
# clone the repo
git clone https://github.com/nickthelegend/arenarise.git
cd arenarise

# install dependencies
pnpm install

# run the dev server (http://localhost:3000)
pnpm dev

# production build
pnpm build
pnpm start
```

## Project Structure

```
app/
  page.tsx              # landing page
  create/               # beast generator
  inventory/            # beast collection + details
  battle/               # PVE/PVP arena
    [id]/start/         # stake to enter
    [id]/arena/         # turn-based combat
  swap/                 # $RISE <-> TON swap
  layout.tsx            # root layout, fonts, analytics
components/
  8bitcn/               # pixel-styled UI primitives
  navbar.tsx
  ui/                   # shadcn/ui components
hooks/
lib/
public/
styles/
```

---

Built by [nickthelegend](https://github.com/nickthelegend) · [nickthelegend.tech](https://nickthelegend.tech)
