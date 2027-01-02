---
name: verify-change
description: >-
  Use before declaring a code or config change done, or when the user asks to
  verify a feature end to end or create a reusable verification runbook for a repo.
  Enforces real runtime evidence instead of "it compiles".
---

# 真实运行验收

不要把“编译通过”“语法没报错”或“看起来没问题”当成完成。

1. **走真实用户路径**：优先用项目自带的启动命令、CLI、接口请求或浏览器去实际操作一次，别只测内部函数或 mock。
2. **看结果也看副作用**：除了看返回码或界面显示，还要确认落盘的文件、数据库记录、进程状态等副作用符合预期。
3. **先验证“安全模式”真的安全**：使用 `--dry-run`、测试模式时，实际观察它有没有真的跳过网络请求、写入或副作用，别光信参数名字。
4. **做完要清理，但留住证据**：停掉测试启动的临时进程、删掉临时脏数据，保留输出日志或截图等证据路径。
5. **如果需要反复验证该项目**：把“怎么启动、怎么判断就绪、怎么操作核心功能、怎么收尾清理”写进项目的 `.agents/skills/verify-<app>/SKILL.md`，以后每次改动直接照着跑。
