# Superintelligent Marketing Design System

**Status:** Derived from code, 2026-07-29. Source of truth for all outward-facing marketing: websites, sales decks, client-facing documents, ads, social.

**Where it comes from.** Every rule below was extracted from the running code at `register.besuper.ai` (repo `enterpriseclaw-landing`): `src/app/globals.css` (708 lines), `src/app/layout.tsx`, and 55 marketing components under `src/components/landing/`, `src/components/sprint/`, and `src/components/ui/`. Nothing here is aspirational. Where the code contradicts itself, this document picks the winner and says why.

**Scope.** Marketing only. Two things are explicitly out of scope and must not be changed to match this document:

1. **The training platform** (`training-platform`, `tp-wt`). Its own design system.
2. **Maturity Maps** (`super-website/src/app/maps/**`). Its own standalone product with a deliberate, semantic color system. See Part 0.

---

# Part 0: The Maturity Maps semantic colors are off limits

**What is protected under `super-website/src/app/maps/` is the MEANING-CARRYING color system**: the five-stop score band ramp, the interpolation between its anchors, the PDF report surface constants, and the celebration set. Those were chosen deliberately, they carry meaning, and no marketing reconciliation touches them.

**The page ground is NOT protected.** Ryan's ruling, 2026-07-29: Maps runs on the marketing ground (`#1A1D24` as of v1.0.1) like the rest of the site. When the marketing ground changes, Maps' ground follows; the band ramp does not move.

This section exists because the semantic colors look like drift and are not. Anyone auditing besuper.ai will find rose, amber, emerald, and violet outside the marketing palette and reach for a find-and-replace. Do not.

## The score scale (semantic, five stops)

Defined in `maps/utils/generatePDF.ts` as `RING_STOPS` and the legend, resolved through `getScoreColor` / `scoreRgb` / `ringColorAt`.

| Band | Hex | rgb | Means |
|---|---|---|---|
| Lowest | `#FB7185` | `251, 113, 133` | Significantly behind |
| Low | `#FBBF24` | `251, 191, 36` | Behind |
| Mid | `#5BC4C4` | `91, 196, 196` | On track |
| High | `#34D399` | `52, 211, 153` | Ahead |
| Highest | `#A78BFA` | `167, 139, 250` | Significantly ahead |

Score colors interpolate between stops (`lerpColor`), so these are not five swatches. They are the anchors of a continuous ramp. Changing one value shifts every score reading between it and its neighbors.

## The report surface (print, deliberately not the marketing ground)

| Constant | rgb | Role |
|---|---|---|
| `BG` | `10, 10, 12` | PDF ground |
| `CARD` | `18, 19, 24` | Card |
| `ZEBRA` | `15, 16, 20` | Table stripe |
| `BODY` | `195, 195, 210` | Body text |
| `MUTED` | `120, 120, 140` | Secondary text |
| `DIM` | `70, 70, 85` | Tertiary text |

This is a generated PDF, not a web page. It does not use `#1A1D24` and should not.

## Celebration

`CONFETTI_COLORS = ["#5BC4C4", "#2dd486", "#f5b82e", "#9d4edd", "#ffffff"]` in `CelebrationPopup.tsx` and `DashboardUnlockedPopup.tsx`.

## The one real cross-product constraint

**`#5BC4C4` means two things.** On marketing it is the brand teal. Inside Maturity Maps it is the "on track" score band, sitting between amber and emerald on a semantic ramp.

If the marketing teal is ever revalued, the Maturity Maps scale silently re-means, and a company reading "on track" gets a different color than the one the legend was designed around. Any change to `--teal` must be checked against `RING_STOPS` first. Today they agree, which is why nobody has noticed.

## The reconciliation, measured

Every Maturity Maps color against its nearest marketing color, CIEDE2000. Below 2 is imperceptible, 2 to 10 is visible at a glance, above 10 reads as a different color.

| ΔE | Maturity Maps | Role | Nearest marketing | Verdict |
|---|---|---|---|---|
| **0.00** | `#5BC4C4` | On track | `#5BC4C4` brand teal | Already unified |
| **0.00** | `#A78BFA` | Significantly ahead | `#A78BFA` agent 3 | Already unified |
| 2.38 | `#121318` | PDF card | `#14181F` tinted card | Print surface, leave |
| **3.81** | `#F5B82E` | Confetti gold | `#E8B64D` brand gold | **Align** |
| 5.24 | `#0A0A0C` | PDF ground | `#14181F` | Print surface, leave |
| **5.36** | `#FBBF24` | Behind | `#E8B64D` brand gold | **Collision, see below** |
| 5.43 | `#34D399` | Ahead | `#5DCAA5` agent mint | Semantic, leave |
| **7.81** | `#2DD486` | Confetti green | `#10B981` agent 6 | **Align** |
| **7.83** | `#9D4EDD` | Confetti violet | `#7C3AED` agent 9 | **Align** |
| 10.81 | `#46465A` | PDF dim text | `#262A35` | Print, leave |
| 21.50 | `#78788C` | PDF muted text | — | No equivalent |
| 30.52 | `#FB7185` | Significantly behind | — | **No equivalent, correctly** |

**Two of the five score bands already sit exactly on marketing colors.** That is not an accident and it is the right amount of alignment. Teal means both "our brand" and "on track," which reinforces rather than confuses.

### Align these three. They carry no meaning.

Confetti fires on a celebration. It is decoration, not data. All three are near-misses of colors you already own:

