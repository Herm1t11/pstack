---
name: bug-fix
description: >-
  Use when debugging or fixing a bug, regression, flake, or unexpected behavior.
  Guides the agent to reproduce first, trace the root cause, make the smallest fix,
  and verify before/after with real runtime output.
---

# 先复现，再修根因

1. **先复现**：用真实的启动命令、请求、测试或浏览器操作稳定触发问题，记录修前的具体报错或现象。复现不出来就先别乱改代码。
2. **定位第一处出错的地方**：顺着调用链和数据流往回追，找到最早状态变错的地方，而不是在最后报错的地方加判空遮丑。
3. **写最小修复**：只修根因，尽量顺手补一条能抓到这个问题的最小行为测试（如果本地测试成本低）。
4. **两次同思路失败就换思路**：如果基于同一个假设改了两次还是挂在同一个地方，停下来把假设写出来，直接跑实验验证它到底是不是错的。
5. **用真实结果验收**：重跑第 1 步的复现步骤确认问题消失，再跑相关检查确认没把别处改坏。汇报时把“原因、改动、修前/修后证据”说清楚。
