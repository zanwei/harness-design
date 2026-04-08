# Scoring Rubric

Detailed scoring rules for the Design DNA Harness. Five dimensions scored 0–100 each, then weighted to produce a final composite score.

## Dimension 1: design_system (Weight: 25%)

Scored by mechanical token matching enhanced with actual browser-rendered values. Each sub-category has equal weight.

### Sub-categories (8 total, 12.5 points each)

#### 1. Color (12.5 pts)
- **12.5**: Every color in output exactly matches DNA palette hex values. Semantic and surface colors correct. No rogue colors. Actual rendered RGB values match expected hex conversions.
- **9**: 1–2 colors off by minor shade (±10 in any RGB channel). All roles correct.
- **6**: 3–4 color mismatches or 1 wrong role assignment (e.g., accent used as primary).
- **3**: Major palette drift — more than half the colors don't trace to DNA.
- **0**: Output uses an entirely different color scheme.

#### 2. Typography (12.5 pts)
- **12.5**: Font families match exactly AND are confirmed loaded via network requests. All scale levels use correct size/weight/line-height/tracking per `getComputedStyle`.
- **9**: Families correct and loaded, 1–2 scale levels have minor size or weight deviation.
- **6**: Families correct but scale is noticeably off, or 1 family failed to load (fallback font rendered).
- **3**: Multiple families wrong or scale is completely flat.
- **0**: No relationship to DNA typography specification.

#### 3. Spacing (12.5 pts)
- **12.5**: Base unit and scale values used consistently. Content density and section rhythm match DNA. Verified via computed pixel values.
- **9**: Base unit correct, 1–2 spacing inconsistencies.
- **6**: General density correct but specific scale values not followed.
- **3**: Spacing is inconsistent and doesn't reflect DNA rhythm.
- **0**: No discernible spacing system.

#### 4. Layout (12.5 pts)
- **12.5**: Grid, max-width, columns, gutter, breakpoints, and alignment all match DNA. Verified in browser at multiple viewport widths.
- **9**: Structure correct, 1 value off.
- **6**: General layout approach correct but specific values diverge.
- **3**: Layout structure fundamentally different from DNA spec.
- **0**: No relationship to DNA layout.

#### 5. Shape (12.5 pts)
- **12.5**: All border-radius values match DNA. Border usage and divider style correct.
- **9**: Radius values correct, minor border usage deviation.
- **6**: Some radius values match, others don't.
- **3**: Shape language is noticeably different.
- **0**: No relationship to DNA shape tokens.

#### 6. Elevation (12.5 pts)
- **12.5**: Shadow values match DNA levels. Shadow style and depth cues correct.
- **9**: Style correct, 1 level slightly off.
- **6**: General approach correct but specific values diverge.
- **3**: Elevation treatment fundamentally different.
- **0**: No shadows when DNA specifies them, or vice versa.

#### 7. Components (12.5 pts)
- **12.5**: Button, input, card, navigation, modal, and list styles all match DNA descriptions.
- **9**: 1 component style slightly off.
- **6**: 2–3 component styles deviate.
- **3**: Most components don't match DNA patterns.
- **0**: Generic/default components with no DNA influence.

#### 8. Motion & Iconography (12.5 pts)
- **12.5**: Easing curves, duration scale, entrance/exit patterns match DNA. Icon style and size correct.
- **9**: Motion philosophy correct, 1–2 specific values off.
- **6**: General motion approach correct but timing/easing deviate.
- **3**: Motion feels fundamentally different from DNA spec.
- **0**: No motion when DNA specifies it, or chaotic motion when DNA says "minimal".

### design_system Score Calculation
```
design_system_score = sum(sub_category_scores)  // max 100
```

## Dimension 2: design_style (Weight: 20%)

Scored by qualitative assessment informed by screenshot evidence from Pass 2. Six sub-categories.

### Sub-categories (6 total, ~16.7 points each)

