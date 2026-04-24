# Real Car Cost — MVP

## What This Is

A web app that shows the real monthly cost of buying a car (loan + insurance, combined). Users enter a price, optionally refine with credit tier/term/down payment/ZIP/coverage, and see an estimated monthly cost range plus a benchmark comparison against other cars in the same price range.

## Core Principles

- **MVP discipline.** Simple > clever. Ship > polish. Reject over-engineering.
- **Spec before code.** No function gets written without its contract defined first.
- **Ranges, not exact numbers.** Every estimate is `{low, high}` — users see ranges because that's honest.
- **No premature infrastructure.** No database. No auth. No backend beyond what Next.js gives for free.

## Tech Stack

- Next.js 16 (App Router) + TypeScript + Tailwind CSS
- React Compiler enabled (automatic memoization)
- shadcn/ui for components (to be added)
- Vitest for testing the estimation logic (to be added)
- Deployed to Vercel (to be set up)

## Architecture

- All app logic runs in the browser (pure client-side React)
- State lives in React `useState` / `useReducer` — no global store, no persistence in v1
- Estimation is pure math, no API calls

## Project Structure

src/
app/ # Next.js pages (framework convention)
components/ # React UI components
lib/ # Pure logic (estimation, benchmarks) — testable without a browser
config/ # Rates config — single file, updated quarterly
types.ts # Shared TypeScript types
public/ # Static assets (images, icons)

## Key Product Decisions

- **No URL extraction in v1.** User pastes price directly. Extraction is v1.1.
- **Price-bucket benchmark.** User sees "above/below/typical for cars at this price" — targeted at active shoppers comparing options.
- **Quarterly manual rate updates.** All rates in `src/config/rates.ts` with a `lastUpdated` field shown in the UI footer.

## Features in Scope (MVP)

1. Price input (single field) → estimate
2. Result display: total monthly range, loan range, insurance range, 5-year total, benchmark message
3. Refinement controls (optional, collapsed by default): credit tier, term, down payment, ZIP, insurance type
4. Multi-car comparison (list of cars with monthly ranges, cheapest highlighted)

## Explicitly Out of Scope for v1

- Auth, accounts, saving cars across sessions
- Database of any kind
- URL scraping / link extraction
- Real lender or insurance APIs
- Mobile app

## Rates & Benchmarks Sources

See `src/config/rates.ts` (when created). Primary sources:

- APR: Experian State of Automotive Finance Market (Q4 2025), Bankrate weekly surveys
- Insurance: Bankrate / Insurify / MoneyGeek April 2026 national averages
- Benchmarks: Experian Sept 2025 (combined loan + insurance average ~$921/mo)

## How I Want You to Work With Me

- I am learning TypeScript (coming from Python). Explain TypeScript-specific syntax and idioms when you introduce them.
- I am writing the core logic myself — estimation math, benchmark comparison, component structure. Don't implement these unless I explicitly ask.
- You can implement: scaffolding, boilerplate, config files, test harness setup, TypeScript types FROM a spec I give you, obvious unit tests.
- When I ask for a review, flag bugs, suggest idiomatic improvements, and explain anything non-obvious.
- When I'm stuck, ask me what I've tried before suggesting solutions.
- Always use Plan Mode for anything touching more than one file or adding new logic. I want to see the plan before you touch files.

## Style

- TypeScript strict mode on
- No external libraries unless I approve them (Next.js, Tailwind, shadcn, Vitest are pre-approved)
- Prefer simple over clever
- Keep functions small and testable
- Pure functions where possible — they're easier to test and reason about

## Decisions Log

See `DECISIONS.md` for the full rationale behind architectural choices.
