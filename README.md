# AIPM-Vibecoding-Skill

> vibecoding 专用 Skill 库 —— 让不会写代码的人，用自然语言指挥 AI 构建产品。

## 这是什么

一套 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) Skills，专为 **vibe coding** 场景设计。

**Vibe coding** = 用自然语言描述需求 → AI 写代码 → 你验收。使用者不是程序员，是产品经理、设计师、创业者等通过描述"我要什么"来让 AI 做出产品的人。

这套 Skill 解决的核心问题：**如何写出 AI 能直接执行的需求文档（PRD），而不是传统给人看的需求文档。**

传统 PRD 说"做什么"，Vibe Coding PRD 说"怎么做 + 不做什么 + 怎么验证做对了"。

## 适用人群

- 不会写代码，但想用 AI（Claude Code / Cursor / Windsurf / Trae 等）构建产品的人
- 产品经理、设计师、创业者等非技术背景的 builder
- 已经在 vibe coding，但每次 AI 都跑偏、加戏、做一半做不完的人

## 包含的 Skills

| Skill | 状态 | 做什么 |
|-------|------|--------|
| **vibe-coding**（母 skill） | ✅ 可用 | 流程编排 + 引导问答，串联所有子 skill |
| **vibe-prd** | ✅ 可用 | 撰写 AI 可执行的 PRD（5 模块解耦输出） |
| **session-handoff** | ✅ 可用 | 上下文交接，换窗口不丢进度 |
| vibe-audit | 🔜 规划中 | 项目文档完备性审查 |
| vibe-preflight | 🔜 规划中 | 开发前预检（技术栈锁定 + 环境搭建） |
| vibe-review | 🔜 规划中 | 工程完备性审查（6 维框架） |
| vibe-accept | 🔜 规划中 | 三层验收测试（能跑→能用→能扛） |

## 工作流

```
你说"我想做一个 XX"
        ↓
  母 skill 问你 5 个问题（一次一个）
        ↓
  vibe-prd 复述理解 → 你确认
        ↓
  vibe-prd 设计产品架构 → 你确认
        ↓
  vibe-prd 生成 PRD/ 文件夹（5 个模块文件）→ 你逐模块确认
        ↓
  把 PRD/ 丢给 Claude Code / Cursor，开始写代码
        ↓
  上下文太长？→ session-handoff 打包交接到新窗口
```

## 安装

### 前提

- 已安装 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)（CLI 或桌面版均可）

### 一键安装

```bash
git clone https://github.com/ouyanghaotian111/AIPM-Vibecoding-Skill.git ~/.claude/skills/vibe-coding
```

如果 `~/.claude/skills/vibe-coding` 已存在，先删除或备份：

```bash
# 备份已有的
mv ~/.claude/skills/vibe-coding ~/.claude/skills/vibe-coding.bak
# 再克隆
git clone https://github.com/ouyanghaotian111/AIPM-Vibecoding-Skill.git ~/.claude/skills/vibe-coding
```

安装后重启 Claude Code 或开启新对话即生效。

### 更新

```bash
cd ~/.claude/skills/vibe-coding && git pull
```

## 使用方法

### 写 PRD（最常用）

直接告诉 Claude：

```
"我想 vibe code 一个产品"
"帮我写一份 vibe coding PRD"
```

Claude 会引导你走完完整流程，产出 5 个解耦的模块文件：

```
PRD/
├── README.md                      # 入口导航 + 30 秒摘要
├── 01-product-identity.md         # 产品定义（是什么、给谁、解决什么）
├── 02-scenarios-features.md       # 场景与功能（核心流程 + P0/P1/P2）
├── 03-ui-interaction.md           # 界面与交互（色彩、组件、状态处理）
├── 04-constraints.md              # 约束与边界（不做清单 + 技术护栏）
└── 05-acceptance-criteria.md      # 验收标准（可检查的 checklist）
```

### 换窗口交接

```
"帮我打包上下文带到新窗口"
```

生成精简的交接文档，复制粘贴到新窗口即可接续。

## Vibe Coding PRD 的 5 个必写模块

| # | 模块 | 解决什么问题 |
|---|------|------------|
| 1 | **产品定义** | AI 不知道做什么、给谁用、解决什么问题 → 后面全跑偏 |
| 2 | **场景与功能** | 没有优先级 → AI 什么都做、什么都做不好 |
| 3 | **界面与交互** | 写"蓝色"不写 `#2563EB` → AI 每次选不同的蓝 |
| 4 | **约束与边界** | 没说不做什么 → AI 自作主张加登录、加暗色模式、加国际化 |
| 5 | **验收标准** | 写"功能正常" → 你和 AI 对"正常"的理解完全不同 |

核心原则：**数值 > 形容词，约束 > 自由，不做什么比做什么更重要。**

## 文件结构

```
vibe-coding/
├── README.md                      # 本文件
├── SKILL.md                       # 母 skill（流程编排 + 引导问答）
├── vibe-prd/
│   └── SKILL.md                   # PRD 撰写子 skill（4 阶段流程 + 5 模块规范）
├── session-handoff/
│   └── SKILL.md                   # 上下文交接子 skill
└── references/
    └── methodology.md             # 方法论原文（完整参考资料）
```

## 从实战中踩出来的教训

这套 Skill 不是凭空设计的，每一条规则背后都是真实踩过的坑：

| 踩过的坑 | 这套 Skill 怎么防 |
|---------|-----------------|
| AI 自行添加 PRD 之外的功能 | 模块 4 的"不做清单"+ "行为红线" |
| 架构没锁就开写，做到一半推翻重来 | Phase 2 必须用户确认架构后才写 PRD |
| Next.js 用了 `latest`，装了 16 而非计划的 14 | 模块 4 强制锁定版本号 |
| 上下文用完了关键进度全丢 | session-handoff 随时可用 |
| PRD 太长 AI 一次读不完 | 5 文件解耦，Agent 按需加载 |
| 颜色字体每次生成都不一样 | 模块 3 强制 hex 值 + 具体字体名 |
| PRD 写了但没确认就执行，方向偏了 | 4 阶段流程，每步必须用户确认 |

## 后续规划

按方法论的 6 Skills 体系，后续将补齐：

- **vibe-audit**：项目文档完备性审查（L1/L2/L3 三级检查）
- **vibe-preflight**：开发前预检（技术栈锁定 + 环境搭建 + 端口排查）
- **vibe-review**：工程完备性审查（可观测性 / 可控性 / 反馈回路 / 稳定性 / 鲁棒性 / 边界完备性）
- **vibe-accept**：三层验收测试（能跑 → 能用 → 能扛）

## 相关项目

- [AIPM-Skills](https://github.com/ouyanghaotian111/AIPM-Skills)：AI 产品经理完整工具箱（BRD → MRD → PRD → 求职），与本仓库独立但可共存

## License

MIT