```
#F5B82E  →  #E8B64D   (brand gold)
#2DD486  →  #10B981   (agent 6 emerald)
#9D4EDD  →  #7C3AED   (agent 9 violet base)
```

That is the whole safe opportunity. Free, invisible to customers, three fewer off-system hexes.

### Leave the score bands alone.

`#FBBF24` and `#34D399` are 5.4 from marketing neighbors. Close enough to look like drift, but they are anchors of an interpolated ramp. Moving one shifts every score reading near it, including in reports customers already received. Tidiness is not worth that.

### The gold "collision" is mostly not one. Hex is one variable of five.

`#E8B64D` (Leadership) and `#FBBF24` (Maturity Maps "behind") are 5.36 apart, which on a swatch chart looks like a problem. On the actual surfaces it mostly is not, because **a color's identity is the whole tuple: hue, material, area, motion, shape, and context.** ΔE measures one of those, and it happens to be the axis where these two are closest.

What the code actually does with gold:

| Axis | Marketing gold | Maturity Maps `#FBBF24` |
|---|---|---|
| **Material** | Foil in 11 places: a five-stop metal gradient | Flat |
| **Motion** | 6s shimmer sweep, `background-size: 250%` | Static |
| **Area at full saturation** | Small text only, ~12 sites: eyebrows, a `+` glyph, a 9px badge, hover states. **Never an area fill.** | Bar, ring, and legend-chip fills |
| **Everything else** | `rgba` at 0.09–0.55: washes and 1px hairlines | Solid |
| **Shape** | Pill CTA, uppercase eyebrow, hairline seam | Data mark inside a chart |
| **Context** | Marketing page or deck | Report surface, usually PDF |

A shimmering five-stop metal on a pill and a flat swatch inside a bar chart are not the same color to a viewer, whatever the arithmetic says. The eye reads material and motion before it reads hue.

**So do not move either value.** Alternatives were tested and none help enough to be worth the cost:

| Candidate | ΔE from current gold | ΔE from "behind" |
|---|---|---|
| `#E8B64D` (current) | 0.00 | 5.36 |
| `#D9A63F` | 4.26 | 8.42 |
| `#C8961E` | 9.04 | 12.10 |

`#C8961E` gets separation, but it is already a mid-stop of `--foil-gold`, so promoting it to the flat gold would flatten the metal. Hue cannot solve a problem that is not primarily about hue.

**And the two never co-occur.** Maturity Maps and the Executive Agent Leadership Program are separate products with separate decks (Ryan, 2026-07-29). The only scenario where the discriminators would collapse, two small flat static gold marks in one eyeline, cannot arise. **No action falls out of this. Do not open it again.**

The one condition that would change that: a deck that pitches both products together, for example an audit-to-program upsell. If that ever gets built, the rule is one line: on a slide presenting Maturity Maps score output, the section eyebrow is teal, not gold.

### The general rule this proves

**Never resolve a color question with a distance number alone.** Before calling two colors a conflict, check all six axes above. Two colors 5 ΔE apart are a problem if both are flat fills of similar size in the same eyeline, and a non-issue if one shimmers on a button and the other sits in a chart.

The same test applies to the other near-misses in this table. `#34D399` at 5.43 from the agent mint never co-occurs with it, because one lives in a score ramp and the other in a robot-head stroke at 34–55% opacity.

### `#FB7185` has no marketing equivalent, and it should stay that way.

Nothing in the marketing palette is within 30 ΔE of the "significantly behind" rose. That is correct and deliberate. Part 2.2 reserves semantic color for state, and a marketing page has almost no state. Maturity Maps is entirely state. The two palettes are supposed to diverge at the warning end. Do not add a rose to marketing to "complete the set."

---

---

# Part 1: What the code proves

Before the rules, the three findings that change what you do next.

### 1. The token layer is bypassed almost entirely

`globals.css` declares a proper token architecture: `--teal-light/mid/dark/darker`, `--card-bg`, `--near-black`, nine `--agent-*` hues, `--gold-ink`, `--silver-ink`, all exported as Tailwind utilities through `@theme inline`.

Consumers in the component tree:

| Token | Files consuming it |
|---|---|
| `--teal-light`, `--teal-mid`, `--teal-dark` | 1 each, all in `AmbientBackground.tsx` |
| `--teal-darker`, `--card-bg`, `--agent-1..9`, `--violet-glow`, `--gold-ink`, `--silver-ink` | **zero** |
| Tailwind utilities `text-teal-light`, `bg-teal-mid`, etc. | **zero** |

Every accent on the site is a hardcoded literal (`text-[#5BC4C4]`) or an inline style string. The system exists on paper and is not wired up. That is why the same color appears in the codebase at three different values, and it is the root cause of nearly every defect below.

### 2. `font-semibold` and `font-bold` render identically

`layout.tsx` loads four Stabil Grotesk faces: 300 Light, 400 Regular, 500 Medium, 700 Bold. There is **no 600 face**. CSS font matching resolves a requested 600 upward to 700. So all 45 `font-semibold` sites, plus every eyebrow on the site (`.eyebrow { font-weight: 600 }`), render as Bold 700.

Roughly 98 of about 108 weighted elements on the site are the same weight. The bold/semibold distinction in the source is invisible today and would break in the wrong direction the moment anyone adds a SemiBold face.

Light 300 is loaded on every page and referenced zero times.

### 3. Gold has three different values that are supposed to be one

