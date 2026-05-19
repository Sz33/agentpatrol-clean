# AgentPatrol — Landing Site

<a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License" /></a> <img src="https://img.shields.io/badge/Next.js-16.2.1-black" alt="Next.js 16" /> <img src="https://img.shields.io/badge/React-19-149eca" alt="React 19" />

Marketing / landing site for **AgentPatrol — Runtime Security for AI Agents**.

> AgentPatrol sits below your agent stack and enforces exactly what AI agents can and cannot do — kernel-level security for autonomous AI.

A single-page, scroll-driven experience built with Next.js 16, a real-time 3D robot hero (Three.js / React Three Fiber), GSAP scroll animations, and a working early-access capture endpoint backed by Neon Postgres. Fully responsive down to mobile.

## Tech Stack

| Area | Choice |
| --- | --- |
| Framework | **Next.js 16.2.1** — App Router, Turbopack, React 19, TypeScript (strict) |
| Styling | **Tailwind CSS v4** (oklch tokens) + global CSS, `shadcn/ui` (Radix) |
| 3D | **Three.js** + `@react-three/fiber`, `@react-three/drei`, `@react-three/postprocessing` |
| Animation | **GSAP** + ScrollTrigger, **Framer Motion** / `motion` |
| Data | **Neon serverless Postgres** (`@neondatabase/serverless`) for early-access signups |
| Icons | `lucide-react` + extracted SVGs |

## Prerequisites

- [Node.js](https://nodejs.org/) **24+**
- A Neon Postgres connection string (only required for the `/api/early-access` endpoint — the site renders fine without it; the form will error on submit if unset)

## Quick Start

```bash
git clone https://github.com/Sz33/agentpatrol-clean.git
cd agentpatrol-clean
npm install

# optional — only needed for the early-access form to persist
echo 'DATABASE_URL="postgres://..."' > .env.local

npm run dev          # http://localhost:3000
```

Production:

```bash
npm run build
npm run start        # serves the optimized build on :3000 (PORT=xxxx to override)
```

## Commands

```bash
npm run dev        # Dev server (Turbopack)
npm run build      # Production build
npm run start      # Serve the production build
npm run lint       # ESLint
npm run typecheck  # tsc --noEmit
npm run check      # lint + typecheck + build
```

## Page Composition

Rendered in `src/app/page.tsx`, top to bottom:

1. **SolaisLoadingScreen** — entry loader
2. **Navbar** (`hero-3d/Navbar`) — brand, nav links, "Request Early Access" CTA (opens modal)
3. **TeamHero** — fixed 3D robot canvas (`Hero3D` → `RobotScene`), headline, floating status chips
4. **TeamProblem** — MagicCard bento "Now what?" problem cards
5. **AboutFlythrough** — scroll-driven 3D fly-through
6. **SecuringHeadingZone**
7. **StackingSteps** — pinned, stacking how-it-works terminal cards
8. **FeaturesSection** — "What AgentPatrol Does" MagicCard grid
9. **SolaisMarqueeSection**
10. **WhyKernelSection** — application-layer vs. kernel-level comparison
11. **LiveDemoSection** — scripted live threat-catch terminal demo
12. **CinematicFooter** (`ui/motion-footer`) — curtain-reveal footer
13. **CustomCursor**, plus a global **Early-Access modal** wired via `EarlyAccessContext` and surfaced by every "Request Early Access" / "Try on your agent" CTA

## Key Behaviors

- **Early-access modal** — global context (`EarlyAccessContext` / `EarlyAccessRoot`); all CTAs across Navbar, hero, feature, demo, and footer call `open()`. Submissions POST to `/api/early-access`.
- **`POST /api/early-access`** — `src/app/api/early-access/route.ts`. Lazily creates the table and inserts the email via Neon. `neon()` is instantiated **inside** the handler (not at module scope) so the build doesn't require `DATABASE_URL`.
- **3D robot** — single fixed canvas shared across the hero + problem zones; scroll-driven rotation/eye-color, faded out past the problem section. Static (non-spinning) pose on touch devices.
- **Responsive** — three-tier system in `globals.css` (`≤640px` phone, `641–1024px` tablet) with `mobile-hide` / `mobile-grid-1` / `mobile-stack` utilities; hero relayout, robot constraint, and headline reflow on mobile. `viewport` export set in `layout.tsx`.
- **Scroll restoration** — `ScrollToTopOnReload` forces every refresh back to the hero (`history.scrollRestoration = "manual"`).

## Project Structure

```
src/
  app/
    layout.tsx              # fonts, metadata, viewport, EarlyAccessRoot, ScrollToTopOnReload
    page.tsx                # page composition
    globals.css             # design tokens + responsive system
    api/early-access/route.ts
  components/
    team-hero/              # TeamHero, Hero3D, RobotScene, TeamProblem
    hero-3d/                # Navbar, Hero
    ui/ , magicui/          # shadcn primitives + MagicCard/MagicBento
    *.tsx                   # section components
    EarlyAccess*            # modal + context + provider
    ScrollToTopOnReload.tsx
  lib/    types/    hooks/
public/                     # 3d models, robot assets, images, videos, seo, favicon
```

## Deployment

Standard Next.js. On Vercel (or any Node 24+ host): set `DATABASE_URL` for the early-access endpoint, then deploy. `npm run build && npm run start` is verified to produce a working server returning HTTP 200.

## License

MIT
