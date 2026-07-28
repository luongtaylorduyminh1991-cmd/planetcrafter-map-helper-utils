# mapa

**Purpose:** A Planet Crafter map helper — plot and manage markers (rooms, ore deposits, custom points) on a coordinate grid to remember locations in the game. (npm package name: `planetcrafter-map-helper`.)

**Stack:** Next.js 13.4 (App Router) + React 18 + TypeScript, Tailwind CSS.

**Run:**
- `npm run dev` – start dev server (http://localhost:3000)
- `npm run build` – production build
- `npm run start` – serve production build
- `npm run lint` – ESLint

**Structure (`src/`):**
- `app/page.tsx` – the entire app: an SVG canvas where you click to place markers, an add form (type = room/ore/custom + description), a marker list, and hover/selected coordinate readouts. Markers persist to `localStorage`.

**Status/Notes:** Single-file, self-contained utility themed around the game Planet Crafter. All logic lives in `page.tsx`; no backend, state saved client-side in localStorage.
