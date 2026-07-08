# Maintenance Capsule · 维护胶囊

一个目标导向、窄腰结构的仓库维护 Skill。

它帮助新的 Agent 在换窗口、换模型或换环境后，快速恢复项目目标、关键边界和验收方式；同时避免用厚重规则冻结实现。

## 和 minimal-skill 的关系

- `minimal-skill` 负责识别复杂项目不可删除的核心关系：目标、边界、契约、证据和演化。
- `maintenance-capsule` 负责把已经确认的项目核心保存到仓库本地，让新窗口、新模型或新维护者能恢复当前项目。

一句话：**minimal-skill 找到项目内核，maintenance-capsule 把内核保存成可维护状态。**

## 为什么需要

同一段提示词不能保证不同模型产生相同结果。稳定项目更可靠的方法是固定少量跨环境不变量：

```text
目标 → 边界 → 验收证据 → 当前基准
```

实现路径仍由模型自主判断。新版本只要更接近目标、没有越过边界，并且能用真实证据证明改善，就可以升级。

## 三种模式

- `init`：为没有胶囊的仓库建立最小结构。
- `audit`：删除重复、过时和过度限制的项目规则。
- `refresh`：目标或稳定基准变化后，更新胶囊中的当前事实。

默认只创建：

```text
GOAL.md
AGENTS.md
一份真正有助于验收的基准（按需）
```

不会默认生成目录蓝图、Handoff、Changelog 或流程检查表。

## 完整胶囊长什么样

一个最小胶囊通常只包含：

```text
GOAL.md              项目目标、边界、验收证据和当前基准
AGENTS.md            新 Agent 的少量仓库规则，指向 GOAL.md
baseline artifact    只有在它能显著改善验收时才加入
```

示例见 [`examples/portfolio-site-capsule.md`](examples/portfolio-site-capsule.md)。它展示了一个个人网站仓库如何保存目标、数据来源、验收方式和自动同步边界，而不冻结 CSS、布局或实现细节。

## 安装

```bash
git clone https://github.com/xiaogege6697/maintenance-capsule-skill.git \
  ~/.codex/skills/maintenance-capsule
```

重新打开 Codex 会话后即可使用。

## 使用

可以显式调用：

```text
使用 $maintenance-capsule 为这个项目建立维护胶囊
使用 $maintenance-capsule 审计现有胶囊，删除过度约束
```

也支持自然语言触发，例如：

- “保存这个项目，方便以后继续维护”
- “固定当前项目风格”
- “换窗口后还能稳定接着做”
- “给这个仓库做项目交接”
- “维护升级一下现有胶囊”

普通修 bug 或日常代码维护不会因为出现“维护”“固定”等单个词而误触发。

## 核心原则

- 先检查真实仓库，再写胶囊。
- 固定目标与验收，不固定普通实现细节。
- 一轮只改变一个主要变量，避免无法判断效果来源。
- 用“改善 / 持平 / 退化 + 证据”比较版本，不使用无标尺数字评分。
- 优先删除不改变未来决策的规则。
- 不越过用户的覆盖、提交、推送、部署和删除边界。

## 验收

本仓库的行为样例在 [`evals/evals.json`](evals/evals.json)。重点覆盖：

- 应触发：保存项目、跨窗口继续、仓库交接、胶囊刷新。
- 不应触发：普通 bug 修复、只出现“固定”一词的视觉任务。
- 核心质量：先检查真实仓库，不凭用户描述编造胶囊；审计时删除过度约束；刷新时替换旧事实而不是堆历史。

完整执行规范见 [`SKILL.md`](SKILL.md)。

## License

[MIT](LICENSE)
