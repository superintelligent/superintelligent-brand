# Brand assets (v2.0.0, the paper brand)

From here consumers copy; never redraw a logo or a robot.

## logos/

| File | Use |
|---|---|
| `logo-full-ink.png` | **The lockup on paper** (652×104, ink). What the websites' top bar and footer use. |
| `logo-full-on-light.png` | Lockup for other light grounds (566×93). |
| `logo-full-on-dark.png` | Lockup on an ink band (566×91, white). |
| `logo-full-white-master.png` | High-resolution white master (11090×1800), for large exports on ink. |
| `icon-on-light.png` | Square icon mark on light grounds (473×473). |
| `icon-on-dark.png` | Square icon mark on ink (473×473). |
| `aidb-logo.png` | The AI Daily Brief logo (related property). |

Per-app favicons stay in each app.

## robots/

The paper agent head: the geometry of the site's `PaperRobot` (viewBox `0 0 44 48`), a filled body, an outline in the deep step of the same hue on every part (stroke 2.4), and white eyes (stroke 1.4). Never black eyes, never a body without its outline.

| File | Use |
|---|---|
| `agent-head-blue/violet/green/orange/red/yellow.svg` | One head per set hue (`tokens.json` → `hues`). Program heads: violet Catch-Up, blue Bootcamp, orange Agent Leadership. |
| `agent-head-lilac.svg` | The default accent (for fixed media). |
| `agent-head-ink.svg` | The head on an accent ground: ink body, paper eyes. |
| `agent-head-template.svg` | Same geometry reading `--robot-fill`, `--robot-edge`, `--robot-eye`, for inlining where CSS sets the hue (on the web: fill `var(--acc)`, edge `var(--acc-deep)`). |

## retired-v1-dark-robots/

The v1 dark brand's teal mascot and nine outline heads. Retired; kept only so old collateral can be recognized. Do not use.
