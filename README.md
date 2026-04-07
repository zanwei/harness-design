<h1 align="center">harness-design</h1>

<p align="center">
English | <a href="README.zh-CN.md">中文</a> | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.zh-TW.md">繁體中文</a>
</p>

A Claude Code / Cursor marketplace plugin: a **design-dna** Phase 3 verification skill. After an agent generates HTML from Design DNA JSON + content, this skill scores fidelity (tokens, style, effects) and drives a correction loop until the output is ship-ready.

## Prerequisites

- [Node.js](https://nodejs.org/) installed
- Ability to run `npx` commands

## Installation

### Quick Install (Recommended)

```bash
npx skills add zanwei/harness-design
```

### Install to Specific Agent

```bash
# Cursor only, non-interactive, global install
npx skills add zanwei/harness-design -a cursor -g -y

# Claude Code only
npx skills add zanwei/harness-design -a claude-code -g -y
```

### Install from Local Clone

```bash
git clone https://github.com/zanwei/harness-design.git
cd harness-design
npx skills add . -y
```

Install **only** the skill folder:

```bash
npx skills add ./skills/harness-design -y
```

### Register as plugin marketplace (Claude Code)

```text
/plugin marketplace add zanwei/harness-design
```

Then install the plugin from the marketplace UI, or:

```text
/plugin install harness-design@harness-design
```

### List skill metadata

```bash
npx skills add zanwei/harness-design --list
```

## Available Skill

| Skill | Description |
|-------|-------------|
| **harness-design** | Pass 1–3 verification, weighted scoring, fix plan vs. DNA JSON ([SKILL.md](skills/harness-design/SKILL.md)) |

References: [rubric](skills/harness-design/references/rubric.md) · [verification checks](skills/harness-design/references/verification-checks.md)

## Workflow

```mermaid
flowchart LR
    A["Design DNA JSON<br/>Phase 2 output<br/><br/>Immutable spec"]
    B["Generated HTML<br/>Phase 3 output<br/><br/>Agent-produced design"]
    C["Harness Report<br/>Grade A–F · fix plan<br/><br/>Ship-ready output"]

    A --> B
    B -->|"Pass 1 — Mechanical checks"| C
    B -->|"Pass 2 — Perceptual review"| C
    B -->|"Pass 3 — Effects audit"| C
    C -.->|"Score < 90 → correction loop"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) Phase 2 → Design DNA JSON
2. design-dna Phase 3 → generated HTML
3. **harness-design** → verify, score, correct (loop until pass or iteration cap)

The harness **does not** modify the DNA JSON.

> [!TIP]
> **Iterative correction.** If the first verification produces a grade below A, the harness automatically generates a prioritized fix plan and drives a correction loop — up to 3 iterations — before recommending accept-as-is or re-generate.

## Compatibility

Follows the [Agent Skills specification](https://github.com/anthropics/skills). Installable via `skills` CLI to all supported agents including Cursor, Claude Code, Codex, GitHub Copilot, and more.

## Contributing

For behavior changes, update `skills/harness-design/SKILL.md`, `skills/harness-design/references/`, and bump `metadata.version` in `.claude-plugin/marketplace.json` together.

## License

MIT
