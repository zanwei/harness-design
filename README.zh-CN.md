<h1 align="center">harness-design</h1>

<p align="center">
<a href="README.md">English</a> | 中文 | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.zh-TW.md">繁體中文</a>
</p>

Claude Code / Cursor 插件市场技能：**design-dna** 第三阶段验证技能，带**基于浏览器的视觉验证**。在智能体根据 Design DNA JSON 与内容生成 HTML 后，本技能会通过控制台/网络检查收集页面资源、与参考网站逐段截图对比、采样动画帧，并驱动修正闭环，直至产出达到可交付标准。

## 环境要求

- 已安装 [Node.js](https://nodejs.org/)
- 可执行 `npx` 命令

### 可选（完整验证）

- [Playwright](https://playwright.dev/) — `web-shader-extractor` 用于资源采集
- 浏览器 MCP 工具 — Playwright 不可用时的备选

### 辅助技能（推荐）

以下技能为深度动效验证提供领域能力：

```bash
npx skills add https://github.com/lixiaolin94/skills --skill web-shader-extractor
npx skills add https://github.com/greensock/gsap-skills --skill gsap-scrolltrigger
npx skills add https://github.com/sickn33/antigravity-awesome-skills --skill 3d-web-experience
```

## 安装

### 快速安装（推荐）

```bash
npx skills add zanwei/harness-design
```

### 安装到指定智能体

```bash
# 仅 Cursor，全局、非交互
npx skills add zanwei/harness-design -a cursor -g -y

# 仅 Claude Code
npx skills add zanwei/harness-design -a claude-code -g -y
```

### 从本地克隆安装

```bash
git clone https://github.com/zanwei/harness-design.git
cd harness-design
npx skills add . -y
```

仅安装技能目录：

```bash
npx skills add ./skills/harness-design -y
```

### 注册为插件市场（Claude Code）

```text
/plugin marketplace add zanwei/harness-design
```

随后在插件市场界面安装，或：

```text
/plugin install harness-design@harness-design
```

### 列出技能元数据

```bash
npx skills add zanwei/harness-design --list
```

## 可用技能

| 技能 | 说明 |
|------|------|
| **harness-design** | 五轮基于浏览器的验证、加权打分、截图证据、相对 DNA JSON 与参考 URL 的修正计划（见 [SKILL.md](skills/harness-design/SKILL.md)） |

参考：[评分细则](skills/harness-design/references/rubric.md) · [验证检查项](skills/harness-design/references/verification-checks.md) · [浏览器验证](skills/harness-design/references/browser-verification.md)

## 工作流

```mermaid
flowchart LR
    A["Design DNA JSON<br/>阶段 2 产出<br/><br/>不可变规格"]
    B["生成的 HTML<br/>阶段 3 产出<br/><br/>智能体生成设计"]
    R["参考 URL<br/>原始网站<br/><br/>视觉真值"]
    C["Harness 报告<br/>等级 A–F · 截图<br/><br/>可交付产出"]

    A --> B
    R --> C
    B -->|"Pass 0 — 资源审计"| C
    B -->|"Pass 1 — 机械核对"| C
    B -->|"Pass 2 — 视觉对比"| C
    B -->|"Pass 3 — 感知审查"| C
    B -->|"Pass 4 — 动效审计"| C
    C -.->|"分数 < 90 → 修正循环"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) 阶段 2 → Design DNA JSON（来自参考 URL）
2. design-dna 阶段 3 → 生成的 HTML
3. **harness-design** → 对照 DNA JSON 与参考 URL 验证、打分、修正（循环直至通过或达到迭代上限）

本 harness **不会**修改 DNA JSON。

### 五轮验证

| Pass | 名称 | 方法 |
|------|------|------|
| **0** | 资源审计 | 通过 Playwright 或浏览器 MCP 从两个页面收集网络请求、控制台信息、canvas 信息 |
| **1** | 机械核对 | 在 DNA JSON 令牌匹配基础上，结合浏览器实际渲染值（getComputedStyle） |
| **2** | 视觉对比 | 生成页与参考页逐段截图对比 |
| **3** | 感知审查 | 基于截图证据的定性风格评估 |
| **4** | 动效审计 | 动画帧采样、滚动触发校验、3D/Shader 深度检查、CPU 分析 |

### 评分维度

| 维度 | 权重 |
|------|------|
| design_system（令牌） | 25% |
| design_style（感知） | 20% |
| visual_effects（渲染） | 20% |
| resource_integrity | 10% |
| visual_alignment | 25% |

### 辅助技能集成

| 动效类型 | 辅助技能 | 作用 |
|----------|----------|------|
| WebGL / Canvas / Shader | `web-shader-extractor` | 资源采集脚本 + Shader 参数提取 |
| GSAP ScrollTrigger | `gsap-scrolltrigger` | 滚动位置与触发点校验 |
| Three.js / R3F / 3D | `3d-web-experience` | 三维渲染验证与引擎分析 |

> [!TIP]
> **迭代修正。** 若首轮验证未达到 A 级，harness 会自动生成带截图证据的优先级修正计划并驱动修正循环 — 最多 3 轮 — 再建议维持现状或重新生成。

## 兼容性

遵循 [Agent Skills 规范](https://github.com/anthropics/skills)，可通过 `skills` CLI 安装到 Cursor、Claude Code、Codex、GitHub Copilot 等智能体。

## 贡献

若改动行为，请同步更新 `skills/harness-design/SKILL.md`、`skills/harness-design/references/`，并在 `.claude-plugin/marketplace.json` 中提升 `metadata.version`。

## 许可证

MIT
