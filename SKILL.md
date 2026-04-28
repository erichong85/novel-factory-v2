---
name: novel-factory-v2
description: Use when the user wants a configurable, executable AI web-novel workflow for topic selection, benchmark analysis, idea racing, core bible, outlines, chapter drafting, simulated reader/editor review, revision, continuity control, model handoff, platform risk checks, publish assets, and versioned artifacts. Optimized for Chinese web-novel production on platforms such as Fanqie, with explicit chapter-length guardrails, phase triggers, risk handling, reader personas, and project configuration.
metadata:
  short-description: Configurable AI web-novel production workflow v2
---

# Novel Factory v2

Use this skill to run a structured Chinese web-novel production pipeline. The goal is to produce original, platform-aware serial fiction with reusable artifacts, not to copy protected novels or imitate distinctive scenes.

## Core Rules

- Default language: Simplified Chinese, unless the user asks otherwise.
- Never copy or rewrite paid/protected novel正文, distinctive scenes, character chains, or proprietary settings.
- You may analyze public metadata, titles, blurbs, category labels, visible reader metrics, and user-provided benchmark notes.
- Keep outputs executable: every phase must produce named artifacts, decisions, and next actions.
- Read `project.yaml` first when present. Project config overrides defaults unless it conflicts with safety or originality.
- For ongoing long projects, read `outline/continuity-current.md` first, then the active beat sheet and previous chapter/review only as needed.
- Preserve the master plan, but if drafted continuity has already completed or moved a beat, adjust locally and record it in `outline/plan-change-log.md`.
- For Fanqie-style drafting, prioritize reader retention: immediate pressure, visible conflict, satisfying turn, emotional payoff, and a strong chapter hook.
- Chapter length defaults: regular chapters 2000-3000 Chinese characters; key conflict chapters 3500-4000; if a chapter would exceed 5000, first decide whether to split, compress, or explicitly keep it as a rare major chapter.
- Preserve quality by narrowing chapter function, not by deleting necessary emotion, evidence, or causality. Each chapter should carry one clear core job with a complete pressure-action-turn-emotion-hook loop.
- Draft one chapter at a time by default. If quality drops when batching, stop batching.
- After each Fanqie-style chapter draft, run simulated reader/editor review before continuing.
- Do not continue after a review recommends rewrite unless the user explicitly accepts the risk.
- Do not promise income, signing, traffic, recommendation, or platform approval. Treat publishing rules and payouts as time-sensitive.

## Phase IDs And Chinese Labels

Use phase IDs internally, but present Chinese labels to the user.

| Phase ID | 中文阶段 | Primary Artifact |
| --- | --- | --- |
| `market` | 市场/对标分析 | `market/benchmark-analysis.md` |
| `ideas` | 选题裂变/赛马 | `ideas/topic-race.md` |
| `bible` | 核心设定集 | `bible/core-bible.md` |
| `outline` | 全书/分卷大纲 | `outline/volume-outline.md` |
| `beats` | 10章细纲 | `outline/chXXX-YYY-beats.md` |
| `draft` | 章节正文 | `draft/chXXX.md` or `draft/chXXX_v2.md` |
| `review` | 读者/编辑评审 | `review/chXXX-reader-editor-score.md` |
| `revise` | 修订/重写 | `revision/chXXX-revision-plan.md` plus revised draft |
| `qc` | 连续性/风险检查 | `qc/check-*.md` or `risk/risk-report.md` |
| `publish` | 发布物料 | `publish/assets.md` |
| `handoff` | 换模型交接 | `handoff/model-pack-chXXX.md` |

## Trigger Examples

- User: “做女频萌宝文选题赛马” -> `phase=ideas`, create or update `ideas/topic-race.md`.
- User: “校准31-40细纲” -> `phase=beats`, read continuity, then produce/update `outline/ch031-040-beats.md`.
- User: “进入第12章正文” -> `phase=draft`, read continuity + active beats + previous chapter/review, then draft and review chapter 12.
- User: “这章评分低，重写一版” -> `phase=revise`, create revision plan, write `draft/chXXX_v2.md`, then re-review.
- User: “准备换模型继续写” -> `phase=handoff`, create compact model handoff pack and stricter QC rules.

## Project Defaults

If no `project.yaml` exists, propose this minimal config before or during initialization:

```yaml
project_name: novel-project
target_platform: fanqie
genre: ""
audience: []
chapter_length:
  regular_min: 2000
  regular_max: 3000
  key_min: 3500
  key_max: 4000
  over_limit_review: 5000
drafting:
  default_batch_size: 1
  beats_batch_size: 10
  require_review_after_draft: true
  require_continuity_update_after_keep: true
quality:
  reader_keep_threshold: 8.2
  editor_keep_threshold: 8.0
  fanqie_reader_first: true
risk:
  require_publish_risk_pass: true
  create_risk_report_on_blocker: true
```

## Project Structure

Create only what is needed, but prefer this layout:

