# AI4S 工作入口

AI4S 按基模设置 Program，每个 Program 可以容纳多个 research。母项目维护论文问题、共享评估协议和写作，Program 在各自的活动链与授权范围内推进研究。当前 L1/L2/L3 组合以 [Prompt Index](PROMPT_INDEX.yaml) 为准，具体运行看 State，证据看 Evidence Index，需要正式判断某项 Claim 时再查适用的 Claim Ledger。

Foundry 独立生成候选，由用户选择后交接给相应 Program。用户也可以直接提出研究方向。Foundry 的交接不会自动创建 research 或启动实验，历史 proposed 流程只用于追溯原有记录。

| Program | 配置 | 运行状态 | 证据 |
|---|---|---|---|
| MVCNet | [PROGRAM](programs/mvcnet/PROGRAM.yaml) | [State](programs/mvcnet/research/STATE.yaml) | [Evidence Index](programs/mvcnet/research/EVIDENCE_INDEX.yaml) |
| DSAINet | [PROGRAM](programs/dsainet/PROGRAM.yaml) | [State](programs/dsainet/research/STATE.yaml) | [Evidence Index](programs/dsainet/research/EVIDENCE_INDEX.yaml) |
| OTA | [PROGRAM](programs/ota/PROGRAM.yaml) | [State](programs/ota/research/STATE.yaml) | [Evidence Index](programs/ota/research/EVIDENCE_INDEX.yaml) |
| DBConformer | [PROGRAM](programs/dbconformer/PROGRAM.yaml) | [State](programs/dbconformer/research/STATE.yaml) | [Evidence Index](programs/dbconformer/research/EVIDENCE_INDEX.yaml) |
| SST-DPN | [PROGRAM](programs/sstdpn/PROGRAM.yaml) | [State](programs/sstdpn/research/STATE.yaml) | [Evidence Index](programs/sstdpn/research/EVIDENCE_INDEX.yaml) |

## 每次任务的读取顺序