`#e8b64d` is the Executive Agent Leadership identity hue, declared as a local `const GOLD` in six separate files. Its correct rgb triple is `232,182,77`. But `234,191,88` (which is `#EABF58`) is used 24 times against the correct triple's 15, including inside a single object literal in `ProgramsPricing.tsx` that declares both:

```js
const GOLD = { hue: "#e8b64d", rgb: "234,191,88" }   // these are different colors
```

Visible effect: on the Leadership pricing card, the border and glow are a measurably lighter, yellower gold than the eyebrow text sitting on top of them.

---

# Part 2: Color

## 2.1 The two program identities

The system has **two identity hues**, and the pairing is explicit in code (`TwoProgramsSplit.tsx`, `ToolRiver.tsx`, `AgentCore.tsx`, `LeadershipBody.tsx`).

| | Hex | rgb | Program |
|---|---|---|---|
| **Teal** | `#5BC4C4` | `91, 196, 196` | Executive Catch-Up |
| **Gold** | `#E8B64D` | `232, 182, 77` | Executive Agent Leadership |

**Rule:** the section eyebrow takes the page's program identity hue. Inline links stay teal on every page, regardless of program. Teal is the house color; gold is the Leadership signature.

`234,191,88` is wrong everywhere it appears. Correct it to `232,182,77`.

## 2.2 The full color set

Nothing outside this table ships in a marketing surface.

### Neutrals (the field)

| Token | Value | Role |
|---|---|---|
| `--bg` | `#1A1D24` | Page ground. Every fade and wash terminates here. |
| `--surface` | `#14181F` | Tinted card base |
| `--card-top` | `#262A35` | Card core gradient, top stop |
| `--card-bottom` | `#21242E` | Card core gradient, bottom stop |
| `--card-flat` | `#23272F` | Untinted card fill |
| `--ink-on-light` | `#050507` | Text on a teal fill |
| `--ink-on-gold` | `#3A2A08` | Text on a gold or foil fill |
| `--ink-on-teal-gradient` | `#071615` | Text on the teal gradient CTA |

`--near-black` is misnamed in the current code. `#050507` is never a background; it is ink on light fills. Renamed above to match its job.

### Teal scale (three steps, no more)

| Token | Value | Role |
|---|---|---|
| `--teal` | `#5BC4C4` | Rest. Eyebrows, links, icons, solid CTA fill. |
| `--teal-hover` | `#4AB3B3` | Hover and pressed only. Never a resting color. |
| `--teal-deep` | `#1A5F5F` | Gradient floor, seal and core bottom stop. |

Plus one **compound token**, used as a pair and never separately:

```
--cta-teal: linear-gradient(to bottom, #6FD3D3, #2A9D9D)
```

These are the only teals. `#3A9D9D`, `#0D3D3D`, `#6DD0D0`, `#4AABAB`, `#2A7A7A`, `#0F1119` are dead or orphaned in the current CSS and must not travel to any new surface. `#4AABAB` in particular is a near-clone of the live hover value and is exactly the kind of pair that gets copied into production later.

### Gold scale

| Token | Value | Role |
|---|---|---|
| `--gold` | `#E8B64D` | Leadership eyebrows, bullets, borders, washes |
| `--gold-rgb` | `232, 182, 77` | The triple for every `rgba()` derivation |

### Metals (multi-stop, treat each as one token)

```
--foil-gold:   linear-gradient(120deg, #E6BF58, #F8ECC0 22%, #C8961E 48%, #F4E199 72%, #D9A520)
--foil-teal:   linear-gradient(120deg, #4FBCBC, #CDEEEE 22%, #2A8F8F 48%, #86DADA 72%, #3EA8A8)
--foil-silver: linear-gradient(120deg, #B9BEC4, #EEF1F4 24%, #9AA0A6 50%, #E2E6EA 74%, #B0B6BC)
```

The individual stops are not colors in the palette. They are a metal ramp. Never pull `#86DADA` out and use it as a teal.

Shimmer is `background-size: 250% 100%`, `animation: foil 6s linear infinite`. The 6s pace is deliberate (raised from 3.4s, which read as a loading spinner rather than a finish). Do not speed it up.

### Agent hues (the nine-color capstone set)

`#EDE9FE` `#C4B5FD` `#A78BFA` `#E3F3F2` `#5DCAA5` `#10B981` `#F59E0B` `#F4E199` `#7C3AED`

**Constraint the code enforces without exception:** these appear only as robot-head strokes at 34 to 55% opacity, card washes at 30% or less, or tile borders at 35%. There is no marketing surface anywhere where an agent hue is a full-strength text or fill color. Keep it that way. They are a subject, not a palette.

Note: `#5DCAA5` is mint green and `#10B981` is emerald. One code comment calls `#5DCAA5` "teal." It is not. Fix the comment; never treat it as a teal step.

### Bundle

`#D8C58E` is the only color meaning "both programs." It sits between teal and gold by design. One use, correct.

## 2.3 The color budget

Measured across a typical section, by rendered area:

- **85 to 90% neutral.** Ground, white and gray text, hairline borders, low-alpha card grounds.
- **6 to 8% teal.** Almost entirely as `rgba(91,196,196, 0.07–0.11)` section wash and card-hover glow.
- **4 to 6% gold.** Same shape, plus the foil CTA, which is the single largest saturated block on any page.
- **1 to 2% agent hues.** Never at full strength.

