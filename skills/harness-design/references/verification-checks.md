# Verification Checks

Complete checklist for Pass 1 (Mechanical Checks). Each check is binary: extract expected value from DNA, find it in HTML output, compare.

## Color Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| C1 | Primary color hex | `design_system.color.primary.hex` | CSS custom property or inline style using this hex |
| C2 | Secondary color hex | `design_system.color.secondary.hex` | Used in secondary elements |
| C3 | Accent color hex | `design_system.color.accent.hex` | Used in CTAs, links, highlights |
| C4 | Neutral scale | `design_system.color.neutral.scale` | Background, text, border colors from this scale |
| C5 | Semantic colors | `design_system.color.semantic.*` | Success/warning/error/info colors match |
| C6 | Surface colors | `design_system.color.surface.*` | Background/card/elevated surface colors match |
| C7 | No rogue colors | — | Every color in output traceable to DNA palette |
| C8 | Contrast strategy | `design_system.color.contrast_strategy` | Text/bg pairings follow the stated strategy |

## Typography Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| T1 | Heading font family | `design_system.typography.font_families.heading` | `font-family` on h1–h6 elements |
| T2 | Body font family | `design_system.typography.font_families.body` | `font-family` on body/p elements |
| T3 | Mono font family | `design_system.typography.font_families.mono` | `font-family` on code/pre elements (if present) |
| T4 | Display scale | `design_system.typography.type_scale.display.*` | Size, weight, line-height, tracking match |
| T5 | H1 scale | `design_system.typography.type_scale.heading_1.*` | Size, weight, line-height, tracking match |
| T6 | H2 scale | `design_system.typography.type_scale.heading_2.*` | Size, weight, line-height, tracking match |
| T7 | H3 scale | `design_system.typography.type_scale.heading_3.*` | Size, weight, line-height, tracking match |
| T8 | Body scale | `design_system.typography.type_scale.body.*` | Size, weight, line-height, tracking match |
| T9 | Caption/small scale | `design_system.typography.type_scale.caption.*` | Size, weight match |
| T10 | Font loaded | — | Google Fonts / local @font-face actually included |

## Spacing Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| S1 | Base unit | `design_system.spacing.base_unit` | Spacing values are multiples of this unit |
| S2 | Scale values | `design_system.spacing.scale` | Padding/margin values drawn from this scale |
| S3 | Content density | `design_system.spacing.content_density` | Visual density matches (compact/comfortable/spacious) |
| S4 | Section rhythm | `design_system.spacing.section_rhythm` | Vertical spacing between sections follows DNA pattern |

## Layout Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| L1 | Grid system | `design_system.layout.grid_system` | CSS grid/flexbox matches DNA grid type |
| L2 | Max content width | `design_system.layout.max_content_width` | `max-width` on container matches |
| L3 | Column count | `design_system.layout.columns` | Grid column count matches |
| L4 | Gutter | `design_system.layout.gutter` | Gap/gutter value matches |
| L5 | Breakpoints | `design_system.layout.breakpoints` | Media queries at DNA breakpoint values |
| L6 | Alignment | `design_system.layout.alignment_tendency` | Content alignment follows DNA tendency |

## Shape Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| SH1 | Border radius small | `design_system.shape.border_radius.small` | `border-radius` on small elements matches |
| SH2 | Border radius medium | `design_system.shape.border_radius.medium` | `border-radius` on medium elements matches |
| SH3 | Border radius large | `design_system.shape.border_radius.large` | `border-radius` on large elements matches |
| SH4 | Pill radius | `design_system.shape.border_radius.pill` | Pill-shaped elements use this value |
| SH5 | Border usage | `design_system.shape.border_usage` | Border presence/style matches DNA description |
| SH6 | Divider style | `design_system.shape.divider_style` | Dividers (if any) match DNA description |

## Elevation Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| E1 | Shadow style | `design_system.elevation.shadow_style` | Overall shadow approach matches |
| E2 | Shadow low | `design_system.elevation.levels.low` | Low-elevation shadow values match |
| E3 | Shadow medium | `design_system.elevation.levels.medium` | Medium-elevation shadow values match |
| E4 | Shadow high | `design_system.elevation.levels.high` | High-elevation shadow values match |
| E5 | Depth cues | `design_system.elevation.depth_cues` | Depth technique matches DNA description |

