---
name: harness-design
description: >-
  Quality harness for design-dna Phase 3 output. After an agent generates a design
  from a Design DNA JSON + user content, this skill acts as a verification and
  scoring layer — inspecting the HTML output against every DNA field, grading
  fidelity per dimension, flagging deviations, and driving a correction loop until
  the design passes. Use this skill when: (1) a design has been generated from a
  Design DNA JSON and needs quality verification, (2) you want to score how
  faithfully output matches its DNA spec, (3) you need to review and correct
  design drift between DNA intent and generated code, or (4) you are iterating
  on a design and want structured pass/fail gates before delivery.
  Triggers on "harness", "verify design", "score design", "design QA",
  "check design fidelity", "design review against DNA", "design quality gate",
  "audit design output", "does this match the DNA".
metadata:
  displayName: design-dna-harness
  icon: "🔬"
  color: '#b6d4e2'
  pinned: true
---

# Design DNA Harness

A verification-loop skill that applies harness engineering principles to design-dna Phase 3 output. The harness constrains, verifies, scores, and corrects agent-generated designs against the source DNA JSON specification.

**Core philosophy**: The agent that generates the design is the horse. This skill is the harness — reins, feedback loops, and quality gates that ensure the output faithfully expresses the DNA intent.

## When to Activate

- After design-dna Phase 3 produces HTML output
- When a user provides both a Design DNA JSON and a generated HTML file and asks for review
- When iterating on a design that isn't matching its DNA spec
- Whenever the user says "harness", "verify", "score", "QA", "audit" in the context of design output

## Inputs Required

1. **DNA JSON** — the Design DNA specification (immutable source of truth)
2. **Generated HTML** — the output to verify (file path or inline code)
3. *(Optional)* **User intent notes** — additional context about priority areas

## Verification Loop

Three-pass verification inspired by harness engineering: mechanical enforcement first, then perceptual review, then effects audit. Loop until pass or max iterations.

### Pass 1: Mechanical Checks (Token Fidelity)

Deterministic pass/fail against `design_system` values. Read [references/verification-checks.md](references/verification-checks.md) for the full checklist.

For each check:
1. Extract expected value from DNA JSON
2. Locate corresponding value in generated HTML/CSS
3. Compare — exact match or within tolerance
4. Record: `✅ PASS`, `⚠️ DRIFT (expected X, found Y)`, or `❌ MISS (not found)`

**Categories**: color palette, typography, spacing, shape, elevation, layout, components, effects presence, tech stack, accessibility, animation hygiene.

### Pass 2: Perceptual Review (Style Fidelity)

Qualitative assessment of `design_style` alignment. For each field:
1. State the DNA specification
2. Assess whether output embodies it
3. Rate: **Strong match** / **Partial match** / **Mismatch**
4. If mismatch → describe deviation + concrete fix

**Categories**: aesthetic mood, visual language, composition, imagery, interaction feel, brand voice.

### Pass 3: Effects Audit (Visual Effects Fidelity)

Deep inspection of `visual_effects` implementation. For each enabled effect:
1. Verify correct technology used
2. Verify parameters match DNA (count, colors, speed, blend modes)
3. Verify fallback strategy implemented per `overview.fallback_strategy`
4. Verify disabled effects are truly absent
5. Check `composite_notes` for layered-effect interactions

## Scoring

Read [references/rubric.md](references/rubric.md) for detailed scoring rules.

| Dimension | Weight | Score Range |
|---|---|---|
| design_system (tokens) | 40% | 0–100 |
| design_style (perception) | 30% | 0–100 |
| visual_effects (rendering) | 30% | 0–100 |
| **Weighted Total** | 100% | 0–100 |

**Grades**: A (90–100) ship-ready · B (75–89) minor drift · C (60–74) significant deviation · D (40–59) major departure · F (0–39) does not represent DNA.

## Correction Loop

If score < 90:

1. **Fix plan** — ordered corrections, highest-impact first
2. **Apply fixes** — modify HTML directly, one category at a time
3. **Re-verify** — repeat Pass 1–3 on corrected output
4. **Loop** until score ≥ 90 or 3 iterations reached

After 3 iterations without grade A → output final score with remaining issues, recommend accept-as-is or re-generate.

## Output Format

Always output a structured harness report:

```
## Design DNA Harness Report

### Summary
- Grade: [A/B/C/D/F] ([score]/100)
- design_system: [score]/100
- design_style: [score]/100
- visual_effects: [score]/100
- Iteration: [n]/3

### Pass 1: Mechanical Checks
[table of check results with ✅ ⚠️ ❌ indicators]

### Pass 2: Perceptual Review
[field-by-field assessment]

### Pass 3: Effects Audit
[effect-by-effect verification]

### Fix Plan (if score < 90)
[ordered corrections with expected score impact]

### Corrected Output (if fixes applied)
[updated HTML or summary of changes]
```

## Integration with design-dna

Downstream companion workflow:
1. **design-dna Phase 2** → Extract DNA JSON
2. **design-dna Phase 3** → Generate design from DNA + content
3. **design-dna-harness** → Verify, score, correct
4. Loop to step 3 if needed

The harness **never modifies the DNA JSON**. It treats DNA as the immutable source of truth and only adjusts the generated output to conform.