**The operative rule, which the code keeps consistently:** *fully saturated color appears at most twice per section: the eyebrow, and the CTA. Everything else is a wash.*

When a surface feels loud, count the saturated moments and remove one. Do not mute the hue.

## 2.4 Borders and dividers

This is the most disciplined subsystem in the codebase. Follow it exactly.

| Step | Role |
|---|---|
| `white/5` | **The section seam.** Top border of every section. One opacity, one meaning. |
| `white/8` | Structure inside a surface: nav rule, table rules, card shell border |
| `white/10` | Card edge, list divider, console outer border |
| `white/12` | Ghost button edge, certificate slab edge |
| `white/15` | Raised secondary control |
| `white/25`, `white/30` | **Hover states only.** Never a resting border. |

Accent borders never use a white step. They use `rgba(<hue>, α)` on a four-stop ladder:

| Alpha | Role |
|---|---|
| `0.26` | Quiet or closed state |
| `0.30 – 0.35` | Resting card |
| `0.40 – 0.45` | Active plate |
| `0.50 – 0.55` | Featured pricing card |

Retire `white/6` and `white/14` (one use each, off-scale).

## 2.5 Grays

Four steps carry everything: `white`, `gray-300`, `gray-400`, `gray-500`.

A **second gray scale is forming** in `OpportunityMap.tsx` (`#8B93A1`, `#79808D`, `#6B727E`, `#5F6672`), and `#5F6672` has already escaped into `Impact.tsx`. Kill it. Use the Tailwind steps.

---

# Part 3: Typography

## 3.1 The font

**Stabil Grotesk.** Four faces, but only three are real and effectively only two are visible.

**Decision required, and this is the highest-leverage typographic call in the system:**

| Option | What happens |
|---|---|
| **A. Collapse (recommended)** | Delete `font-semibold` everywhere in favor of `font-bold`. Drop the Light 300 face from `layout.tsx`, since it is unused bytes on every page load. Honest, zero visual change, ships today. |
| **B. Ship the SemiBold face** | License and load Stabil Grotesk SemiBold at 600, then audit all 45 semibold sites, because today's assignments are arbitrary and half of them will look wrong once the weight is real. |

Do not leave it as it is. The current state is a distinction the code makes and the browser ignores.

For decks and documents where Stabil Grotesk is unavailable, the substitution stack is a neutral grotesque at the same optical weight. Do not substitute a humanist or geometric face.

## 3.2 The type scale, by role

Pick by role. Never by eye.

| Role | Size | Weight | Tracking | Leading |
|---|---|---|---|---|
| **hero** (H1) | `clamp(2.4rem, 7vw, 6.75rem)` | Bold | `-0.035em` | `0.92` |
| **display** (section H2) | `text-4xl md:text-6xl lg:text-7xl` | Bold | `-0.02em` | `0.98` |
| **title-2** (prominent card) | `text-2xl` | Bold | `tight` | `snug` |
| **title-3** (card) | `text-xl` | Bold | `tight` | `snug` |
| **lead** (section intro) | `text-lg md:text-xl` | Regular | normal | `relaxed` |
| **body** | `text-base` | Regular | normal | `relaxed` |
| **body-card** | `15px` (`0.9375rem`) | Regular | normal | `relaxed` |
| **body-sm** | `text-sm` | Regular | normal | `relaxed` |
| **eyebrow** | `text-xs` (12px) | Bold | `0.18em` | none |
| **numeral** | `text-5xl` | Bold | `tighter` | `none` + `tabular-nums` |

**On `body-card` (15px).** This is a real role, not laziness. Tailwind's ramp goes 12 → 14 → 16. On the `#1A1D24` ground, 14px reads thin as running copy and 16px is too loud inside a six-line card. 15px is the gap, and it is used 16 times for exactly one job: *body copy inside a bordered surface.* Name it. Its `md:` step is 17px (`1.0625rem`).

**Delete these:** `text-[14px]` (identical to `text-sm`), `text-[13px]`, `text-[9px]`. The shipped small end currently runs 9, 11, 12, 13, 14, 15, 16, 17px. Eight steps under 20px is not a scale.

**On the eyebrow.** It is 12px in about 40 places and re-implemented inline at 11px in four. Pick 12px, use the class, delete the inline copies.

## 3.3 Headline treatments

The rule here is clean and worth keeping verbatim.

1. **H1:** `gradient-text` on the setup lines, **foil on the final line only**. The foil metal encodes program identity: gold for Agent Leadership, teal for Catch-Up. Never more than one foil line per headline.
2. **H2:** `gradient-text`, always, no exceptions, never foil. This holds across all 24 section headlines in the codebase.
3. **H3 and card titles:** solid white or a solid accent hue. Never gradient, never foil.
4. **Foil as a button fill** (without `foil-text`) marks a Leadership CTA.

`gradient-text` is `linear-gradient(to bottom, #FFFFFF, rgba(255,255,255,0.6))` clipped to text, with a `padding-bottom: 0.25em` / `margin-bottom: -0.15em` descender guard. Keep the guard. Tight display leadings clip descenders without it.

**One live violation:** `landing/Pricing.tsx` renders three prices in a row; two use `gradient-text` and one uses solid white. Make all three solid, per rule 3.

## 3.4 The H2 problem

The dominant H2 configuration covers only 5 of 24 headlines. Across the rest there are **seven display leadings, four tracking values, and twelve responsive ramps** for one role.

**The canonical H2 is:**