## Component Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| CP1 | Button style | `design_system.components.button_style` | Button appearance matches DNA description |
| CP2 | Input style | `design_system.components.input_style` | Input/form field appearance matches |
| CP3 | Card style | `design_system.components.card_style` | Card containers match DNA description |
| CP4 | Navigation | `design_system.components.navigation_pattern` | Nav structure/style matches DNA |
| CP5 | Modal style | `design_system.components.modal_style` | Modal appearance matches (if present) |
| CP6 | List style | `design_system.components.list_style` | List rendering matches DNA description |

## Motion Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| M1 | Easing curve | `design_system.motion.easing` | CSS `transition-timing-function` or JS easing matches |
| M2 | Duration micro | `design_system.motion.duration_scale.micro` | Micro interactions use this duration |
| M3 | Duration normal | `design_system.motion.duration_scale.normal` | Standard transitions use this duration |
| M4 | Duration macro | `design_system.motion.duration_scale.macro` | Page-level animations use this duration |
| M5 | Entrance pattern | `design_system.motion.entrance_pattern` | Elements enter viewport using this pattern |
| M6 | Exit pattern | `design_system.motion.exit_pattern` | Elements exit using this pattern |
| M7 | Philosophy | `design_system.motion.philosophy` | Overall motion amount matches DNA philosophy |

## Effects Presence Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| FX1 | Background effect | `visual_effects.background_effects.type` | If not "none", corresponding implementation exists |
| FX2 | Particles | `visual_effects.particle_systems.enabled` | If true → particles exist; if false → no particles |
| FX3 | 3D elements | `visual_effects.3d_elements.enabled` | If true → 3D rendering exists; if false → absent |
| FX4 | Shaders | `visual_effects.shader_effects.enabled` | If true → shader code exists; if false → absent |
| FX5 | Scroll parallax | `visual_effects.scroll_effects.parallax.enabled` | If true → parallax layers exist |
| FX6 | Scroll triggers | `visual_effects.scroll_effects.scroll_triggered_animations.enabled` | If true → scroll-triggered anims exist |
| FX7 | Text effects | `visual_effects.text_effects.type` | If not "none", text effect implementation exists |
| FX8 | Cursor effects | `visual_effects.cursor_effects.enabled` | If true → custom cursor exists; if false → absent |
| FX9 | Image effects | `visual_effects.image_effects.type` | If not "none", image effect implementation exists |
| FX10 | Glass/Neumorphism | `visual_effects.glassmorphism_neumorphism.enabled` | If true → glass/neumorphic styles exist |
| FX11 | Canvas drawings | `visual_effects.canvas_drawings.enabled` | If true → canvas element and drawing code exist |
| FX12 | SVG animations | `visual_effects.svg_animations.enabled` | If true → animated SVG elements exist |

## Tech Stack Checks

| # | Check | DNA Path | What to Find in HTML |
|---|---|---|---|
| TS1 | Primary technology | `visual_effects.overview.primary_technology` | Correct library/framework loaded via CDN or inline |
| TS2 | Performance tier | `visual_effects.overview.performance_tier` | Implementation complexity matches tier |

## Accessibility & Hygiene Checks

| # | Check | Expected | What to Find in HTML |
|---|---|---|---|
| A1 | prefers-reduced-motion | Respected | `@media (prefers-reduced-motion: reduce)` query or JS check present |
| A2 | Contrast body text | ≥ 4.5:1 WCAG AA | Body text color on background meets ratio |
| A3 | Contrast large text | ≥ 3:1 WCAG AA | Heading text on background meets ratio |
| A4 | requestAnimationFrame | Used for loops | No `setInterval` for animation; `requestAnimationFrame` used |
| A5 | Canvas resize | Handled | Canvas elements respond to container resize (ResizeObserver or window resize) |
| A6 | Cleanup | Present | Animation loops / event listeners have cleanup/destroy path |
| A7 | Fallback strategy | `visual_effects.overview.fallback_strategy` | Fallback code matches DNA specification |

## How to Report

For each check, record one of:
- `✅ PASS` — value matches DNA
- `⚠️ DRIFT` — value exists but differs (note: expected vs. found)
- `❌ MISS` — value not found in output at all
- `➖ N/A` — DNA field is empty/null or not applicable to this output

Count totals per category for the scoring rubric in [rubric.md](rubric.md).
