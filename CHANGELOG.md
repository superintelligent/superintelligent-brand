# Changelog

## 1.0.0 — 2026-07-29

First extraction. Derived from the running code at register.besuper.ai (`enterpriseclaw-landing`): 708 lines of `globals.css`, `layout.tsx`, and 55 marketing components. Nothing in this release is aspirational.

**Decisions made at extraction:**

- `#1A1D24` is the marketing ground. besuper.ai's `#050507` becomes ink-on-teal only.
- Gold is `#E8B64D` / `232,182,77`. The `234,191,88` variant in circulation is wrong.
- Weight collapses to Bold 700. No 600 face exists, so `font-semibold` was never real.
- The teal scale closes at three steps plus the CTA gradient. Six values retired.
- Section washes cap at 0.11 alpha and terminate at `rgba(26,29,36,0)`.
- Fonts are excluded from this public repo (commercial license); they live in each consumer.
- Token rewiring in consumers is deferred and opportunistic. Correct values written as literals are not drift; the weekly report watches for actual divergence.

**Known open, tracked in BRAND.md Part 9:**

- Four shared components would benefit from extraction someday: Button, TintedCard, TierCard, GuideWindow. 24 inline button implementations and one 130-line chat component duplicated verbatim. Deferred deliberately; cross-repo component packaging is heavier than a solo operation needs.
- `.animate-pulse-slow` and all hover motion are unguarded for reduced motion.
- Roughly 40 dead CSS rules await deletion, minus those retained for archived sections.

**Explicitly out of scope, do not change to match:** the training platform, and Maturity Maps.
