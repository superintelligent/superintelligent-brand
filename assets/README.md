# Brand assets

Canonical image assets. At extraction (2026-07-29) every copy of these
files across the three consumer repos was byte-identical, so nothing was
lost by centralizing; from now on this folder is the source and consumers
copy FROM here.

## logos/

| File | What it is |
|---|---|
| `logo-full-on-dark.png` | Full Superintelligent lockup for dark grounds (566×91) |
| `logo-full-on-light.png` | Full lockup for light grounds (566×93) |
| `logo-full-white-master.png` | High-resolution white lockup master (11090×1800), the source the sized exports come from. Was `decks/shared/assets/Full Logo White.png` |
| `icon-on-dark.png` | Square icon mark for dark grounds (473×473). NOTE: `si-icon-on-dark.png` in super-website and decks is this exact file under an older name |
| `icon-on-light.png` | Square icon mark for light grounds (473×473) |
| `aidb-logo.png` | The AI Daily Brief logo (related property, used across SI surfaces) |

Per-app favicons (`favicon.ico`, `icon.png`, `apple-icon.png`) are build
derivatives and deliberately stay in each app.

## robots/

| File | What it is |
|---|---|
| `mascot-robot.svg` | The mascot robot, static vector export. Hue parts use the registered robot body teal `#2A7A7A` (`tokens.json` → `robot.body`); mechanical parts are fixed slate. The animated, interactive source of truth remains the `MascotRobot` component in `enterpriseclaw-landing` |
| `robot-head-agent-1..9-*.svg` | The subtle outline robot heads, one per agent hue (`tokens.json` → `agentHues.values`, same order and names) |
| `robot-head-template.svg` | Same geometry with `currentColor`, for inlining where CSS sets the hue |

Robot head rules (from the capstone system): strokes at 34-55% opacity,
washes at 30% or less, borders 35%, never full strength on a marketing
surface. The soft glow seen on the sites is a presentation effect
(`drop-shadow(0 0 7px <hue at 40%>)`), deliberately not baked into the
files. Geometry is verbatim from `RobotHead.tsx` (viewBox `0 0 44 48`).
