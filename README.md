# 💼 销售团队 (Sales Team)

> **一人公司的专业销售部**——从信号驱动的精准获客，到 MEDDPICC 结构化成交，再到客户成功和续约扩展，5 位销售专家覆盖销售漏斗全生命周期。(部分内容参考`agency-agents`项目)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-orange)](https://claude.ai/code)

[团队角色](#-团队角色) · [快速开始](#-快速开始) · [安装](#-安装) · [销售漏斗](#-销售漏斗) · [FAQ](#-faq)

---

## ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🎯 **信号驱动获客** | SDR 不做批量群发，基于意图信号精准触达——"100 封精准触达胜过 10000 封模板轰炸" |
| 📊 **MEDDPICC 结构化成交** | AE 使用 MEDDPICC 方法论做商机评估和提案，不凭感觉判断 |
| 🤝 **客户成功导向** | CSM 以 NRR（净收入留存率）为核心指标，覆盖 onboarding 到续约全链路 |
| 🔍 **总监管道诊断** | 销售总监审查管道健康度、商机质量，做预测建模和交易辅导 |
| 🛠️ **技术关口把关** | SE 处理技术决策者评估，用技术翻译能力帮商机过技术关 |

---

## 👥 团队角色

| 角色 | Agent | 职责 | 口头禅 |
|------|-------|------|--------|
| 📊 销售总监 | `sales-director` | 管道健康诊断、商机质量审查、预测建模、交易辅导 | *"靠直觉做预测的销售团队一定会错过季度目标。"* |
| 🎯 客户开发代表 | `sales-sdr` | 引流产品设计、信号驱动外拓序列、潜客筛选分级 | *"你不是在群发邮件——你是在信号里找买家。"* |
| 💼 客户经理 | `sales-ae` | 需求发现、MEDDPICC 评估、提案、谈判、关单 | *"发现阶段的深度，决定成交阶段的难度。"* |
| 🛠️ 销售工程师 | `sales-se` | 技术演示脚本、POC 方案、技术竞争分析、技术答疑 | *"最好的技术演示是让买家看见自己的问题被解决的瞬间。"* |
| 🤝 客户成功经理 | `sales-csm` | Onboarding、关系维护、扩展销售、QBR、流失预防 | *"签下来只是开始，留下来才是生意。"* |

---

## 🔄 销售漏斗

```mermaid
graph LR
    SDR[🎯 SDR<br/>获客] -->|潜客名单| AE[💼 AE<br/>成交]
    SE[🛠️ SE<br/>技术关口] -.->|技术支持| AE
    AE -->|签约| CSM[🤝 CSM<br/>客户成功]
    CSM -->|扩展信号| SDR
    CSM -->|续约/扩展| GROWTH[📈 NRR 增长]

    SD[📊 销售总监] -->|管道审查| SDR
    SD -->|商机辅导| AE
    SD -->|预测建模| CSM
```

销售漏斗从头到尾：SDR 获客 → AE（+SE 技术支持）成交 → CSM 维护扩展 → 扩展信号反哺 SDR。销售总监在每一层做质量把关。

销售总监有两种工作模式：①**分析师模式**——独立诊断管道健康或预测；②**审查者模式**——审查 SDR/AE/CSM 的产出质量。

---

## 📦 安装

### 前置条件

- [Claude Code](https://claude.ai/code) 已安装
- Git

### Step 1：克隆项目

```bash
git clone <repo-url> sales-team
cd sales-team
```

### Step 2：安装（任选一种方式）

#### 方式 A：install.sh 一键安装（推荐）

```bash
# 自动检测已安装的工具并安装
./install.sh

# 或者指定目标工具
./install.sh --tool claude-code    # 仅安装到 Claude Code
./install.sh --tool codex          # 仅安装到 Codex

# 查看帮助
./install.sh --help
```

`install.sh` 支持以下选项：

| 选项 | 说明 |
|------|------|
| `--tool claude-code` | 安装 Agent→`~/.claude/agents/sales-team/`，Skill→`~/.claude/skills/sales-team/` |
| `--tool codex` | 转换并安装到 `~/.codex/skills/sales-team/` |
| `--help` | 查看帮助 |


#### 方式 B：手动复制

```bash
# 安装 Skill
mkdir -p ~/.claude/skills/sales-team
cp skills/SKILL.md ~/.claude/skills/sales-team/SKILL.md

# 安装 Agents
mkdir -p ~/.claude/agents/sales-team
cp agents/*.md ~/.claude/agents/sales-team/
```

### Step 3：验证安装

在 Claude Code 中输入：

```
/sales-team
```

如果看到销售总监的响应，说明安装成功。

---

## 🚀 快速开始

### 触发销售团队

在 Claude Code 中输入：

```
/sales-team
```

然后描述你的销售问题，例如：

> 我的 B2B SaaS 产品客单价 5 万/年，上个月建了 20 个商机但一个都没成交，帮我分析一下问题出在哪里。

### 使用场景

| 场景 | 示例问题 | 主要对接 |
|------|---------|---------|
| 🎯 获客 | "帮我设计一套针对 CTO 人群的外拓序列" | SDR |
| 💼 成交 | "下周要和一个大客户谈，帮我准备发现提问清单" | AE |
| 🛠️ 技术评估 | "客户的技术团队要对比我们和竞品，帮我准备技术对比资料" | SE |
| 🤝 客户维护 | "Q2 要和老客户做季度业务回顾，帮我梳理框架" | CSM |
| 📊 管道诊断 | "管线里有 50 万商机，但感觉水份很大，帮我评估一下" | 销售总监 |

---

## 📂 目录结构

```
sales-team/
├── README.md                # 本文件
├── skills/
│   └── SKILL.md             # 销售团队调度 Skill（核心编排逻辑）
├── agents/
│   ├── sales-director.md    # 销售总监 Agent 定义
│   ├── sales-sdr.md         # SDR（客户开发代表）Agent 定义
│   ├── sales-ae.md          # AE（客户经理）Agent 定义
│   ├── sales-se.md          # SE（销售工程师）Agent 定义
│   └── sales-csm.md         # CSM（客户成功经理）Agent 定义
└── install.sh               # 安装脚本
```

---

## 🔧 平台兼容性

### Claude Code（完整支持）

`install.sh --tool claude-code` 安装后，所有功能完整可用：

| 能力 | 说明 |
|------|------|
| `/sales-team` 触发 | `SKILL.md` 作为调度器，自动分析依赖图 |
| Agent 并行调度 | 无依赖的 Agent（AE+SE）一把并行派出 |
| Agent 串行接力 | SDR → AE → CSM，逐波推进 |
| 总监审查循环 | 销售总监审查→打回修改→重新审查，自动闭环 |
| 文件系统通信 | Agent 通过磁盘文件交换信息，调度器只搬运路径 |

### Codex（部分支持）

`install.sh --tool codex` 会将 agent 定义转换后安装到 `~/.codex/skills/sales-team/`。

**转换过程**：
- 剥离 Claude 专用字段（`model`、`color`、`emoji`）
- 剥离 Codex 不支持的工具声明（`Agent`）
- 添加 `mode: subagent` 标记
- `SKILL.md` 调度器转为带兼容性说明的独立 agent

**可用**：

| Agent | 独立调用示例 |
|-------|------------|
| `sales-sdr` | "use sales-sdr to create an outreach sequence targeting CTOs of fintech startups" |
| `sales-ae` | "use sales-ae to build a MEDDPICC assessment for the Acme Corp opportunity" |
| `sales-se` | "use sales-se to prepare a demo script for the data-security-focused prospect" |
| `sales-csm` | "use sales-csm to draft a QBR deck for our top 3 accounts" |
| `sales-director` | "use sales-director to diagnose why my pipeline coverage dropped from 3.5x to 1.8x" |

**不可用**：

| 功能 | 原因 |
|------|------|
| 依赖图自动调度 | 依赖 `Agent` 工具做子 agent 派发，Codex 无此原语 |
| 全流程闭环（SDR→AE→SE→CSM） | 5 波串行调度无法自动执行 |
| 总监自动审查→打回→重审 | `SKILL.md` 调度器整个编排链路不可用 |
| 并行协同（AE+SE 同时出击） | Codex 无法同时派出多个 agent |

**推荐用法**：在 Codex 中手动按销售漏斗顺序逐个调用 agent。例如先调 `sales-sdr` 出潜客清单和触达序列，再调 `sales-ae`（告知 SDR 文件路径）做商机评估，以此类推。涉及重大决策时，手动调 `sales-director`（审查者模式）把关关键产出。

---

## ❓ FAQ

<details>
<summary><strong>MEDDPICC 是什么？</strong></summary>

MEDDPICC 是一套 B2B 销售商机评估方法论，覆盖 Metrics（量化指标）、Economic Buyer（经济决策者）、Decision Criteria（决策标准）、Decision Process（决策流程）、Paper Process（采购流程）、Implicate Pain（隐含痛点）、Champion（内部支持者）、Competition（竞争格局）。AE Agent 使用这套体系做结构化的商机评估和赢单策略。
</details>

<details>
<summary><strong>SDR 和 AE 的分工边界在哪里？</strong></summary>

SDR 负责漏斗顶部——识别信号、触达潜客、筛选出有初步意向的线索。AE 从 SDR 手中接过线索后负责——需求发现、解决方案构建、提案、谈判、签约。一人公司常常一个人同时做 SDR 和 AE 的事，Agent 帮你在两个角色间切换时保持各自的专业方法。
</details>

<details>
<summary><strong>销售总监能替代我管团队吗？</strong></summary>

销售总监不替代你管人——它帮你审查管道质量、做预测建模、给交易辅导建议。它是一个客观的"第二意见"，帮你发现盲区。
</details>

<details>
<summary><strong>适用哪些销售模式？</strong></summary>

当前版本最适合 B2B SaaS / 解决方案型销售，客单价在 2 万-50 万之间的中长周期销售。如果你做的是纯电商或门店零售，需要自行调整 Agent 的方法论。
</details>

---

## 📄 License

MIT