日常问下一步用 `python scripts/ai4s/program_controller.py --program <program> next-action`，避免展开整个 State。按绑定版本取 [L2 v5.1](prompts/LEVEL2_EXECUTION_v5.1.md#1-绑定对象读取当前需要的证据) 或 [v5.0](prompts/LEVEL2_EXECUTION_v5.0.md#1-绑定对象读取当前需要的证据) 的对应步骤。MVCNet 新多库历史可能只含判决摘要，按[完整判决读取](programs/mvcnet/PROJECT_PROMPT_v5.1.md#4-实现判读和续接)核原件。恢复备份须包含 Evidence Index 和引用的判决原件。

干净 checkout 提供提示链、Program 配置、共享执行代码与离线测试。接续现有研究时，从该 Program 的可核验备份恢复与目标 Run 对应的 State、Evidence Index、冻结合同及其清单所需产物，再按原绑定核对。离线接口测试可直接运行 `python -B tests/run_ai4s_transaction_regression.py --suite interfaces`。

1. 从 `PROMPT_INDEX.yaml` 找到 Program 条目，结合 State 中所选对象的身份选链：新设计用 active_chain；已有 Run／operation／冻结续接用其精确旧工作绑定。共享 L1/L2 本轮只读适用版本，模型差异查对应 L3。
2. 查运行时读取 `PROGRAM.yaml` 与 `research/STATE.yaml` 的 active_run、active_operation、campaign/续接身份；查结果时用 `research/EVIDENCE_INDEX.yaml` 的精确 evidence ID。由这些引用定位合同、准备记录、staging 或 intake，不从目录新旧或标题猜当前对象。
3. 只读取所选对象及核验所需的直接引用。先用 [历史路径映射](archive/PATH_MAP.json) 解析旧路径。历史 staging、Run 或其他机器产物在本地缺失时，按[外盘归档资产指南](../docs/ASSET_ARCHIVE.md)查对应索引、清单和批次回执。缺少明确路径时，在该 Program 内按文件名查找。
4. 部署准备按 `prompts/TRANSACTION_RUNTIME.md` 的“包内资源策略摘要”与“新启动接口的离线验收”；查新包实际资源字段及源码身份先读包内 `RESOURCE_POLICY_SUMMARY.json`，异常再核对冻结合同与所列 runtime。摘要缺失的旧包沿其原合同/源码读取，不现场改包补摘要。
   各 Program 新合同冻结前运行 `python scripts/ai4s/transaction.py validate-new --contract <合同路径>`；缺少精简回传策略会阻断冻结续接、打包和新 Run 登记。按该文档“精简回传”填写实际分析依赖；全 Program 历史实验归档/本地清理使用 [全库执行提示词](prompts/ALL_PROGRAMS_HISTORICAL_CLEANUP_AGENT_PROMPT.md)。覆盖实际目录与索引外实验，不限 checkpoint、大文件或 Lab10 匹配项；盘点清单仅作定位，保留端及消费者仍逐项核验。
   字段、返回结构、遥测补写或来源子清单发生变化时，按 runtime“字段接口与产物闭环”验证实际生产者到消费者，运行原统一入口的 `--suite interfaces`；通用接口通过不替代 Program 专属分析／复用分支覆盖。近期案例与修复见 [_work/retro_field_contract_20261028/REPORT.md](_work/retro_field_contract_20261028/REPORT.md)。
5. 用 `python scripts/ai4s/program_controller.py --program <program> next-action` 查动作。摘要、日志和解释均不授予执行权限；按原授权及冻结规则推进。

先确认本次使用的 L2。按绑定版本查选题与多库前筛、收尾及预测检查。[v5.1 选题](prompts/LEVEL2_EXECUTION_v5.1.md#多库前置筛查) · [收尾](prompts/LEVEL2_EXECUTION_v5.1.md#6-把结果转成认识与下一项行动) · [预测检查](prompts/LEVEL2_EXECUTION_v5.1.md#回收后的预测一致性) · [v5.0](prompts/LEVEL2_EXECUTION_v5.0.md#多库前置筛查)。绑定 v4.5 的工作从[分阶段比较](prompts/LEVEL2_EXECUTION_v4.5.md#从问题选择最小比较)与[选题复核](prompts/LEVEL2_EXECUTION_v4.5.md#串行探索中的选题复核)判断潜在贡献和上一轮反例的适用范围。涉及新队列或人员扩展时，先核对[共享人员保护边界](references/CONFIRMATION_COHORTS.md)。[v5.0 预测检查](prompts/LEVEL2_EXECUTION_v5.0.md#回收后的预测一致性) · [v4.5 预测检查](prompts/LEVEL2_EXECUTION_v4.5.md#回收后的预测一致性)。把改变判断的认识合并回原主题。[MVCNet 研究总览](programs/mvcnet/research/CURRENT_UNDERSTANDING.md) · [DSAINet 研究总览](programs/dsainet/research/CURRENT_UNDERSTANDING.md)。其他活动或冻结链仍按各自版本执行。

### v4 追加核验与阶段汇报

本节用于绑定 v4 共享执行规则的新工作和未冻结研究复盘。冻结工作按精确原链、合同和授权执行。

- **追加核验前先说明它会改变哪个决定。** 在现有 brief、分析记录或进度汇报中，写明待决问题、要补齐的证据缺口，以及不同结果各自会怎样改变去留、设计、主张范围或原定资格判定。能用既有证据决定就直接收尾。正反结果都不会改变决定时，保留已有认识并停止追查。
- **有明确决策价值时完成整组必要核验。** 在现有授权、数据角色、预算及冻结边界内，自主完成足以作出该决定的检查和复算。用已有覆盖排除重复工作。达到预定证据或停止条件后，直接登记决定，并进入已获准的下一项行动。新异常只有会改变决定才继续查；确缺数据、权限或额度时，说明具体阻塞和停点。
- **阶段汇报先给四项。** 当前研究问题、所在阶段、已做决定及其依据、当前停点。若继续，注明唯一下一项行动和完成条件；若暂停或结束，注明恢复条件或已关闭的范围。技术细节放在四项之后，复用原 brief、结果或交接记录。

MVCNet 和 DSAINet 均已接入 Transaction v2。接入不启动实验；当前状态仍以 State 为准。旧 VOGD operation 已按用户授权关闭，未记为 verified intake 或科学负结果。

## 新 Program 如何选择第一项和后续主创新

新基模按[项目接入](prompts/PROJECT_ADMISSION.md)指定的共享版本准备候选链，核验后交用户确认。已有 Program 的新工作由 [Prompt Index](PROMPT_INDEX.yaml) 选链，具体宿主、数据与比较由各自活动 L3 落实。

1. 尚缺第一项主创新时，从目标应用条件和判别问题选题。可沿原模型改进模块、重组架构或独立设计完整方法。选题同时看能否形成独立论文贡献、成败能增加什么科学认识，以及用什么公平参照检验。
2. A 已可作为宿主时，固定 A，选择另一项有独立预测的核心问题。只有指出 A 在哪种条件下仍会失效，才据此选择更能区分解释的开发库，并预留原优势库的回测。强对照若追平候选，就按证据收窄机制解释。
3. 核心方法已足以支撑论文时，集中复核并收敛。训练配比、稳定性或效率等辅助项最后按完整核心方法上的边际价值决定去留。

### MVCNet 与 DSAINet 的新研究委托

本节适用于 MVCNet 与 DSAINet 的新委托。分别读取 [Prompt Index](PROMPT_INDEX.yaml) 登记的活动 L3，确定各自的研究主线。按当次任务确定可做的阶段、数据、预算与交回点。仅设计、仅核查、暂停或只上传均按用户指定范围执行。已有委托和冻结工作沿用原约定。

- **选下一项。** 在原 brief 说明潜在贡献、实际作用范围、最强简单替代与各结果会改变的决定。只问整体效用，默认宿主与候选两臂。归因影响本轮去留，同期加入决定性控制。复核与独立确认按问题分别安排。各阶段核对真实判定入口，不因首轮减臂降低效用、风险或完整性要求。
- **MVCNet 新研究。** [L3 v5.1](programs/mvcnet/PROJECT_PROMPT_v5.1.md)从紧凑解码器保留、学习和使用哪些判别信息选题。按论文问题选择强参照，检验 VCN-P1 上的新增量时才固定 S0。通用主创新首次正式训练覆盖适用且获准的核心开发条件，局部问题按需限定。先查[研究判断](programs/mvcnet/research/CURRENT_UNDERSTANDING.md#当前研究判断)、[执行入口的适用范围](programs/mvcnet/PROJECT_PROMPT_v5.1.md#4-实现判读和续接)和[V5 多库开发入口](programs/mvcnet/development_multidataset_v5/README.md)。
- **DSAINet 新研究。** [L3 v5.1](programs/dsainet/PROJECT_PROMPT_v5.1.md)从判别信息的学习、保留和利用选题。通用主创新首次正式训练默认[同时检验 001 和 PhysioNet MI](programs/dsainet/development_multidataset_v5/README.md)，先看分库效用与损害，再决定扩大、定向培育或收束。局部机制、简化参照和同人应用按待决问题限定范围。单库原入口保留[源侧配方开发](programs/dsainet/development_recipe/README.md)、[九折效用比较](programs/dsainet/development_utility_v2/README.md)、[CO 开发协议](programs/dsainet/development_co/PROTOCOL.md)和 [B0 核验](programs/dsainet/baseline_reuse/README.md)。
- **选验证方式。** 冻结保真直接检验候选的预测时，才用它决定科学去留，例如检验低成本替换能否保住某条判别信息。效应依赖共同学习时，零训练只核查必要前提，如输入线索可观测、干预生效、对照匹配。数据合格、有可证伪预测和必要对照后，按 Program 当前绑定的 L2 第 2 节设计最小比较，训练规模随问题确定。零步接线、梯度或恒等回退通过只说明技术可行。
- **串行续接。** 在获准自主寻找候选时，一次推进一项。候选失败就登记其关闭范围；只要仍有可区分的新预测，实际开始下一项，续接限于已获准的阶段。例如仅授权构思时只推进设计。若只是换算子却仍在检验同一个预测，先结合历史反例换一个解释。允许的证据和资源已无法区分剩余解释时，说明试过什么、缺什么以及重新推进的条件；连续失败次数本身不决定整项委托的去留。
- **模型分工。** GPT-6.2 Sol High 负责日常构思（提出备选、整理历史反例）、执行已定核查、判读结果并给出去留建议。进入具体 idea 设计、选定关键对照或决定候选去留时，由 GPT-6.2 Astra High 担任主 Agent，依据证据作决定。定案后的日常工作交回 Sol High，出现下一个研究决策时再由 Astra High 主持。
- **执行方式。** 宿主支持切换主模型时按上述阶段切换。主模型在会话内固定时，可用 Astra High 主会话串行委派 Sol High 完成日常工作并回收证据，沿同一委托推进。若当前是 Sol 主会话且无法切换主模型，到决策点时带着待决问题、关键证据和备选对照交接给 Astra High 主会话；按实际执行者记录。外部第二意见及机制反复或关键证据冲突时的定向复核仍由 Neon High 承担，见[科研交叉思考](prompts/EXTERNAL_REVIEW.md#科研交叉思考)。
- **按授权交回。** 首个达到有限训练资格的候选，按当次授权推进。若停点是训练前，交回证据、关键对照与最小训练方案。仅授权上传时核实上传回执即交回。授权到派发时，完成冻结、资格与派发；若只有上传回执或远端状态未知，继续核对同一 Run。核验已运行或按合同合法等待资源后，交回 Run ID、实际状态和只读监测入口；核验确实受阻时报告最后已知状态及缺口。若已授权到结果判读，则继续到约定停点。

## 正式评估与版本激活

**追溯同版修订。** `chain_id` 标识绑定关系，`prompt_chain.py` 检查身份、父版本和路径。原地修订时，在当次验收材料中保留修订前后的正文与 SHA-256，注明适用范围。已有启动记录优先用于核对当时的正文，缺失的摘要记为未知。[V5 修订核对与快照](_work/workflow_review_20261229/PLAN.md#版本留痕) · [同版清理前后回执](_work/workflow_cleanup_20261230/REPORT.md) · [精简后的科研规则修复与核验](_work/workflow_prompt_repair_20261230/REPORT.md)。索引的 `implementation_readiness` 按所引验收范围解释，单轮依赖、实机资格和授权查当轮合同与回执。

当前活动链以 Prompt Index 为准。正式候选的选择审计、benchmark 和 Claim 判断按 `prompts/EVALUATION_EVIDENCE.md` 执行，普通探索不建立正式评估台账。外审何时触发、如何联合审查及复用，见 [`prompts/EXTERNAL_REVIEW.md`](prompts/EXTERNAL_REVIEW.md)。普通探索不例行外审，高风险设计或实现按需复核；正式 Claim 采用一次覆盖完整的联合审查，并保留两份职责报告和真实 trace。冻结合同已有的审查要求继续有效。

MVCNet 与 DSAINet 的新工作按索引选择父链。[MVCNet L3 v5.1](programs/mvcnet/PROJECT_PROMPT_v5.1.md)、[DSAINet L3 v5.1](programs/dsainet/PROJECT_PROMPT_v5.1.md)。共享 [L1 v5.1](prompts/LEVEL1_RESEARCH_v5.1.md)、[L2 v5.1](prompts/LEVEL2_EXECUTION_v5.1.md) 以有合理创新性和实测竞争力的完整模型为首要目标。[v5.1 核验](_work/workflow_v51_20261230/REPORT.md)。v5.0 工作按[原 L1](prompts/LEVEL1_RESEARCH_v5.0.md)、[原 L2](prompts/LEVEL2_EXECUTION_v5.0.md) 和原绑定 L3 续接。[MVCNet v5.0 核验](_work/mvcnet_v5_20261226/VERIFICATION.md) · [DSAINet v5.0 核验](_work/workflow_v5_20261226/VERIFICATION.md)。MVCNet 已绑定 v4.7 的对象继续使用 [L1 v4.3](prompts/LEVEL1_RESEARCH_v4.3.md)、[L2 v4.5](prompts/LEVEL2_EXECUTION_v4.5.md) 和 [L3 v4.7](programs/mvcnet/PROJECT_PROMPT_v4.7.md)。[前期核验](_work/workflow_first_batch_20261213/VERIFICATION.md)。DBConformer、OTA 和 SST-DPN 继续按其原活动链工作。已有 campaign 与冻结工作按登记的旧绑定续接。[当前活动索引](PROMPT_INDEX.yaml) · [配方开发实施核验](_work/architecture_maturation_20261210/VERIFICATION.md) · [架构与协议入口核验](_work/workflow_strategy_20261209/VERIFICATION.md) · [上次核验](_work/shared_v41_20261204/REPORT.md)

2026-11-17：DSAINet、MVCNet 与 DBConformer 的新工作默认链先后激活 v4.0。各 Program 的当前版本查 [Prompt Index](PROMPT_INDEX.yaml)，既有 campaign、冻结 Run 和执行授权按精确绑定读取。见 [v4.0 离线验收](_work/prompt_v4_design_20261116/REPORT.md)与 [v3.4 激活验收](_work/prompt_v34_implementation_20261111/ACTIVATION.md)。

2026-10-29：L1/L2 与五 Program L3 v3.3 已交付。MVCNet、DSAINet、SST-DPN 的新工作链已激活；OTA 后经用户明确授权、旧 SPAR 本地完整性复核与历史收尾，亦已激活 v3.3，继续暂停。DBConformer 在 SBN-R1 收尾后，依用户明确指令完成空闲边界检查并激活 v3.3，继续暂停，本轮仅下一方向设计。旧工作、合同及预算保持原绑定，没有新实验授权。当前详情以 Prompt Index 和 State 为准；[初始实施与验收](_work/prompt_v33_implementation_20261029/REPORT.md)、[OTA 后续激活](_work/ota_v33_activation_20261029/REPORT.md)、[DBConformer 接入与研究设计](programs/dbconformer/research/reassessment_v33_20261029/research_brief.md)。

新工作读取索引指定的 L1/L2/L3，已有工作按精确旧绑定收尾。

2026-09-19：DBConformer、SST-DPN 已按用户选择接入 v2.1。历史基模与研究边界随各自 Evidence Index 引用，初始未创建 campaign 或启动实验。接入验证见 `_work/baseline_program_admission_20260919/REPORT.md`。

### v4.0 激活检查

`python scripts/ai4s/activate_evaluation_governance.py --program <program> --target-version 4.0` 生成只读预览。激活前须满足空闲边界、就绪检查及完整父绑定；存在活动 Run、operation、待续接或未收尾 campaign 时，检查会阻断。获准时使用 `--apply` 切换该 Program 的新工作默认链。激活不改 State、历史合同或实验权限。再次切换前重新核对状态和授权。

基模理解、可用的历史认识、反例与未决问题从各 L3 的唯一研究总览入口读取。新方向构思按活动 L2 和 `prompts/MIEEG_AI4S_SKILL_ROUTER.md`；明确的高价值下一步直接推进，Foundry 仍独立调用。

[正式文献库](https://github.com/oldlady21/lzx-mieeg-ai4s-context/blob/main/refs/papers/_index/PUBLIC_SEARCH.md)是各 Program 共享的外部研究依据。Program 的历史记录说明本地已经试过什么、哪些解释仍然成立；文献库补充其他研究提出过的机制、区分这些机制的对照，以及结论成立的实验条件。构思时可以从其他领域借来一个能产生不同预测的解释，也可以用最近邻工作检验候选的创新之处。迁移到当前基模后是否有效，由本地实验判断。具体问题按[共享检索规则](prompts/MIEEG_AI4S_SKILL_ROUTER.md#新方向构思的限定调用)按需查证。

实验室发来新 PDF 时，按[增量入库手册与可复用提示词](references/LITERATURE_INTAKE.md)整理收件箱、更新正式库并验证新增条目的检索结果。

历史版本仅在追溯相应工作时读取：[MVCNet v3.2](_work/mvcnet_v32_activation_20261024/REPORT.md)、[DSAINet v3.2](_work/dsainet_v32_activation_20261023/REPORT.md)、[DBConformer／SST-DPN v3.2](_work/prompt_v32_activation_20261020/REPORT.md)、[v3.1](_work/prompt_v31_activation_20261008/REPORT.md)。历史部署与验收依据继续见 [启动接口](_work/launch_interface_20261014/REPORT.md)、[资源摘要](_work/resource_summary_20261014/REPORT.md)、[调度](_work/deployment_optimization_20261010/REPORT.md)；不把这些记录里的旧状态当作当前状态。

## 从研究准备到结果回交

新项目先按 `prompts/PROJECT_ADMISSION.md` 结合用户需求和已有证据准备独立 L3，再确认接入。已有项目则先核对冻结边界、campaign 目标、预算、执行器和授权。适用 v3 链的新候选用一份 `research_brief` 说明问题、文献、实施和对照，并使用唯一冻结 Transaction v2 科学配置；`SCREEN_NEW` 核对 brief 路径及 SHA-256，旧链仍按绑定要求使用三卡。`DISCOVER_NEXT` 阶段只形成设计。

按时长自主推进时，agent 在授权内持续完成“累计证据综合 → 下一问 → research_brief 与科学配置 → 冻结合同 → 执行 → 决策”。尚缺 research_brief、配置或合同意味着继续准备；一轮 NO_SIGNAL 不自动停止整个 campaign。准备器只从已冻结 contract 生成 Bundle/manifest，不自动把 research_brief 展开为完整科学合同。新合同的 governance_binding 使用 `chain_id`、`continuation_policy_version`、`campaign_id`、`question_id`、`data_scope_id`。完整的停止条件与默认监测节奏见 L2“按时长自主推进”。ccmu 专用 GPU0 的后台短暂占用按共享资源策略等待，不采用其他 PID 一出现就退出的门。

填完整共享 `prompts/TRANSACTION_CONTRACT.template.yaml`，通过科学与 Transaction 校验，生成不可变 Bundle、登记 Run。技术 smoke 在同一 Transaction 内按依赖执行；科学 pilot 在决策边界停止。随后 fetch → manifest verify → intake → 身份/闭集核验 → Codex 分析 → 决策登记。后续 Transaction 沿用研究预算与 seed 上限；新 campaign 不能洗掉历史关闭边界。

[REDACTED_MACHINE]/lab10 的连接信息在 Program.executors；Lab10 容量规则见 `experiments/REMOTE_LAB10_AI4S.md`。自动与手动运输使用相同合同与启动器；授权中包含相应操作即可自动推进，不逐项要求用户报 PASS。真实服务器/GPU 验收状态单列，不以离线测试替代。

Lab10 校内用 `[REDACTED_MACHINE]`，校外默认用 `[REDACTED_MACHINE]` 经 `[REDACTED_MACHINE]` 跳板。完整 SSH 配置集中在 `experiments/REMOTE_LAB10_AI4S.md`；切换连接链路时继续核对同一 Run，不重新提交实验。

2026-11-12 用户确定执行地点。各 Program 的新长时实验默认绑定 Lab10，包括完整训练、跨折或跨 seed 批量拟合、长时审计和持续占用本机计算资源的诊断。本机执行短时低负载的源码核对、单批 smoke、小样本 TECH 与精简结果复算。选址以实际耗时和持续资源占用判断。已有 Run 按冻结执行器收尾。需迁移的未完任务先核对已封存资产、继续或复用资格以及目标端成本，并按该 Run 的授权和预算门推进。

## 目录职责

| 路径 | 用途与编辑边界 |
|---|---|
| `prompts/` | 当前共享 L1/L2、接入规范和唯一新合同模板；各版本提示词以独立文件保存 |
| `programs/<program>/PROGRAM.yaml`、`PROJECT_PROMPT_*` | 当前配置与项目 L3；有效版本由索引指定 |
| `programs/<program>/research/` | 当前 State、Evidence Index 和本轮工作；已关闭内容归档 |
| `archive/programs/<program>/research/` | 已关闭合同、决策、失败、operation、交接与研究资料，按原文件名检索 |
| `archive/programs/<program>/bundles/` | 历史不可变 Bundle，每个 Bundle 保持完整内部目录 |
| `archive/programs/<program>/tools/`、`templates/`、`configs/` | 仅用于历史复核的工具、诊断源码和配置 |
| `references/` | 共用参考资料；资料不是执行授权 |
| `archive/pre_transaction_v2/` | 旧可变规则、提示词、模板和生成器的完整原文；只供追溯 |
| `archive/engineering/` | 历史回传来源、tmp 检查与工程诊断 |
| `_work/` | 本地治理记录和审计快照 |

旧 controller、模板和生成器已从日常目录删除，完整原文仅在 archive。历史文件迁移保持字节不变；当前索引已改用新路径。旧不可变记录中的原路径由 `archive/PATH_MAP.json` 精确映射，读取历史路径不授予执行权限。最新治理验收见 `_work/structure_20260905/REPORT.md`；Transaction 实现范围见 `_work/migration_20260905/IMPLEMENTATION.md`。


AI4S Transaction 新合同的资源排队不计入实验预算；上传并启动服务器后台执行器后，同一 Run 自动等资源并执行，不因排队时长失败。实际执行超时仍生效；旧冻结 Bundle 保留原规则。计时字段和恢复方式见 `ai4s/prompts/TRANSACTION_RUNTIME.md` 的“排队与执行分别计时”。


上传/启动后必须交付只读终端看板命令 `monitor_powershell`，由共享 transaction-handoff/advance 自动生成。详见 `ai4s/prompts/TRANSACTION_RUNTIME.md` 的用户只读终端看板段。


2026-09-16：用户要求上传实验时默认自动衔接同一冻结Run的启动与probe；明确只上传时用 --upload-only。执行规则见 ai4s/prompts/TRANSACTION_RUNTIME.md。


## 历史运行记录

以下为当时的交接记录。MVCNet 的现行状态查 [State](programs/mvcnet/research/STATE.yaml)。

2026-10-24 后续状态（VBR-R1 首次派发与旧Run最终收尾）：旧Run已完成标准intake并以NO_SIGNAL收尾。新VBR-R1首次Run在source-import工程失败，0资格/科学拟合，Program已登记INVALID并暂停；路径修复已过真实CPU18划分验收，一次修复Run仍待授权。见 [派发报告](programs/mvcnet/research/vbr-r1/execution/LAUNCH_REPORT.md)。上文设计/准备记录保留当时状态。
