# QQChat-Distill

> **License**: [MIT](./LICENSE) ｜ **Agent Skills Spec**: Compatible ｜ **Runtime**: Python 3.8+ (Stdlib Only) ｜ **Target**: [MaiBot](https://github.com/Mai-with-u/MaiBot) WebUI

> **调用方式提示**：为避免与 `distilly` 等通用人设 Skill 抢触发，也便于通过 `run_overrides.md` 灵活适配非 QQ 场景，**本 Skill 建议在对话中显式点名调用**（例如明确写出“请调用 `qqchat-distill` Skill”或使用宿主的 `/qqchat-distill` 命令），不建议依赖模糊口语自动唤起。

一个面向本地 AI Agent 的 **QQ 聊天记录 → 人格蒸馏 → 隔离盲测 → MaiBot 实装** 端到端标准工作流 Skill（Skill 标识：`qqchat-distill`）。

它可以指导任意本地 Agent 从零开始，将**已获本人明确同意并脱敏**的 QQ 聊天记录（[QCE](https://github.com/shuakami/qq-chat-exporter) 导出）转化为高还原度的人格母版，经由三层严格隔离盲测与裸档验收收敛封版，最终按需差异化并转译为适用于 [MaiBot](https://github.com/Mai-with-u/MaiBot) WebUI 五槽位（及轻量高 RP 模型）的实装配置。

```text
QCE 导出 (JSON/JSONL)
  ──▶ Python 3 流式脱壳、三类 Bot 过滤与离散度统计 (零外部依赖脚本自举)
  ──▶ Distilly (或用户批准的内置等价结构) 多轨自适应母版 (稳态/波动 × 双源/纯群聊/纯私聊)
  ──▶ 三层严格隔离盲测 (独立双 Actor ─▶ 数据驱动脚本 ─▶ 独立 Judge + 熟人终审 ─▶ 裸档验收)
  ──▶ 差异化与安全阀对齐 ─▶ MaiBot WebUI 五槽位纯文本配置 & 实机联调
```

---

## 核心特性

1. **零假设冷启动向导（`Phase -1`）**
   哪怕尚未导出聊天记录、没有准备任何预处理脚本，Agent 也会先做 5 项最小盘点、给出 QCE 导出参数指引，并在 7 个关键门控节点（`CP-0` ~ `CP-6`）暂停等待确认，不会盲跑报错。
2. **跨不同 Agent 工具无缝接力（`project_state.md`）**
   支持在同一个项目文件夹里自由切换不同 Agent 工具（如编码工具跑清洗脚本 → 高推理模型做蒸馏与 Judge → 快速模型跑盲测）。状态与口头偏好统一沉淀在项目目录的 `project_state.md`，换工具不失忆；自举脚本全部基于 Python 3 标准库与相对路径。
3. **分阶段模型软建议（绝不强制中止）**
   按阶段提供推荐模型档位（蒸馏与 Judge 强烈建议高推理模型；盲测 Actor 建议 Flash / 线上拟用底座），若用户不切换模型，自动启用分批增量蒸馏、逐槽位复核等降级补偿继续推进。
4. **反过拟合与多场景自适应**
   - **稳态 vs 情绪/风格波动双轨**：通过句长分位数（P10/P50/P90）与时间离散度自动分流；波动型自动放宽情绪诱因上下文窗口、蒸馏多状态切换模型、防 RLHF 强行圣母化，并在群聊实装前询问是否加设**情绪安全阀**。
   - **双源 / 纯群聊 / 纯私聊自适应**：原生支持 `dual`、`group_only`（严禁根据群聊脑补私聊，自动切换纯群聊盲测与保守私聊策略）和 `private_only`。
   - **脚本按目标动态自举**：预处理脚本与盲测评分脚本取消硬编码人物阈值，改为先探针识别导出 Schema，再由当前目标的真实 `style_stats.md` 派生指标区间。
5. **Distilly 缺失强制交互门控**
   若当前宿主未安装 [Distilly](https://github.com/titanwings/distilly) Skill，Agent 不会静默跳过，而是暂停反馈并让用户明确选择「先安装 Distilly」或「降级使用内置等价结构」。
6. **三层隔离盲测 + 裸档验收（Clean Ablation）**
   采用「独立双 Actor（私/群隔离）→ 确定性数据驱动脚本 → 独立高推理 Judge + 熟人人工终审」闭环，封版前剥离测试启动词的外挂提醒做裸档盲测，验证母版脱离脚手架后的真实承载力。
7. **MaiBot WebUI 五槽位与轻量高 RP 模型适配**
   将跨场景规则与 WebUI 独立的「群聊提示词 / 私聊提示词」解耦，去除代码壳开箱即粘；针对轻量高 RP 且无 `temperature` 调节的模型，内置**去比喻改肯定句、清空例句防复读、群聊旁观插嘴防抢话、压低私聊 QQ 表情包并激活文字颜文字、`llm`/`rule` 分段按需择优**等策略。
8. **项目级局部覆写 + 收尾受控进化**
   遇到未预见的边角情况时，不硬套也不擅改母 Skill，而是写入项目目录 `run_overrides.md` 局部覆写；仅在实机稳定收尾时，提纯普适共性向用户提案，经审批再反哺母 Skill。
9. **定稿后随时回跳返工与存量项目接管**
   流程非单向一次性：项目定稿后可随时重开并回跳至 Phase 5 / Phase 6 做增量调优或换模型重译（自动保护既有微调成果）；指向缺少 `project_state.md` 的历史存量目录时，自动逆向扫描产物补建交接单而非误走冷启动。

---

## 目录结构

采用「1 主控 + 3 按需参考文档」的渐进式加载结构，Agent 走到哪一阶段再读取对应参考文档，避免上下文膨胀与注意力稀释：

```text
QQChat-Distill/
├── LICENSE                                # MIT 开源协议
├── README.md                              # 本说明文档
├── .gitignore                             # 防误提交聊天记录、映射表与运行态文件
├── SKILL.md                               # 总控向导（name: qqchat-distill）
└── references/
    ├── 01_data_prep_and_scripts.md        # Phase 0–2：QCE 导出、三类 Bot 过滤、预处理脚本自举契约、别名与语序核查
    ├── 02_distill_and_eval.md             # Phase 3–4：多轨自适应蒸馏模板（含降级结构）、三层隔离盲测与数据驱动评分契约
    └── 03_maibot_and_tuning.md            # Phase 5–6：差异化与安全阀、MaiBot WebUI 五槽位转译、实机排障与归档
```

---

## 安装方法

### 方式一：使用 `npx skills` 一键安装（推荐）

```bash
npx skills add mlpoki/QQChat-Distill
```

### 方式二：直接让本地 Agent 自动安装

在 Claude Code、Codex、OpenClaw 等支持 Skill 管理的本地 Agent 中直接发送：

> 请从 GitHub 仓库 `mlpoki/QQChat-Distill` 安装这个 Agent Skill。

### 方式三：手动克隆（GitHub CLI / Git）

将本仓库克隆到你的 Agent 宿主 Skills 目录中（建议目标目录命名为 `qqchat-distill` 以与 `SKILL.md` 中的 `name` 字段保持一致）：

```bash
# 使用 GitHub CLI（通用 Agent Skills 目录：Codex / 兼容宿主）
gh repo clone mlpoki/QQChat-Distill ~/.agents/skills/qqchat-distill

# 使用 GitHub CLI（Claude Code）
gh repo clone mlpoki/QQChat-Distill ~/.claude/skills/qqchat-distill

# 或使用 Git SSH 克隆
git clone git@github.com:mlpoki/QQChat-Distill.git ~/.agents/skills/qqchat-distill
```

---

## 前置依赖与推荐环境

- **Python 3.8+**：用于运行 Agent 按目标自动生成的清洗与盲测统计脚本（**仅依赖 Python 标准库，无需 `pip install` 任何第三方包**）。
- **QCE (QQ Chat Exporter)**：用于导出结构化 JSON / 分块 JSONL 聊天记录（若尚未导出，启动后 Agent 会直接给出推荐参数）。
- **Distilly（可选但推荐）**：如未安装，走到 Phase 3 时 Agent 会暂停并让你选择「现在安装 Distilly」或「降级使用内置等价结构」。
- **MaiBot**：用于实装 Phase 5 产出的 WebUI 五槽位纯文本配置。

---

## 快速开始

### 1. 零基础冷启动
新建一个独立于本 Skill 仓库之外的项目工作目录（例如 `./my-persona-project/`），然后对本地 Agent 说：

> 请调用 `qqchat-distill` Skill，带我从零开始把一位已同意的朋友蒸馏成 MaiBot 人设，本次项目目录是 `<你的项目目录>`。

Agent 会自动进入 `Phase -1` 冷启动盘点，一步步引导你完成 QCE 导出、清洗、蒸馏、盲测与转译。

### 2. 跨不同 Agent 工具无缝接力
中途切换到另一个模型或另一个 Agent 工具（例如切到高推理模型工具执行 Phase 3 蒸馏或 Phase 4 Judge 评审）时，在新工具里发送：

> 请调用 `qqchat-distill` Skill，读取 `<你的项目目录>` 下的 `project_state.md` 和 `run_overrides.md`，从当前进度继续推进。

新工具会自动接续全部进度与你的口头确认偏好，无需重复交代背景。

### 3. 定稿后回跳 Phase 5 / 6 增量调整或模糊反馈排障
哪怕项目已经跑完全流程定稿，日后想微调 WebUI 槽位、修改人设差异化或更换 MaiBot 底座模型，**无需记忆阶段编号**，只需指向同一项目目录直接用自然语言反馈问题：

> 请调用 `qqchat-distill` Skill，打开 `<你的项目目录>`，我觉得目前在 MaiBot 上的效果不太好（可附 1~2 句出戏表现，或直接说明想更换底座模型 / 新增固定称呼）。

Agent 会先结合项目状态与现象做症状分诊，给出通俗可选方案（标明首选推荐与改动范围），经你确认后再核对留存产物做增量修改，不会冲掉此前实机调好的稳定配置。

---

## 关联上游项目、协议与独立性声明

本仓库仅包含纯 Markdown 方法论与 Agent 工作流指令，**不包含、未复制也未代码级链接**下列上游项目的任何源代码，与下列项目无官方从属关系：

| 上游项目 | 仓库地址 | 开源协议 / 附加条款 | 在本工作流中的角色 |
| :--- | :--- | :--- | :--- |
| **QCE (QQ Chat Exporter)** | [shuakami/qq-chat-exporter](https://github.com/shuakami/qq-chat-exporter) | **GPL-3.0** | Phase 0：用户自行导出结构化 QQ 聊天记录 |
| **Distilly** | [titanwings/distilly](https://github.com/titanwings/distilly) | **MIT** | Phase 3：可选调用其 `relationship` 分支执行母版蒸馏 |
| **MaiBot** | [Mai-with-u/MaiBot](https://github.com/Mai-with-u/MaiBot) | **GPL-3.0**（附官方 EULA 与隐私协议） | Phase 5–6：用户自行部署并粘贴五槽位人设配置 |

> 使用者在下载、部署或调用上述任意上游工具时，请自行阅读并严格遵守各自仓库的开源协议、用户协议（EULA）及隐私政策。

---

## 隐私、伦理与免责声明

1. **知情同意原则**：使用本 Skill 采集聊天记录、脱敏分析、生成人设及部署 Bot 前，**必须先获得目标人物本人的明确知情同意**；若计划投入多人公开群聊，须提前确认允许投放的范围。
2. **禁止滥用**：严禁将本工作流用于未经授权收集他人隐私数据、冒充他人实施欺诈、网络骚扰、诽谤或任何违反适用法律法规与平台条款的行为。
3. **身份差异化与安全阀**：若部署的 Bot 与真人原型处于同一社交圈，强烈建议按 Phase 5 做好网名、兴趣重心与“独立好朋友关系”差异化；对情绪高波动人设应按需启用群聊安全阀。
4. **本地数据清理**：请勿在克隆本仓库的目录下存放真实聊天记录；实机调试定稿后，请及时加密归档或彻底删除原始 QCE 导出信息、别名映射表及中间 `slim_*.jsonl` 文件。
5. **免责条款**：本项目基于 [MIT License](./LICENSE) 按“现状（AS IS）”提供，作者不对使用本工作流及其衍生配置所产生的任何直接或间接后果承担责任。
