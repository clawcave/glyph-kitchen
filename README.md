# Glyph Kitchen

A playful recipe organizer where each recipe is visualized as a customizable “glyph card” (simple icons + color tags for cuisine, difficulty, time, and dietary notes). Users can add/edit recipes, generate a randomized weekly menu with a constraint picker (e.g., under 30 minutes, vegetarian, no repeats), and export/share the menu as a printable card layout. Everything runs client-side with localStorage, with clear components for Recipe Form, Recipe Library grid, Filter/Tag panel, Weekly Menu generator, and Print/Export view.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