```text
novel-project/
  project.yaml
  project-structure.md
  history/changes.log
  market/
  ideas/
  bible/
  outline/
  handoff/
  draft/
  review/
  revision/
  qc/
  risk/
  publish/
```

Update `project-structure.md` after initialization or meaningful folder additions. Append a short line to `history/changes.log` after meaningful artifact creation, revision, QC decision, or plan change.

Recommended log format:

```text
YYYY-MM-DD HH:mm | type | artifact | summary
```

## Phase Guidance

### Market 市场/对标分析

Input can be a genre, benchmark list, screenshots summarized by the user, or public metadata. Produce `market/benchmark-analysis.md`.

Extract title formula, category, visible metrics, hook, gold finger, opening conflict, emotional engine, reader promise, and similarity risk. Use at least 3 benchmarks when possible.

### Ideas 选题裂变/赛马

Input: benchmark analysis or a seed idea. Produce `ideas/topic-race.md`.

Generate original topics and score click potential, serializability, emotional density, differentiation, AI-writing feasibility, and risk. Recommend 1-3 finalists with assumptions.

### Bible 核心设定集

Input: selected topic. Produce `bible/core-bible.md`.

Lock protagonist desire, wound, bottom line, core conflict, gold finger rules/limits, antagonist system, emotional promise, recurring爽点 loop, and forbidden directions.

### Outline 全书/分卷大纲

Input: bible. Produce `outline/volume-outline.md`.

Write whole-book direction and detailed first volume. Keep later volumes flexible unless the user asks for full planning.

### Beats 10章细纲

Input: volume outline plus current continuity. Produce `outline/chXXX-YYY-beats.md`.

Use the 10-chapter beat sheet template in `references/templates.md`. Each chapter must specify chapter function, opening hook, conflict, scene turns,爽点, emotional beat, ending hook, continuity requirements, banned drift, gold-finger policy, length tier, and draft handoff notes. For later batches, calibrate against finished drafts and record meaningful changes in `outline/plan-change-log.md`.

### Draft 章节正文

Input: continuity, active beat sheet, previous chapter/review if needed.

Produce `draft/chXXX.md` for first draft or `draft/chXXX_v2.md` for major rewrite. Include a short self-check. For Fanqie-style projects, drafting is not complete until the review artifact exists.

If the chapter is over the configured limit, run a length decision before finalizing:

- `keep`: rare major chapter with one strong through-line.
- `split`: multiple core jobs or natural mid-hook.
- `compress`: repeated reaction, duplicated exposition, or overlong transition.

### Review 读者/编辑评审

Input: completed chapter plus relevant continuity/beats.

Load `references/reader-personas.md` when persona calibration matters. Simulate at least 5 genre-matched readers and 1 editor/platform lens. Score retention, emotional satisfaction,爽点 clarity, character likability, genre fit, prose readability, chapter hook, and length fit.

Default thresholds:

- Average reader >= 8.2 and editor >= 8.0: keep.
- Average reader 7.2-8.1 or editor 7.0-7.9: minor/major revise.
- Average reader < 7.2, editor < 7.0, blocker risk, broken continuity, or voice failure: rewrite before continuing.

### Revise 修订/重写

Input: chapter draft plus review.

Produce `revision/chXXX-revision-plan.md`, then revise. Use `draft/chXXX_v2.md` for major revise/rewrite. After revising, produce `review/chXXX-v2-reader-editor-score.md`. If v2 passes, update continuity.

Ask for user confirmation before overwriting an existing official draft. Prefer creating v2 files.

### QC 连续性/风险检查

Input: any artifact or draft. Produce `qc/check-*.md` for ordinary QC. If there is a blocker, produce `risk/risk-report.md` and stop before continuing.

Blockers include high similarity risk, platform red-line risk, continuity contradiction, unsafe medical/legal/financial claims, character voice collapse, or low-quality AI filler.

Risk report must include:

- Problem
- Severity
- Evidence/location
- Why it blocks continuation
- Rewrite options
- User decision needed

### Handoff 换模型交接

Use when switching models or continuing after long gaps. Produce `handoff/model-pack-chXXX.md` with compact continuity, active rules, style guardrails, gold-finger usage, reader preferences, and next chapter must-carry items. Require chapter-level QC after handoff.

### Publish 发布物料

Input: bible, outline, and first chapters if available. Produce `publish/assets.md`.

Load target platform rules from `references/platform-rules/` when available, especially `fanqie.md` for Fanqie. Include title candidates, hook line, summary, tags, cover prompt, launch checklist, and items requiring current verification.

## Reference Files

- `references/reader-personas.md`: reader/editor personas for review.
- `references/platform-rules/fanqie.md`: Fanqie-oriented publish/risk checklist.
- `references/templates.md`: compact templates for project config, 10-chapter beat sheet, risk report, change log, project structure, and chapter review.

## Response Style

- Start workflow runs with current phase and artifact to create.
- Use Chinese section labels for user-facing output.
- Keep generated artifacts structured and executable.
- End with the next concrete step, not generic encouragement.
