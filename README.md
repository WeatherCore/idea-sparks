<div align="center">

# 💡 Idea Sparks

**把真实项目里已经存在的东西，变成下一步真正值得做的点子**

*Grounded next-step ideas, not generic brainstorming*

[![Agent Skill](https://img.shields.io/badge/Agent-Skill-6E56CF?style=flat-square)](./idea-sparks/SKILL.md)
[![Markdown](https://img.shields.io/badge/Format-Markdown-000000?style=flat-square&logo=markdown&logoColor=white)](./idea-sparks/SKILL.md)
[![No Dependencies](https://img.shields.io/badge/Dependencies-none-2EA043?style=flat-square)](./idea-sparks/SKILL.md)
[![License](https://img.shields.io/badge/License-MIT-D4AF37?style=flat-square)](./LICENSE)

[快速开始](#-快速开始) · [设计支柱](#-设计支柱) · [架构总览](#-架构总览) · [项目结构](#-项目结构)

</div>

---

> ### 不给通用清单，只给这个项目才能长出来的点子

**Idea Sparks** 是一个给 AI 编程助手用的 Agent Skill：一份可被宿主加载的技能说明（`SKILL.md` + `references/`）。它回答“这个项目接下来还能做什么”，但不会一上来就列一堆“加暗色模式 / 加评论区 / 加个聊天机器人”。它会先读你的项目——页面与路由、近期改动、数据文件、README、脚本、部署约束和已经在跑的集成——找出被低估的资产，再给出少量、按杠杆排序、能直接拿去决策的下一步建议。

它不写代码、不修 bug、不做 code review，也不接受没有项目上下文的泛泛头脑风暴。输出是一份**决策菜单**，不是实现补丁。

---

## 🧱 设计支柱

| 🔍 先看项目，再开口 | 🧠 用视角，而不是等灵感 | 🚫 反套话护栏 |
|---|---|---|
| 每条点子必须落到项目里真实存在的资产、数据、服务、内容或受众上；没有锚点就删掉。上下文不足时先要 repo / 链接 / 简短 brief，而不是硬编一份清单。 | `references/idea-patterns.md` 提供 12 个杠杆视角：被埋没的资产、可以自动化的重复手工、内容变工具、两个受众之间的桥、小仪式、维护风险……并配 8 条排序启发式。 | 约束与反模式明确禁止：通用功能和“AI 加持”、编造数据或增长预测、把高维护需求伪装成 quick win、重新推销已经搁置的点子。 |

---

## ✨ 功能全景

- 🔎 **先勘察后生成** — 先读页面/路由、近期改动、数据文件、README、脚本与部署约束，写出“杠杆清单”后再想点子（[SKILL.md](idea-sparks/SKILL.md)）
- 🧠 **12 个创意视角** — 从已有资产、手工回路、内容工具化、受众路径、记忆与仪式等角度系统生成候选（[idea-patterns.md](idea-sparks/references/idea-patterns.md)）
- 🗂️ **三档努力阶梯** — 候选被归入「短期小件 / 值得一个阶段的大件 / 小彩蛋」，每档有清楚的判定边界
- 🎯 **一个明确推荐** — 结尾给“如果只选一个…”以及时间紧时的“一周内能落地的…”
- 🛡️ **反套话约束** — 禁止无项目钩子的通用功能、虚构指标和高维护“伪小件”，也不重复推荐已实现的能力
- 🧾 **可复用参考** — 视角矩阵、排序启发式、反模式与完整 worked example 放在 `references/`，细节不挤占主文件
- ✅ **交付前自检** — 7 条检查：真实资产锚点、不重复已上线功能、特定受众收益、诚实的工作量标签、尊重约束与 parked 决策、单一推荐与分阶段路径、无通用填充

---

## 🏗️ 架构总览

Idea Sparks 没有代码运行时，它的“架构”是一条把项目事实变成决策菜单的工作流：

```mermaid
flowchart TB
    U["👤 用户触发：下一步还能做什么"]
    S["🧭 SKILL.md<br/>触发边界 · 六步流程 · 决策树 · 约束 · 自检"]

    subgraph G["🔍 1 · 先读项目"]
        IN["项目输入<br/>路由 · 数据文件 · README · 近期改动<br/>脚本 · 部署约束 · 已有集成"]
        LS["🧾 杠杆清单<br/>被低估的资产 · 重复的手工回路<br/>没离开孤岛的内容"]
    end

    subgraph C["🧠 2–4 · 生成、筛选、分级"]
        P["references/idea-patterns.md<br/>12 个杠杆视角 + 排序启发式 + 反模式"]
        CAN["8–12 个候选<br/>真实资产 · 用户欲望 · 具体改动 · 为何是它"]
        CUT["5–8 个最强<br/>删掉通用 · 重复 · 已实现 · 编造"]
        CLS["三档分类<br/>短期小件 · 阶段大件 · 小彩蛋"]
    end

    subgraph O["📝 5–6 · 写给忙碌的人"]
        OUT["一句主张 + 2–3 个分组<br/>每点 1–2 句 + 真实锚点<br/>一个推荐 + 一周内路径"]
        CHECK["7 条自检清单"]
    end

    W["references/worked-example.md<br/>Weather Blog 完整案例<br/>校准分组 · 语气 · 具体性"]

    U --> S --> IN --> LS --> CAN
    P --> CAN
    S --> CAN
    CAN --> CUT --> CLS --> OUT --> CHECK
    W -.-> OUT
    S --> CHECK
```

图中两个层次是理解这个技能的关键：`SKILL.md` 只负责路由与约束，细节按需加载到 `references/`，避免把整套方法论一次性塞进上下文；`worked-example.md` 负责校准“具体到什么程度才算 grounded”。

---

## 🧠 核心机制：一个点子要过四道关

候选不是靠“想得多”选出来的，而是靠四道关筛出来的：

| 关口 | 必须回答的问题 | 过不了怎么办 |
|---|---|---|
| 真实资产 | 它落在哪个已有的路由、数据文件、服务、内容或受众上？ | 删掉 |
| 真实欲望或痛点 | 谁会受益？他们现在被什么卡住？ | 重写或删掉 |
| 具体改动 | 最小可交付的改动是什么？ | 退回候选池 |
| 为什么是这个项目 | 为什么是它、为什么是现在？ | 降权或删掉 |

工作流先产生 8–12 个候选，再按这四道关筛到 5–8 个，并用 `idea-patterns.md` 里的 8 条排序启发式（具体性、可发现性、杠杆、交付速度、低维护、目标契合、情绪回报、诚实成本）决定呈现顺序。最后放进三档：**短期小件**（几天内、低维护、价值可见）、**值得一个阶段的大件**（需要设计/内容/运营，回报更大）与 **小彩蛋**（小惊喜或养成习惯的触点）。

> 对它来说，最重要的一条约束是：**不要重复已实现的功能，也不要编造数字**。没有项目依据的点子会被删除，而不是换个说法保留。

---

## 🧰 技术栈

| 分类 | 组成 |
|---|---|
| 技能载体 | Agent Skill 目录：`SKILL.md` + `references/` + `agents/openai.yaml` |
| 文本格式 | Markdown（带 YAML frontmatter）+ YAML |
| 运行依赖 | 无：不需要 Python / Node，不联网，不调用外部服务 |
| 宿主适配 | 支持 `SKILL.md` 的 Agent Skills 宿主（如 DeepSeek Harness；目录附带 Codex 风格界面元数据） |
| 许可证 | MIT |

---

## 📦 项目结构

```text
idea-sparks/
├── README.md                      # 📖 项目门面（本文件）
├── Description.md                 # 🪪 项目名片 · 中英双版
├── LICENSE                        # ⚖️ MIT
├── .gitignore
└── idea-sparks/                   # 🧠 技能本体
    ├── SKILL.md                   # 🧭 路由层：触发边界 / 流程 / 决策树 / 约束 / 自检
    ├── agents/
    │   └── openai.yaml            # 🪟 宿主界面元数据：显示名 / 简介 / 默认提示
    └── references/
        ├── idea-patterns.md       # 🎯 12 个杠杆视角 + 排序启发式 + 反模式
        └── worked-example.md      # 🧪 Weather Blog 案例与成功原因
```

**读法建议**：先看 [SKILL.md](idea-sparks/SKILL.md) 了解它如何被触发与约束，再看 [idea-patterns.md](idea-sparks/references/idea-patterns.md) 的 12 个视角，最后用 [worked-example.md](idea-sparks/references/worked-example.md) 对照一次完整输出。对于这个纯文档型 Skill，最细的逐文件说明就是 `SKILL.md` 与两份 `references` 本身。

---

## 🚀 快速开始

### 0️⃣ 环境要求

| 组件 | 要求 | 说明 |
|---|---|---|
| Agent Skills 宿主 | 支持加载 `SKILL.md` 的技能目录 | 如 DeepSeek Harness；技能目录附带 Codex 风格界面元数据 |
| 项目访问 | 宿主能读取目标项目文件 | 建议在目标项目根目录发起会话 |
| 运行时依赖 | 无 | 不需要 Python / Node，无外部服务、无 API Key |

> 💡 这是一个纯 Markdown 技能，没有编译、依赖安装或环境变量配置步骤——装好目录就能用。

### 1️⃣ 安装

先获取仓库（仓库根下的 `idea-sparks/` 子目录才是技能本体，里面有 `SKILL.md`）：

```bash
git clone https://github.com/WeatherCore/idea-sparks.git
cd idea-sparks
```

**安装到 DeepSeek Harness（DSH）**：把 `idea-sparks/` 复制到 `~/.dsh/skills/idea-sparks/`：

```powershell
# Windows PowerShell
$dest = "$env:USERPROFILE\.dsh\skills\idea-sparks"
New-Item -ItemType Directory -Force $dest | Out-Null
Copy-Item -Recurse -Force ".\idea-sparks\*" $dest
```

```bash
# macOS / Linux
mkdir -p ~/.dsh/skills/idea-sparks
cp -R ./idea-sparks/. ~/.dsh/skills/idea-sparks/
```

<details>
<summary><b>🤖 Codex 风格宿主的安装路径</b>（点击展开）</summary>

默认安装到 `$CODEX_HOME/skills/idea-sparks`；没有设置 `CODEX_HOME` 时就是 `~/.codex/skills/idea-sparks`：

```powershell
# Windows PowerShell
$dest = "$env:USERPROFILE\.codex\skills\idea-sparks"
New-Item -ItemType Directory -Force $dest | Out-Null
Copy-Item -Recurse -Force ".\idea-sparks\*" $dest
```

```bash
# macOS / Linux
mkdir -p ~/.codex/skills/idea-sparks
cp -R ./idea-sparks/. ~/.codex/skills/idea-sparks/
```

</details>

其他宿主：把 `idea-sparks/` 整个目录放进该宿主的 skills 目录，确保目标目录下能直接看到 `SKILL.md` 即可。

### 2️⃣ 触发技能

在对话里直接说触发语，宿主会按技能描述自动路由：

- “你还有什么想法吗”
- “这个项目下一阶段做什么”
- “给这个项目想点创意”
- “what else could we build”

也可以显式调用：DeepSeek Harness 的技能选择器里选择 `idea-sparks`（或输入 `/idea-sparks`）；Codex 风格宿主可使用 `$idea-sparks`。

首次使用时，最好在目标项目根目录打开会话；项目在别处的话，直接给它仓库链接或一段简短 brief。上下文不足时它会先索要资料，而不是编一份通用清单。

### 3️⃣ 看输出

结果会按固定形状组织：**一句主张** → **2–3 个命名分组** → **每个点子 1–2 句说明 + 真实锚点** → 结尾只推荐一个，并给出时间紧时的一周内路径。完整样例见 [`references/worked-example.md`](idea-sparks/references/worked-example.md)。

---

## 🧭 适用边界

| ✅ 适合 | ❌ 不适合 |
|---|---|
| 给已有项目找下一批功能方向 | 没有项目上下文的泛泛头脑风暴 |
| 盘点被低估的数据、服务、内容与受众 | 直接实现点子、写代码 |
| 制定或重排下一阶段 roadmap | 修 bug、code review |
| 一个人维护的项目，需要在有限精力内取舍 | 用“加个暗色模式 / 评论区 / 聊天机器人”凑数 |

---

<div align="center">

## 🤝 参与贡献

**Fork → Branch → PR**。改动 `SKILL.md` 时，请保持它精简，把例子与细节放进 `references/`；遇到通用套话、无锚点点子或触发失败，欢迎提 Issue / PR。

📜 本项目基于 [MIT License](./LICENSE) 开源 · 项目名片见 [Description.md](./Description.md)

**如果它帮你找到了一个真正属于这个项目的点子，欢迎 Star ⭐**

</div>
