<h1 align="center">harness-design</h1>

<p align="center">
<a href="README.md">English</a> | <a href="README.zh-CN.md">中文</a> | <a href="README.ja.md">日本語</a> | 한국어 | <a href="README.es.md">Español</a> | <a href="README.zh-TW.md">繁體中文</a>
</p>

Claude Code / Cursor 마켓플레이스 플러그인: **design-dna** 3단계 검증 스킬이며 **브라우저 기반 시각 검증**을 제공합니다. 에이전트가 Design DNA JSON과 콘텐츠로 HTML을 생성한 뒤, 콘솔·네트워크 조사로 페이지 리소스를 수집하고 참조 웹사이트와 섹션별 스크린샷을 비교하며 애니메이션 프레임을 샘플링하고, 결과물이 출하 가능할 때까지 수정 루프를 돌립니다.

## 사전 요구 사항

- [Node.js](https://nodejs.org/) 설치
- `npx` 명령 실행 가능

### 선택(전체 검증)

- [Playwright](https://playwright.dev/) — `web-shader-extractor`가 리소스 수집에 사용
- 브라우저 MCP 도구 — Playwright를 쓸 수 없을 때 대체

### 보조 스킬(권장)

심화 이펙트 검증을 위한 도메인 지식을 제공합니다:

```bash
npx skills add https://github.com/lixiaolin94/skills --skill web-shader-extractor
npx skills add https://github.com/greensock/gsap-skills --skill gsap-scrolltrigger
npx skills add https://github.com/sickn33/antigravity-awesome-skills --skill 3d-web-experience
```

## 설치

### 빠른 설치(권장)

```bash
npx skills add zanwei/harness-design
```

### 에이전트별 설치

```bash
# Cursor만, 전역, 비대화형
npx skills add zanwei/harness-design -a cursor -g -y

# Claude Code만
npx skills add zanwei/harness-design -a claude-code -g -y
```

### 로컬 클론에서

```bash
git clone https://github.com/zanwei/harness-design.git
cd harness-design
npx skills add . -y
```

**스킬 폴더만** 설치:

```bash
npx skills add ./skills/harness-design -y
```

### 플러그인 마켓플레이스 등록(Claude Code)

```text
/plugin marketplace add zanwei/harness-design
```

마켓플레이스 UI에서 설치하거나:

```text
/plugin install harness-design@harness-design
```

### 스킬 메타데이터 목록

```bash
npx skills add zanwei/harness-design --list
```

## 사용 가능한 스킬

| 스킬 | 설명 |
|------|------|
| **harness-design** | 5패스 브라우저 기반 검증, 가중 점수, 스크린샷 증거, DNA JSON + 참조 URL 대비 수정 계획 ([SKILL.md](skills/harness-design/SKILL.md)) |

참고: [루브릭](skills/harness-design/references/rubric.md) · [검증 체크리스트](skills/harness-design/references/verification-checks.md) · [브라우저 검증](skills/harness-design/references/browser-verification.md)

## 워크플로

```mermaid
flowchart LR
    A["Design DNA JSON<br/>2단계 산출<br/><br/>불변 스펙"]
    B["생성 HTML<br/>3단계 산출<br/><br/>에이전트 설계"]
    R["참조 URL<br/>원본 사이트<br/><br/>시각 기준"]
    C["Harness 보고서<br/>등급 A–F · 스크린샷<br/><br/>출하 가능 산출"]

    A --> B
    R --> C
    B -->|"Pass 0 — 리소스 감사"| C
    B -->|"Pass 1 — 기계 점검"| C
    B -->|"Pass 2 — 시각 비교"| C
    B -->|"Pass 3 — 지각 검토"| C
    B -->|"Pass 4 — 이펙트 감사"| C
    C -.->|"점수 < 90 → 수정 루프"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) 2단계 → Design DNA JSON(참조 URL에서)
2. design-dna 3단계 → 생성 HTML
3. **harness-design** → DNA JSON과 참조 URL 모두에 대해 검증·채점·수정(통과 또는 반복 한도까지)

하네스는 DNA JSON을 **수정하지 않습니다**.

### 5패스 검증

| Pass | 이름 | 방법 |
|------|------|------|
| **0** | 리소스 감사 | Playwright 또는 브라우저 MCP로 두 페이지에서 네트워크·콘솔·canvas 정보 수집 |
| **1** | 기계 점검 | DNA JSON 토큰 일치에 브라우저 실제 렌더 값(getComputedStyle) 반영 |
| **2** | 시각 비교 | 생성 페이지와 참조 페이지의 섹션별 스크린샷 비교 |
| **3** | 지각 검토 | 스크린샷 증거 기반 정성 스타일 평가 |
| **4** | 이펙트 감사 | 애니메이션 프레임 샘플링, 스크롤 트리거 검증, 3D/셰이더 심층 점검, CPU 프로파일링 |

### 채점 차원

| 차원 | 가중치 |
|------|--------|
| design_system(토큰) | 25% |
| design_style(지각) | 20% |
| visual_effects(렌더링) | 20% |
| resource_integrity | 10% |
| visual_alignment | 25% |

### 보조 스킬 연동

| 이펙트 유형 | 보조 스킬 | 역할 |
|-------------|-----------|------|
| WebGL / Canvas / Shader | `web-shader-extractor` | 리소스 수집 스크립트 + 셰이더 파라미터 추출 |
| GSAP ScrollTrigger | `gsap-scrolltrigger` | 스크롤 위치 및 트리거 지점 검증 |
| Three.js / R3F / 3D | `3d-web-experience` | 3D 렌더링 검증 및 엔진 분석 |

> [!TIP]
> **반복 수정.** 첫 검증 등급이 A 미만이면 하네스가 스크린샷 증거가 포함된 우선순위 수정 계획을 자동 생성하고 최대 3회까지 수정 루프를 돌린 뒤, 현 상태 수용 또는 재생성을 권장합니다.

## 호환성

[Agent Skills 사양](https://github.com/anthropics/skills)을 따르며, `skills` CLI로 Cursor, Claude Code, Codex, GitHub Copilot 등에 설치할 수 있습니다.

## 기여

동작을 바꿀 때는 `skills/harness-design/SKILL.md`, `skills/harness-design/references/`를 함께 수정하고 `.claude-plugin/marketplace.json`의 `metadata.version`을 올리세요.

## 라이선스

MIT