```
text-4xl md:text-6xl lg:text-7xl font-bold leading-[0.98] tracking-[-0.02em] gradient-text text-balance
```

Everything else is drift and should converge on it. Note that `tracking-[-0.025em]` is byte-identical to `tracking-tight`; collapse those for free.

## 3.5 Casing

Two laws, both already followed in most of the code.

- **Sentence case for anything that says something.** Section headlines, card titles, buttons, body. Capitalize the first word and proper nouns only.
- **Title Case for anything that names something.** Product names, document names, nav labels.

Section H2s are 24 for 24 clean, all sentence case with a terminal period. Keep the period; it is part of the voice.

**Live violations to fix:**

| Where | Issue |
|---|---|
| `landing/WhoFor.tsx` | All 5 card titles in Title Case ("Named Teams, Not Open Enrollment"). These are statements, not names. |
| `landing/Syllabus.tsx` | 3 card titles in Title Case. Its Catch-Up counterpart `sprint/Syllabus.tsx` already uses sentence case. |
| `sprint/Syllabus.tsx:65` | "The Agent Frontier" sits among three sentence-case siblings. |
| 5 sites | `"Register Now"` where the rest of the site says `"Register now"`. Every other CTA on the site is sentence case. |

Also: `landing/Pricing.tsx` renders the literal string `"// Recommended"` as an eyebrow. A code comment sigil in customer-facing copy.

## 3.6 Orphan control

**This is the strongest part of the system. Do not touch it.** All 27 display headlines have explicit orphan control, and the H1/H2 split is a real rule, not an accident:

- **H1s** are hand-set line by line with `<span className="block">`. Zero use `text-balance`.
- **H2s** let the browser balance: 19 of 24 use `text-balance`. The five that do not substitute explicit `<br />` or spans, which is correct, since the two mechanisms fight each other.
- Hard-glue entities (`&nbsp;`, `&#8209;`) pin phrases that must never break.
- Body copy uses `text-balance` on short paragraphs and `text-pretty` on long ones.

Carry this rule to decks and documents. No single word alone on a line, at any width, ever.

---

# Part 4: The background stack

The page ground is not a color. It is four layers, and every marketing surface uses this exact stack. This is the register.besuper.ai composition and it is canonical.

## 4.0 The stack

**Layer 0: the flat ground.**

```css
body { background: #1A1D24; }
```

Charcoal, not black. Every fade, wash, and gradient in the system terminates at `rgba(26,29,36,0)`, which is this color at zero alpha. A darker ground breaks that, because the same teal at the same opacity reads hotter over a darker field.

**Layer 1: the ambient teal field.** Fixed, full-viewport, behind everything, on every page.

```tsx
<div className="fixed inset-0 z-0 overflow-hidden pointer-events-none">
  <div className="absolute top-[-10%] left-[-10%] w-[50%] h-[50%] rounded-full bg-[var(--teal)]/30 blur-[120px] animate-pulse-slow" />
  <div className="absolute bottom-[-10%] right-[-10%] w-[60%] h-[60%] rounded-full bg-[var(--teal-mid)]/25 blur-[120px] animate-pulse-slow delay-1000" />
  <div className="absolute top-[40%] left-[40%] w-[30%] h-[30%] rounded-full bg-[var(--teal-deep)]/20 blur-[100px]" />
</div>
```

Three blobs, fixed opacities 30 / 25 / 20, blurs 120 / 120 / 100px. Do not retune these per page. Content mounts above it at `z-10`.

**This layer is currently unguarded for reduced motion on both properties.** `animate-pulse-slow` scales and pulses two full-screen blurred blobs on an 8s loop behind every screen. Guard it.

**Layer 2: nothing.** Marketing pages have no particle field. besuper.ai runs a `ParticleField` canvas on its home page; that is not part of this system and does not travel.

**Layer 3: the section wash.** One per section, `aria-hidden`, `pointer-events-none`, absolutely positioned inside the section.

```css
/* teal section, top-anchored */
radial-gradient(80% 50% at 20% 0%, rgba(91,196,196,0.10) 0%, rgba(26,29,36,0) 60%)

/* gold section, top-anchored */
radial-gradient(70% 44% at 50% 0%, rgba(232,182,77,0.09) 0%, rgba(26,29,36,0) 65%)

/* bottom-anchored variant */
radial-gradient(70% 45% at 50% 100%, rgba(91,196,196,0.08) 0%, rgba(26,29,36,0) 60%)
```

**The alpha ceiling is 0.11. This is the rule that keeps teal a wash instead of a light source.** A wash written as `radial-gradient(circle, #5BC4C4 0%, transparent 70%)` puts full-saturation teal on the page and breaks the color budget in Part 2.3. besuper.ai does this today.

**Hero texture.** Heroes add `.bg-grid-faint` (72px grid at 3% white) under the wash, radial-masked so it fades at the edges:

```css
mask-image: radial-gradient(ellipse 82% 74% at 50% 46%, black 0%, transparent 82%)
```

## 4.1 The section shell

Every marketing section is this shape:

```tsx
<section id="…" className="relative border-t border-white/5 scroll-mt-20 overflow-hidden">
  <div aria-hidden className="pointer-events-none absolute inset-0"
       style={{ background: "radial-gradient(80% 50% at 20% 0%, rgba(91,196,196,0.10) 0%, rgba(26,29,36,0) 60%)" }} />
  <div className="relative max-w-7xl mx-auto px-6 py-24 md:py-32">
    <Reveal>
      <Eyebrow color={ACCENT}>Eyebrow</Eyebrow>
      <h2 className="text-4xl md:text-6xl lg:text-7xl font-bold leading-[0.98] tracking-[-0.02em] gradient-text text-balance">
        Headline.
      </h2>
      <p className="mt-6 text-lg md:text-xl text-gray-400 leading-relaxed text-balance">Lead.</p>
    </Reveal>
    <div className="mt-16">{/* content */}</div>
  </div>
</section>
```

