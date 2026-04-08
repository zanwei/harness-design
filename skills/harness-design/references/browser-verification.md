# Browser Verification Procedures

Detailed procedures for browser-based verification in the Design DNA Harness. Two execution paths are supported: Playwright (via `web-shader-extractor`) and browser MCP tools.

## Resource Collection

### Path A: Playwright (Preferred)

The `web-shader-extractor` skill bundles a Playwright script that extracts everything in one pass.

```bash
# 1. Ensure Playwright is installed
RUNNER_DIR="$HOME/.cache/playwright-runner"
if [ ! -d "$RUNNER_DIR/node_modules/playwright" ]; then
  mkdir -p "$RUNNER_DIR"
  echo '{"type":"module"}' > "$RUNNER_DIR/package.json"
  npm install playwright --prefix "$RUNNER_DIR"
  npx --prefix "$RUNNER_DIR" playwright install chromium
fi

# 2. Collect reference page data
node ~/.claude/skills/web-shader-extractor/scripts/fetch-rendered-dom.mjs '<REFERENCE_URL>'
mkdir -p /tmp/harness/ref && mv /tmp/rendered/* /tmp/harness/ref/

# 3. Collect generated page data
node ~/.claude/skills/web-shader-extractor/scripts/fetch-rendered-dom.mjs '<GENERATED_URL>'
mkdir -p /tmp/harness/gen && mv /tmp/rendered/* /tmp/harness/gen/

# 4. Identify framework signatures
bash ~/.claude/skills/web-shader-extractor/scripts/scan-bundle.sh /tmp/harness/ref/*.js 2>/dev/null
bash ~/.claude/skills/web-shader-extractor/scripts/scan-bundle.sh /tmp/harness/gen/*.js 2>/dev/null
```

**Output files per page:**

| File | Contents | Used In |
|---|---|---|
| `dom.html` | Rendered DOM after JS execution | Pass 1 (structure) |
| `canvas-info.json` | WebGL context, engine version, component tree | Pass 0, 4 (effects) |
| `network.json` | All requests: URL, status, type, size | Pass 0 (resources) |
| `screenshot.png` | Viewport screenshot at load time | Pass 2 (visual) |
| `console.log` | All console output (errors, warnings, info) | Pass 0 (errors) |

### Path B: Browser MCP (Fallback)

When Playwright is unavailable, use browser MCP tools step by step.

**For each page (reference and generated):**

```
Step 1: Navigate
  browser_navigate url=<URL> newTab=true
  → Record the viewId from the response

Step 2: Wait for page load
  browser_wait_for time=3
  → Allow JS execution, font loading, animation init

Step 3: Capture network requests
  browser_network_requests viewId=<viewId>
  → Returns all requests since page load with status codes

Step 4: Capture console messages
  browser_console_messages viewId=<viewId>
  → Returns all console output (filter for errors/warnings)

Step 5: Take initial screenshot
  browser_take_screenshot filename="<page>-initial.png" viewId=<viewId>

Step 6: Capture DOM structure
  browser_snapshot viewId=<viewId>
  → Returns accessibility tree with element refs
```

### Resource Comparison

After collecting data from both pages, compare:

| Category | What to Compare | Red Flag |
|---|---|---|
| Fonts | Font family names in network requests (.woff2/.ttf URLs) | Reference loads "Inter" but generated loads "Roboto" |
| CSS frameworks | Tailwind / Bootstrap / custom CSS file presence | Missing framework CSS |
| JS libraries | Three.js / GSAP / PixiJS / p5.js / anime.js presence + version | Different library or major version mismatch |
| WebGL engine | `canvas-info.json` → `dataEngine` field | "three.js r170" vs "null" (raw WebGL) |
| Images | Image URLs, formats, load status | 404 on hero image |
| Console errors | Error count and types | Generated has errors that reference doesn't |
| CORS | Blocked cross-origin requests | Font or image CORS failure |

## Section-by-Section Screenshot Comparison

### Viewport Setup

Standardize the viewport for fair comparison:

```
browser_resize width=1440 height=900
```

Use 1440x900 as the default desktop viewport. For responsive checks, also test at:
- Tablet: 768x1024
- Mobile: 375x812

### Scrolling Strategy

```
viewport_height = 900  # pixels

# Calculate total sections from full-page screenshot or page height
# For a page of height H:
#   sections = ceil(H / viewport_height)

For section N (0-indexed):
  scroll_position = N * viewport_height
  
  # Scroll generated page
  browser_scroll direction="down" amount=viewport_height viewId=<genViewId>
  browser_take_screenshot filename="gen-section-{N}.png" viewId=<genViewId>
  
  # Scroll reference page to same position
  browser_scroll direction="down" amount=viewport_height viewId=<refViewId>
  browser_take_screenshot filename="ref-section-{N}.png" viewId=<refViewId>
```

### Screenshot Naming Convention

```
/tmp/harness/screenshots/
├── gen-full.png          # Full page
├── ref-full.png          # Full page
├── gen-section-0.png     # Viewport at scroll=0 (hero/header)
├── ref-section-0.png
├── gen-section-1.png     # Viewport at scroll=900
├── ref-section-1.png
├── ...
├── gen-frame-1.png       # Animation frame 1
├── ref-frame-1.png
├── gen-scroll-trigger-1-before.png  # Before scroll trigger
├── ref-scroll-trigger-1-before.png
└── ...
```

### Per-Section Assessment

For each section pair, evaluate:

