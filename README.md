# superintelligent-brand

The single source of truth for Superintelligent **marketing** design.

If you are about to make anything a customer will see that is not the training platform or Maturity Maps, it obeys this repo.

---

## Why this exists as its own repo

Creating a single source of truth for brand consistency across new marketing assets 

The measured result of that arrangement, as of 2026-07-29:

- Three repos ran the same forked `globals.css`, diverged on two token values, and nobody knew
- Gold existed at two different hex values, one object literal declared both
- `font-semibold` and `font-bold` rendered identically because no 600 face was ever loaded
- The decks carried a header saying "keep in sync with the production app," dated three months stale
- Roughly 40 CSS rules were dead, copied forward at each fork

None of that was carelessness. It is what copies do.

**This repo is consumed, never copied.** If you find yourself pasting a value out of here into another repo, stop. Read it from here instead.

---

## What is in here

| File | What it is | Who reads it |
|---|---|---|
| `BRAND.md` | The system. Rules, rationale, and what is out of scope. | Humans and agents, before designing anything |
| `tokens.css` | Custom properties and primitives | Next.js apps, deck HTML |
| `tokens.json` | The same values, parseable | PDF generators, Python, docx/xlsx builds, anything not CSS |
| `assets/` | Logos, icon marks, the mascot robot, the nine agent robot heads (see `assets/README.md`) | Anything that places a logo or robot |

`tokens.json` matters more than it looks. Half of what gets made here is not a web page: exported PDFs, client reports, LinkedIn banners, spreadsheets. Those need the values in a form a Python or Node script can read, and without it people retype hexes from memory. That is how drift starts.

**Fonts are deliberately NOT in this repo.** This repo is public and Stabil Grotesk is a commercially licensed typeface; its files must not be publicly redistributed. The four `.otf` faces live inside each consumer that renders text (`enterpriseclaw-landing/src/fonts/`, `decks/shared/fonts/`). They essentially never change, so they are the least drift-prone part of the system.

---

## Current state

The three consumers do not yet import `tokens.css` directly; each still declares its own values, which were verified equal to this repo's at extraction (see `CHANGELOG.md`). Mass-rewiring correct literals to `var()` references was considered and deliberately deferred: high touch count, real visual risk, no drift benefit while the weekly report runs. New code should reference tokens; existing correct literals get rewired opportunistically when a file is touched anyway.

A weekly scheduled drift report compares all three consumers against this repo and reports any divergence.

---

## Consuming it

### Anything running on Ryan's machine or in CI

Read the raw files, no auth needed:

```
https://raw.githubusercontent.com/superintelligent/superintelligent-brand/main/tokens.json
```

### Next.js apps (`enterpriseclaw-landing`, `super-website`), eventually

```bash
npm install github:superintelligent/superintelligent-brand
```

```css
/* src/app/globals.css */
@import "superintelligent-brand/tokens.css";
```

Local values may extend the token set. They may not redefine it. If you need a color this repo does not have, that is a pull request here, not a literal at the call site.

### Everything else

Read `tokens.json`. Never retype a hex.

```python
import json
brand = json.load(open("tokens.json"))
teal = brand["identity"]["teal"]["hex"]
```

### Agents

There is a companion skill, `brand-system`, installed at `~/.claude/skills/brand-system/`. Any agent drafting a marketing asset should load it before making a single design decision. Same pattern as `voice-ryan` for copy: the skill is how the rules reach work that happens in a fresh session with no context.

---

## Changing the brand

**This repo is the source of truth. A change starts here** (Ryan's rule, 2026-07-29). Four steps, in order:

1. **Change the values in this repo**: `tokens.json` and `tokens.css` (and `BRAND.md` if a rule changes), and bump the version in `tokens.json` + `package.json`.
2. **Note it in `CHANGELOG.md`**, including what breaks.
3. **Bring each consumer into line**: the register site and besuper.ai each get the change as a PR, and a human looks at the preview before it merges. The decks' `shared/` folder gets the new values; individual decks follow the one-off rule in that project.
4. **The Monday drift report is the backstop**: it compares every consumer against this repo and flags anything that was missed.

**Two checks before any color change:**

- Does it collide with the Maturity Maps score ramp? `#5BC4C4` and `#A78BFA` are shared. See `BRAND.md` Part 0.
- Is it actually a conflict, or just a small number? Hex is one of six axes. Material, motion, area, shape, and context all matter more than distance. `BRAND.md` Part 0 has the test.

---

## Out of scope

Two things this repo does not govern, and must never be changed to match it:

- **The training platform** (`training-platform`, `tp-wt`). Its own design system.
- **The Maturity Maps semantic colors** (`super-website/src/app/maps/**`). Its score colors carry meaning: `#FB7185` significantly behind, `#FBBF24` behind, `#5BC4C4` on track, `#34D399` ahead, `#A78BFA` significantly ahead. They interpolate, so moving one shifts every reading near it, including in reports already delivered. The Maps page ground is the one exception: it follows the marketing ground (Ryan, 2026-07-29). See `BRAND.md` Part 0.
