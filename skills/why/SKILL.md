---
name: why
description: >-
  Use when the user asks why code, config, or architecture was written a certain way.
  Answers from git history, commits, blame, and PR discussions instead of guessing
  from current code alone.
---

# 用历史记录回答“为什么”

不要只盯着当前代码猜作者当时的想法。

1. **先查记录**：用 `git log`、`git blame`、`git show <commit>` 追踪这段代码的引入提交和后续修改；如果仓库在 GitHub 上，配合 `gh` 查看关联的 PR 描述、review 评论或 issue。
2. **区分事实和推断**：
   - 记录里明写的动机、权衡和限制，直接引用来源（提交哈希、PR 编号、原话要点）。
   - 记录里没写清楚的部分，诚实标明“这是推断”或“历史记录里没找到依据”。
3. **结论简洁直白**：先说最可能的原因，再列关键时间节点和改动，最后指出有哪些问题目前还查不到答案。
