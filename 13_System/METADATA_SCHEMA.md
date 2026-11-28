---
type: metadata-schema
ownership: ai-maintained
created: 2026-11-28
updated: 2026-11-28
tags: [system, metadata]
---

# YAML 元数据规范

推荐最小字段：

```yaml
---
type: project
ownership: ai-maintained
created: 2026-11-28
updated: 2026-11-28
status: active
tags:
  - project
---
```

## 字段
- `type`：文档类型，如 `profile`、`project`、`technology`、`timeline`、`source-note`、`template`。
- `ownership`：`user-authored`（本人原文）、`ai-maintained`（AI 整理/维护）、`collaborative`（本人和 AI 共同维护）。
- `created`、`updated`：ISO 日期。迁移时保留已知原始日期；未知不编造。
- `status`：简洁状态，如 `active`、`historical-plan`、`awaiting-user-update`、`unverified`。
- `tags`：少量稳定主题词。

## 来源标签
正文中可按段落/条目使用 `Verified`、`Self-reported`、`Observed`、`Inferred`、`Unconfirmed`。旧文中的 `[FACT]`、`[OBSERVATION]`、`[INFERENCE]`、`[UNCONFIRMED]`、`[OUTDATED]` 在本迁移期保留，避免丢失语义。DeepSeek 摘要另标 `Second-hand report`，不与原始本人表达等同。
