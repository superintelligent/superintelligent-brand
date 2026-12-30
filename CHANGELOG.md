# Changelog

## 2.0.1 — 2026-12-29

Two trainings have new names. No value changed.

- Executive Catch-Up is now **AI & Agents Professional** (violet) and Executive Agent Leadership is **AI & Agents Advanced** (orange), live since 2026-12-28.
- The keys in `tokens.json` (`executiveCatchUp`, `executiveAgentLeadership`) stay, so nothing that reads them breaks.

## 2.0.0 — 2026-12-03

The paper brand. A breaking change: every value is new.

- **Ground:** charcoal `#1A1D24` and the blurred teal blobs are gone. The page is paper `#f6f6f1` with ink `#161616` text; one ink band is the dark moment.
- **Accent:** teal as the house color is gone. The accent is ONE pastel the viewer picks (Lilac default, Sky, Mint, Pink, Yellow). Text on it is ink; it is never a text color.
- **Programs:** Catch-Up is violet, the AI Champions Bootcamp blue, Agent Leadership orange (was teal / none / gold). Fixed for every viewer.
- **Sets:** six hues (blue, violet, green, orange, red, yellow) replace the nine agent hues.
- **Type:** Inter and Inter Tight replace Stabil Grotesk. Headlines are Inter Tight 800, tight tracking, two sizes. No gradient or foil text.
- **Shape:** 6px controls, 10px cards, 1.5px ink outlines; flat. CTAs are no longer pills.
- **Assets:** new `logo-full-ink.png` for paper; new paper agent heads in `assets/robots/`. The teal robots moved to `assets/retired-v1-dark-robots/`.
- **Archive:** v1 rules and values kept in `archive/` so old values can be recognized.

**What breaks:** anything reading `identity.teal`, `identity.gold`, `teal.*`, `agentHues`, `background`, `gradient` or `robot.body` from `tokens.json`. Those keys are gone; read `archive/tokens-v1-dark.json` only to recognize old values.

Source: the live code (besuper.ai and register.besuper.ai, live 2026-11-12) and the training platform's `DESIGN.md` sections 1 and 2.

## 1.1.0 — 2026-07-29

Assets arrive, and one color is promoted to a token.

- **`assets/logos/`**: the full lockup (dark and light grounds), the
  high-res white master, the square icon marks, and the AI Daily Brief
  logo. Inventory across all three consumers found every copy
  byte-identical, so this is a centralization, not a reconciliation.
  (`si-icon-on-dark.png` in two repos is the same file as
  `icon-on-dark.png` under an older name.)
- **`assets/robots/`**: the mascot robot as a static SVG (the animated
  component in `enterpriseclaw-landing` stays the interactive source of
  truth), plus the outline robot head in all nine agent hues and a
  `currentColor` template. See `assets/README.md` for usage rules.
- **New token `robot.body` = `#2A7A7A`**: the mascot's body teal,
  previously an unregistered literal on the register chat widget.

## 1.0.1 — 2026-07-29

Boundary correction, no token value changes. The Maturity Maps exclusion
was scoped too wide: what is protected is the SEMANTIC color system (the
five-stop score band ramp, the PDF report surface, the celebration set),
not the page ground. Ryan's ruling: Maps runs on the marketing ground
(`#1A1D24`) and follows it when it changes; only the band ramp is
untouchable. BRAND.md Part 0 and `tokens.json.outOfScope` updated to
match. Nothing breaks: no consumer reads the old wording mechanically.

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
