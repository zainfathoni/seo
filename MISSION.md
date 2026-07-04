# Mission: Fix "Duplicate without user-selected canonical" on my SPA

## Why
Google Search Console flags my Vite/CRA React SPA (hosted on Supabase, data fetched
client-side from Supabase) with "Duplicate without user-selected canonical", so my
pages don't get indexed. I want to understand *why* Google sees my routes as
duplicates and ship a fix that gets every route indexed under its own URL.

## Success looks like
- I can explain, without notes, why every route of a client-rendered SPA looks like
  the same page to Googlebot's first crawl wave.
- I can explain what a canonical is, how Google picks one, and why "no user-selected
  canonical" appears.
- I pick and implement the right fix for a Vite SPA on static Supabase hosting
  (prerendering/SSG vs meta-tag-only vs SSR migration) and can defend the choice.
- GSC's Page indexing report shows the affected URLs moving to "Indexed".

## Constraints
- Stack is fixed for now: Vite/CRA React SPA + Supabase backend and hosting (static).
- Learner prefers interactive quizzes and micro-world demos
  (per Geoffrey Litt, "Understanding is the new bottleneck", 2026-07-02).

## Out of scope
- Full migration to Next.js/Remix (mention as an option, don't teach it yet).
- Off-page SEO, content strategy, Core Web Vitals.
