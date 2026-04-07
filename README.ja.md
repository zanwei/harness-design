<h1 align="center">harness-design</h1>

<p align="center">
<a href="README.md">English</a> | <a href="README.zh-CN.md">中文</a> | 日本語 | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.zh-TW.md">繁體中文</a>
</p>

Claude Code / Cursor 向けマーケットプレイスプラグイン：**design-dna** フェーズ 3 の検証スキルです。Design DNA JSON とコンテンツから生成された HTML に対し、忠実度（トークン、スタイル、エフェクト）を採点し、修正ループを回して出荷可能な状態に仕上げます。

## 前提条件

- [Node.js](https://nodejs.org/) がインストールされていること
- `npx` を実行できること

## インストール

### クイックインストール（推奨）

```bash
npx skills add zanwei/harness-design
```

### 特定のエージェントにインストール

```bash
# Cursor のみ・グローバル・非対話
npx skills add zanwei/harness-design -a cursor -g -y

# Claude Code のみ
npx skills add zanwei/harness-design -a claude-code -g -y
```

### ローカルクローンからインストール

```bash
git clone https://github.com/zanwei/harness-design.git
cd harness-design
npx skills add . -y
```

**スキルフォルダのみ**：

```bash
npx skills add ./skills/harness-design -y
```

### プラグインマーケットプレイスに登録（Claude Code）

```text
/plugin marketplace add zanwei/harness-design
```

UI からインストールするか：

```text
/plugin install harness-design@harness-design
```

### メタデータの一覧

```bash
npx skills add zanwei/harness-design --list
```

## 利用可能なスキル

| スキル | 説明 |
|--------|------|
| **harness-design** | パス 1–3 の検証、加重スコア、DNA JSON 対照の修正計画（[SKILL.md](skills/harness-design/SKILL.md)） |

参照：[ルーブリック](skills/harness-design/references/rubric.md) · [検証チェックリスト](skills/harness-design/references/verification-checks.md)

## ワークフロー

```mermaid
flowchart LR
    A["Design DNA JSON<br/>フェーズ 2 出力<br/><br/>不変の仕様"]
    B["生成 HTML<br/>フェーズ 3 出力<br/><br/>エージェント生成デザイン"]
    C["ハーネスレポート<br/>グレード A–F · 修正計画<br/><br/>出荷可能な成果物"]

    A --> B
    B -->|"パス 1 — 機械的チェック"| C
    B -->|"パス 2 — 知覚レビュー"| C
    B -->|"パス 3 — エフェクト監査"| C
    C -.->|"スコア < 90 → 修正ループ"| B
```

1. [design-dna](https://github.com/zanwei/design-dna) フェーズ 2 → Design DNA JSON
2. design-dna フェーズ 3 → 生成 HTML
3. **harness-design** → 検証・採点・修正（合格または上限までループ）

ハーネスは DNA JSON を**変更しません**。

> [!TIP]
> **反復修正。** 初回検証でグレード A 未満の場合、ハーネスは優先度付きの修正計画を自動生成し、最大 3 回の修正ループを実行します。その後、現状承認または再生成を推奨します。

## 互換性

[Agent Skills 仕様](https://github.com/anthropics/skills) に準拠。`skills` CLI を通じて Cursor、Claude Code、Codex、GitHub Copilot などのエージェントにインストール可能です。

## コントリビューション

挙動を変える場合は `skills/harness-design/SKILL.md`、`skills/harness-design/references/` を更新し、`.claude-plugin/marketplace.json` の `metadata.version` を上げてください。

## ライセンス

MIT
