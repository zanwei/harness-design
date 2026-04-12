# Changelog

## 2.0.0

**Browser-based visual verification** — major upgrade from code-only analysis to real browser rendering evidence.

### New Features
- **Reference URL input** — verify generated pages against the original website visually.
- **Pass 0: Resource Audit** — collect network requests, console messages, canvas-info via Playwright (`web-shader-extractor` scripts) or browser MCP tools.
- **Pass 2: Visual Comparison** — section-by-section screenshot comparison between generated and reference pages.
- **Pass 4: Effects Audit** — animation frame sampling (5–8 frames), scroll-trigger position verification, 3D/shader deep inspection, CPU profiling.
- **Auxiliary skill integration** — delegates to `web-shader-extractor`, `gsap-scrolltrigger`, and `3d-web-experience` for domain-specific effect verification.
- **New reference file** — `references/browser-verification.md` with detailed browser operation procedures.

### Changed
- Multilingual READMEs (中文 / 日本語 / 한국어 / Español / 繁體中文) aligned with English v2.0.0: prerequisites, auxiliary skills, 5-pass workflow diagram, scoring tables, and browser-verification reference link.
- Verification expanded from 3-pass to **5-pass** architecture.
- Scoring expanded from 3 dimensions to **5 dimensions**: added `resource_integrity` (10%) and `visual_alignment` (25%).
- Dimension weights rebalanced: `design_system` 40%→25%, `design_style` 30%→20%, `visual_effects` 30%→20%.
- Mechanical checks now use three-way comparison: DNA JSON vs. generated (browser-rendered) vs. reference page.
- Verification checks expanded with Resource Checks (R1–R10) and Visual Alignment Checks (VA1–VA8).
- Harness report now includes screenshot file references as evidence.

## 1.0.3

- Open-sourced on GitHub under MIT license.
- Added Quick Install (`npx skills add zanwei/harness-design`) to all multilingual READMEs.
- Added Compatibility section linking to the [Agent Skills specification](https://github.com/anthropics/skills).
- Removed `"private": true` from `package.json`.

## 1.0.2

- Added Mermaid workflow diagrams to all multilingual READMEs (matching design-dna style).
- Enhanced Compatibility sections with links to `skills` CLI and supported agents.
- Added `[!TIP]` callout for iterative correction in all languages.

## 1.0.1

- Multilingual READMEs aligned with [design-dna](https://github.com/zanwei/design-dna): English, 简体中文, 日本語, 한국어, Español, 繁體中文 (centered title + HTML language switcher).

## 1.0.0

- Initial marketplace layout: `.claude-plugin/marketplace.json`, `skills/harness-design/` (SKILL.md + references).
