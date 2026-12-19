---
name: qqchat-distill
license: MIT
description: End-to-end universal wizard workflow for distilling a consented friend's QQ chat logs (exported via QCE) into a high-fidelity Person Profile (via Distilly or user-approved fallback), validating it through 3-layer isolated blind evaluation and clean ablation, and translating it into MaiBot's WebUI 5-slot configuration. Supports zero-prep cold starts, legacy project adoption, post-completion rollback/re-entry to any phase, cross-agent tool relay via project_state.md, steady/volatile and dual/group-only/private-only personas, per-stage model recommendations, and controlled skill evolution.
---

# QQ 聊天记录 → 人格蒸馏 → 隔离盲测 → MaiBot 实装标准工作流（总控向导）

本 Skill 是一套**面向零基础冷启动与跨 Agent 工具接力**的普适端到端方法论，用于将**已获本人同意并脱敏**的 QQ 聊天记录（通过 [QCE / qq-chat-exporter](https://github.com/shuakami/qq-chat-exporter) 导出）蒸馏为高还原度的人格母版，经由三层严格隔离盲测收敛封版后，按需差异化并转译为 [MaiBot](https://github.com/Mai-with-u/MaiBot) WebUI 五槽位配置（**人格设定 / 行为风格 / 表达风格 + 群聊提示词 / 私聊提示词**）。

> **渐进式按需加载原则**：本文件仅承载总控状态机、冷启动向导、停顿门控、跨工具接力与异常演化协议。**进入具体阶段时，按下方路由表仅读取当前阶段对应的 `references/*.md` 文件**，不要提前吞入无关阶段细节。

---

## 一、最高执行铁律（Agent 必须优先遵守）

### 1. 零假设冷启动、存量接管与断点接力（`Phase -1` 三态必走入口）
无论用户是零资料冷启动、中途换工具接力、对已定稿项目回跳返工，还是指向一个未建交接单的历史存量目录，Agent **严禁一上来甩出长篇教程或直接盲跑脚本**，必须先扫描项目目录，按以下三态精准路由：
1. **状态 A（存在 `project_state.md` — 标准接力或定稿后回跳）**：
   - 完整读取 `project_state.md` 与 `run_overrides.md`（若存在），向用户简明汇报“检测到当前进度为 Phase X（或已实装定稿）、最新母版与实装配置版本”，**无需用户复述前情**。
   - 若项目尚未完成且用户未指定阶段：询问是否直接衔接下一阶段；
   - 若项目已标记 `已实装定稿` 或用户提出调整/反馈（哪怕仅是“效果不太好”这类模糊反馈）：直接按下方「三、阶段回跳与返工协议」执行分诊或切入指定阶段。
2. **状态 B（无 `project_state.md`，但检测到 `cleaned/`、`*_final.md`、`maibot_*_config.md`、`style_stats.md` 等存量产物 — 历史项目自动接管）**：
   - **严禁误判为冷启动去走 5 项基础盘点**，也严禁在目录内顺手读取残留的旧版同名说明/旧 `SKILL.md` 文件（始终以当前已挂载的 `qqchat-distill` Skill 为唯一准绳）。
   - 先逆向扫描现有产物文件列表与核心元信息，自动推断项目已完成阶段，**草拟并补建 `project_state.md`**；向用户展示关键摘要请求快速确认（如有未写入文件的口头偏好一并补齐），确认后按用户指定切入目标 Phase；若用户仅提出模糊反馈，则按下方「三、阶段回跳与返工协议」执行分诊。
3. **状态 C（全新空目录 — 零基础冷启动）**：
   - 仅做一次精简的 **5 项冷启动盘点**（每次只问缺失项）：
     1. **授权与投放范围**：是否已征得本人同意？最终计划用在私聊、小圈子群还是公开大群？
     2. **数据源状态**：是否已用 QCE 导出聊天记录？是**私聊 + 群聊双源（`dual`）**、**仅纯群聊（`group_only`）**，还是**仅私聊（`private_only`）**？（若尚未导出，**立刻暂停后续阶段**，读取 `references/01_data_prep_and_scripts.md` 的 Phase 0，仅给出 QCE 极简导出指引，等用户交出文件后再继续。）
     3. **目标画像初判**：目标人物的性格与说话风格更偏 **稳态一致型（`steady`）**，还是 **情绪/风格波动型（`volatile`，如平时短句但上头会长段刷屏、易炸毛或冷场）**？（最终仍以 Phase 1 离散度统计为准。）
     4. **本地环境体检**：确认本地是否具备 Python 3，以及当前宿主是否已安装 `distilly` Skill。
     5. **项目目录确认**：确认本次人物的项目工作目录（后续跨不同 Agent 工具接力时，始终指向此目录）。
   - 完成盘点后立刻在项目根目录生成 `project_state.md`（格式见第五节），此后每完成一个 Phase、发生回跳返工或用户敲定新决策，均须同步更新该文件。

### 2. `distilly` Skill 缺失时的强制交互门控（严禁静默降级）
当检测到当前 Agent 宿主**未安装 `distilly` Skill**（无论是在 `Phase -1` 体检还是走到 `Phase 3` 准备蒸馏时）：
- Agent **必须暂停流程并向用户明确汇报**：“当前工具环境未检测到 `distilly` Skill。”
- 提供两个明确选项请用户拍板，**严禁未经询问擅自降级**：
  - **选项 A：安装 Distilly** — 向用户提供仓库地址（`https://github.com/titanwings/distilly`），暂停当前阶段，等待用户安装完成并告知后继续；
  - **选项 B：降级使用内置等价结构** — 经用户明确同意后，在 `project_state.md` 记录 `distilly_mode: fallback`，改用 `references/02_distill_and_eval.md` 中内置的等价 Person Profile 蒸馏规范继续执行。

### 3. 分阶段「模型选用建议」（软建议，绝不强制中止）
在进入需要模型深度参与的阶段前，Agent 应主动给出下方建议供用户决定是否切换模型或切换窗口；**若用户表示不采用建议模型或手头暂无该档位模型，绝不中止流程**，直接按右侧降级补偿策略平稳继续：

| 阶段 | 建议模型档位 | 推荐理由 | 用户不采用时的降级补偿策略 |
| :--- | :--- | :--- | :--- |
| **Phase -1 ~ 2**<br>冷启动 / 清洗脚本 / 别名核查 | 常规编码 / 通用模型即可 | 以需求对齐和确定性 Python 脚本编写为主，无需高推理额度 | 无影响，直接执行 |
| **Phase 3**<br>人格母版蒸馏 / 提纯定稿 | **强烈建议：高推理 / 旗舰模型** | 需一次吸收 4~6 万字聊天记录，提炼深层反差、多态切换与留白边界，避免把人设写平 | 若用中低推理模型，自动将 `sessions.md` 按时间拆为 2~3 万字/批分次增量蒸馏，减少信息遗漏 |
| **Phase 4 · Actor**<br>闭卷试聊被测方 | **建议：快速（Flash）模型 / 线上拟用底座** | 盲测目的是提前暴露上线真实模型的通病（复读、话痨、背设定）；用顶配模型会掩盖实装掉血风险 | 若用户想测强模型上限或做横向对比，完全兼容，仅在报告中如实记录模型名 |
| **Phase 4 · Judge**<br>独立评审官 | **强烈建议：高推理 / 旗舰模型** | 需挑剔不护短，能拆穿“脚本全绿但本质是短句拼盘 / 照念设定词 / RLHF 强行圣母化”等隐性失真 | 若用轻量模型当 Judge，强制逐条对照 `eval_rubric.md` 核对，并提高熟人人工终审权重 |
| **Phase 5**<br>差异化与 MaiBot 五槽位转译 | **建议：高推理 / 强指令遵循模型** | 需同步落实去比喻、去复读例句、五槽位分工不打架与安全阀控制 | 若用普通模型，改为**逐槽位分步生成 + 用户逐框复核**，防止一次全出漏项 |
| **Phase 6**<br>实机排障与 Skill 反哺提纯 | **建议：中高推理模型** | 需准确区分“人物特例”与“普适共性”，防止污染母 Skill | 由用户人工把关最终反哺提案 |

### 4. 强制停顿门控（Hard Checkpoints）
严禁跳过人工确认一口气跑完全流程，以下 7 个节点**必须暂停等待用户确认**：
1. **CP-0（导出前）**：用户尚未导出数据时，仅输出 QCE 参数指引并暂停。
2. **CP-1（Bot 归类）**：Phase 1 Step 0 扫描完 `manifest` 与疑似 Bot 列表后，暂停等待用户确认 `FUNC / HYBRID / CHAT` 三类 Bot 归类（`private_only` 模式跳过）。
3. **CP-2（语料审计与别名）**：Phase 1 Stage 3 产出初次切片后，暂停汇报体积与抽样，等用户提供 `ALIAS_MAP.txt`、确认第三人称自称/语序习惯与主观印象。
4. **CP-3（Distilly 缺失决策）**：若未安装 `distilly` Skill，暂停等用户选择“安装”或“降级使用”。
5. **CP-4（盲测熟人终审）**：Phase 4 每轮 Judge 产出报告后，暂停交由熟人复核，由用户拍板“继续迭代”“换模型对照”还是“封版母版”。
6. **CP-5（实装前置对齐）**：Phase 5 转译前先与用户对齐差异化、安全阀与 WebUI 现状再落盘。
7. **CP-6（母 Skill 反哺审批）**：Phase 6 任何回写母 Skill 的普适改进提案，必须经用户明确批准才可修改。

---

## 二、全链条阶段路由表（按需读取对应参考文档）

| 阶段 | 核心目标 | 对应参考文档 | 阶段关键产物 |
| :--- | :--- | :--- | :--- |
| **Phase -1** | 冷启动诊断、断点恢复、`project_state.md` 初始化 | 本文件（`SKILL.md`） | `project_state.md` |
| **Phase 0** | QCE 导出参数指导（兼容双源 / 纯群聊 / 纯私聊） | `references/01_data_prep_and_scripts.md` | 原始导出 JSON / JSONL |
| **Phase 1** | 探针检测、按目标动态自举清洗脚本、三类 Bot 过滤、离散度统计与自适应切片 | `references/01_data_prep_and_scripts.md` | `preprocess_chat.py`、`cleaned/style_stats.md`、`cleaned/sessions.md` |
| **Phase 2** | 高频熟人全局别名对齐、统一占位符规范、第三人称自称与标志性语序核查 | `references/01_data_prep_and_scripts.md` | 更新后的 `cleaned/sessions.md`、`ALIAS_MAP.txt` |
| **Phase 3** | Distilly（或用户同意的降级结构）蒸馏母版（稳态/波动 × 双源/纯群聊/纯私聊多轨自适应） | `references/02_distill_and_eval.md` | `cleaned/<slug>_v1.md` |
| **Phase 4** | 三层严格隔离盲测（自动/跨工具手动双模）、数据驱动评分脚本自举、裸档收敛封版 | `references/02_distill_and_eval.md` | `cleaned/test/*`、`cleaned/<slug>_final.md` |
| **Phase 5** | 实装差异化与安全阀对齐、MaiBot WebUI 五槽位纯文本转译与轻量 RP 适配 | `references/03_maibot_and_tuning.md` | `cleaned/maibot_<bot名>_config.md` |
| **Phase 6** | 实机联调排障、受控反哺母 Skill 门控、原始语料安全归档/清理 | `references/03_maibot_and_tuning.md` | 最终稳定配置 + 清理归档 |

---

## 三、阶段回跳与返工协议（Rollback & Re-entry）

本工作流**非一次性单向流水线**。项目即便已在 Phase 6 标记为 `已实装定稿`，日后仍可随时重新打开并回跳至任意历史阶段进行增量调整、换模型重译或追加新语料重馏。

### 1. 模糊反馈分诊路由（Fuzzy Intent Triage）
当用户未指定具体 Phase、仅给出模糊感受或笼统诉求（例如“我觉得目前在 MaiBot 上效果不太好”“聊起来有点怪”“想再微调一下”）时：
- **严禁直接盲改配置文件**，也**严禁抛出一堆阶段编号让用户自己背流程表**；
- **标准分诊动作**：
  1. 先读取 `project_state.md`（及当前实装配置摘要）；若用户描述过于笼统、缺少具体现象，先礼貌请用户贴 **1~2 句出戏聊天片段**或用一句话说明“哪里觉得怪”；
  2. 结合现象对照下表「症状 → 候选阶段映射」，向用户给出 **2~4 个通俗可选方案（标注首选推荐与预计改动范围）**，等用户拍板后再切入对应 Phase 执行：

| 用户常见模糊症状 / 反馈线索 | 首选推荐回跳阶段 | 给用户的通俗选项说明 |
| :--- | :--- | :--- |
| 单点表现瑕疵：私聊狂发表情包、群聊没被 `@` 乱抢话、老复读某几个词、冒出小说旁白、动作语序错 | **Phase 6**（实机排障微调） | 精准只修出问题的单个 WebUI 槽位，不碰其他已稳定配置 |
| 整体壳子 / 模型适配问题：换了新底座模型、觉得整体太僵硬或太油腻、想改昵称/差异化程度、想加或放宽群聊安全阀 | **Phase 5**（增量重译适配） | 基于封版母版与现有配置做增量重译，保留之前调好的有效微调 |
| 核心性格 / 三观还原度偏差：觉得“根本不像本人”、情绪起伏没抓准、母版设定本身就有偏差 | **Phase 4**（母版修订与补测） | 修订封版母版并补跑盲测验收，确认还原度后再联动同步至实装配置 |
| 语料过时或样本偏少：又攒了几个月新聊天记录想补充、想重新调整 Bot 过滤或熟人别名 | **Phase 1 ~ 3**（追加语料重馏） | 备份旧版资产后追加新语料重切重馏 |

### 2. 回跳前置依赖检查表
确认目标回跳阶段后，Agent 必须先核对所需产物是否仍在项目目录中；若缺少前置文件，直接明确告知用户需要补齐或从归档恢复哪份文件，严禁盲跑报错：

| 回跳目标阶段 | 典型使用场景 | 必需留存产物 | 返工执行原则 |
| :--- | :--- | :--- | :--- |
| **Phase 6**（实机联调微调） | 局部吐槽/单槽位修补（如压低表情包、微调群聊插嘴、改固定称呼、新增排障） | `cleaned/maibot_<bot名>_config.md`、`project_state.md`（可选 `run_overrides.md`） | 按 `references/03_maibot_and_tuning.md` 排障表**只改对应槽位**，严禁无故动其他已稳定的槽位，更新 `project_state.md` |
| **Phase 5**（差异化 / 换模型重译） | 更换线上底座模型、调整差异化人设壳、新增或修改安全阀、适配 MaiBot 新版 WebUI 槽位 | `cleaned/<slug>_final.md`、`cleaned/style_stats.md`、`project_state.md`（增量改需现有 `maibot_*_config.md`） | 走「增量返工模式」：复用 `project_state.md` 已确认项，**只向用户确认本次变更点**，保护既有实机微调成果 |
| **Phase 4**（补测 / 微调母版） | 换新模型做盲测对照，或修正封版母版中的细微三观/语序瑕疵 | `cleaned/<slug>_final.md`（或最新 `vX`）、`cleaned/style_stats.md`、`cleaned/test/*` | 以新版本号（如 `v4.3` 或 `final_v2`）迭代验证，定稿后同步判断是否联动更新 Phase 5 实装配置 |
| **Phase 1 ~ 3**（追加新语料重馏） | 过了几个月追加近期新聊天记录、重新调整 Bot 过滤或别名映射 | 原始 QCE 导出包或 `cleaned/slim_*.jsonl`（若已在 Phase 6 清理，提示用户重新导出或从加密归档恢复） | 备份旧 `*_final.md` 后再重切重馏，避免覆盖历史可用资产 |

### 3. 回跳后的状态记录
每次重开回跳时，先将 `project_state.md` 中的当前阶段更新为 `Re-entry: Phase X（原因简述）`，调整定稿后再更新版本与状态，确保后续继续跨工具接力时脉络清晰。

---

## 四、双层灵活适配与受控进化协议（应对未预见的边角情况）

任何固定流程都不可能穷举所有人物与平台特例（如极高冷话极少、全员抽象黑话、非 QCE 语料源、特殊 Bot 框架等）。为同时保证**实战灵活性**与**母 Skill 长期整洁**，严格执行双层分离机制：

### 第一层：项目级局部覆写（执行中绝不擅改母 Skill）
- **何时触发**：任意阶段中，当当前目标或环境的真实情况与 Skill 默认规则冲突时，**严禁硬套规则强行推进，也严禁在任务中途直接篡改本 Skill 目录下的任何文件**。
- **标准动作**：
  1. 暂停并简明向用户说明：“在 Phase X 遇到未覆盖情况 Y → 建议本项目临时调整为 Z → 其余流程照常沿用”。
  2. 获用户确认后，在**当前人物的项目根目录**写入/追加 `run_overrides.md`（记录：生效阶段、冲突原因、本项目替代规则）。
  3. 后续所有步骤（含脚本自举、蒸馏、Judge 评审与 MaiBot 转译）以及**切换其他 Agent 工具接力时**，一律遵循 **「主 Skill 流程 + `run_overrides.md`（局部优先级更高）」** 合并执行。

### 第二层：收尾受控反哺进化门控（Skill Evolution Gate）
- **触发时机**：仅在 Phase 6 实机联调稳定、准备收尾归档时触发。
- **二分类提纯**：Agent 复盘本项目的 `run_overrides.md` 与实机排障记录：
  - **人物特例**（仅适用于该目标的个性、特定群黑话、一次性参数）：保留在项目目录，**绝不写回母 Skill**。
  - **普适共性**（对未来蒸馏其他人物同样有价值的规律，如新模型通病、新语料模式、MaiBot WebUI 槽位变更）：整理成极简修改提案（指明修改哪个文件、拟增改哪几句、是否同步合并旧条款防臃肿）。
- **审批落盘铁律**：仅在用户明确批准后，才可更新本 Skill 目录对应文件；回写时严守三条红线——**永不写入真实私名/QQ号、永不硬编码单一目标的量化阈值、优先合并精简防止文件膨胀**。

---

## 五、跨 Agent 工具接力规范（`project_state.md` 最小契约）

为保证使用者在多个不同 Agent 工具（如不同 IDE 插件、CLI Agent 或网页端协作工具）之间无缝切换操作同一项目文件夹，**项目根目录必须维护 `project_state.md`**，且全部自动生成的脚本均须采用 **Python 3 标准库（零第三方依赖）+ 相对路径解析**，不绑定任何特定宿主或 Shell 语法。

### `project_state.md` 标准模板

```markdown
# 项目交接状态单（Project State）

- **目标代号（Slug）**：`<例如 friend-xxxx>`
- **当前所处阶段**：`<例如 Phase 4 - v2 盲测待人工终审>`
- **数据源模式**：`dual（私聊+群聊）` / `group_only（仅纯群聊）` / `private_only（仅私聊）`
- **人格波动类型**：`steady（稳态一致型）` / `volatile（情绪或风格波动型）`
- **Distilly 模式**：`installed` / `fallback（用户已同意降级）`
- **投放目标与权限**：`<私聊 / 小圈子群 / 公开大群；已获本人同意>`

## 核心路径与脱敏配置（使用项目内相对路径）
- 原始导出位置：`<相对或本地路径>`
- 清洗与切片产物：`cleaned/style_stats.md`、`cleaned/sessions.md`
- 别名映射表：`ALIAS_MAP.txt`（状态：`<未建 / 已确认>`）
- Bot 归类清单：FUNC=[...] / HYBRID=[...] / CHAT=[...]
- 局部覆写文件：`run_overrides.md`（`<无 / 已生效，接力 Agent 必读>`）

## 迭代与验收记录
- 当前最新母版：`cleaned/<slug>_vX.md`（是否封版：`<否 / 是>`）
- 历史盲测记录：
  - `v1` | 模型：`<Model>` | 评分：`<X.X/5.0>` | 关键问题：`<简述>`
- 实装配置产物：`cleaned/maibot_<bot名>_config.md`（状态：`<未开始 / 实机联调中 / 已定稿>`）

## 用户口头确认的关键偏好（跨工具严禁丢失）
- `<例如：保留极短感叹词自然分行呼吸感，不强行合并>`
- `<例如：转译层昵称设为 XX、仅用单字自称，保留原型为重要好朋友关系>`
```