#### 1. Aesthetic (16.7 pts)
- Does the screenshot mood match `aesthetic.mood`?
- Does it feel like the described `genre`?
- Would the `personality_traits` describe this design accurately?
- **Strong match (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 2. Visual Language (16.7 pts)
- Complexity, ornamentation, whitespace usage, visual weight, contrast level
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 3. Composition (16.7 pts)
- Hierarchy method, balance type, flow direction, grouping, negative space
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 4. Imagery (16.7 pts)
- Photo treatment, illustration style, graphic elements, image shape
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 5. Interaction Feel (16.7 pts)
- Feedback style, hover behavior, transition personality, loading style, microinteraction density
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 6. Brand Voice in UI (16.7 pts)
- Tone, formality, CTA style, empty state approach, error tone
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

### design_style Score Calculation
```
design_style_score = sum(sub_category_scores)  // max ~100
```

## Dimension 3: visual_effects (Weight: 20%)

Scored by implementation audit AND frame-by-frame comparison with the reference page.

### If DNA has effects (`overview.effect_intensity` ≠ "none")

Score across all effect categories present in DNA. Each enabled category scored 0–100, then averaged.

#### Per-effect scoring:
- **Technology correct** (20 pts): Uses the right library/API as specified. Confirmed by `canvas-info.json` engine match and `scan-bundle.sh` output.
- **Parameters match** (20 pts): Count, colors, speed, size, blend modes match DNA params. Verified via shader uniform extraction where possible.
- **Visual similarity** (20 pts): Frame sampling shows similar visual characteristics to reference page. Motion intensity, color, and density are comparable.
- **Behavior correct** (20 pts): Interaction, animation loop, scroll triggers work as specified.
- **Fallback + a11y** (20 pts): Fallback strategy implemented, `prefers-reduced-motion` respected, `requestAnimationFrame` used, cleanup on unmount.

#### Aggregate:
```
effects_score = average(all_enabled_effect_scores) × 0.8 + disabled_compliance × 0.2
```

### If DNA has no effects
- **100**: No effects present
- **50**: Minor decorative CSS animations (acceptable if subtle)
- **0**: Significant effects present that DNA did not specify

## Dimension 4: resource_integrity (Weight: 10%)

Scored by Pass 0 resource audit findings. Binary checks aggregated into a percentage.

### Checks (10 total, 10 points each)

| Check | Full Score | Zero Score |
|---|---|---|
| R1: Fonts loaded (200 status) | All font requests succeed | Any font 404/failed |
| R2: CSS loaded | All stylesheets loaded | Missing stylesheet |
| R3: JS libraries match reference | Same frameworks, compatible versions | Different framework or major version |
| R4: Images loaded | No image 404s | Image resources missing |
| R5: WebGL context created | canvas-info shows valid context (when expected) | Canvas present but context null |
| R6: No console errors | Zero `console.error` (excluding known 3rd-party noise) | Errors present that reference doesn't have |
| R7: Engine type matches | Same rendering engine as reference | Different engine |
| R8: Engine version compatible | Version within 1 major of reference | Major version mismatch |
| R9: CDN consistency | Resources from consistent CDN sources | Mixed CDNs for same resource type |
| R10: No CORS/mixed content blocks | All resources load without CORS issues | Blocked resources |

### resource_integrity Score Calculation
```
resource_integrity_score = (passed_checks / 10) × 100
```

Checks not applicable to a given page (e.g., R5 when no canvas exists) count as passed.

## Dimension 5: visual_alignment (Weight: 25%)

Scored by section-by-section screenshot comparison between generated and reference pages. This is the most direct measure of "does it look the same?"

### Section scoring (each section 0–100)

For each viewport-height section captured in Pass 2:

- **100 (Aligned)**: Layout, colors, typography, and components are visually near-identical. Minor pixel differences only.
- **75 (Close)**: Same layout structure with minor differences in spacing, font rendering, or color shade. Recognizably the same design.
- **50 (Drifted)**: Same general approach but noticeable differences. Layout structure similar but components or colors diverge.
- **25 (Diverged)**: Fundamentally different layout or major visual elements missing/wrong. Barely recognizable as the same page.
- **0 (Misaligned)**: Completely different visual appearance. No resemblance to reference.

### Animation alignment (if applicable)

When animation frame sampling was performed in Pass 4:

- **Animation presence match** (+0 or -20): Both pages have animation, or both don't. Mismatch = -20 penalty on effects score.
- **Animation character match** (0–100): Frame sequences show similar visual behavior (motion direction, intensity, color shifts). Scored qualitatively from the frame comparison.

### visual_alignment Score Calculation
```
section_scores = [score for each section]
base_score = average(section_scores)

if animations_present:
  animation_score = animation_character_match
  visual_alignment_score = base_score × 0.7 + animation_score × 0.3
else:
  visual_alignment_score = base_score
```

## Final Score

```
final_score = (design_system × 0.25)
            + (design_style × 0.20)
            + (visual_effects × 0.20)
            + (resource_integrity × 0.10)
            + (visual_alignment × 0.25)
```

## Grade Thresholds

| Grade | Range | Meaning | Action |
|---|---|---|---|
| **A** | 90–100 | Ship-ready | Deliver as-is |
| **B** | 75–89 | Minor drift | Apply 1–3 targeted fixes, re-verify |
| **C** | 60–74 | Significant deviation | Structured rework on failing dimensions |
| **D** | 40–59 | Major departure | Consider re-generating with better prompting |
| **F** | 0–39 | DNA not expressed | Re-generate from scratch |

## Score Impact Heuristics

When prioritizing fixes in the correction loop, estimate impact:

| Fix Type | Typical Score Impact |
|---|---|
| Fix wrong font family + ensure CDN loads | +5–8 pts on design_system, +5 on resource_integrity |
| Fix color palette (all hexes) | +8–12 pts on design_system, +5 on visual_alignment |
| Add missing visual effect | +15–25 pts on visual_effects, +10 on visual_alignment |
| Fix spacing scale | +3–5 pts on design_system |
| Adjust mood/tone alignment | +5–10 pts on design_style |
| Add fallback strategy | +5–8 pts on visual_effects |
| Fix border-radius values | +2–4 pts on design_system |
| Fix layout structure to match reference | +10–20 pts on visual_alignment |
| Fix console errors (missing resources) | +10 pts on resource_integrity |
| Match JS library version to reference | +5 pts on resource_integrity, +5 on visual_effects |
