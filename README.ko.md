<h1 align="center">harness-design</h1>

<p align="center">
<a href="README.md">English</a> | <a href="README.zh-CN.md">中文</a> | <a href="README.ja.md">日本語</a> | 한국어 | <a href="README.es.md">Español</a> | <a href="README.zh-TW.md">繁體中文</a>
</p>

Claude Code / Cursor 마켓플레이스 플러그인: **design-dna** 3단계 검증 스킬입니다. Design DNA JSON과 콘텐츠로 생성된 HTML에 대해 충실도(토큰, 스타일, 이펙트)를 채점하고 수정 루프를 돌려 출시 가능한 상태로 만듭니다.

## 사전 요구 사항

- [Node.js](https://nodejs.org/) 설치
- `npx` 실행 가능

## 설치

### 빠른 설치 (권장)

```bash
npx skills add zanwei/harness-design
```

### 특정 에이전트에 설치

```bash
# Cursor 전용, 전역, 비대화형
npx skills add zanwei/harness-design -a cursor -g -y

# Claude Code 전용
npx skills add zanwei/harness-design -a claude-code -g -y
```

### 로컬 클론에서 설치

```bash
git clone https://github.com/zanwei/harness-design.git
cd harness-design
npx skills add . -y
```

**스킬 폴더만** 설치:

```bash
npx skills add ./skills/harness-design -y
```

### 플러그인 마켓플레이스 등록 (Claude Code)

```text
/plugin marketplace add zanwei/harness-design
```

UI에서 설치하거나:

```text
/plugin install harness-design@harness-design
```

### 스킬 메타데이터 목록

```bash
npx skills add zanwei/harness-design --list
```

## 포함 스킬

| 스킬 | 설명 |
|------|------|
| **harness-design** | 1–3단계 검증, 가중 점수, DNA JSON 대비 수정 계획 ([SKILL.md](skills/harness-design/SKILL.md)) |

참고: [루브릭](skills/harness-design/references/rubric.md) · [검증 체크리스트](skills/harness-design/references/verification-checks.md)

## 워크플로

```mermaid
flowchart LR
    A["Design DNA JSON<br/>2단계 출력<br/><br/>불변 사양"]
    B["생성된 HTML<br/>3단계 출력<br/><br/>에이전트 생성 디자인"]
    C["하네스 보고서<br/>등급 A–F · 수정 계획<br/><br/>출시 가능한 산출물"]

    A --> B
    B -->|"패스 1 — 기계적 점검"| C
    B -->|"패스 2 — 지각 리뷰"| C
    B -->|"패스 3 — 이펙트 감사"| C
    C -.->|"점수 < 90 → 수정 루프"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) 2단계 → Design DNA JSON
2. design-dna 3단계 → 생성 HTML
3. **harness-design** → 검증·채점·수정 (통과 또는 반복 한도까지)

하네스는 DNA JSON을 **수정하지 않습니다**.

> [!TIP]
> **반복 수정.** 첫 번째 검증에서 A 등급 미만일 경우, 하네스는 우선순위 기반 수정 계획을 자동 생성하고 최대 3회 수정 루프를 실행한 뒤, 현 상태 수용 또는 재생성을 권장합니다.

## 호환성

[Agent Skills 사양](https://github.com/anthropics/skills)을 따릅니다. `skills` CLI를 통해 Cursor, Claude Code, Codex, GitHub Copilot 등 주요 에이전트에 설치할 수 있습니다.

## 기여

동작을 바꿀 때는 `skills/harness-design/SKILL.md`, `skills/harness-design/references/`를 함께 수정하고 `.claude-plugin/marketplace.json`의 `metadata.version`을 올리세요.

## 라이선스

MIT
