# Decisions Log — Real Car Cost

## 2026-04-23 — Initial Architecture

**Decision:** Next.js 16 (App Router) + TypeScript + Tailwind CSS, deployed on Vercel.

**Context:** Building an MVP web app that estimates monthly cost of car ownership (loan + insurance) with benchmark comparisons. Must ship in days, not weeks.

**Why:**

- Next.js: one framework for frontend + any future backend needs (API routes if we add URL extraction later). Free hosting on Vercel.
- TypeScript: catches type errors at compile time; makes data contracts explicit; transferable skill.
- Tailwind: fast styling, no CSS file sprawl.
- Vercel: zero-ops deployment, instant from git push, free tier covers MVP.

**Alternatives rejected:**

- Vite + separate backend: more moving parts than needed.
- Python (Flask/FastAPI): browser doesn't run Python natively; would require JS frontend anyway, doubling the stack.
- Database (Postgres/etc.): no persistence needed for v1 — React state only.

## 2026-04-23 — URL Extraction Deferred to v1.1

**Decision:** v1 will ask for price directly, not extract from a URL.

**Why:** The core value prop is the combined cost estimate, not URL scraping. Extraction is high-risk (sites block bots, change HTML) and low-contribution to the core value. Validate the estimate feature first; add extraction once we know users care.

## 2026-04-23 — Benchmark: Price-Bucket Over National Average

**Decision:** v1 uses a price-bucket benchmark ("vs. other cars in this price range") rather than a national-average benchmark.

**Why:** Target user is an active car shopper comparing options, not a curious browser. Price-bucket benchmark becomes a "deal detector" that gets more useful when users adjust refinement controls (credit tier, term length, down payment). National average would always show used cars as "below average," which is true but unhelpful for someone choosing between two used cars.

**Tradeoff accepted:** Benchmark data is derived from published averages (Experian, Edmunds), not direct from a paid dataset. Directionally correct rather than precisely sourced — acceptable for MVP.

## 2026-04-23 — Rate Update Strategy: Quarterly Manual

**Decision:** All rates/benchmarks live in a single config file. Manual quarterly updates. No auto-fetching pipeline for v1.

**Why:** Rates (APR, insurance) move slowly enough that quarterly updates keep us accurate. Automated pipeline is ~10x the work for ~2% better accuracy at MVP scale.

## 2026-04-23 — Collaboration Style: Hybrid with AI

**Decision:** Jonathan writes all core logic (estimation, benchmarks, component structure, types). Claude Code handles scaffolding and boilerplate. Jonathan reviews everything before accepting.

**Why:** Goal is mid-level engineering skill development while shipping an MVP. "AI writes everything" produces a working app but no learned skills. "No AI" produces slow progress. Hybrid balances both — deep work on core logic stays human, leverage on boring parts is delegated.

## 2026-04-23 — React Compiler Enabled

**Decision:** Enabled React Compiler during `create-next-app` scaffolding.

**Why:** Automatically handles memoization (useMemo/useCallback/React.memo) at build time. Lets us write simpler component code without manually optimizing for re-renders. Stable as of late 2025. Fits our "simple > clever" principle — the compiler handles cleverness for us.

**Tradeoff accepted:** Slightly slower builds; extremely rare chance of compiler bugs. Acceptable given our small project scale.

## 2026-04-23 — Project Structure: src/ Directory

**Decision:** Use the `src/` directory for all application code, rather than keeping `app/` at the project root.

**Why:** Cleaner separation between config files (at root) and code (in `src/`). Matches convention of many larger Next.js codebases. Small aesthetic win at zero cost since we caught this early in scaffolding.

**Tradeoff accepted:** One extra folder level in all import paths. Negligible.
