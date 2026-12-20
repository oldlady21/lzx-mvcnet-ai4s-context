---
name: mieeg-ai4s
description: 在 MI-EEG 仓库中启动、恢复或审阅已登记的 AI4S Program，按唯一 Prompt Index 路由。
---

# MI-EEG AI4S

外审触发、联合审查与复用按 `ai4s/prompts/EXTERNAL_REVIEW.md`：普通探索不例行外审；高风险设计/实现按需复核；正式 Claim 联合审计一次，保留两份职责报告及真实 trace。已有冻结合同的明确要求保持有效。

## 外部审查后端与材料授权

科研构思、对照设计和研究取舍需要第二意见或定向复核时，按[科研交叉思考](EXTERNAL_REVIEW.md#科研交叉思考)经 `agy-cli-collab` 调用 Neon High。其他新外审也统一走该 Skill 的 `review` 路径，依任务选择模型并遵循项目材料授权和平台审批。既有冻结合同保留原 reviewer 绑定；绑定退役后端且尚未完成的审查记 pending，更换审查者须单独批准。


只在用户明确调用 `$mieeg-ai4s` 时使用。工作根目录为 `./`。这是入口路由；研究与执行规则由仓库中的活动提示词链、Program 和冻结合同维护。

1. 读取 `ai4s/PROMPT_INDEX.yaml`、对应 Program 的 `PROGRAM.yaml`、`research/STATE.yaml` 和 `research/EVIDENCE_INDEX.yaml`。绑定精确 Program、活动 operation/Run 与合同。历史 imports 和当前 round_evidence 都是证据入口；不只读取 anchor 或 last_decision。
2. 只使用该 Program 的 `active_chain`；草案不授予执行权限。新工作读取唯一 Prompt Index 所指向的活动链 L1/L2/L3；旧 campaign、Run、operation 和冻结续接读取其显式版本绑定，核对保留的单条及追加历史绑定。新链读取其 L1/L2/L3、runtime_controller；索引与 Program 不一致则阻断。控制器路径从 Program 读取，不固定旧版本。
3. 所有 Program 均使用 `scripts/ai4s/program_controller.py --program <program> guard`；原 MVCNet/DSAINet CLI 只作为共享控制器路由。目录入口与历史内容处置先读 `ai4s/README.md`。不调用已退休的旧 Bundle 生成器。
4. 查询用 `next-action`（旧 DSAINet 用 `status`）。`resume-plan` 可能写状态，不能作为纯查询。除非用户明确要求，不创建 Goal 或 heartbeat。
5. 新 v3 链依 `ai4s/prompts/TRANSACTION_RUNTIME.md` 执行。研究入口遵循“论文问题→可证伪干预→最小配对检验→结果去向”；已有 campaign 授权内的技术检查、运输与 intake 不增加人工确认门。科学 pilot 完成后必须 verified intake、分析、登记决策，才可冻结下一 Transaction；DISCOVER_NEXT 不授权实验。
6. 旧活动 operation/Run 不补写 Transaction 字段。断线先核对同一 Run，按原路径 fetch → verify → intake。提示词升级保留活动 operation/Run 的精确原绑定。旧行为参考归档 `ai4s/_work/migration_20260905/before/external/mieeg-ai4s-SKILL.md`，其中旧常量不得覆盖当前合同与用户授权。
7. start/resume 不扩张权限。远端上传和启动须有明确授权；“继续”只续接已有授权。新 campaign 使用 `continuation_policy_version=evidence_to_design_v1`，新执行授权需要完整 `research_scope`（`question_id`、`data_scope_id`、`allowed_stages`、`allowed_module_ids`、`allow_new_module`），新合同的 `governance_binding` 绑定 chain/policy/campaign/question/data。缺字段的旧对象保持旧规则；后继候选还必须给出 intervention_id、contrast、next_stage 和 source_evidence_ids，字段存在不等于获得训练权限。暂停只阻止后续派发，不杀现有任务。结果、技术证据、科研决策和论文主张分开记录。

治理与迁移状态见 `ai4s/_work/migration_20260905/IMPLEMENTATION.md`。报告已实现、已验证、已激活、真实 GPU 验收分别是什么，不将提示词草案称为已运行流程。

## 新方向构思的限定调用

按活动链 L2 的具体构思触发条件与直接推进例外选路，默认使用 `idea-creator` 的构思部分；先完整读取其 SKILL.md，再传精确 Program／实现、总览相关的基模理解、允许用于选型的本地认识、相关反例与旧案、未决问题、来源指针、输出目录及停止点。关键基模事实依 L2 首次核对规则处理，已有适用核对直接复用。原论文的问题列表是启发，允许质疑作者解释和当前拟议主张，不作为候选白名单。

MVCNet 与 DSAINet 的新委托按[选题、验证与串行续接规则](../README.md#mvcnet-与-dsainet-的新研究委托)比较构思结果。

**正式文献库已启用按需检索。** 构思新方向、寻找机制近邻或选择关键对照时，主 Agent 自主判断外部证据能否改变当前取舍，可直接查询 [refs/papers 正式库](https://github.com/oldlady21/lzx-mieeg-ai4s-context/blob/main/refs/papers/_index/PUBLIC_SEARCH.md)。已有 Program 证据、精读卡或上轮已核实的定位足够时直接推进，无需逐轮检索或记录跳过理由。

**新构思怎样使用文献**

仅在活动 L2 已触发、尚未绑定旧设计的新构思或选题复核中使用下列方法。现有 campaign、研究、Run、operation、冻结续接和结果验收沿原记录进行，已选候选无需重做。沿用 L2 的直接推进、复用和停止例外。以下检索不增加外审、实验或审批门。详见[构思示例与适用条件](../references/LITERATURE_IDEATION.md)。

1. **先提问题。** 保留真实输入、训练和部署限制，写清要区分的解释，第一轮暂去基模名、指定算子和上轮推荐答案。选题复核时指出一个一直被保留的前提，例如“两路必须交互”。决定保留还是放开它需要什么观察？既有正信号要保护，不能为了换路线而放弃有价值的验证。
2. **按解释检索。** 先用 `explore --problem`，按缺口考虑直接近邻、其他路线、跨领域类比、反例和强简单对照。用具体术语表达每个视角，不能把同一个问题复制五次。仅命中宽泛词、结果集中或零命中时，换成可观测量、输入与算子再查；仍无依据就保留缺口。收到协议或消融问题时使用下表的专用入口。已有定位足够时不重查。
3. **回到宿主。** 以 `inspect-mechanism` 和原文核查实际干预、比较、数据角色与限制。把论文事实、迁移设想和本地证据分开。将能改变取舍的事实及反例、可检验预测、关键对照与旧案边界交给构思阶段。论文名、被引量、算子数与召回条数不作候选排序依据。多篇论文若依赖同一信息路径、给出相同预测且由同一对照判别，就合并该解释。候选仍相似时，比较保留前提的最强简单方案和放开前提后能产生不同预测的方案，必要时收束。
4. **只留决定。** 文献改变选择时在原 brief 留一两句，保留关键查询、论文 ID、版本/页表、改变了什么判断及哪项比较会使其撤回。复用旧依据可直接回链。引用基模、沿用本地代码和重新借鉴机制分别说明，不能按论文出现次数惩罚基模或强参照。多路命中、卡片和同一论文各版本共用一个来源。检索失败沿原总账和 PDF 继续，不能把未覆盖写成无先例。

各 Program 在构思、核对协议或设计对照时，按当前待决问题选用相应入口，可单独使用其中一项。

| 需要作出的判断 | 优先使用的入口 | 核对重点 |
|---|---|---|
| 原论文结果能否与本轮协议比较？ | 用 `query-facts` 按数据集、划分和目标被试数据用途筛选协议事实。 | 沿字段的原文定位核对训练、选模和测试分别用了哪些人、会话或试次，再决定比较范围。 |
| 已发表的消融能否排除当前的简单解释？ | 用 `search-text` 查已解析论文的实验章节。已知论文时用 `--paper` 限定，定位消融表时加 `--tables-only`。 | 对照表头、脚注与方法段，查清移除了什么、两臂保留哪些输入、参数或训练机会。 |
| 新机制与哪种已有方法最接近，哪项对照能区分它们？ | 开放问题用 `explore`，已知定位用 `search`；用 `inspect-mechanism` 查看适用条件、消融和不同证据。按需用 `search-text` 定位方法段或用 `citations` 追踪来源。 | 比较实际信息路径与可观察预测，区分论文已验证的效果和向本 Program 迁移的假设。 |

只有核实的文献事实确实改变了设计、对照或其适用范围时，才在现有 brief 留一句依据。例如：“[论文 ID、版本或路径，页码或表号] 的两臂同时改变了输入和融合位置，因此本轮固定输入，只比较融合位置。”已有证据足够时直接推进。

确需扩大召回或定位指定 PDF 时，再用[原文检索](../references/lab_literature_lookup.py)。库内无命中仅说明本地覆盖有限；正式查新沿用既有触发条件。以下命令从仓库根运行。

```powershell
$researchPython = '[REDACTED_MACHINE]'
& $researchPython -B -X utf8 ai4s/references/paper_library.py explore --problem '粗时间定位和细时间读数是否应分开处理' --near '多尺度 注意力' --alternative '小波 状态空间' --simple '多尺度 池化' --brief --limit 8
& $researchPython -B -X utf8 ai4s/references/paper_library.py inspect-mechanism wavessm
& $researchPython -X utf8 ai4s/references/paper_library.py search '梯度 多损失' --limit 3
& $researchPython -X utf8 ai4s/references/lab_literature_lookup.py 'global local decoupling'
& $researchPython -X utf8 ai4s/references/lab_literature_lookup.py 'ablation gated memory' --paper '06-ai-methods/01-architecture-theory/03_2026_CVPR_局部卷积与全局记忆解耦.pdf'
```

**试点检索入口（协议结构化筛选与已解析全文检索）：** 当需要按数据集、划分方式或目标被试数据用途做协议初分组，或在已解析论文的正文/表格深处定位细节时，可直接调用以下试点命令（与现有总账共用 `refs/papers/_index/search.sqlite`，无需额外运行环境）。返回结果仅提供协议初分组与原论文原生报告值，仍须按返回页码/引句核对测试会话、试次范围与预处理细节，不替代本地 UEP 复跑或授予实验权限；标注 `visual_table_manual` 的非文本表格数值依赖人工视觉复核。

```powershell
& $researchPython -X utf8 ai4s/references/paper_library.py query-facts --dataset BCI-IV-2a --split loso --pack protocol
& $researchPython -X utf8 ai4s/references/paper_library.py search-text 'euclidean alignment online' --limit 5
& $researchPython -X utf8 ai4s/references/paper_library.py search-text 'ablation' --paper dsainet --tables-only
& $researchPython -X utf8 ai4s/references/paper_library.py citations dbconformer
```

调用方已准备的上下文替代 Phase 0/1 的重复准备，采用 Phase 1.5 多视角、Phase 2 构思及 Phase 3 合并。跳过 standalone 的 wiki rebuild、pilot、完整评审／报告、wiki 写入和自动后续阶段。输出回原 research 目录／brief，记录实际 `adapted` 范围与产物引用；技能不可用时主 Agent 可完成等价构思并如实注明，不假称已调用。

Foundry 继续仅由用户独立调用，使用同一来源入口；用户选择后才交接 Program，不自动创建研究或获得实验权限。同问题、来源及范围已覆盖的构思复用，新证据或问题实质变化时只补变化部分。贡献核对、限定查新及独立科研反驳按 L1／EXTERNAL_REVIEW 的条件触发，不串成每轮必经技能链。

## wait-what 项目解释规则

本节只约束通用 wait-what 的项目解释任务；不调用 AI4S 运行入口，不启动或恢复任何 Run。

Re-pitch the current object without changing it. Stay in the current conversation. Do not open a task, delegate review, score the idea, alter a contract, authorize an experiment, or upgrade evidence.

### Build the context bundle

For an AI4S research object, bind the exact Program and its baseline implementation first. Read context in this order:

1. `ai4s/PROMPT_INDEX.yaml`, the exact Program `PROGRAM.yaml`, `research/STATE.yaml`, and `research/EVIDENCE_INDEX.yaml`;
2. the exact frozen Transaction, EVALUATION_PLAN.yaml, research card, decision, evidence, round, or Run cited by the user; for a Claim ID, read its Program research/CLAIM_LEDGER.yaml revision when present;
3. applicable `AGENTS.md` for terminology and boundaries; only for a formal candidate's selection audit, benchmark, or claim confirmation, also read `ai4s/prompts/EVALUATION_EVIDENCE.md`;
4. only directly cited supporting artifacts, such as the relevant contract, verification record, analysis, protocol, or decision entry.

An AI4S Program is one baseline implementation with multiple research objects. Do not infer an object from recency, switch Program, or import unrelated project documents. Prefer targeted sections over loading whole large files when the needed section is explicitly identified.

Use this precedence when explaining the object:

```text
exact Program object and frozen contract
> Program state and evidence index
> evaluation-evidence and protocol rules
> directly cited supporting artifacts
> conversational shorthand
```

The frozen contract fixes what is being explained. The active chain and current authorization govern permitted actions; `STATE.yaml` governs runtime, the frozen contract/plan governs scope, and `CLAIM_LEDGER.yaml` is the sole authority for per-Claim judgement. A runtime or benchmark-completion status cannot replace Claim review; explanation does not activate an object or grant an action. When an old chain is active, use its frozen records and do not apply newer evaluation rules.

For a historical proposed object, use its exact `research_cycle.md`, frozen contract, and directly cited historical artifacts. It is explanation-only: do not invoke the retired skill, bind a new cycle, or revise historical state. Do not silently repair a conflict; explain the frozen meaning and name the discrepancy.

### Explain the idea

Write the explanation in the user's language; use Chinese for MI-EEG user-facing output. Use plain, concrete wording and preserve exact identifiers, formulas, paths, metrics, and protocol names when they matter.

Cover these seven points:

1. what problem remains in the baseline;
2. the one module-level change being proposed;
3. why that change might help;
4. the first fair, discriminating comparison;
5. the largest risk or confounder;
6. the exact scope that a negative result would close;
7. what is not yet claimed.

Separate established context, frozen hypotheses, and untested expectations. Do not turn literature inspiration, diagnostics, check/smoke output, or discovery evidence into a confirmed claim.

### Return provenance

Include a compact context manifest with:

```yaml
context_primary: <frozen-contract-path-and-version>
context_supporting: []
context_excluded: []
context_gaps: []
```

For AI4S, set `context_primary` to the exact Program object and frozen contract when applicable. For historical proposed explanation, set it to the exact historical object. Mark `degraded` only when a source needed to explain one of the seven points is actually missing or contradictory; mark `blocked` only when the exact object cannot be resolved safely.

For a standalone conversational re-pitch with no frozen research contract, use the last user-visible answer and the directly relevant current-conversation context, state any missing context briefly, and explain the same object more simply.

