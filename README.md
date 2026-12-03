<p align="center">
  <img src="assets/hero.png" alt="Codex PPT Prompt - Engineering slide storytelling, density caps, and speaker notes skill" width="100%" />
</p>

<p align="center">
  <strong>Language:</strong>
  <a href="README.md">English</a> |
  <a href="docs/zh-TW/README.md">繁體中文</a>
</p>

<p align="center">
  <a href="SKILL.md"><img src="https://img.shields.io/badge/skill-codex--ppt--prompt-E07856?style=flat" alt="Skill codex-ppt-prompt" /></a>
  <img src="https://img.shields.io/badge/dependencies-zero-2ea44f" alt="Zero dependencies" />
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
  <img src="https://img.shields.io/badge/-.pptx%20%26%20Outlines-D24726" alt="PPTX and Outlines" />
</p>

> [!WARNING]
> **Content & storytelling rule set — pairs with your `.pptx` layout skill.** Install `codex-ppt-prompt` only from [github.com/ncusspm25/codex_ppt_skill](https://github.com/ncusspm25/codex_ppt_skill). This skill enforces slide logic, density budgets, engineer-facing visuals, and speaker-note quality; quantitative claims must still come strictly from your actual repository evidence, scripts, or reports.

## Quick Links

<div align="center">

<table aria-label="Codex PPT Prompt primary links">
<tr>
<td width="33%" align="center">
  <a href="#install-codex-ppt-prompt">
    <img src="assets/icons/install.svg" height="42" alt="Install Codex PPT Prompt" /><br />
    <strong>Install Guide</strong>
  </a><br />
  <sub>Pure Markdown · Zero deps</sub>
</td>
<td width="33%" align="center">
  <a href="SKILL.md">
    <img src="assets/icons/architecture.svg" height="42" alt="Deck Rules and Arc" /><br />
    <strong>Deck Rules &amp; Arc</strong>
  </a><br />
  <sub>5-stage flow · Strict caps</sub>
</td>
<td width="33%" align="center">
  <a href="docs/zh-TW/README.md">
    <img src="assets/icons/docs.svg" height="42" alt="Traditional Chinese Docs" /><br />
    <strong>繁體中文說明</strong>
  </a><br />
  <sub>安裝步驟 · 簡報密度規範 · 講稿規則</sub>
</td>
</tr>
</table>

</div>

<sub>**Zero runtime dependencies.** Pure Markdown Agent Skill (`codex-ppt-prompt`) with `agents/openai.yaml` metadata and original reference prompt (`references/prompt-source.md`).</sub>

<p align="center"><a href="#install-codex-ppt-prompt">Jump to install ↓</a></p>

# Codex PPT Prompt

**Turn dense technical work into crisp, engineer-ready slide decks with real speaker notes.**

`codex-ppt-prompt` applies a disciplined presentation rule set (McKinsey / Apple clarity tuned for engineering reviews) whenever an AI agent creates or revises slide outlines or `.pptx` files. It pairs cleanly with layout/template skills: the template skill handles theme assets, while this skill governs narrative flow, visual hierarchy, density caps, and presenter notes.

```text
Problem -> Analysis -> Insight -> Solution -> Conclusion  (1 message / slide · diagrams > bullets)
```

> One message per slide. Visuals over bullet walls. Quantitative claims tied to real artifacts.

| Rule Domain | Constraint | Purpose |
| --- | --- | --- |
| Story arc | `Problem -> Analysis -> Insight -> Solution -> Conclusion` | Logical flow tailored for ~10-minute engineering talks |
| Headlines & message | Max **10 words** per headline; **1 key message** per slide | Immediate scannability during technical reviews |
| Density budget | Max **5 bullets** per slide; **&lt; 12 words** per bullet; zero paragraphs | Prevents text-heavy walls and overlapping boxes |
| Speaker notes | Required on every slide (**~80–120 words**) | Natural engineer-to-engineer narration with slide-to-slide continuity |
| Visual palette | Max **2–3 primary colors**; diagrams, state machines, before/after tables | Replaces bullet-only slides with concrete architecture views |

## Install Codex PPT Prompt

> [!IMPORTANT]
> Works with any Agent Skills-compatible host (Codex, Claude Code, Antigravity, Cursor). No Python packages, Node modules, or external tools required by this skill itself.

### Clone into your skills directory

**macOS / Linux:**

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/ncusspm25/codex_ppt_skill.git "$HOME/.agents/skills/codex-ppt-prompt"
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills" | Out-Null
git clone https://github.com/ncusspm25/codex_ppt_skill.git "$HOME\.agents\skills\codex-ppt-prompt"
```

<details>
<summary><strong>Codex-specific or single-project install paths</strong></summary>

- **Codex global:** `~/.codex/skills/codex-ppt-prompt/`
- **Claude Code global:** `~/.claude/skills/codex-ppt-prompt/`
- **Single repository:** `.agents/skills/codex-ppt-prompt/` inside that repo

Restart your agent client after copying if the skill does not appear immediately.

</details>

## Start Using Codex PPT Prompt

Invoke `$codex-ppt-prompt` for slide outlines or `.pptx` generation:

```text
Use $codex-ppt-prompt to create a technical slide deck with strong visuals, concise story flow, and speaker notes.
```

You can also combine it with an existing `.pptx` layout/template skill so that the template skill supplies slide themes while `codex-ppt-prompt` controls slide logic, note length, and engineering visuals.

### Output Contracts

<details>
<summary><strong>Slide-outline text mode vs. editable .pptx mode</strong></summary>

- **When generating slide-outline text**, each slide follows a strict 5-part structure:
  1. `Title`
  2. `Key Message`
  3. `Bullet Points`
  4. `Suggested Visual`
  5. `Speaker Notes`
- **When generating an actual `.pptx` file**, the output preserves editable shapes/text, clean margins, zero overlapping elements, balanced whitespace, and all narrative/note/density rules above.

</details>

## Engineering Mode Priorities

- Prefer **system diagrams, data flows, state machines, architecture partitions, and before-vs-after comparisons**.
- Present **problem definition, root cause, solution, and validation** where supported by evidence.
- Tie every quantitative claim explicitly to repository scripts, benchmarks, or test reports — never fabricate metrics or generic filler.

## What's Inside

```text
codex_ppt_skill/
|-- assets/
|   |-- hero.png                          # Repository hero banner
|   |-- icons/                            # Quick-link SVG icons
|-- SKILL.md                              # Core presentation workflow & rule set
|-- agents/openai.yaml                    # Codex display metadata & default prompt
|-- references/prompt-source.md           # Original saved presentation prompt source
|-- docs/zh-TW/README.md                  # Traditional Chinese README
```
