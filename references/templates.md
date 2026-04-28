# Novel Factory v2 Templates

## project.yaml

```yaml
project_name: novel-project
target_platform: fanqie
genre: ""
audience:
  - ""
benchmark_preferences: []
personal_red_lines: []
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

## history/changes.log

```text
YYYY-MM-DD HH:mm | create | outline/ch011-020-beats.md | calibrated beats after ch001-010 drafts
YYYY-MM-DD HH:mm | draft | draft/ch011.md | drafted chapter 11 and created review
YYYY-MM-DD HH:mm | revise | draft/ch011_v2.md | rewrote after review, v2 marked official
YYYY-MM-DD HH:mm | qc | qc/check-ch011-020.md | length and continuity audit
```

## project-structure.md

```markdown
# Project Structure

- `project.yaml`: project defaults and preferences.
- `market/`: benchmark analysis.
- `ideas/`: topic race.
- `bible/`: core setting.
- `outline/`: volume outline, beat sheets, continuity, plan changes.
- `draft/`: chapter drafts.
- `review/`: reader/editor scoring.
- `revision/`: revision plans.
- `qc/`: continuity and quality checks.
- `risk/`: blocker reports.
- `publish/`: title, intro, tags, cover prompt, launch checklist.
```

## 10-Chapter Beat Sheet

Use this exact structure for `outline/chXXX-YYY-beats.md` so different models produce consistent outlines.

```markdown
# 第XXX-YYY章细纲

## 批次目标

- 阶段定位：
- 本批核心读者承诺：
- 主线推进：
- 情绪推进：
- 经营/资源推进：
- 反派压力：
- 本批结尾应到达：

## 校准依据

- 已成稿最新事实：
- 与全书/分卷大纲的关系：
- 本批允许调整：
- 本批禁止偏离：

## 字数与章法护栏

- 常规章：2000-3000字。
- 重点冲突章：3500-4000字。
- 超过5000字：必须先判断拆章/压缩/保留为少数重大章。
- 每章只承担一个清晰核心功能；不要用扩写代替质量。

## 金手指/能力控制

- 本批允许触发：
- 本批禁止触发：
- 若触发，代价：
- 不可直接给出的答案：

## 本批连续性检查

- 证据链：
- 人物关系：
- 资源状态：
- 反派状态：
- 待回收伏笔：

## 第XXX章《标题》

- 章节功能：
- 长度档位：常规章 | 重点冲突章 | 少数重大章
- 开场钩子：
- 场景配置：
- 主要冲突：
- 场景转折：
  1. 
  2. 
  3. 
- 爽点/痛点：
- 情绪点：
- 生活/资源落点：
- 结尾钩子：
- 连续性要求：
- 金手指策略：
- 禁止写偏：
- 正文交接提示：

## 第YYY章《标题》

同上，逐章填写。

## 批次风险检查

- 节奏风险：
- 字数风险：
- 相似/套路风险：
- 平台风险：
- 连续性风险：
- 角色漂移风险：

## 下一步

- 进入第XXX章正文前优先读取：
  1. `outline/continuity-current.md`
  2. 本细纲
  3. 上一章正文/评审
- 第XXX章正文重点：
```

### Per-Chapter Field Rules

- `章节功能`: One sentence only. It defines the chapter's single core job.
- `长度档位`: Must be chosen before drafting.
- `场景转折`: 3-5 beats, not full prose.
- `正文交接提示`: Tell the drafting model what to preserve, what to avoid, and where the hook points.
- If one chapter has two unrelated core jobs, split or resequence in the beat sheet.

## risk/risk-report.md

```markdown
# Risk Report

## Severity

blocker | high | medium | low

## Problem

What was detected.

## Evidence

Artifact and location.

## Why It Blocks Continuation

Why continuing would damage quality, continuity, safety, originality, or platform fit.

## Options

1. Rewrite direction A.
2. Rewrite direction B.
3. Ask user for missing source/preference.

## User Decision Needed

What the user must confirm before continuing.
```

## Chapter Review

```markdown
# 第XXX章 读者/编辑模拟评审

评审对象：`draft/chXXX.md`

## 结论

- 决策：keep | minor revise | major revise | rewrite
- 读者均分：
- 编辑分：
- 字数判断：fit | compress | split | rare major chapter

## Persona Scores

| 读者画像 | 分数 | 喜欢点 | 可能不满 |
| --- | ---: | --- | --- |

## Editor Lens

- 留存：
- 爽点：
- 情绪：
- 连续性：
- 平台适配：
- 风险：

## 修改处方

3-7 concrete tasks if revise/rewrite.
```
