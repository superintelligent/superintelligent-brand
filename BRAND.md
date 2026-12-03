# Superintelligent Brand: the paper brand (v2.0.0)

**Status:** live on besuper.ai and register.besuper.ai since 2026-11-12, and on the training platform since 2026-11-09. Written down here on 2026-12-03 from the running code. This is the source of truth for anything a customer sees under the Superintelligent name: websites, decks, PDFs, invoices, emails, ads, social images.

**Where it comes from.** The live implementation is besuper.ai (`superintelligent/website`): the "PAPER BRAND" block at the end of `src/app/globals.css`, the shared parts in `src/components/paper/`, the program and set hues in `src/components/landing/program/palette.ts`. The training platform's `DESIGN.md` sections 1 and 2 say the same in app terms. The values are in `tokens.json` and `tokens.css` here; read them, never retype them.

**What it replaced.** The v1 dark brand (charcoal ground, teal and gold, Stabil Grotesk, blurred teal blobs, gradient and foil headlines) is retired. Its rules are in `archive/BRAND-v1-dark.md` for reference only. Nothing new is made in it. Old decks, campaign emails and documents keep the dark look until someone remakes them; new work never copies from them.

---

## 1. The idea in one line

Warm paper, near-black ink, ONE pastel accent, Inter and Inter Tight. Loud at the top of the type scale, quiet below it. Weight and tight tracking carry the personality, not color.

## 2. Color

### 2.1 The frame: paper and ink

| Token | Hex | Use |
|---|---|---|
| paper | `#f6f6f1` | The page ground and cards. There is no white surface; white is for form fields only. |
| paper band | `#ebeae4` | The deeper band a section sits on, or a set-apart fill inside a card. |
| paper line | `#dcdcd4` | Hairlines on paper. |
| paper rule | `#d2d1c9` | Hairlines on the band. |
| ink | `#161616` | Text, outlines, the dark moment's ground. |
| ink soft / faint | `#55554f` / `#77776f` | Secondary and tertiary text on paper. |
| on ink / soft / faint | `#f6f6f1` / `#b9b9b2` / `#8a8a83` | Text on an ink ground. |

An ink band (ink ground, paper text) is the one "dark moment" a page may have. It is a section, not the page.

### 2.2 The accent

The accent is one pastel the viewer picks on the web, with the five dots in the top bar: **Lilac `#b9a7ff` (the default), Sky `#7cc2ff`, Mint `#7ee0b5`, Pink `#ff8fa3`, Yellow `#ffdb33`.** The pick lives in the browser (`localStorage` key `super-accent`, `<html data-accent>`), shared by the website and the training platform.

- **The accent is a FILL.** Text on it is ink, never white; white fails on all five.
- **The accent is never a text color.** Emphasis in running text is ink weight, an underline, or the highlighter (the accent drawn behind the last words of a headline).
- **Never hard-code an accent hex on the web.** Use `var(--acc)` or the accent tokens, so the viewer's pick reaches it.
- **Check a new surface in Yellow and in Lilac.** They are the two extremes; a surface that reads in both reads in all five.
- **Fixed media** (a PDF, a slide, an ad, an email, an image) cannot follow a pick. Use Lilac, unless the piece belongs to one program, in which case that program's hue may take the places a program hue goes (2.3).

### 2.3 Programs have their own hues

A program's hue is the same for every viewer, whatever accent they picked:

| Program | Hue | fill / soft / strong |
|---|---|---|
| Executive Catch-Up | violet | `#8a55d6` / `#eae3f4` / `#5e33a6` |
| AI Champions Bootcamp | blue | `#2f6fde` / `#e0e8f5` / `#1f4fa8` |
| Executive Agent Leadership | orange | `#f08c2e` / `#f8e9da` / `#9a5310` |
| Executive Bundle | none of its own | ink and the accent |

`strong` is dark enough to read as text on paper or on the tint. The hue is carried by something already there (a card's edge, a label's text in `strong`, a picture), never by a dot added for it.

### 2.4 Paper is not colorless: the six hues for sets

Inside the frame, a SET of like things (weeks, specialists, departments, phases) gives each item its own hue so the viewer can tell them apart: **blue, violet, green, orange, red, yellow**, each with fill, soft and strong steps (`tokens.json` → `hues`). Six, no others, and never the viewer's accent. A seventh color is a brand decision, not a styling one.

Keep a mechanic that works (collapsing week cards, a crowd of agents) and change its colors; a section that runs to several screens collapses instead.

### 2.5 Status colors

Success `#2aa05a`, warning `#f2b90f`, danger `#e5484d`, on track `#5b8fe8`. State only, never decoration. Saturated on purpose so a status never reads as one of the pastels.

### 2.6 The color budget

Most of any surface is paper and ink. Color appears where it has a job: the accent on the one primary action and the highlighter; program hues on that program's things; set hues on the items of a set. When a surface feels loud, count the colored moments and remove one. Do not mute the hue.

### 2.7 Dots are rare, and each one has a job