1. **Layout alignment** — Are major elements (headings, images, cards, buttons) in similar positions?
2. **Color match** — Do dominant colors match? Is the overall temperature (warm/cool) similar?
3. **Typography** — Are heading sizes, body text, and hierarchy visually similar?
4. **Spacing** — Is the whitespace rhythm similar? Same content density?
5. **Component fidelity** — Do buttons, cards, inputs, nav items look similar?

Rate each section: **Aligned** (minor differences) / **Drifted** (noticeable differences) / **Misaligned** (fundamentally different layout)

## Animation Frame Sampling

### Continuous Animation (Particles, Shaders, Background Effects)

These animations run in a loop. The goal is to verify they exist and have similar visual characteristics.

```
Strategy:
1. Navigate to page, wait 2 seconds for animation to stabilize
2. Take 6 screenshots at 400ms intervals
3. Compare frame-to-frame changes

browser_navigate url=<URL>
browser_wait_for time=2

For frame F in 1..6:
  browser_take_screenshot filename="<page>-frame-{F}.png"
  browser_wait_for time=0.4
```

**What to compare between frame sequences:**
- Both sequences show frame-to-frame visual change (animation is running)
- Motion intensity is similar (large movements vs subtle shifts)
- Color palette of animated elements is consistent
- Particle density / count appears similar
- Blend modes and transparency look similar

### Entrance Animations (Page Load Transitions)

These fire once when elements enter the viewport. Capture by refreshing the page.

```
Strategy:
1. Navigate to page (triggers entrance animations)
2. Immediately start capturing frames at 200ms intervals
3. Capture 8-10 frames to cover the full entrance sequence

browser_navigate url=<URL>
For frame F in 1..10:
  browser_take_screenshot filename="<page>-entrance-{F}.png"
  browser_wait_for time=0.2
```

### Scroll-Triggered Animations

These fire when scrolling reaches specific positions. Requires controlled scrolling.

```
Strategy:
1. Identify trigger positions from code (ScrollTrigger config or IntersectionObserver thresholds)
2. Scroll to 100px BEFORE the trigger point
3. Take a "before" screenshot
4. Scroll through the trigger zone in small increments (50-100px), capturing at each
5. Take an "after" screenshot past the trigger end

For each trigger point T:
  # Position before trigger
  browser_scroll deltaY=(T - 100) viewId=<viewId>
  browser_take_screenshot filename="<page>-scroll-trigger-{N}-before.png"
  
  # Scroll through trigger zone (e.g., 10 steps of 50px)
  For step S in 1..10:
    browser_scroll direction="down" amount=50 viewId=<viewId>
    browser_take_screenshot filename="<page>-scroll-trigger-{N}-step-{S}.png"
    browser_wait_for time=0.3
  
  # Position after trigger
  browser_take_screenshot filename="<page>-scroll-trigger-{N}-after.png"
```

### Identifying Scroll Trigger Positions

When using the `gsap-scrolltrigger` auxiliary skill, look for these patterns in the source code:

- `scrollTrigger: { trigger: ".selector", start: "top center" }` → the trigger fires when `.selector` reaches center of viewport
- `pin: true` → element stays fixed during scroll range
- `scrub: true` → animation progress tied to scroll position

Convert these to pixel positions based on the element's position in the page layout (available from `browser_snapshot` or `browser_get_bounding_box`).

## Computed Style Extraction

To get actual rendered CSS values from the browser, navigate to the generated page and use the browser tools to inspect computed styles.

**Key elements to sample:**

| Element | CSS Properties to Extract |
|---|---|
| `h1` | font-family, font-size, font-weight, line-height, color |
| `h2`, `h3` | font-family, font-size, font-weight, line-height, color |
| `body`, `p` | font-family, font-size, line-height, color |
| `button` (primary) | background-color, color, border-radius, padding, font-family |
| `.card` or equivalent | background-color, border-radius, box-shadow, padding |
| `nav` | background-color, height, position |
| `body` / main container | background-color, max-width |

**Extraction method:**

Use `browser_snapshot` to identify elements, then `browser_get_bounding_box` for dimensions. For CSS values, check the source code's computed output or use the browser's accessibility snapshot which includes some style information.

For precise computed style values, check the rendered DOM from `fetch-rendered-dom.mjs` output (`dom.html`) which contains inline computed styles.

## Performance Profiling

```
browser_profile_start viewId=<genViewId>
browser_wait_for time=3
browser_profile_stop viewId=<genViewId>
```

Profile output is saved to `~/.cursor/browser-logs/`. Read the summary file for:

- **Total samples** — high count = high CPU usage
- **Top functions by hit count** — identify animation hot spots
- **requestAnimationFrame usage** — should be present for smooth animation
- **setInterval absence** — should not be used for animation loops

## Auxiliary Skill Dispatch

Based on Pass 0 findings, determine which auxiliary skills to consult:

```
canvas-info.json → dataEngine:
├── "three.js rXXX"  → Read 3d-web-experience skill
├── "Babylon.js vX"  → Read 3d-web-experience skill
├── null + WebGL ctx → Read web-shader-extractor skill (raw WebGL/shader)
└── no canvas        → Skip 3D/shader verification

scan-bundle.sh output:
├── "ScrollTrigger"  → Read gsap-scrolltrigger skill
├── "gsap"           → Read gsap-scrolltrigger skill
└── "IntersectionObserver" → Standard scroll verification (no aux skill needed)
```

Read only the auxiliary skills that are relevant. Each skill's SKILL.md contains the domain knowledge needed for deep verification of that effect type.
