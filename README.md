# Minimalist Skincare (Config Scaffolding Only — No Source Code Committed)

**This repository does not contain the application's source code.** `package.json`, `vite.config.ts`, and `tsconfig.json` all reference `client/`, `server/`, and `shared/` directories (React frontend, Express backend, Drizzle schema), but none of those directories exist in this repo — `git ls-files` shows only config files (`package.json`, `vite.config.ts`, `tailwind.config.ts`, `drizzle.config.ts`, `tsconfig.json`, `postcss.config.js`, `components.json`, `.replit`) plus a `replit.md` design document. There is a single commit ("Add files via upload"), consistent with only the project scaffolding having been uploaded.

## What the app was intended to be (per `replit.md`, unverified against actual code)

According to `replit.md`, this was meant to be a mobile-first web app for AI-powered skin analysis: a guided multi-step flow (profile setup, skin-concern selection, chat-style consultation with camera photo capture) ending in product recommendations and a shopping cart/checkout. None of this logic can be confirmed since the `client/`/`server/`/`shared/` source is missing from the repo — the description here is the project's own stated intent, not verified functionality.

## Tech Stack (from `package.json`, dependencies only — code that uses them is missing)

- Frontend: React 18 + TypeScript + Vite, Radix UI + shadcn/ui, Tailwind CSS, Wouter (routing), TanStack Query, React Hook Form + Zod
- Backend: Express.js, Drizzle ORM (PostgreSQL dialect), `@neondatabase/serverless` (Neon serverless Postgres), Passport (local auth), `express-session` with `connect-pg-simple`
- Payments: Stripe (`@stripe/stripe-js`, `@stripe/react-stripe-js`, `stripe`)
- Built for/deployed via Replit (`@replit/vite-plugin-*`, `.replit` config)

## Status

Incomplete upload / scaffolding only. To make this repo usable, the `client/`, `server/`, and `shared/` source directories described in `replit.md` and referenced by the build config need to be added.
