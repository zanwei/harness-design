# Scoring Rubric

Detailed scoring rules for the Design DNA Harness. Each dimension is scored 0–100, then weighted to produce a final composite score.

## Dimension 1: design_system (Weight: 40%)

Scored by mechanical token matching. Each sub-category has equal weight within the dimension.

### Sub-categories (8 total, 12.5 points each)

#### 1. Color (12.5 pts)
- **12.5**: Every color in output exactly matches DNA palette hex values. Semantic colors correct. Surface colors correct. No rogue colors.
- **9**: 1–2 colors off by minor shade (±10 in any RGB channel). All roles correct.
- **6**: 3–4 color mismatches or 1 wrong role assignment (e.g., accent used as primary).
- **3**: Major palette drift — more than half the colors don't trace to DNA.
- **0**: Output uses an entirely different color scheme.

#### 2. Typography (12.5 pts)
- **12.5**: Font families match exactly. All scale levels (display through caption) use correct size/weight/line-height/tracking.
- **9**: Families correct, 1–2 scale levels have minor size or weight deviation.
- **6**: Families correct but scale is noticeably off, or 1 family is wrong.
- **3**: Multiple families wrong or scale is completely flat (no hierarchy).
- **0**: No relationship to DNA typography specification.

#### 3. Spacing (12.5 pts)
- **12.5**: Base unit and scale values used consistently. Content density and section rhythm match DNA.
- **9**: Base unit correct, 1–2 spacing inconsistencies.
- **6**: General density correct but specific scale values not followed.
- **3**: Spacing is inconsistent and doesn't reflect DNA rhythm.
- **0**: No discernible spacing system.

#### 4. Layout (12.5 pts)
- **12.5**: Grid, max-width, columns, gutter, breakpoints, and alignment all match DNA.
- **9**: Structure correct, 1 value off (e.g., slightly different max-width).
- **6**: General layout approach correct but specific values diverge.
- **3**: Layout structure fundamentally different from DNA spec.
- **0**: No relationship to DNA layout.

#### 5. Shape (12.5 pts)
- **12.5**: All border-radius values match DNA (small/medium/large/pill). Border usage and divider style correct.
- **9**: Radius values correct, minor border usage deviation.
- **6**: Some radius values match, others don't.
- **3**: Shape language is noticeably different.
- **0**: No relationship to DNA shape tokens.

#### 6. Elevation (12.5 pts)
- **12.5**: Shadow values match DNA levels (low/medium/high). Shadow style and depth cues correct.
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

## Dimension 2: design_style (Weight: 30%)

Scored by qualitative assessment. Six sub-categories, scored 0–16.67 each (rounds to 100).

### Sub-categories (6 total, ~16.7 points each)

#### 1. Aesthetic (16.7 pts)
- Does the output's mood match `aesthetic.mood`?
- Does it feel like the described `genre`?
- Would the `personality_traits` describe this design accurately?
- **Strong match (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 2. Visual Language (16.7 pts)
- Complexity level matches?
- Ornamentation level matches?
- Whitespace usage matches?
- Visual weight distribution matches?
- Contrast level matches?
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 3. Composition (16.7 pts)
- Hierarchy method matches DNA?
- Balance type matches?
- Flow direction matches?
- Grouping strategy matches?
- Negative space role matches?
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 4. Imagery (16.7 pts)
- Photo treatment matches?
- Illustration style matches?
- Graphic elements match?
- Image shape matches?
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 5. Interaction Feel (16.7 pts)
- Feedback style matches?
- Hover behavior matches?
- Transition personality matches?
- Loading style matches?
- Microinteraction density matches?
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

#### 6. Brand Voice in UI (16.7 pts)
- Tone matches?
- Formality level matches?
- CTA style matches?
- Empty state approach matches?
- Error tone matches?
- **Strong (16.7)** / **Partial (10)** / **Weak (5)** / **Mismatch (0)**

### design_style Score Calculation
```
design_style_score = sum(sub_category_scores)  // max ~100
```

## Dimension 3: visual_effects (Weight: 30%)

Scored by implementation audit. Two scoring modes depending on whether effects are specified.

### If DNA has effects (`overview.effect_intensity` ≠ "none")

Score across all effect categories present in DNA. Each enabled category is scored 0–100, then averaged. Disabled categories scored binary (100 if absent, 0 if wrongly present).

#### Per-effect scoring:
- **Technology correct** (25 pts): Uses the right library/API as specified
- **Parameters match** (25 pts): Count, colors, speed, size, blend modes match DNA params
- **Behavior correct** (25 pts): Interaction, animation loop, responsiveness work as specified
- **Fallback + a11y** (25 pts): Fallback strategy implemented, `prefers-reduced-motion` respected, `requestAnimationFrame` used, cleanup on unmount

#### Aggregate:
```
effects_score = average(all_enabled_effect_scores) × 0.8 + disabled_compliance × 0.2
```

### If DNA has no effects (`overview.effect_intensity` = "none")

- **100**: No effects present in output
- **50**: Minor decorative CSS animations present (acceptable if subtle)
- **0**: Significant effects present that DNA did not specify

## Final Score

```
final_score = (design_system_score × 0.4) + (design_style_score × 0.3) + (visual_effects_score × 0.3)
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
| Fix wrong font family | +5–8 pts on design_system |
| Fix color palette (all hexes) | +8–12 pts on design_system |
| Add missing visual effect | +15–25 pts on visual_effects |
| Fix spacing scale | +3–5 pts on design_system |
| Adjust mood/tone alignment | +5–10 pts on design_style |
| Add fallback strategy | +5–8 pts on visual_effects |
| Fix border-radius values | +2–4 pts on design_system |
