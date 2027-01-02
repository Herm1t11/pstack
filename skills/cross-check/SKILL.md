---
name: cross-check
description: >-
  Use when reviewing an important or contested diff, comparing design options,
  or asking for a second opinion via independent subagents. Keeps only findings
  backed by concrete evidence.
---

# 独立挑刺与多方案对比

适用于改动风险较高、方案拿不准，或用户明确想听第二意见的时候。

1. **开干净上下文的子代理**：用 `invoke_subagent` 派出独立的审查者或方案对比者；不要把主对话里已经倾向某个结论的长篇铺垫原封不动塞进去，只给目标、改动范围和文件路径。
2. **找不同角度**：
   - 审查 diff（挑刺）：要求对方专找真实 bug、边界遗漏、并发/状态风险和多余复杂度。
   - 对比方案（赛马）：给出同一个需求，让不同子代理各自出最小可行方案，再横向比对改动量、风险和可维护性。
3. **只留能证实的问题**：子代理报上来的问题，先回到真实代码或运行测试去核实；空泛的“建议加强错误处理”直接丢掉，只保留有证据的问题。
4. **汇总给用户**：用大白话列出“真问题 + 证据”“值得采用的建议”“没采纳的噪音及原因”。