**Rules the code establishes:**

- `border-t border-white/5` on every section, **except** the one directly under a hero, because the hero closes with its own seam.
- `max-w-7xl` in 25 of 26 sections. The one exception is a wide table.
- `py-24 md:py-32` default. Two sanctioned reliefs: `py-24 md:py-28` when the content column is a tall self-animating stage, `py-20 md:py-24` for dense enumeration sections. The decider is content height, not content type.
- The wash div must carry `pointer-events-none`. Half the current sections omit it, which is a live hit-testing hazard on a full-bleed overlay.
- Wash transparent stop is `rgba(26,29,36,0)`, always. Some sections use `rgba(5,5,7,0)`; same visual result, but it means there is no single wash token.

**Fix the eyebrow gap.** `Eyebrow.tsx` bakes in `mb-5`, and eight sections also add `mt-3` to the H2 while eight do not. The same joint is 20px on half the site and 32px on the other half. Pick one, put it in the component, delete the `mt-3`s.

## 4.2 Spacing rhythm

The type scale is closed and documented. **The spacing set is not, and this is the largest structural gap in the system.** Ten different `mt-*` values currently serve three joints.

**Close it:**

| Joint | Value |
|---|---|
| Eyebrow → H2 | `mb-5` (in the component, nowhere else) |
| H2 → lead | `mt-6` |
| Lead → content | `mt-16` |
| Within a group | `gap-2` / `gap-3` |
| Between blocks | `gap-5` |
| Editorial two-column | `gap-12 lg:gap-14` |

## 4.3 Grid

- **Card rows:** `gap-5`, at `md:grid-cols-3` or `sm:grid-cols-2 lg:grid-cols-4`.
- **Editorial two-column:** the canonical split is **5 / 7 on a 12-column grid**, left column sticky at `md:top-28`. Used for every FAQ and most feature sections.
- **6 / 6** is reserved for the chat-transcript sections, where the panel needs equal weight.

## 4.4 Radius

| Value | Role |
|---|---|
| `rounded-full` | **Every CTA, without exception.** 113 uses. |
| `1.75rem` | Card shell (outer) |
| `1.375rem` | Card core (inner) |
| `1.5rem` | Pricing tier card |
| `rounded-2xl` | Tiles, chat windows, quote plates |
| `2rem` | The reward slab, one use |

---

# Part 5: Components

## 5.1 Buttons

There is **no shared Button component**. Twenty-four inline implementations of eight recipes. Collapse to four, plus one special case.

| Variant | Fill | Ink | Use |
|---|---|---|---|
| **primary** | `linear-gradient(to bottom, #6FD3D3, #2A9D9D)` | `#071615` | The main ask on any page |
| **foil** | `--foil-gold` | `#3A2A08` | Leadership CTAs |
| **ghost** | `bg-white/[0.03]`, `border-white/12` | white | Secondary action beside a primary |
| **tinted** | `rgba(hue, 0.09)`, `border rgba(hue, 0.4)` | the hue | Tertiary, program-colored |

All are `rounded-full`, `font-bold`, `transition-all hover:scale-105`, and carry `btn-fluid` for the magnetic press. Standard padding `px-8 py-4` at hero scale, `px-6 py-3 text-sm` inside cards.

**Current defects:** the solid teal nav fill is a fifth variant that duplicates primary; the teal gradient CTA has four different paddings and two different glow shadows across five files; three of six foil buttons silently omit `btn-fluid`; the ghost button exists in three mutually inconsistent border/background pairs.

The **tier chip** in `programs-depth/Depth.tsx` stays its own component. It mounts both skins permanently and cross-fades on opacity, because `background-image` is not animatable and remounting a foil class restarts the shimmer mid-sweep. That is correct engineering; do not simplify it.

## 5.2 Cards

Twelve recipes exist. Four survive.

| Keep | What it is |
|---|---|
| **`Card`** | The double-bezel shell and core. Already shared. Machined outer tray, distinct inner plate, so a card reads as hardware rather than a div. |
| **`TintedCard`** | The hue-tinted lift card, currently duplicated three times with only numbers changed. Parameterize on `{ rgb, radius, padding, intensity }`. |
| **`TierCard`** | The pricing card, currently copied across three files with a comment admitting the copy. Parameterize on `{ accent, rgb, seam }`. |
| **`GuideWindow`** | The chat transcript panel. `BuildGuide.tsx` and `sprint/Guide.tsx` are the same 130-line component twice, byte-identical state machine, differing only in accent hue and transcript array. **The worst duplication in the codebase.** |

Genuine one-offs to leave alone: certificate slab, reward slab, tool tile, agent medallion, quote plate.

**The card formula**, for porting to any surface:

```
background:  #14181F
             + linear-gradient(180deg, rgba(hue,0.24) 0%, rgba(hue,0.07) 40%, rgba(20,24,31,0) 74%)
border:      1px solid rgba(hue, 0.30)
box-shadow:  0 0 52px -26px rgba(hue, 0.8)
radius:      1.75rem
padding:     1.75rem (p-7)
hover:       translateY(-6px), corner blob opacity 0.6 → 1.0
```

