# superintelligent-brand

The single source of truth for Superintelligent **marketing** design.

If you are about to make anything a customer will see that is not the training platform or Maturity Maps, it obeys this repo.

---

## The brand today: paper (v2.0.0)

Warm paper, near-black ink, ONE pastel accent the viewer picks from five, Inter and Inter Tight. Live on besuper.ai and register.besuper.ai since 2026-11-12 and on the training platform since 2026-11-09. The v1 dark brand (charcoal, teal and gold, Stabil Grotesk) is retired; its files are kept in `archive/` for reference only.

This repo exists so every surface (both websites, decks, invoices, emails, ads, images) reads one set of values instead of a copy. **This repo is consumed, never copied.** If you find yourself pasting a value out of here into another repo, stop. Read it from here instead.

---

## What is in here

| File | What it is | Who reads it |
|---|---|---|
| `BRAND.md` | The system. Rules, rationale, and what is out of scope. | Humans and agents, before designing anything |
| `tokens.css` | Custom properties and primitives | Next.js apps, deck HTML |
| `tokens.json` | The same values, parseable | PDF generators, Python, docx/xlsx builds, anything not CSS |
| `assets/` | Logos and the paper agent heads (see `assets/README.md`) | Anything that places a logo or robot |
| `archive/` | The retired v1 dark brand (rules and values) | Nobody, except to recognize an old value |

`tokens.json` matters more than it looks. Half of what gets made here is not a web page: exported PDFs, client reports, LinkedIn banners, spreadsheets. Those need the values in a form a Python or Node script can read, and without it people retype hexes from memory. That is how drift starts.

**Fonts.** Inter and Inter Tight are free (SIL Open Font License) on Google Fonts; load them from there or with `next/font/google`. Nothing to license.

---

## Current state

besuper.ai is the reference implementation (the "PAPER BRAND" block of its `src/app/globals.css`); register.besuper.ai shares `src/components/paper/` with it byte for byte. Neither imports `tokens.css` yet; both declare the same values, checked against this repo on 2026-12-03. A weekly drift report (`com.ryan.brand-drift-report`) compares the consumers against this repo.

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
ink = brand["ink"]["ink"]["hex"]
lilac = brand["accent"]["values"][0]["hex"]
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

- Does it still read with ink text on it, and in both Yellow and Lilac? See `BRAND.md` 2.2.
- Does a new hue collide with a program hue or a status color? A program hue must never read as a status.

---

## Out of scope

- **Maturity Maps** (retired 2026-09-24): its semantic score colors stay in the legacy code, untouched, until it is removed.
- **Internal tools** (`/admin`, the interview builder).
- **Old collateral** made before 2026-11-12 keeps the dark look until it is remade.

The training platform is no longer out of scope in spirit: it wears the same paper brand, and its `DESIGN.md` applies these values to app UI.
