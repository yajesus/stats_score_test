The Sports Hub

Lightweight React + Vite frontend for browsing football matches and match details.

This project is a frontend client that consumes TheSportsDB public API to display upcoming/last matches, live-like updates (via polling), and detailed match pages. It demonstrates a component-driven architecture, reusable hooks, and Tailwind-based styling.

---

## Table of Contents

- Overview
- Features
- Tech Stack
- Getting Started
- Available Scripts
- Configuration
- Project Structure
- Contributing
- License

---

## Overview

The app provides a fixtures dashboard (live/upcoming), league/team filtering, and detailed match pages including an events timeline and summaries. It is implemented in TypeScript with a focus on maintainability and UI fidelity.

## Features

- Fixtures dashboard: live and upcoming matches, league filters
- Match detail pages: event timelines, lineups, summary
- Favorites support (local state/hooks)
- Polling for live match updates (configurable interval)
- Responsive layout using Tailwind CSS

## Tech Stack

- React + Vite
- TypeScript
- Tailwind CSS
- React Router
- Axios (for HTTP requests)

---

## Getting Started

Prerequisites

- Node.js 18+ (recommended)
- npm or yarn

Install

```bash
npm install
```

Run locally (development)

```bash
npm run dev
```

Build

```bash
npm run build
```

Preview production build

```bash
npm run preview
```

Lint

```bash
npm run lint
```

---

## Available Scripts (from package.json)

- `dev`: start Vite dev server
- `build`: compile TypeScript and build with Vite
- `preview`: preview production build
- `lint`: run ESLint

## Configuration / API

The app points to TheSportsDB API. Key constants are in `src/constants/api.ts`:

- `API_BASE_URL` — base API URL (default: https://www.thesportsdb.com/api/v1/json/3)
- `DEFAULT_LEAGUE_ID` — default league used by the app
- `LIVE_POLLING_INTERVAL` — polling interval (milliseconds) used to simulate live updates

If you need to override the API URL or keys, update the constants or add env-driven configuration as needed.

---

## Project Structure (high level)

- `src/components` — UI components (MatchCard, MatchesDashboard, MatchDetails, etc.)
- `src/hooks` — reusable hooks (`useMatches`, `useLiveMatches`, `useFavorites`)
- `src/constants` — API endpoints and theme constants
- `src/services` — API service wrappers
- `src/types` — TypeScript types and interfaces
- `src/utils` — small utilities

---

## Contributing

- Open issues or PRs for bug fixes and improvements.
- Follow the existing code style (TypeScript, React hooks, Tailwind utilities).

---