## 5.3 The pill law

A `rounded-full` element renders **only** when it is a real control (a CTA, a filter, a toggle, a tab) or an earned badge. Status text, category labels, dates, and metadata are not pills. They are a colored word, an uppercase eyebrow, or plain text.

A button-shaped element that does nothing is the single clearest signal of machine-generated design. This law exists to kill it.

---

# Part 6: Motion

| Primitive | Spec |
|---|---|
| **Easing** | `--ease-fluid: cubic-bezier(0.32, 0.72, 0, 1)`. The brand curve. |
| **Scroll reveal** | `IntersectionObserver` at `threshold 0.12`, `rootMargin 0px 0px -8% 0px`, disconnects on first intersect. From `opacity 0, translateY(24px), blur(6px)` over `0.8s`. Never a scroll listener. |
| **Card hover** | `translateY(-4px)`, border to `rgba(91,196,196,0.38)`, glow `0 0 44px -14px rgba(91,196,196,0.3)`, over `0.6s` on the brand curve. |
| **Button press** | `scale(0.98)` on `:active`, `0.5s`. |
| **Foil shimmer** | `6s linear infinite`, `background-size: 250% 100%`. |
| **Marquee** | Content duplicated, translate to `-50%`, 40 to 60s linear. |
| **Stagger** | `i * 90ms` between siblings. |

**Every animation must be guarded for `prefers-reduced-motion`.** Thirty-one classes currently are, and the guards are thoughtful (the drift wall does not just freeze, it opens into a static list and drops the duplicate pass).

**Two live failures:**

1. **`.animate-pulse-slow` is unguarded and runs behind every single page.** `AmbientBackground.tsx` mounts two fixed, full-screen, 120px-blurred color blobs that scale and pulse on an 8s loop, in the root layout. This is the one unguarded animation that actually ships.
2. **No hover motion is guarded at all.** `.card-shell:hover` lift, every `hover:-translate-y-1.5`, every `hover:scale-105`.

Also: the card lift is two different motions depending on which card you land on. `.card-shell` uses `-4px` over `0.6s` on the brand curve; every hand-rolled tinted card uses `-6px` over `0.5s` on Tailwind's default curve. Unify on the brand curve.

---

# Part 7: Page composition

The narrative spine, invariant across both program pages:

```
1.  HERO           giant type, foil payoff line, primary + ghost CTA pair
2.  MECHANISM      what actually gets built
3.  STRUCTURE      how the time is shaped
4.  SUPPORT        why you will not fail
5.  DEPTH          the mastery ceiling
6.  PROOF          outcomes
7.  QUALIFICATION  who it is for
8.  PRICE
9.  FORK           the other program
10. FAQ
11. FINAL CTA
```

Beats 5 through 10 are identical on every page. That tail is the system. Beats 2 through 4 are where pages legitimately diverge.

**One correction to the usual reading:** "proof" here is not testimonials. It is *artifact* proof: the four agent patterns, the Opportunity Map, the seven frameworks, the Agent Team diagram. You show the thing that gets built. Social proof (logo wall) arrives late and thin. That ordering is a deliberate and effective choice, and it should carry to decks.

**Two composition defects:** `/programs` hand-inlines a copy of the FAQ section rather than importing it (third copy of the same disclosure list), and `/executive-ai-sprint` ends on the FAQ with no closing CTA and no form.

---

# Part 8: Dead code

Present in `globals.css`, zero consumers. Remove before this system is packaged for reuse, or it will be copied forward.

- **Gradients:** `.gradient-hero`, `.gradient-teal-light`, `.gradient-teal-dark`, `.gradient-teal-to-dark`, `.gradient-text-teal`
- **Surfaces:** `.card-dark` (superseded by `.card-shell`)
- **Animation utilities:** `.animate-float`, `.animate-pulse-glow`, `.animate-bounce-slow`, `.animate-fade-in-up`, `.animate-wave` and its four delay variants
- **Keyframes never referenced by any rule:** `slideUp`, `fadeSlideIn`, `shimmer`
- **Modal set:** `.animate-backdrop-in`, `.animate-modal-enter`, `.modal-stagger` and its four steps
- **Certificate cycle:** `.animate-cert-phase`, `.animate-cert-step`, `.cert-rest-on`, `.cert-rest-off` (the handoff doc confirms the variant that used them lost)
- **Lab leftovers:** `.animate-tool-swap`, `.animate-caret`, `.animate-hero-orbit`, `.animate-hero-orbit-rev`
- **Hero intro:** `.hero-fade`
- **Blur helpers:** `.blur-120`, `.blur-60`. Note `AmbientBackground.tsx` writes `blur-[120px]` inline, duplicating a class nobody knew existed.
- **Reward grounds:** `.reward-silver`, `.reward-teal`
- **Tokens:** all nine `--agent-*`, `--violet-glow`, `--gold-ink`, `--silver-ink`, `--teal-darker`, `--card-bg`

## Archived, not dead. Do not delete.

`Credibility.tsx`, `AgentTeamRing.tsx`, `MascotRobot.tsx`, and `RewardSeal.tsx` have no importers because they are **archived sections**, held deliberately (Ryan, 2026-07-29). They are not broken production code and they are not demotion residue.

**Their CSS is retained with them.** Anyone working Part 8 must leave these alone:

