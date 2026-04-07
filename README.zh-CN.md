<h1 align="center">harness-design</h1>

<p align="center">
<a href="README.md">English</a> | 中文 | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.zh-TW.md">繁體中文</a>
</p>

Claude Code / Cursor 插件市场技能：**design-dna** 第三阶段验证工具。在智能体从 Design DNA JSON + 内容生成 HTML 后，本技能对忠实度（设计令牌、风格、特效）进行评分，并驱动修正闭环，直到产出可交付。

## 环境要求

- 已安装 [Node.js](https://nodejs.org/)
- 可执行 `npx`

## 安装

### 快速安装（推荐）

```bash
npx skills add zanwei/harness-design
```

### 安装到指定智能体

```bash
# 仅安装到 Cursor，全局、非交互
npx skills add zanwei/harness-design -a cursor -g -y

# 仅安装到 Claude Code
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

随后在 Browse UI 中安装，或：

```text
/plugin install harness-design@harness-design
```

### 列出技能元数据

```bash
npx skills add zanwei/harness-design --list
```

## 包含技能

| 技能 | 说明 |
|------|------|
| **harness-design** | 三阶段验证、加权打分、修正计划（见 [SKILL.md](skills/harness-design/SKILL.md)） |

参考：[评分细则](skills/harness-design/references/rubric.md) · [机械核对清单](skills/harness-design/references/verification-checks.md)

## 与 design-dna 的配合

```mermaid
flowchart LR
    A["Design DNA JSON<br/>阶段 2 产出<br/><br/>不可变规格"]
    B["生成的 HTML<br/>阶段 3 产出<br/><br/>智能体生成的设计"]
    C["Harness 报告<br/>等级 A–F · 修正计划<br/><br/>可交付产出"]

    A --> B
    B -->|"Pass 1 — 机械核对"| C
    B -->|"Pass 2 — 感知审查"| C
    B -->|"Pass 3 — 特效审计"| C
    C -.->|"分数 < 90 → 修正循环"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) 阶段 2 → DNA JSON
2. design-dna 阶段 3 → HTML
3. **harness-design** → 验证与迭代

**harness-design** 不修改 DNA JSON。

> [!TIP]
> **迭代修正。** 若首轮验证未达到 A 级，harness 会自动生成优先级排序的修正计划并驱动修正循环 — 最多 3 轮迭代 — 然后建议接受现状或重新生成。

## 兼容性

遵循 [Agent Skills 规范](https://github.com/anthropics/skills)，可通过 `skills` CLI 安装到 Cursor、Claude Code、Codex、GitHub Copilot 等主流智能体。

## 贡献

若改动行为，请同步更新 `skills/harness-design/SKILL.md`、`skills/harness-design/references/`，并在 `.claude-plugin/marketplace.json` 中提升 `metadata.version`。

## 许可证

MIT
