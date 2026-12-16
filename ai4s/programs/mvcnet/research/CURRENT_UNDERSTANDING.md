# MVCNet 当前研究认识

本总览按科学问题汇总可改变设计取舍的认识，原轮判断及数据角色以直接记录为准，运行状态见 [State](STATE.yaml)，新工作以 [Prompt Index](../../../PROMPT_INDEX.yaml) 为准。[重整前原文快照](CURRENT_UNDERSTANDING_before_20261208.md)

## 当前研究判断

2026-12-16 [逐试次反传分配跨任务筛查](allocation_transfer_20261216/CLOSEOUT.md)按 001 主判登记 SCREEN_POSITIVE，限于组合效用。P−S0 在 001 为 +0.858 点，两种子均正，脚、舌召回增加伴随左手下降。P−C 平均 +0.733 点但 seed 4 精确持平，分配归因未过。Zhou 首期左右手 P−S0 −0.114 点，P 两种子均低于 C。保留固定组合的 001 线索，不能声称双库增量、VCN 协同或独立分配机制成立。原 002 判决不变，本轮停止，004 暂缓。

**S0（VCN-P1）的分视图归一化已有开发收益，辅助训练和 raw 读出各自还有多大价值？** 先按原判决巩固可信信号。若无优先复核对象，且删支结果会改变后续宿主或训练成本，优先评估 M3。若只问零校准解码增量，优先检验远隔时段联合读出，先解决时间错位与简单替代解释。M1 只在任务标签和空间证据适合时前移。[当前未决问题](#当前未决问题) · [F 条件式路线](../../../_work/integrated_research_strategy_20261213/REPORT.md#s6)

S0 是限定条件下的开发宿主，主创新资格、新颖性及完整方法比较仍需证据。独立完整架构可另选合适的强参照与评价条件。E 阶段脚类错分可启发设计，不自动进入新机制的晋级门。[2026-12-13 专题 A–F](../../../_work/integrated_research_strategy_20261213/REPORT.md#s1) 与候选稿共用历史记录。排序反映一次比较有望排除哪些解释，不代表实测胜率或实验排期。[活动 L3](../PROJECT_PROMPT_v4.7.md) · [三臂冻结记录](identity_freeze_20261118/README.md)

## 基模设计先验

作者论文的 raw 分类使用 CNN/Transformer 特征拼接。本地 UEP 和 VCN-P1 适配的 raw 推理路径为 CNN/IFNet 与分类头，Transformer 经对比训练影响参数，不能据论文的分类连接推断本地信息流。raw、flip、freq、cr 有各自 BN 状态及 affine，各 bank 仍是普通 BN。切断 CMC 一侧梯度也可能保留 CVC 的跨支影响。原论文、源码及本地证据应按各自身份读取。[论文解析](../../../../refs/paper-cards/mvcnet/MVCNet-paper-xray.md) · [来源与实现清单](next_auxiliary_20261029/CONTEXT_MANIFEST.json) · [历史 U1 与 U7](CURRENT_UNDERSTANDING_before_20261208.md#u1视图间的状态隔离不等于视图内部的训练推理一致)

**变换与标签的约定须分开核对。** flip 取负，cr 镜像电极。002 的 cr 保持右手／脚标签，这是一项训练假设。001 交换手别，脚舌保持。仅含左右手且镜像换签的 004 和本地 Zhou 二分类中，修订 M1 的对称化再去公共分量使新增分支恒零，不能据此判断原主干。001 仍可改变手组与非手组分差。[第三批视图和类对推导](CANDIDATE_RESERVE_20261213_BATCH3.md#m1)

**部署读出有可定位的限制。** 对已固定预处理的输入，在评估态，IFNet 的逐点空间投影、63 点时间卷积、GELU、均值池化与线性头使远隔局部贡献只能相加。若两处改动最近采样点相差至少 63，任一类别原始分数或分差的联合变化恰为两次单独变化之和。此结论不外推至 softmax 概率或重新整段归一化的波形。它给出可检验的结构差异，任务是否需要这种联合信息仍未知。[本地 IFNet](../../../../src/baselines/mvcnet.py) · [S0 实现](../../../../src/models/proposed/vcn_p1_mvcnet.py) · [C 表达限制](../../../_work/mi_eeg_science_20261213/REPORT.md#representation)

## 宿主与可比边界

S0 为 VCN-P1，raw/flip 配比 G0 是 S0 加静态 CE 权重。G0 在 001 有开发正信号，002、004 和 Zhou 的扩展没有建立稳定优势。Zhou 上 G0 低于反向配比。F0（G0 加 ACM）在 001 对 G0 平均 −0.376 pp，不能以 F0 高于 B0 推断 ACM 增益。按数据集、seed、完整配方和留人协议比较，不把配比预设为 M 的必要宿主。[四库配比](ifnet_view_ce_balance_xdataset_20261128/SCIENCE_CLOSEOUT.md) · [F0 五臂](damvnet_001_20261128/SCIENCE_CLOSEOUT.md)

四库均已用于开发。002 的 14 人在 seed 间共享，完整训练后按源验证准确率选点，容差内比较验证损失。不能移用 DSAINet 的双源 NLL 窗口。按主张选库。002 的右手／脚问题不能单独检验左右手或跨日。002 起步的可信 M 若在 001 有同一预测，固定后优先回 001 复核。若再问配比交互，比较 S0、G0、S0＋M、G0＋M。问 M 是否与分视图 BN 互补，则需 B0 和 S0 各自有无 M。[G 的人员核查](../../../_work/independent_confirmation_strategy_20261213/REPORT.md#mplan)建议先保护 Yang2025 双分类整批 51 人，按[共享保护边界](../../../references/CONFIRMATION_COHORTS.md)隔离，尚无已核实的主确认人群。[002 拟合入口](within_person_stage_class_direction_002_20261207/worker.py) · [源验证选择实现](ifnet_view_ce_balance_xdataset_20261128/source_snapshot/s8_r8/scripts/run_dsainet_bnci2014001.py)

**同为四秒，先确认事件起点。** 001 的双 BN 及配比旧案约取 cue 前两秒至后两秒，002 取 cue 后四秒。复核历史效用要保留原窗。检验同一提示后时段机制时，事前选定对齐窗口并同窗重建各臂参照。早期使用本人历史的结果也不能直接估计零校准增量。[事件绑定](next_core_direction_20261106/cue_protocol_binding/REPORT.md) · [B 协议复盘](../../../_work/mvcnet_scientific_retrospective_20261213/REPORT.md)

## 按问题综合的认识

四库五 seed 的 S0−B0 ACC 分别为 001 +2.284、002 +1.920、004 +0.370、Zhou +1.436 pp。两 seed 的 G0−S0 则分别为 +1.235、+0.179、+0.292、+0.321 pp。两组数来自不同复验，应在各自矩阵内配对。四库 P0（S0 加 ACM）相对 B0 的组合效用门过了三库，ACM 对 S0 的增量门四库均未过。保留 S0 的开发价值，将新机制 M 和固定配比分开检验。[冻结三臂身份与四库表](identity_freeze_20261118/README.md) · [G0 四库对照](ifnet_view_ce_balance_xdataset_20261128/SCIENCE_CLOSEOUT.md)

在同期 raw／增强双 BN 对照下，S0−D2 在 001 为 +2.402 pp，在 004 为 +0.033 pp 且两个 seed 方向不同。这项直接对照给出了按增强分别参数化的适用边界，也说明 001 的优势不能直接成为 002 或 004 的预期增量。[001 对照](dual_bn_001/SCIENCE_CLOSEOUT_20261120.md) · [004 对照](task_evidence_selection_20261119/dual_bn_004/SCIENCE_CLOSEOUT_20261120.md)

**按真值计数和按错分对手计数会改变机制解释。** 旧 001 双 seed 的 S0 相对 D2 净增 249 个预测位置，按真值有 206 个来自脚或舌，按错分对手则为手与非手间 +154、脚舌间 +83、左右手间 +12。S0 的 2,105 个真手类错误中，989 个已有另一只手分数更高。固定主干时，修订 M1 对左右手等量加分，无法直接挽回这部分。检验 M1 先看组间与脚舌变化，保留四类总体主判。只有专问手别才考虑 [M11](CANDIDATE_RESERVE_20261213_BATCH3.md#m11)。[B 逐人复算](../../../_work/mvcnet_scientific_retrospective_20261213/EVIDENCE.md#persons) · [F 错误分解](../../../_work/integrated_research_strategy_20261213/EVIDENCE.md#m-types)

### 视图归一化与辅助信息

VCN-P1 的视图独立状态与 affine 支持不同视图统计的明确建模，但不证明各视图内 BN 训练和推理一致，也不自动证明与新模块正交。单独增强读出虽有均值收益，seed 方向不一致及被试覆盖不足，关闭固定读出实例。后续判断区分源内可读性、相对 S0 的净收益和与简单控制的机制差。[历史 U1–U3](CURRENT_UNDERSTANDING_before_20261208.md#u1视图间的状态隔离不等于视图内部的训练推理一致) · [读出原分析](augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/REPORT.md)

逐试次 raw CVC 冲突投影的原生接线可在同范数下区分方向，但在 002 的原生 B64 初始化核查中，卷积更新差仅 0.021%–0.040%，两个 seed 各 0/14 折达到 0.5% 门。关闭该固定辅助梯度实例，保留实际传入卷积的剂量核查作为后继设计约束。[源侧收束](raw_cvc_ce_conflict_002_20261209/CLOSEOUT.md)

**辅助分支的训练价值仍待直接比较。** [001 保留辅助前向只关对比损失](contrastive_factorial/REPORT.md)与[001 普通 BN 下物理删支](next_core_direction_20261106/cue_production/REPORT.md)中，完整方法的平均优势分别为 +0.280、+0.048 pp。后者 18 对拟合的删支／完整调度时长比中位数为 0.437。两项都未证明 002 的 S0 可以无损删支，计时也不代表部署提速。[A 中的 DSAINet](../../../_work/dsainet_scientific_retrospective_20261213/REPORT.md#native) 两支均参与推理，不能照搬其删支结论。应区分固定权重替换、关闭损失和删支重训。[B 计时复算](../../../_work/mvcnet_scientific_retrospective_20261213/REPORT.md)

### 已暴露错分与可纠正性

**召回下降可能伴随排序改善。** 002 五 seed 的 S0 从 T 到 E，脚召回平均下降 8.87 pp，但受影响者的人内手脚排序有升有降。反馈和时间顺序同时变化。七轮中六个候选在 E 的排序改善，七个匹配对照也都在 E 改善、T 下降。判断阶段特异性要看相对控制的变化，区分排序、决策点和共同参照。[B 阶段复算](../../../_work/mvcnet_scientific_retrospective_20261213/EVIDENCE.md#stages) · [F 信息条件](../../../_work/integrated_research_strategy_20261213/REPORT.md#s4)

原 S0 双 seed 共错的 144 条 E 脚中，135 条在所审五轮任一臂均未双 seed 稳定纠正。这个交集遗漏单 seed 错误及连续分数改善，不能推断 EEG 判别上限。共同时间形变也会影响原本正确的样本，后续同时看改对与改错，避免沿同一切片反复换扰动。[逐行审计](persistent_error_audit_002_20261207/REVIEW_DISPOSITION.md) · [形变复核](common_clock_warp_002_20261207/REVIEW_DISPOSITION.md)

在 001，跨日教师的电极幅度响应有一定重现性，但单窗教师与四秒学生的目标不同，已有对照没有排除普通平滑或均匀混合。原教师和读出实例停于源侧。新的跨带或跨人设计需说明哪项关系能够迁移、哪个同信息控制能解释表面收益。[教师处置](serial_selection_v42_20261130/14_CLOSEOUT.md) · [均匀混合对照](serial_selection_v42_20261130/15_CLOSEOUT.md)

### 跨带信息与整体效用

固定跨带 CSP 森林对 S0 总体 +0.938 pp、对同树数分带森林 +0.357 pp，两种子均正。同时胜两项排序对照仅 3 人，E 脚召回对 S0 −1.429 pp，原实例依冻结门 STOP。它支持把跨带信息列为开发线索，不证明端到端可迁移。新结构若主张跨带交互，应比较相同合法输入下有竞争力的独立分带处理，事前定义整体效用、个体风险及自身机制预测。[跨带 CSP 收尾](joint_band_csp_002_20261205/CLOSEOUT.md)

随后训练的跨频带条件读出在 002 上对 S0 平均 −1.004 pp，对同输入、同参数的本带门控平均 −0.871 pp，两项比较在两个 seed 均负，且一人双 seed 平均下降至少 10 pp。按 `NO_SIGNAL / STOP` 关闭固定整窗跨带门控。本带门控自身均值也未超过同期 S0，暂不沿旁路门控换频段或剂量。[冻结判决](mvcnet-cross-band-conditional-readout-002-development-v1_decision.yaml)

### 跨阶段与跨人类别方向

同源人的 T/E 类别方向在原分类头正交残差中的源侧检查通过，各 seed 14/14 折。随后联合训练对 S0 的干净准确率仅 +0.045 pp，两个 seed 方向相反。对同剂量错配对照的 E 阶段手脚排序增量为 −0.897／+0.992 pp，均低于原定 +2 pp，原实例按 `NO_SIGNAL / STOP` 收束。冻结表示中的跨阶段方向可读性仍可作为有范围的观察，下一项开发优先检验不同的类别信息路径。[源侧结果与原门](within_person_stage_class_direction_002_20261207/RESEARCH_BRIEF.md) · [冻结判决](mvcnet-within-person-stage-class-direction-002-development-v1_decision.yaml)

### 共享参照与个体风险

002 七轮共 196 条 S0 记录，仅有 28 个不同的 seed×人坐标。同一坐标的预测跨轮逐行相同。七轮候选对 S0 均未达到各自原均值门，四轮在两个 seed 上的增量方向相反。先按人平均 seed，并列候选对 S0、控制对 S0、候选对控制的差值。跨轮一致的受益或回撤可能受共同参照影响，无法据此估计真实误淘汰率。[D 筛查研究](../../../_work/screening_methods_20261213/REPORT.md) · [S0 身份核对](../../../_work/screening_methods_20261213/mvc002_identity.csv)

七轮 × 14 人中，对 S0 平均回撤至少 5 pp 的九格全在 3、4 号，其中七格对 C 也跌至少 5 pp。七轮无一双 seed 同涨。M99 对 C +1.205 pp，而 C 对 S0 −1.071，P 对 S0 只有 +0.134。保留逐人保护，避免把弱控制的损失算成新机制的效用。[风险与反例](../../../_work/mvcnet_reliability_20261213/REPORT.md#risks)

**阶段和选点的两类混杂。** 002 的 seed 0/4 每名源人验证集 E 分别占 11/32、18/32，训练样本和训练随机流也会变。ACC 并列时，七批等权 CE 使末位源人权重为其他人的两倍。历史 002 未记录可重建的逐轮分项，不知道影响了多少选点。新入口在原验证中同步计算等样本 CE，先看选择是否改变。001/004 的 180 次源验证中 31 次最高 ACC 并列，不能借此推算 002 的效用。[源验证分析](../../../_work/mvcnet_reliability_20261213/REPORT.md#training) · [并列复算](../../../_work/workflow_second_batch_20261213/RECHECK.json)

## 已检验解释和关闭边界

- X0 002 晚段跨人交换受逐人类别阶段覆盖约束，run 约束复核后仍有两折不达门。已有设计收束，002 联合训练效用未测。[X0 收尾](development_v43_20261204/X0_WEB_REVIEW_DISPOSITION_20261205.md)
- P8 辅助路径类别基相对宽带同秩与标签置乱控制的 AUROC 增量均未达事前门，固定选轴停止，未进入联合训练。[P8 收尾](development_v43_20261204/P8_SOURCE_CLOSEOUT.md)
- 近邻插值、最坏时间格、困难度加权、正反频移和相对增益模式的 002 联合训练按各自合同 NO_SIGNAL。不同实例的负结果不能证明所有类别线索或结构改动无效。[逐行审计](persistent_error_audit_002_20261207/REVIEW_DISPOSITION.md) · [五轮指标来源](EVIDENCE_INDEX.yaml)
- 工程失败与有效科学反例分开保留，原合同、冻结比较与精确关闭范围不可通过改名或事后换门重释。[旧认识完整来源](CURRENT_UNDERSTANDING_before_20261208.md)

## 当前未决问题

**raw CE 径向分量已收束。** 2026-12-15，[002 开发筛查判决](mvcnet-raw-ce-radius-002-development-v1_decision.yaml)为 NO_SIGNAL / STOP。相同归一化前向下，P 对分母求导，C 停止分母梯度。P 对 S0、C 分别为 −0.804、−2.165 个百分点，两项比较在两个种子均为负。相对 S0，3 人下降至少 5 个百分点，其中 1 人下降 11.25 个百分点。[逐试次预测复算](raw_ce_radius_002_20261209/REMOTE_ANALYSIS.json)对应每臂两种子合计 4,480 次判断，S0、C、P 各正确 3,086、3,147、3,050 次。P 在 T、E 两阶段均呈足类召回上升、手类下降，不能解释为总体判别改善。该固定读出下去除径向分量伴随梯度范数变化，证据不足以归因到幅度本身。C 对 S0 的 +1.362 个百分点只作对照观察，未预设为独立晋级对象。停止该 P 实例，不调参救援、不进入 001 或配比组合。后续若单独研究 C，须提出独立预测和匹配控制，保留逐人保护门。

**旧 C 有独立追问价值。** 按旧判决中的逐折记录，旧 C 对 S0 两 seed 为 +1.607/+1.116 pp，9/14 人平均改善，最大平均回撤 3.75 pp。它同时改变了前向和各试次的反传倍率，旧 P 还改变了梯度方向。现优先用[同前向、同分类分支梯度总范数的统一倍率对照](stopnorm_transfer_20261215/RESEARCH_BRIEF.md)单独检验相对分配。本轮 P 沿用旧 C，本轮 C 是新对照。只有这个新比较增加机制证据，重复同一对象的成绩不算独立复核。[源侧核查](stopnorm_transfer_20261215/LOCAL_DECISION.md)表明差异能传到卷积。若统一倍率追平，关闭这项解释，不为旧 P 补救。此问题先于独立储备的选择，不组合干预。

### 先判别辅助训练能否简化

若没有优先复核对象且辅助路径的去留会影响后续投入，先考虑 [M3 物理删支](CANDIDATE_RESERVE_20261213_BATCH3.md#aux)。原 001 普通 BN 的删支结果无法回答 002 逐视图 BN 的问题。[直接冲突删边](cross_objective_collision/REPORT.md)也只关闭了另一套固定干预。不要据辅助参数量推定运行收益。

- 只问能否节省训练时，S0 对物理删除 Transformer、投影器、CVC 与 CMC 的版本。保持四视图、各自 BN、CE、配对主干初值与随机流。若还要判断增强是否必要，加四次 raw、四套 BN、独立 dropout 的对照。三臂仍不能估计完整交互。
- 按可接受的效用损失、逐人代价、同设备同并发下配对全程用时与峰值显存共同判读。先核验专用判定入口。即使达到简化条件，也需在适用条件复核，另立简化宿主并保留原 S0，对比不能跳接。若辅助包有净价值，再查哪条路径值得保留。

### 现有特征能否联合判别

[E 候选竞争](../../../_work/candidate_competition_20261213/REPORT.md#mm1)和[第三批排序](CANDIDATE_RESERVE_20261213_BATCH3.md#choice)优先 M1。[F 综合研判](../../../_work/integrated_research_strategy_20261213/REPORT.md#s3)将 M12 前移，因为可以先检验已有表示重新组合是否足够，再决定是否需要额外的空间几何。若只决定整体效用，先比 S0 与候选，若当期要区分机制则同期加关键控制。M12 先核对时段对齐、时间抖动和 dropout 旁路，避免把固定位置、线性捷径或训练噪声差异解释成跨段交互。

| 研究问题 | 首次能区分的比较 | 什么结果会改变取舍 |
|---|---|---|
| [M12 远隔时段联合读出](CANDIDATE_RESERVE_20261213_BATCH3.md#m12) | 对 IFNet 第 2–3 格与第 6–7 格分别取均值，同预算比较跨段乘积与段内乘积，同时看对 S0 的净效用。 | 段内追平则收窄跨段解释。乘积可借近常量输入形成线性捷径。若有信号，可在主预测封存后用源侧固定中心去掉中心化乘积、保留可加部分，核查推理是否依赖联合项。普通联合 MLP 追平则放弃乘法专属解释。 |
| [修订 M1 八窗空间关系](CANDIDATE_RESERVE_20261213_BATCH3.md#m1) | 将共同白化后的窗间对应与 S0 及同输入的窗谱对照比较。若要主张白化必要，再比普通坐标。 | 若两格均值反复丢失有用的位置差异，且八窗对应超出窗谱，M1 可前移。截断后子空间不稳或普通几何追平时，收窄不变性或度量主张。 |

M1 的逐窗协方差会漏掉整窗翻号，M12 的分段均值会漏掉某些窗序交换。合成反例只界定表达限制，一项无信号不构成另一项有效的证据。固定空间模式加时变功率也能改变窗间重合，不能直接推断脑源移动。[F 双向反例](../../../_work/integrated_research_strategy_20261213/EVIDENCE.md#third) · [C 空间解释](../../../_work/mi_eeg_science_20261213/REPORT.md#spatial)

### 哪些情况下应换问题

**组合能用与分配机制必要，证据范围不同。** [001 与 Zhou 的配对结果](allocation_transfer_20261216/CLOSEOUT.md)保留了 001 的组合线索，却未确立逐试次分配优于简单控制。若要保留这项复杂度，关键是固定条件下相对简单方案是否有稳定净增量。另一个问题是哪些信息能通过不同的编码或交互进入 raw 推理。[002 径向分量](mvcnet-raw-ce-radius-002-development-v1_decision.yaml)限制该梯度处理实例，[P8](development_v43_20261204/P8_SOURCE_CLOSEOUT.md)限制固定选轴，均未检验所有辅助表征。换类别切片或调分配量无法单独回答后一个问题。

- **辅助路径确有保留价值时。** 再考虑 [M13 试次共有信息](CANDIDATE_RESERVE_20261213_BATCH3.md#m13) 或 M6 局部对齐，先按真实采样器核对批内可用配对。
- **频率组织。** 若有独立证据指向频率坐标，[修订 M7](CANDIDATE_RESERVE_20261213_BATCH3.md#m7)需面对等宽、可学习分带及无序对照。即使未显式提供每带能量，分类器也可能从全带与分带输入恢复份额，不能只归因于频率位置。
- **允许本人信息。** 有本人标签时，[M5](CANDIDATE_RESERVE_20261212.md#m5)先与同标签预算的简单校准和等量换人比较。002 的同日右手／脚任务不能验证同人跨日左右手方向。无标签历史、等待更长输入也各有信息代价，分开评价。[C 个人方向](../../../_work/mi_eeg_science_20261213/REPORT.md#personal)

设计原稿可查[第一批](CANDIDATE_RESERVE_20261212.md)、[第二批](CANDIDATE_RESERVE_20261212_BATCH2.md)和[第三批深化](CANDIDATE_RESERVE_20261213_BATCH3.md)。

## 历史查找

[重整前完整总览](CURRENT_UNDERSTANDING_before_20261208.md)与原件逐字节一致（SHA-256 `fbe8a38768101ab7d9da97456bcf048b568972a23e6a8a9ec2db0632f1e43ebb`）。旧轮次可按原候选名或标题在快照中定位。已有文档直接引用的历史段落如下。

- <a id="u101-c0-正式收束s0-梯度同向筛选未支持训练投入"></a>[C0 与 S0 梯度筛选](CURRENT_UNDERSTANDING_before_20261208.md#u101-c0-正式收束s0-梯度同向筛选未支持训练投入)
- <a id="u102-自主轮依用户纠正继续时段协方差读出关闭"></a>[时段协方差读出](CURRENT_UNDERSTANDING_before_20261208.md#u102-自主轮依用户纠正继续时段协方差读出关闭)