- `.animate-seal-float`, `.animate-seal-glow`, `.animate-ripple`, `.animate-sheen`, `.animate-head-in` and their keyframes (consumer: `AgentTeamRing`)
- The seven `.animate-robot-*` classes and their six keyframes (consumer: `MascotRobot`)
- `.foil-silver`, `--silver-ink`, `.reward-silver` (consumer: `RewardSeal`; `.foil-silver` is additionally live through a template string in `depth-data.ts` for the Expert tier)

Everything else in Part 8 is genuinely orphaned and safe to remove.

**Archived content still obeys this document.** If one of these comes back, it comes back normalized: tokens, scale steps, guarded motion, correct casing. Archiving pauses a section; it does not exempt it.

---

# Part 9: What must be true before this ships anywhere else

In order. Items 1 through 3 are prerequisites; porting the system to besuper.ai or to decks before they are done just copies the defects.

1. **Wire the token layer.** Every literal in the component tree resolves to a token. This is the root fix; most of the rest falls out of it.
2. **Fix the gold triple.** `234,191,88` → `232,182,77` everywhere.
3. **Resolve the weight question.** Collapse semibold into bold, or ship the SemiBold face.
4. **Guard `.animate-pulse-slow` and all hover motion** for reduced motion.
5. **Delete the dead code** in Part 8, so it cannot be copied forward.
6. **Extract the four shared components** (Button, TintedCard, TierCard, GuideWindow), removing 18 of 24 inline button implementations and the duplicated 130-line chat component.
7. **Close the spacing set** per 4.2.
8. **Fix the casing violations** in 3.5.

Then, and only then, package tokens plus fonts plus this document as a single dependency that every marketing surface consumes rather than copies. (Done: this repo is that package, live since 2026-07-29.) The old `brand/` folder had subdirectories named `from-sales-deck`, `from-website`, `from-training-platform` — deleted when this repo replaced them. Those names were the diagnosis. Copies drift. That is what copies do.

---

---

# Part 10: Exploration mode (the labs)

`hero-lab/`, `colossus-lab/`, `frameworks-lab/` are **deliberate exploration mode**. When a new section is being designed, the rules in this document are suspended on purpose so the work can be creative rather than constrained. Variants ship behind query params (`?hero=3`, `?frameworks=7`) and get compared live.

**Keep this. It is the reason the good parts of this system are good.** A design system with no sanctioned place to break the rules either ossifies or gets broken quietly in production. The labs are the pressure valve, and they are working.

**What is missing is the return path.** Lab code and production code share one tree, one `globals.css`, and one build. Today a variant can win or lose and nothing happens to the CSS it brought with it. The evidence:

- `REDESIGN-HANDOFF.md` states outright that `cert-phase` and `cert-step` "were added to `globals.css` for the auto-cycling variant that lost; they are now UNUSED." They are still there.
- `.animate-tool-swap`, `.animate-caret`, `.animate-hero-orbit`, `.animate-hero-orbit-rev`, `.hero-fade` are all orphaned the same way. Their consumers were deleted with the losing variants; the rules stayed.
- `text-[1.4rem]` appears 42 times across the repo and **zero times in production**. It is entirely a lab artifact. Same for roughly half the raw font-weight counts.

That last point cuts in your favor: **the production system is meaningfully tighter than a whole-repo grep suggests.** A naive scan double-counts the drift. But it also means nobody can tell, from the outside, which values are load-bearing.

## The three states

A section is in exactly one of these at any time:

| State | Meaning | CSS |
|---|---|---|
| **Production** | Rendered by a page. Obeys every rule in this document. | Live |
| **Lab** | Under exploration behind a query param. Rules suspended on purpose. | Fenced |
| **Archived** | Built, deliberately held, not currently rendered. | Retained |

Archived is a real state, not a synonym for dead. Four components are in it today: `Credibility`, `AgentTeamRing`, `MascotRobot`, `RewardSeal`. Their supporting CSS stays. See Part 8.

The failure mode this table prevents: an audit finds a component with no importers, assumes it broke, and deletes it along with its CSS. Check this list first.

## The two rituals

**On promotion.** A winning variant is not done when it renders. It is done when it has been normalized: every color resolves to a token, every type size lands on a scale step, every animation is reduced-motion guarded, casing follows the two laws, and orphan control is explicit. That is the moment the lab exemption ends.

**On demotion.** A losing variant takes its CSS with it. Delete the component and the keyframes, classes, and tokens that existed only to serve it, in the same commit. This is the ritual that is currently missing entirely, and it explains most of Part 8.

## The boundary to make explicit

- Lab components live only under a `*-lab/` directory. Nothing outside a lab directory may import from one.
- Lab-only CSS is fenced in `globals.css` under a single `/* ── LAB ─────── */` comment block, so it is obvious what is provisional and what is system.
- A lab route is `noindex`. `/programs` already does this; make it uniform.
- Anything living in a lab for more than one release cycle gets promoted or deleted. Nothing sits there indefinitely.

One gap worth closing: archived sections are currently indistinguishable from broken ones, because both look like a component with no importers. Move them under an `archive/` directory, or mark them with a one-line header comment. Either is enough to stop the next audit from proposing their deletion.

---

**Traceability.** Every value in this document appears in `enterpriseclaw-landing` at the commit read on 2026-07-29. Where the code disagrees with itself, the dominant form won and the alternative is named as drift. Where the code is silent (print variants, non-web type substitution), this document says so rather than inventing an answer.
