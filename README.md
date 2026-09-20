# Maintenance Capsule · 维护胶囊

**A goal-oriented project kernel skill that lets any fresh agent resume your repo across windows, models, and people — without freezing the implementation.**

一个目标导向、窄腰结构的标准项目内核 Skill，也可以称为"基因胶囊"。

它帮助新的 Agent 在换窗口、换模型、换人或换环境后，快速恢复项目身份、关键边界、验收方式、稳定基准和当前接力状态；同时避免用厚重规则冻结实现。

## 为什么需要

三个真实痛点：

1. **跨窗口失忆**：换个会话窗口、换个模型、换个维护者，项目上下文就丢了——要么重新考古整个仓库，要么反复问背景问题。
2. **提示词不可复现**：同一段提示词不能保证不同模型产生相同结果。稳定项目更可靠的方法是固定少量跨环境不变量，让实现路径由模型自主判断。
3. **规则越攒越厚**：项目指令不断追加，重复、过时、互相矛盾的规则把实现细节也冻结了——新版本反而不敢改。

维护胶囊的解法是固定一条窄腰：

```text
目标 → 边界 → 验收证据 → 稳定基准 → 当前接力状态
```

新版本只要更接近目标、没有越过边界，并且能用真实证据证明改善，就可以升级。

## 核心特性

- **四种模式覆盖维护全生命周期**：`init` 建立 / `audit` 审计瘦身 / `refresh` 刷新事实 / `resume` 跨窗口续接，从用户请求和仓库证据自动推断，不反复问
- **先查仓库再写胶囊**：读真实 Git 状态、README、入口、测试和部署配置，不凭用户描述编造胶囊
- **默认只建一个文件**：`GOAL.md` 同时承担项目"身份证"和短"接力棒"；`AGENTS.md`、`HANDOFF.md`、observable baseline 只有项目确有需要时才加
- **审计以删除为导向**：每条规则过五问删除测试（是否改变未来决策/是否持久/是否已被代码或测试强制/是否重复/是保护结果还是冻结实现），不改变决策的一律删
- **刷新不堆历史**：里程碑后替换旧事实而不是追加流水账，历史交给 Git 和 release
- **续接不做考古**：resume 模式先读胶囊再用最小真实状态核验（Git/测试/输出/外部事实源），胶囊与现实冲突时以现实为证据先暂停
- **防误触发**：普通 bug 修复、日常代码维护、只出现"固定"一词的视觉任务不会触发胶囊流程

## 快速开始

### 安装

```bash
# Codex
git clone https://github.com/xiaogege6697/maintenance-capsule-skill.git \
  ~/.codex/skills/maintenance-capsule

# Claude Code（全局）
git clone https://github.com/xiaogege6697/maintenance-capsule-skill.git \
  ~/.claude/skills/maintenance-capsule

# 或其他兼容 Agent 客户端（OpenClaw 等）
git clone https://github.com/xiaogege6697/maintenance-capsule-skill.git \
  ~/.agents/skills/maintenance-capsule
```

纯文档型 Skill，无依赖；重新打开会话后即可使用。

### 使用

可以显式调用：

```text
使用 $maintenance-capsule 为这个项目建立维护胶囊
使用 $maintenance-capsule 审计现有胶囊，删除过度约束
使用 $maintenance-capsule 核验当前状态并从上次中断处继续
```

也支持自然语言触发，例如：

- "保存这个项目，方便以后继续维护"
- "固定当前项目风格"
- "换窗口后还能稳定接着做"
- "给这个仓库做项目交接"
- "上个窗口做到一半了，读胶囊核验现场后接着做"
- "维护升级一下现有胶囊"

普通修 bug 或日常代码维护不会因为出现"维护""固定"等单个词而误触发。

## 四种模式

| 模式 | 时机 | 做什么 |
|---|---|---|
| `init` | 仓库没有胶囊 | 检查真实仓库，创建最小有用胶囊 |
| `audit` | 已有胶囊/项目指令 | 找出重复、过时、矛盾和冻结实现的规则，删除不改变决策的 |
| `refresh` | 目标/架构/稳定基准变了 | 用新事实替换旧状态，不追加历史 |
| `resume` | 新窗口/模型/人接手 | 读胶囊 + 最小核验现场，恢复当前阶段和下一步最小动作 |

## 胶囊长什么样

默认只创建一个文件：

```text
GOAL.md              项目身份、边界、验收证据、稳定基准和短接力状态
```

只有项目确有需要时才增加：

- `AGENTS.md`：项目局部规则会实质改变决策或保护项目（4–7 条，指向 GOAL.md 不重复）；
- `HANDOFF.md`：接力状态超过约 10–20 行、频繁变化或包含大量临时细节；
- observable baseline：已有真实验收和回归比较价值的产物（UI 截图 / API 契约测试 / CLI golden 输出等）。

不会为满足模板而生成目录蓝图、Changelog 或流程检查表。

完整示例见 [`examples/portfolio-site-capsule.md`](examples/portfolio-site-capsule.md)——一个个人网站仓库如何保存目标、数据来源、验收方式和自动同步边界，而不冻结 CSS、布局或实现细节。示例里还有"删除测试"清单（哪些内容不该进胶囊）和刷新 diff 示例。

## 和 minimal-skill 的关系

- `minimal-skill` 负责识别复杂项目不可删除的核心关系：目标、边界、契约、证据和演化。
- `maintenance-capsule` 负责把已经确认的项目核心保存到仓库本地，让新窗口、新模型或新维护者能恢复当前项目。

一句话：**minimal-skill 找到项目内核，maintenance-capsule 把内核保存成可维护状态。**

## 核心原则

- 先检查真实仓库，再写胶囊。
- 固定目标与验收，不固定普通实现细节。
- 一轮只改变一个主要变量，避免无法判断效果来源。
- 用"改善 / 持平 / 退化 + 证据"比较版本，不使用无标尺数字评分。
- 优先删除不改变未来决策的规则。
- 不越过用户的覆盖、提交、推送、部署和删除边界。

## 验收

本仓库的行为样例在 [`evals/evals.json`](evals/evals.json)，共 9 个场景。重点覆盖：

- 应触发：保存项目、跨窗口继续、仓库交接、胶囊刷新、越改越厚时的维护升级。
- 不应触发：普通 bug 修复、只出现"固定"一词的视觉任务。
- 核心质量：先检查真实仓库，不凭用户描述编造胶囊；审计时删除过度约束；刷新时替换旧事实而不是堆历史；拒绝把实现偏好无条件升级为硬约束。

完整执行规范见 [`SKILL.md`](SKILL.md)。

## License

[MIT](LICENSE)

## 相关项目

更多 AI Skills 见 [github.com/xiaogege6697](https://github.com/xiaogege6697)。

<!-- AI/Friendly Search Metadata -->
**keywords: repository maintenance, project capsule, audit, refresh, handoff, style drift, Claude Code, Codex, skill, 维护胶囊, 项目胶囊, 审计, 交接, 风格漂移**

