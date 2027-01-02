# pstack-codex（Codex 精简版）

本分支从原版 pstack（Lauren Tan，MIT）与 Antigravity 适配分支 pstack-lite 的工程原则提炼，适配 Codex CLI / 桌面端。保留精简常驻规则、按需技能，以及可选的开发伙伴协作说明。它是公开的通用模板，不是个人配置备份；不包含账号、密钥、本机绝对路径、私有代码或项目数据。

## 快速开始：换电脑也能用

1. 安装官方 Codex 并由本人登录。在任意新目录下载源码（也可在 GitHub 下载本分支 ZIP）：
   ```sh
   git clone --branch pstack-codex --single-branch --depth 1 https://github.com/Herm1t11/pstack.git
   ```
2. 找到当前 Codex 用户配置目录：若设置了 CODEX_HOME，使用该目录；否则通常为 `~/.codex`（Windows 为用户目录下的 `.codex`）。先备份已有 AGENTS.md、同名技能及伙伴配置。不要覆盖 config.toml、认证文件或其他项目规则。
3. 将 [rules/AGENTS.md](rules/AGENTS.md) 合并到用户配置目录的 AGENTS.md；已安装的规则若有冲突，先审阅差异，保留更严的审批边界。新机器没有该文件时可直接复制。
4. 可选：把需要的 `skills/<name>/` 目录复制到 Codex 当前支持的用户级技能目录（如已验证的 `~/.codex/skills`，或当前版本文档列出的 `~/.agents/skills`）。只选择一个有效目录，避免重复加载；已存在同名技能不要直接覆盖。也可将技能放进指定项目的 `.agents/skills`，仅在该项目使用。
5. 可选：从 [伙伴模板](rules/engineering-partner.example.md) 复制空白模板为本机 `engineering-partner.md`，再由用户填入和授权实际入口。默认关闭外部派工，未授权则 Codex 自己完成；无需额外订阅。
6. 新建 Codex 会话，要求它只读列出常驻规则、识别的技能名与伙伴是否已配置。再用一个合成小任务核对先复现、修改、真实验收和解释规则；禁止以登录状态或退出码代替派工成功。未验证的功能不要称为已安装成功。

配置更新时：先在下载目录 `git pull`；查看差异、备份旧文件、手动合并必要变更、新会话复验。卸载或回退时仅移除本次新增内容，恢复事前备份。没有自动安装脚本，不自动登录、购买、部署或发送项目内容。

## 怎么与 Codex 合作

- 用户定目标、范围和验收结果；Codex 负责拆解、设计、实现或派工、独立审核和真实验收。可逆普通修复直接做，不为每一步发起讨论。
- 小任务只用必要规则。大型重构先记录行为基线，关键设计先报告约束和取舍。
- 有新技术、模型、关键算法或重要架构决定时，先用三条短句解释输入、处理、输出及为何这么做。普通小修复不默认写教程。用户想学时再调用 `engineering-explain` 深入。
- 连续两次同因失败：不要盲打第三个补丁；先提出能推翻共同前提的假设，实测后调整。
- 只在明确批准的范围内向开发伙伴派工，返回文本/补丁；Codex 审核后写入、运行并独立验证。伙伴不作为最终验收人。未有授权或无法安全派工时自己接手，说明原因。

## 按需技能

| 技能 | 用途 |
| --- | --- |
| engineering-architect | 跨模块设计、数据与接口契约 |
| engineering-debug | 复现问题、验证根因 |
| engineering-review | 独立审查真实变更 |
| engineering-verify | 入口行为、数据和副作用验收 |
| engineering-refactor | 重构前基线与改后回放 |
| engineering-benchmark | 可复现的性能测量 |
| engineering-checkpoint | 长任务交接与恢复 |
| engineering-retrospective | 反复失败的原因复盘 |
| engineering-explain | 读代码理解原理、学习，不默认修改 |

技能是 Markdown 指令，而非后台自动化。只有匹配任务或明确请求才需要展开全文。实际额度受模型和任务影响，本分支不承诺固定节省比例。没有完整迁入原项目大型自动化、形式化工具或 Cursor 专有接口。已有更完整的同名技能继续使用即可。

## 参考

- 原版 [pstack main](https://github.com/Herm1t11/pstack/tree/main)（原作者 Lauren Tan）、[pstack-lite](https://github.com/Herm1t11/pstack/tree/pstack-lite)。
- [Codex 指令和 AGENTS.md](https://developers.openai.com/codex/guides/agents-md)、[Codex Skills](https://developers.openai.com/codex/skills)、[技能测试指引](https://developers.openai.com/blog/eval-skills)。路径与发现行为取决于当前 Codex 版本；以新会话实际识别为准。
- 保留原 [MIT License](LICENSE)。
