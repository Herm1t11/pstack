# pstack-lite（Antigravity 精简版）

这个 `pstack-lite` 分支是从本仓库 `main` 分支的完整 `pstack`（原版面向 Cursor，作者 Lauren Tan，MIT 协议）中**取其精华、去掉冗余和 Cursor 专有依赖**后整理出的 **Google Antigravity 全局插件**。

- **`main` 分支保持原样未改动**（完整原版 `pstack` 仍在 `main`）。
- 本分支只保留精简后的插件文件，可以直接克隆到 Antigravity 的全局插件目录使用。

## 分支里有什么

```text
pstack-lite/
├── README.md                 # 本说明文件（Agent 不会加载，仅给人看）
├── LICENSE                   # MIT 许可证（保留原项目协议）
├── plugin.json               # Antigravity 插件清单
├── rules/
│   └── AGENTS.md             # 常驻全局规矩（约 2.4 KB，每次对话自动生效）
└── skills/                   # 按需加载的工作流（平时不占上下文，用到才读）
    ├── bug-fix/SKILL.md      # 先复现 → 找根因 → 最小修复 → 跑前后对比
    ├── verify-change/SKILL.md# 真实运行验收（看结果也看副作用，收尾留证据）
    ├── why/SKILL.md          # 只翻 git 提交和 PR 记录查历史原因，不瞎猜
    ├── clean-diff/SKILL.md   # 收尾清理废话注释、死代码和多余封装
    ├── cross-check/SKILL.md  # 重要改动开独立子代理挑刺或比方案，只留证据
    └── sharpen/SKILL.md      # 把模糊需求收紧成好验证的指令，不擅自扩范围
```

## 留下了什么

- **常驻规矩（`rules/AGENTS.md`）**：
  - 先说清目标和最小改动范围，再动手。
  - 能删就别加，少写只有一处调用的多余封装。
  - 外部输入在入口校验，只修根因，不靠空 `try/catch` 或 `@ts-ignore` 遮丑。
  - 同一思路连挂两次，停下来怀疑前提，先做实验验证假设。
  - 改完必须真跑起来看结果，不凭“编译通过”说好了。
  - 可逆的小事直接干；删数据、强推、发版、对外发消息、花钱前必须先问。
  - 结论放前面、说人话，分清实测、推断和猜测。
- **6 个最常用的按需技能**：见上方目录清单。

## 扔掉了什么

- Cursor 专有工具名、路径与外部插件依赖（`AskQuestion`、`Task`、`~/.cursor/rules/`、`cursor-team-kit`）。
- Cursor 自动化包与 PR 轮询脚本（`automations/benny/`、`watch-pr`）。
- 硬编码的模型套餐列表（Antigravity 中直接由你在界面选模型）。
- 偏重且低频的工具（TLA+/Lean 4 整套 `statechart`、`ketchup-video`、`make-bot-ui`）。
- 过于夸张的角色扮演提示词、重复废话和 10 篇入门教程。

## 换新电脑怎么用

Antigravity 的 `~/.gemini/config/` 是**本机全局**，目前不会随 Google 账号自动云端同步你手写的插件。换一台电脑登录账号后，拉取本分支到全局插件目录即可：

### Windows（PowerShell）

```powershell
git clone -b pstack-lite --single-branch --depth 1 https://github.com/Herm1t11/pstack.git "$env:USERPROFILE\.gemini\config\plugins\pstack-lite"
```

### macOS / Linux

```bash
git clone -b pstack-lite --single-branch --depth 1 https://github.com/Herm1t11/pstack.git ~/.gemini/config/plugins/pstack-lite
```

后续想同步更新，进入该目录执行 `git pull` 即可。

装好后无需重启，Antigravity 会自动发现 `pstack-lite`（如果桌面界面列表暂时没刷新，重启一次应用即可看到）。
