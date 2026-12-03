<p align="center">
  <img src="../../assets/hero.png" alt="Codex PPT Prompt - 工程技術簡報敘事結構、版面密度與講稿規範 Skill" width="100%" />
</p>

<p align="center">
  <strong>語言：</strong>
  <a href="../../README.md">English</a> |
  <a href="README.md">繁體中文</a>
</p>

<p align="center">
  <a href="../../SKILL.md"><img src="https://img.shields.io/badge/skill-codex--ppt--prompt-E07856?style=flat" alt="Skill codex-ppt-prompt" /></a>
  <img src="https://img.shields.io/badge/dependencies-zero-2ea44f" alt="零依賴" />
  <img src="https://img.shields.io/badge/format-Markdown%20Skill-181717" alt="Markdown Skill" />
</p>

<p align="center">
  <a href="https://github.com/ncusspm25/codex_ppt_skill"><img src="https://img.shields.io/github/stars/ncusspm25/codex_ppt_skill?style=flat" alt="GitHub stars" /></a>
  <a href="https://github.com/ncusspm25/codex_ppt_skill/forks"><img src="https://img.shields.io/github/forks/ncusspm25/codex_ppt_skill?style=flat" alt="GitHub forks" /></a>
  <a href="https://github.com/ncusspm25/codex_ppt_skill/issues"><img src="https://img.shields.io/github/issues/ncusspm25/codex_ppt_skill?style=flat" alt="GitHub issues" /></a>
  <a href="https://github.com/ncusspm25/codex_ppt_skill/commits/main"><img src="https://img.shields.io/github/last-commit/ncusspm25/codex_ppt_skill?style=flat" alt="Last commit" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/-Codex-10A37F" alt="Codex" />
  <img src="https://img.shields.io/badge/-Claude%20Code-D97757" alt="Claude Code" />
  <img src="https://img.shields.io/badge/-Antigravity-4285F4" alt="Antigravity" />
  <img src="https://img.shields.io/badge/-.pptx%20%26%20Outlines-D24726" alt="PPTX 與大綱" />
</p>

> [!WARNING]
> **內容與敘事規則集，可與 `.pptx` 排版 Skill 搭配使用。** 請僅從 [github.com/ncusspm25/codex_ppt_skill](https://github.com/ncusspm25/codex_ppt_skill) 安裝。本技能負責控管簡報敘事邏輯、視覺密度與工程師口吻講稿；所有量化數據仍須嚴格對應專案實測證據，不得憑空編造。

## 快速導覽

<div align="center">

<table aria-label="Codex PPT Prompt 快速連結">
<tr>
<td width="33%" align="center">
  <a href="#安裝指南">
    <img src="../../assets/icons/install.svg" height="42" alt="安裝指南" /><br />
    <strong>安裝指南</strong>
  </a><br />
  <sub>純 Markdown · 零依賴</sub>
</td>
<td width="33%" align="center">
  <a href="../../SKILL.md">
    <img src="../../assets/icons/architecture.svg" height="42" alt="簡報規則" /><br />
    <strong>簡報規範細節</strong>
  </a><br />
  <sub>五段敘事 · 嚴格字數上限</sub>
</td>
<td width="33%" align="center">
  <a href="../../README.md">
    <img src="../../assets/icons/docs.svg" height="42" alt="English README" /><br />
    <strong>English README</strong>
  </a><br />
  <sub>Full English documentation</sub>
</td>
</tr>
</table>

</div>

<sub>**零外部套件依賴。** 純 Markdown Agent Skill（`codex-ppt-prompt`），內含 `agents/openai.yaml` 與原始 Prompt 來源檔（`references/prompt-source.md`）。</sub>

<p align="center"><a href="#安裝指南">直接跳至安裝 ↓</a></p>

# Codex PPT Prompt

**讓 AI 代理產出結構俐落、圖表優先且附帶實戰講稿的工程簡報。**

`codex-ppt-prompt` 封裝了一套以工程技術審查與 McKinsey / Apple 清晰度為目標的簡報內容規則。若環境中另有提供版型素材或 `.pptx` 模板的 Skill，兩者可並用：由版型 Skill 負責視覺皮膚，由本 Skill 把關每頁單一訊息、版面留白與工程師口吻講稿。

```text
Problem -> Analysis -> Insight -> Solution -> Conclusion（每頁單一重點 · 圖表勝於長文）
```

> 一頁只講一件事；用系統架構與對照圖取代文字牆；數據必須回扣真實報告或腳本。

| 規範面向 | 硬性限制 | 目的 |
| --- | --- | --- |
| 敘事主軸 | `Problem -> Analysis -> Insight -> Solution -> Conclusion` | 適配約 10 分鐘的技術簡報與設計審查節奏 |
| 標題與主旨 | 標題不超過 **10 個字（words）**；每頁僅 **1 個核心訊息** | 讓工程聽眾一眼抓到該頁結論 |
| 密度上限 | 每頁最多 **5 點**、每點 **&lt; 12 字（words）**、禁大段文字 | 防止簡報擠滿長段落與元件重疊 |
| 講者備忘稿 | 每頁必附約 **80–120 字（words）**講稿 | 以真實工程師口吻自然串接上下文，而非照念條列 |
| 視覺配色 | 最多 **2–3 個主色**；優先系統圖、資料流、狀態機與前後對比表 | 用結構視覺取代純條列投影片 |

## 安裝指南

> [!IMPORTANT]
> 適用於 Codex、Claude Code、Antigravity、Cursor 等任何支援 Agent Skills 的工具，不需額外安裝套件。

**Windows PowerShell：**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills" | Out-Null
git clone https://github.com/ncusspm25/codex_ppt_skill.git "$HOME\.agents\skills\codex-ppt-prompt"
```

**macOS / Linux：**

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/ncusspm25/codex_ppt_skill.git "$HOME/.agents/skills/codex-ppt-prompt"
```

若要僅供 Codex 或單一專案使用，也可放至 `~/.codex/skills/codex-ppt-prompt/` 或專案內的 `.agents/skills/codex-ppt-prompt/`。

## 使用方式與輸出格式

在對話中呼叫 `$codex-ppt-prompt`：

```text
使用 $codex-ppt-prompt 產出一份技術審查簡報，強調系統架構圖、精簡故事線與工程師口吻講稿。
```

- **文字大綱模式**：每頁依序輸出 `1. Title`、`2. Key Message`、`3. Bullet Points`、`4. Suggested Visual`、`5. Speaker Notes`。
- **實體 `.pptx` 模式**：保持排版可編輯、邊界乾淨無重疊、整份簡報視覺平衡，並完整遵守講稿與字數規範。

原始 Prompt 規範原文備存於 [references/prompt-source.md](../../references/prompt-source.md)。
