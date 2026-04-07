# CLAUDE.md

Claude Code marketplace plugin for **design-dna** downstream QA. Bundles a single skill that scores generated HTML against a Design DNA JSON spec.

Root **README** files follow [design-dna](https://github.com/zanwei/design-dna): `README.md` (English), `README.zh-CN.md`, `README.ja.md`, `README.ko.md`, `README.es.md`, `README.zh-TW.md`, with the same centered title and cross-linked language bar.

## Architecture

| Path | Role |
|------|------|
| `.claude-plugin/marketplace.json` | Plugin metadata, version, and skill paths |
| `skills/harness-design/` | `SKILL.md` + `references/` (rubric, verification checklist) |

There is no TypeScript `scripts/` runtime in this skill: the agent performs verification in-context using the rubric and checklists.

## Workflow

1. [design-dna](https://github.com/zanwei/design-dna) Phase 2 → DNA JSON  
2. design-dna Phase 3 → HTML output  
3. **harness-design** → mechanical + perceptual + effects passes, weighted score, correction loop  

The harness does **not** edit the DNA JSON; it only adjusts generated markup/CSS/JS to match the spec.

## Changing This Skill

Update `skills/harness-design/SKILL.md` and `skills/harness-design/references/` together. Bump `metadata.version` in `.claude-plugin/marketplace.json` when releasing.

## Reference

| Topic | File |
|-------|------|
| Scoring weights and grades | `skills/harness-design/references/rubric.md` |
| Pass 1 mechanical checklist | `skills/harness-design/references/verification-checks.md` |
