<h1 align="center">harness-design</h1>

<p align="center">
<a href="README.md">English</a> | <a href="README.zh-CN.md">中文</a> | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | 繁體中文
</p>

Claude Code / Cursor 外掛市集技能：**design-dna** 第三階段驗證工具。在智能體從 Design DNA JSON + 內容生成 HTML 後，本技能對忠實度（設計令牌、風格、特效）進行評分，並驅動修正閉環，直到產出可交付。

## 環境需求

- 已安裝 [Node.js](https://nodejs.org/)
- 可執行 `npx`

## 安裝

### 快速安裝（推薦）

```bash
npx skills add zanwei/harness-design
```

### 安裝到指定智能體

```bash
# 僅安裝到 Cursor，全域、非互動
npx skills add zanwei/harness-design -a cursor -g -y

# 僅安裝到 Claude Code
npx skills add zanwei/harness-design -a claude-code -g -y
```

### 從本地克隆安裝

```bash
git clone https://github.com/zanwei/harness-design.git
cd harness-design
npx skills add . -y
```

僅安裝技能目錄：

```bash
npx skills add ./skills/harness-design -y
```

### 註冊為外掛市集（Claude Code）

```text
/plugin marketplace add zanwei/harness-design
```

隨後在 Browse UI 中安裝，或：

```text
/plugin install harness-design@harness-design
```

### 列出技能中繼資料

```bash
npx skills add zanwei/harness-design --list
```

## 包含技能

| 技能 | 說明 |
|------|------|
| **harness-design** | 三階段驗證、加權評分、修正計畫（見 [SKILL.md](skills/harness-design/SKILL.md)） |

參考：[評分細則](skills/harness-design/references/rubric.md) · [機械核對清單](skills/harness-design/references/verification-checks.md)

## 與 design-dna 的配合

```mermaid
flowchart LR
    A["Design DNA JSON<br/>階段 2 產出<br/><br/>不可變規格"]
    B["生成的 HTML<br/>階段 3 產出<br/><br/>智能體生成的設計"]
    C["Harness 報告<br/>等級 A–F · 修正計畫<br/><br/>可交付產出"]

    A --> B
    B -->|"Pass 1 — 機械核對"| C
    B -->|"Pass 2 — 感知審查"| C
    B -->|"Pass 3 — 特效審計"| C
    C -.->|"分數 < 90 → 修正迴圈"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) 階段 2 → DNA JSON
2. design-dna 階段 3 → HTML
3. **harness-design** → 驗證與迭代

**harness-design** 不修改 DNA JSON。

> [!TIP]
> **迭代修正。** 若首輪驗證未達到 A 級，harness 會自動生成優先順序排列的修正計畫並驅動修正迴圈 — 最多 3 輪迭代 — 然後建議接受現狀或重新生成。

## 相容性

遵循 [Agent Skills 規範](https://github.com/anthropics/skills)，可通過 `skills` CLI 安裝到 Cursor、Claude Code、Codex、GitHub Copilot 等主流智能體。

## 貢獻

若變更行為，請同步更新 `skills/harness-design/SKILL.md`、`skills/harness-design/references/`，並在 `.claude-plugin/marketplace.json` 中遞增 `metadata.version`。

## 授權

MIT
