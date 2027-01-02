---
name: clean-diff
description: >-
  Use before committing, opening a PR, or when the user asks to clean up, simplify,
  remove useless comments, or review their diff for AI bloat.
---

# 清理 diff 里的废话和多余代码

审查本次改动（`git diff`），只处理改动涉及的文件，不顺手乱改无关老代码。

1. **删废话注释**：
   - 删掉：复述代码在干嘛的注释、分隔线、被注释掉的死代码、为临时补丁辩解的长篇说明。
   - 保留：版权/许可证头、外部库/平台/协议的真实坑、公共 API 文档注释、必要的 `issue/RFC` 链接。
   - 遇到 `@ts-ignore`、`eslint-disable`、`# type: ignore` 等屏蔽报错的标记：先查规则本身是不是在抓真 bug；如果是，指出需要改哪处代码，而不是继续压住报错。
2. **砍多余抽象**：合并只调用一次且没降低理解难度的包装函数，删掉没用到的变量、开关和防御性死分支。
3. **精简说明文案**：给用户或 PR 写的说明去掉空话、套话和营销词，直接讲改了什么、为什么改、怎么验证的。
4. **汇报清楚**：列出动了哪些文件、删了什么、哪些地方疑似需要进一步重命名或重构（仅提醒，不擅自大改）。
