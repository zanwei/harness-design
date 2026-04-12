<h1 align="center">harness-design</h1>

<p align="center">
<a href="README.md">English</a> | <a href="README.zh-CN.md">中文</a> | <a href="README.ja.md">日本語</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | 繁體中文
</p>

Claude Code / Cursor 外掛市集技能：**design-dna** 第三階段驗證技能，具**以瀏覽器為基礎的視覺驗證**。在智慧體依 Design DNA JSON 與內容產出 HTML 後，本技能會透過主控台／網路檢查收集頁面資源、與參考網站逐段截圖比對、取樣動畫影格，並驅動修正閉環，直到產出達可交付標準。

## 環境需求

- 已安裝 [Node.js](https://nodejs.org/)
- 可執行 `npx` 指令

### 選用（完整驗證）

- [Playwright](https://playwright.dev/) — `web-shader-extractor` 用於資源蒐集
- 瀏覽器 MCP 工具 — Playwright 無法使用時的備援

### 輔助技能（建議）

下列技能為深度動效驗證提供領域能力：

```bash
npx skills add https://github.com/lixiaolin94/skills --skill web-shader-extractor
npx skills add https://github.com/greensock/gsap-skills --skill gsap-scrolltrigger
npx skills add https://github.com/sickn33/antigravity-awesome-skills --skill 3d-web-experience
```

## 安裝

### 快速安裝（建議）

```bash
npx skills add zanwei/harness-design
```

### 安裝到指定智慧體

```bash
# 僅 Cursor，全域、非互動
npx skills add zanwei/harness-design -a cursor -g -y

# 僅 Claude Code
npx skills add zanwei/harness-design -a claude-code -g -y
```

### 從本機複製安裝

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

隨後在外掛市集介面安裝，或：

```text
/plugin install harness-design@harness-design
```

### 列出技能中繼資料

```bash
npx skills add zanwei/harness-design --list
```

## 可用技能

| 技能 | 說明 |
|------|------|
| **harness-design** | 五輪以瀏覽器為基礎的驗證、加權評分、截圖證據、相對 DNA JSON 與參考 URL 的修正計畫（見 [SKILL.md](skills/harness-design/SKILL.md)） |

參考：[評分細則](skills/harness-design/references/rubric.md) · [驗證檢查項](skills/harness-design/references/verification-checks.md) · [瀏覽器驗證](skills/harness-design/references/browser-verification.md)

## 工作流程

```mermaid
flowchart LR
    A["Design DNA JSON<br/>階段 2 產出<br/><br/>不可變規格"]
    B["產生的 HTML<br/>階段 3 產出<br/><br/>智慧體產出設計"]
    R["參考 URL<br/>原始網站<br/><br/>視覺真值"]
    C["Harness 報告<br/>等級 A–F · 截圖<br/><br/>可交付產出"]

    A --> B
    R --> C
    B -->|"Pass 0 — 資源稽核"| C
    B -->|"Pass 1 — 機械核對"| C
    B -->|"Pass 2 — 視覺對比"| C
    B -->|"Pass 3 — 感知審查"| C
    B -->|"Pass 4 — 動效稽核"| C
    C -.->|"分數 < 90 → 修正循環"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) 階段 2 → Design DNA JSON（來自參考 URL）
2. design-dna 階段 3 → 產生的 HTML
3. **harness-design** → 對照 DNA JSON 與參考 URL 驗證、評分、修正（循環直至通過或達到反覆上限）

本 harness **不會**修改 DNA JSON。

### 五輪驗證

| Pass | 名稱 | 方法 |
|------|------|------|
| **0** | 資源稽核 | 透過 Playwright 或瀏覽器 MCP 從兩個頁面蒐集網路請求、主控台訊息、canvas 資訊 |
| **1** | 機械核對 | 在 DNA JSON 令牌比對基礎上，結合瀏覽器實際渲染值（getComputedStyle） |
| **2** | 視覺對比 | 產生頁與參考頁逐段截圖比對 |
| **3** | 感知審查 | 以截圖證據為基礎的定性風格評估 |
| **4** | 動效稽核 | 動畫影格取樣、捲動觸發驗證、3D／Shader 深度檢查、CPU 剖析 |

### 評分維度

| 維度 | 權重 |
|------|------|
| design_system（代碼） | 25% |
| design_style（感知） | 20% |
| visual_effects（渲染） | 20% |
| resource_integrity | 10% |
| visual_alignment | 25% |

### 輔助技能整合

| 動效類型 | 輔助技能 | 作用 |
|----------|----------|------|
| WebGL / Canvas / Shader | `web-shader-extractor` | 資源蒐集指令碼 + Shader 參數擷取 |
| GSAP ScrollTrigger | `gsap-scrolltrigger` | 捲動位置與觸發點驗證 |
| Three.js / R3F / 3D | `3d-web-experience` | 三維渲染驗證與引擎分析 |

> [!TIP]
> **反覆修正。** 若首輪驗證未達 A 級，harness 會自動產生含截圖證據的優先順序修正計畫並驅動修正循環 — 最多 3 輪 — 再建議維持現狀或重新產生。

## 相容性

遵循 [Agent Skills 規範](https://github.com/anthropics/skills)，可透過 `skills` CLI 安裝到 Cursor、Claude Code、Codex、GitHub Copilot 等智慧體。

## 貢獻

若變更行為，請同步更新 `skills/harness-design/SKILL.md`、`skills/harness-design/references/`，並在 `.claude-plugin/marketplace.json` 中遞增 `metadata.version`。

## 授權

MIT