(Ryan, 2026-11-12: "You overuse these dots next to everything.") A colored dot is earned only where it is the one thing telling the viewer which item is which, with nothing else doing that: the Programs menu's hue dots and the accent picker are the model. Never a dot beside a date, a label, an eyebrow, a heading, a list item or anything already named in words, and never as decoration. Before adding a dot, say what would go wrong without it. If the answer is nothing, leave it out.

## 3. Type

**Two faces, one family.** Reading text is **Inter**. Display text is **Inter Tight**. Code is Geist Mono. Both Inters are free (SIL Open Font License, on Google Fonts), so every deck, PDF and image can use the real faces; no substitute.

### 3.1 Marketing pages

| Role | Face | Weight | Size | Leading | Tracking |
|---|---|---|---|---|---|
| display (hero, section headline) | Inter Tight | 800 | `clamp(2.5rem, 6.4vw, 6rem)` | 0.95 | -0.05em |
| display small (the second size) | Inter Tight | 800 | `clamp(2.25rem, 4.8vw, 4.5rem)` | 0.97 | -0.045em |
| eyebrow | Inter | 600, uppercase | 13px, 14px from 640px | | 0.16em |
| body | Inter | 400 | | | |
| labels, buttons | Inter | 600 | | | |

Two headline sizes, no more. Headlines use `text-balance`.

### 3.2 Dense surfaces (the app, documents, invoices)

The training platform's six-size law: 11 label, 13 body, 15 lead, 18 title, 24 stat, 32 hero. The three large sizes are Inter Tight with tracking -0.02em, -0.03em, -0.04em. Pick by role, never by eye.

### 3.3 Casing and orphans

- **Title Case for things that name** (a card title, a program, a nav label). **Sentence case for things that say** (a headline that makes a statement, a button, body copy).
- No single word alone on a line in display copy, at any width.

## 4. Shape, depth and layout

- **Controls are 6px; cards are 10px.** An outline is 1.5px ink.
- **Flat.** A card is paper with a hairline; no resting shadow. Only an interactive card lifts, on hover.
- **Page shell:** max width 1320px; side padding 20px, 32px from 640px, 40px from 1024px.

## 5. Components

### 5.1 Buttons

| Button | Rest | Hover |
|---|---|---|
| accent | accent fill, ink text | accent 80% toward white |
| ink | ink fill, paper text | `#33332f` |
| outline | 1.5px ink border, ink text | floods to ink, paper text |

The dark side of every hover is ink. On an ink ground, use the on-ink variants so the focus ring (2px, offset 2px) shows. A link in a sentence is ink, semibold, with a 1.5px underline: never an accent-colored link.

### 5.2 Calls to action

- A button that says **Register** goes to the register page with the program in the link, always; never to a section of the same page. The way to the price is a "Pricing" link.
- A contact button is never a bare `mailto:`.
- A button-shaped element that does nothing is not allowed. A control looks like a control only if it is one.

### 5.3 Agents and the robot

An agent is drawn as a colored agent head, never an ink dot: filled body, an outline in the deep step of the same hue on every part, white eyes. Never black eyes, never a body without its outline (a pastel with no edge disappears into the paper). On an accent ground the head is ink with paper eyes. The files are in `assets/robots/`.

### 5.4 Logos

On paper: `assets/logos/logo-full-ink.png`. On an ink band: `logo-full-on-dark.png` (white). See `assets/README.md`.

## 6. Motion

Quiet. Color transitions at 150ms; a new step settles in over 260ms (`cubic-bezier(0.2, 0.7, 0.2, 1)`, from 8px below at zero opacity). Every animation and transition is switched off under `prefers-reduced-motion`.

## 7. Working outside the browser

Slides, PDFs, invoices, emails, ads and images obey this system. Read `tokens.json`; never retype a hex.

- **Absolute sizes change; roles and ratios do not.** A 1920x1080 slide runs bigger than a web page. It still gets the two headline sizes, one body, one eyebrow.
- **Print works now.** Paper prints; the ground may be dropped to white paper stock for a printed page, everything else holds. The accent is a fill, so it survives grayscale only as a tint: never let it carry meaning on its own in print.
- **Email:** the paper ground, ink text, an accent (Lilac) or ink button with ink or paper text. Email clients do not do `color-mix`, so use the sRGB values in `tokens.json` → `accent.lilacStepsApprox`.

## 8. Out of scope

- **Maturity Maps** is retired (since 2026-09-24, `/maps` redirects home). Its semantic score colors stay untouched in the legacy code until it is removed; nothing new uses them.
- **Internal tools** (`/admin` on besuper.ai, the unlisted interview builder) are not brand surfaces.
- **Old collateral** made before 2026-11-12 keeps its dark look until it is remade.

## 9. When the system does not have what you need

Do not invent a color, a size or a component. Name what is missing and stop. A change starts in this repo: change the values, bump the version, note it in `CHANGELOG.md`, then bring each consumer into line behind a preview a human looks at.
