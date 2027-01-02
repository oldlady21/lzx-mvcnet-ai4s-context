# MVCNet 当前研究认识

## 当前研究判断

**停止双库保效方案，保留同一紧凑推断图上的训练贡献。** [复盘第四、五章](../../../_work/mvcnet_lean_factor_20261231/README_R172.md#plan)之后，[R174](lean_factor_20261231/performance/CLOSEOUT.md)资格预算门在科学拟合前正确停止，INVALID 保留。[R175](lean_factor_20261231/performance_cost/CLOSEOUT.md)按相同设计完成五臂、001/004、提示后四秒同人跨会话，原判 NO_SIGNAL / RISK_STOP。新增种子 2–4 的 Lean + Factor 为 81.13% / 86.74%。对本地两层 TCFormer 原配方为 +1.00 / −0.67 点，对四视图配方为 +1.92 / −0.48 点。001 的 A04 未标记试次对两者各有一次下降超过 10 点，004 对原配方的种子 4 和未标记均值均低于 −1。四项主比较只过 004 对四视图。对 SimSR 多 8.53 / 1.62 点，对 SimFour 多 8.92 / 0.82 点，微型对手次问通过。

[个人与重复](lean_factor_20261231/performance_cost/STABILITY.md)限制采用理由。仅三个同配方对象可合并[历史 0、1](lean_factor_20261231/reappraisal/CO_PROFILE.md)与新增三次。对两层原配方，五次均差 +0.74 / −0.50 点。004 新三次较少改变正误，却更常两次都错，两个强对照均触发概率损失警示。B01 五次在两个晚期会话都落后。A02 五次源验证均未落后，晚期却输四次。每库仍是原九人，不支持简单按验证表现路由。[实测代价](lean_factor_20261231/performance_cost/TECHNICAL.md)支持相对两层对手少约九成训练参数，推断 7,748 / 5,506 参数。004 对微型参照的增量较小，参数、拟合时间与峰值更高。

[R173 的同分数对照](lean_factor_20261231/allocation/CLOSEOUT.md)判 NO_SIGNAL / INSUFFICIENT_JOINT_SUPPORT。相对仅让失活扰动决定局部分配，完整式在 001 / 004 多 3.221 / 0.144 点。相对仅让原特征决定分配，多 0.502 / 0.717 点。两库各缺一项，不能声称两种分配缺一不可，也不能从未过线推出等效。停止围绕这个解释追加消融。[九轮复算](lean_factor_20261231/reappraisal/FAMILY_173.md)的 1,008 次完整拟合中 288 次重现已见选点、状态和分数。

**第一篇的增量问题来自同图比较。** 同人跨会话、提示后四秒、固定紧凑单路，训练共享卷积与分类头，按视图分开归一化，同类试次的局部判别贡献进入训练目标。旧编号 0、1 的 001 四类与 004 左右手为 81.17% / 87.25%。[R168 同掩码四格](lean_factor_20261231/view/CLOSEOUT.md)对同目标混合归一化多 2.045 / 1.096 点，对混合归一化普通监督多 4.090 / 1.642 点。两项比较均通过双库开发门，SCREEN_POSITIVE。004 相对分路普通监督只多 0.260 点，不能把全部增量归给 Factor 或宣称两项普遍协同。

[R171 同主干四掩码](lean_factor_20261231/single/CLOSEOUT.md)中，四视图训练比单次编码加相同目标高 5.228 / 2.388 点，对单次普通监督高 9.857 / 3.438 点，两库开发通过，SCREEN_POSITIVE。训练编码量四倍，推断图完全一样。按[相同试次](lean_factor_20261231/single/INTERACTION.md)核，视图和目标的差上差 −1.312 / −0.789，收益部分重合。开发阶段保留四视图，按对手限定目标贡献。[R165–171 总账](lean_factor_20261231/reappraisal/FAMILY_171.md)的 792 次完整拟合里，216 次重复了选中轮、状态和分数。重大使用和正式确认仍待复核。

[R172 对照](lean_factor_20261231/short/CLOSEOUT.md)判 NO_SIGNAL / RISK_STOP。40 方向、31 点核省一半训练参数，准确率低 3.279 / 1.200 点，001 两人跌逾 7 点。32 方向保长核也让 001 全员下降。停止这两种压缩，保留 64×63 原图。见[逐人及代价](lean_factor_20261231/short/SCALE.md)和[跨轮复算](lean_factor_20261231/reappraisal/FAMILY_172.md)，900 次完整拟合含 252 次相同选点、状态和分数的重现。

[R165 分时目标](integration_20261230/vote/CLOSEOUT.md)、[R166 等量重排](lean_factor_20261231/grid/CLOSEOUT.md)、[R167 实际重组](lean_factor_20261231/remix/CLOSEOUT.md)均只有 001 支持，三项 NO_SIGNAL 保留。同一设置的 Factor 重训复现相同预测，不能增加独立人数。仅看旧 0、1，相对本地两层 TCFormer，训练参数少约九成，精度 +0.35 / −0.23 点且各自随种子变号，A02、B01 两次均落后。[真实单条推断](lean_factor_20261231/reappraisal/REPLAY.md)中等价改写的本机中位时延均值为 0.389 / 0.336 毫秒，低于两层参照。更小的 SimSR 在 004 原图上更快，改写后排序反转。[成文对照](lean_factor_20261231/reappraisal/BENCHMARKS.md)与[复盘](lean_factor_20261231/reappraisal/READOUT.md)支持停止重复换供体，保留实际对手与最坏个人。两库已反复曝光，不能用开发成绩代替论文级确认。

[R169 的单视图 EEGNet](lean_factor_20261231/compact/CLOSEOUT.md)只换训练目标，001 对普通训练和波形重组各多 5.826、2.180 点，两项都九人均值全正。004 对普通训练多 2.063 点，对波形重组只多 0.231 点且种子反向，NO_SIGNAL。[等行比较](lean_factor_20261231/compact/CONFIGURATIONS.md)显示该模型对本地两层 TCFormer 低 9.529 / 1.900 点。训练目标的四类收益已有第二种主干支持，完整方法仍保留 Lean。两次主干试验没有独立人员。

[同一批人的七轮比较](integration_20261230/WHOLE_METHOD.md)中，[R160](integration_20261230/pair/CLOSEOUT.md)固定分配双路有 001 四类任务收益，004 未超过更小的空间单路。[R162](integration_20261230/rival_cost/CLOSEOUT.md)相对[两层 TCFormer](integration_20261230/TCFORMER_STEP.md)节省 54%、56% 的参数，两库均差 −0.31、−0.86 点，但种子 1 均超出一点评估容差。两项原判均为 NO_SIGNAL。保留局部互补和成本观察，停止把当前方案当作双库低参数替代。

[R154](co_allocation_20261229/compact/CLOSEOUT.md) 支持在旧窗关注有用的读出时段。提示对齐归入预处理。[整合复算](../../../_work/mvcnet_integration_20261230/README.md)与[交叉意见复核](../../../_work/mvcnet_integration_20261230/view_check/README.md)之后，[R155 八臂重训](integration_20261230/co/CLOSEOUT.md)表明细节可改对部分试次，但相对同样用四视图的简洁模型只在 001 达到预定增量。两库共同支持不足。保留 001 的线索和各自的负面条件，不将 004 的微小正差作为合用依据。

| 论文取舍 | 已有依据 | 什么会改变选择 |
|---|---|---|
| 以轻量主干和有竞争力的整法同时检验贡献，保留完整 VCN-P1 参照 | 删去辅助训练仍可保留分视图归一化。[R141](mvcnet-co-slim-v1_decision.yaml) 的 P 节省训练资源，001 跨会话未保住预定效用。旧窗 [P0](../../../_work/mvcnet_paper_synthesis_20261226/tables/main.csv) 对 B0 四库均正，库均 +1.883 点，36 人中 27 升、2 平、7 降。S0 已贡献 +1.502 点 | 若完整训练在同窗有可重复的实际优势，再判断哪些辅助计算值得保留。ACM 和 raw／flip 配比按各自宿主上的边际价值取舍 |
| 暂缓额外细节读出和固定分工 | [001 提示后四秒 S](v5_20261226/r8/CLOSEOUT.md) 有局部增量。A 提供保护均值分类的训练思路。[R142](mvcnet-co-banks-v1_decision.yaml) 两库均有收益但触发个人保护。[同量轮换](mvcnet-co-duty-v1_decision.yaml)、[联合监督](mvcnet-md5-cojoint-v1_decision.yaml)和[普通增强](mvcnet-md5-cotwin-v1_decision.yaml)削弱了固定分组的解释 | [同窗实测](integration_20261230/co/TABLES.md)在 004 显示细节增益主要补回均值路径的损失。需有新的预测能预先区分得失，才考虑恢复 |
| 尽早判断整套方法的论文竞争力 | 同人跨会话与跨人已有互补的证据。M4 是简单参照，[截至 R140](v5_20261226/r11/DECISION_MAP.png) 的 Half、Free 是跨人原窗的竞争者。换窗或换协议后需重新核对 | [公开对手的配置和分母](integration_20261230/COMPARABILITY.md)表明较窄 CTNet 在 004 的乘加可低于轻量主干。[同窗实测](integration_20261230/peer/SINGLE_TRIAL.md)确认该差异。001 乘加更少的模型在 004 可以反而更慢。按同一方法分协议展示效用与代价，不按数据集拼接赢家 |

[专题 G](../../../_work/independent_topics_20261229/G/REPORT.md#L354)区分论文成熟度与下一项比较价值。[专题 H](../../../_work/independent_topics_20261229/H/REPORT.md#L336)的 DSAINet 优先只适用于新增一次比较的假定。两条线分别取舍。[专题 F](../../../_work/independent_topics_20261229/F/REPORT.md#L172)和[逐人、逐动作复算](#同人跨会话的监督分配)提出的分配问题，以下用后续同量比较更新。

[基模与来源](#基模设计先验) · [参照与数据](#宿主与可比边界) · [证据与反例](#按问题综合的认识) · [下一项取舍](#当前未决问题) · [历史](#历史查找)。运行看 [State](STATE.yaml)，选链看 [Prompt Index](../../../PROMPT_INDEX.yaml)，正式证据与关闭范围回查 [Evidence Index](EVIDENCE_INDEX.yaml) 及原合同。

## 基模设计先验

**从实际分类路径判断哪里值得改。** [原论文解析](../../../../refs/paper-cards/mvcnet/MVCNet-paper-xray.md)描述 CNN 与 Transformer 特征拼接分类，测试使用未增强试次。[本地 MVCNetAdapter](../../../../src/baselines/mvcnet.py)和[核过的 VCN-P1](../../../../src/models/proposed/vcn_p1_mvcnet.py)用 raw → CNN/IFNet → 分类头。Transformer 与投影器通过 CVC、CMC 影响训练。删掉训练路径并重学可以检验训练价值，不能从路径删除推出部署提速。切断 CMC 一侧梯度仍保留其他交互。[来源与实现清单](next_auxiliary_20261029/CONTEXT_MANIFEST.json) · [历史核对](CURRENT_UNDERSTANDING_before_20261208.md#u1视图间的状态隔离不等于视图内部的训练推理一致)

**分开考察归一化与变换。** P1 的 stem 为 raw、flip、freq、cr 分开 BN 运行统计和仿射参数，训练按视图路由，验证和测试只用 raw。每个 bank 内仍有训练与推理差异。flip 是电位取负，cr 是电极镜像。001 交换左右手，脚舌保持，002 保持右手／脚标签是一项训练假设。只含左右手且镜像换签时，对称化后再删公共项可能让新增分差恒零。先算清哪些类对有可能改变。[VCN 锚点](../../../archive/programs/mvcnet/research/VCN_P1_ANCHOR.md) · [类对推导](CANDIDATE_RESERVE_20261213_BATCH3.md#m1)

**压缩位置给出可证伪的限制。** 固定预处理和评估态时，本地 IFNet 的逐点空间投影、63 点时间卷积、GELU、均值池化和线性头使相距至少 63 个采样点的两处输入改动对原始分数或分差只能相加。该结论不覆盖 softmax 或整段重新归一化。池化还会让半格内次序不同的片段得到相同均值。能表示这些差异、模型实际利用差异、重学后少犯错需要不同证据。[表达限制](../../../_work/mi_eeg_science_20261213/REPORT.md#representation) · [时间支持核查](../../../_work/mvcnet_001_time_support_20261223/REPORT.md)

## 宿主与可比边界

| 实验简称 | 对应方法与可以回答的问题 |
|---|---|
| B0、S0、P0 | [同一谱系的冻结定义](identity_freeze_20261118/README.md)。B0 是本地规范 MVCNet。S0 是 VCN-P1。P0 在 S0 上仅切断 CMC 进入 IFNet 特征端的梯度，辅助端仍学。检验 VCN-P1 的新增能力时固定 S0 |
| N1、D2 | N1 共享统计、分视图仿射。D2 隔离 raw，增强共享 BN。用来分辨分开哪些部分有价值，须按对应宿主、监督与合同核对 |
| G0、F0 | G0 是 S0 的固定 CE 权重 1.25／0.75／1／1。F0 再叠加 ACM-R1。配比是辅助选择。[配比收尾](ifnet_view_ce_balance_xdataset_20261128/DIRECTION_CLOSEOUT.md) · [联合实验](damvnet_001_20261128/SCIENCE_CLOSEOUT.md) |
| 删支 P、重复 raw 的 C、M4 | P 物理移除异构辅助分支，保留真实变换。C 为相应重复输入控制。M4 是一个主干对一条 raw 表示使用四张 dropout 掩码。P 与 P0、重复前向与共享特征不同 |
| PP、MM、PM | [R142](co_simplify_20261228/co2/RESEARCH_BRIEF.md) 将 64 个滤波器等分，每组单独计算分类损失，共享分类头偏置。PP 两组都学多视图，MM 两组都只学原始输入，PM 各一组。评估均走同一个原始输入分类头 |
| S、A、F、Fₐ | S 在均值外读激活前的半格差，A 保持推理结构并在训练中监督均值路。F 是相同细分机会的激活后对照，Fₐ 给普通细分相同辅助监督。具体归一化和权重以原实现为准。[旧窗比较](signed_detail_001_20261222/CLOSEOUT.md) · [五臂定义](cue_time_001_20261226/RESEARCH_BRIEF.md) |

S 和 S0 不同，F 和 F0 不同。这里的 A 是实验名，和共享工作流中表示“第一项主创新”的 A 无关。不同研究可能复用同一个臂号，只有原合同能确定身份。

**用一个时间格说明 S、F 和 A 的差异。** 记卷积特征为 z，D 为前后半格的加权差。均值路 m 读取 GELU(z) 的格均值。F 的细节来自 D(GELU(z))，S 来自 D(z/2)。前者连同均值可还原两个半格的均值，已经包含方向变化。后者单独取出线性部分，舍去 GELU 偶函数部分的时间差。记细节分数为 d，S 只优化 CE(m+d)，A 用 ½ CE(m+d) + ½ CE(m)，二者推理均读 m+d。因此要分开判断表示选择和训练约束。各臂独立学到的 z 也可能不同。[细分定义与反例](signed_detail_001_20261222/RESEARCH_BRIEF.md) · [四库训练定义](sa4_20261222/RESEARCH_BRIEF.md)

**数据条件。** 001 四类、9 人。002 右手／脚、14 人，同日无反馈与有反馈阶段和顺序混杂。004 稀疏导联左右手、9 人。这里的 Zhou2016 只含首会话左右手、4 人。均已用于开发。历史 001 四秒窗约为提示前二秒至后二秒，004 约为前三秒至后一秒，002 为提示后四秒。换窗时按原始事件锚、有效感受野、滤波支持和可用时延重建同窗比较。[事件绑定](next_core_direction_20261106/cue_protocol_binding/REPORT.md) · [四库协议](sa4_20261222/RESEARCH_BRIEF.md) · [人员保护](../../../references/CONFIRMATION_COHORTS.md)

同人 CV、同人跨会话 CO、留一人 LOSO 和跨库直接迁移分开。各库分别训练只说明不同条件下的适用性。新 seed 或换协议不会增加独立人员。以下增量为准确率百分点，除非另标指标。先在人内平均配对 seed，再按人、按库等权。三项 BNCI 是事后观察范围，四库和逐人结果一并保留。

## 按问题综合的认识

### 四库扩大开发

[历史 LOSO 原表](../../../_work/mvcnet_paper_synthesis_20261226/tables/main.csv)与[逐人逐种子结果](../../../_work/mvcnet_paper_synthesis_20261226/tables/main_cells.csv)使用各库原窗口。每人五个训练种子。下表是同一批测试试次上的历史比较，跨家族差距代表完整方法差异，不能全部归给一个算子。

| 准确率 % | 001 | 002 | 004 | Zhou | 三项 BNCI | 四库 |
|---|---:|---:|---:|---:|---:|---:|
| B0 | 56.41 | 67.27 | 70.74 | 80.59 | 64.81 | 68.75 |
| S0 | 58.69 | 69.19 | 71.11 | 82.02 | 66.33 | 70.25 |
| P0 | 58.95 | 69.86 | 71.18 | 82.55 | 66.66 | 70.63 |
| M4 | 59.47 | 69.36 | 71.09 | 73.60 | 66.64 | 68.38 |
| S | 61.93 | 70.09 | 71.60 | 65.66 | 67.87 | 67.32 |
| A | 62.37 | 69.81 | 71.85 | 70.97 | 68.01 | 68.75 |

**方法进展来自哪一步。** 在三项 BNCI 上，B0 → M4、M4 → S、S → A 分别 +1.831、+1.234、+0.139。第一步同时改变视图、辅助计算与训练，第二步给出最清楚的结构问题，第三步未显示普遍的独立收益。001 的 A 对 M4 +2.901，9 人和 5 个种子的均值都正。002、004 仅 +0.455、+0.762。Zhou 的 M4 已低于 S0 8.421 点，S 和 A 又比 M4 低 7.946 和 2.634 点，且各自五个种子均负。[四库原判](sa4_20261222/CLOSEOUT.md)为 `NO_SIGNAL / NO_GENERAL_RECIPE`，保留 001 的发现，不再推广这套统一配方。

**汇总对象会改变答案。** A 对 P0 的三项 BNCI 库均 +1.348，四库 −1.884。A 对 B0 的四库等权 −0.002，36 人等权 +1.688，按试次 +2.744。Zhou 的 4 人不足以解释反转成因，也不能被大库淹没。用拟议场景选主要汇总，披露其他口径、分库异质性与损害。不能在结果出来后按库换方法或只留最有利的分母。[权重敏感性](../../../_work/mvcnet_paper_synthesis_20261226/tables/scope_sensitivity.csv) · [配对区间](../../../_work/mvcnet_paper_synthesis_20261226/tables/robustness.csv)

### 视图归一化与辅助信息

**给定真实视图时，分开哪些统计有用。** S0 对 B0 四库分别 +2.284、+1.920、+0.370、+1.436。直接挑战 raw／增强双 BN 时，[001](dual_bn_001/SCIENCE_CLOSEOUT_20261120.md) S0−D2 +2.402，[004](task_evidence_selection_20261119/dual_bn_004/SCIENCE_CLOSEOUT_20261120.md)只有 +0.033 且两种子异向。001 的 249 次净纠错有 206 次真值为脚或舌，按错分对手拆则跨组、脚舌、手别各 +154、+83、+12。改进“主要来自哪类”和“改进了哪种区分”要各自回答。[错误分解](../../../_work/integrated_research_strategy_20261213/EVIDENCE.md#m-types)

**ACM 与配比有参考价值，固定组合缺乏依据。** P0 对 S0 四库平均 +0.380，被试和种子重采样的描述性区间跨零。P0 对 B0 的原效用门过三库，ACM 对 S0 的原增量门四库均未过。[G0 两种子筛查](ifnet_view_ce_balance_xdataset_20261128/SCIENCE_CLOSEOUT.md)对 S0 为 +1.235、+0.179、+0.292、+0.321，只有 001 支持原增量主张。001 的 [F0−G0](damvnet_001_20261128/SCIENCE_CLOSEOUT.md) 为 −0.376。额外收益与交互需同一矩阵估计，不能把沿不同路径取得的正数相加。[三臂身份与原判](identity_freeze_20261118/README.md) · [ACM 析因](../../../_work/mvcnet_paper_synthesis_20261226/tables/ACM_factorial.csv)

**什么时候值得保留 VCN-P1。** 在 001 与 004 的同人跨会话测试中，S0 两库均值 71.184%，对 B0、DSAINet、DBConformer 分别 +1.176、+1.393、−0.227。被试内五折 S0 对 B0 +1.508，对 DSAINet −2.723。同两库 LOSO 对 DSAINet −2.649。外层测试对象对应，训练和验证配方仍有差异。[同人协议差的复算](v5_20261226/source/SESSION_INCREMENT.md)显示，CO 相较 CV 对 DSAINet 的差改善 4.116 点，原生 B0 已改善 4.448 点，分视图这一项的增量反而缩小 0.332 点。CO 的 004 对 DBConformer 五次皆低，平均 −1.690 点。跨会话值得考察，不据此认定分视图专门解决会话变化。这里 CO 是固定会话，区别于原论文的时间八二分割。[按旧简化容差核查](v5_20261226/source/SESSION_INCREMENT.md)后，001 的十种双种子组合只有六种能在减去 0.50 点后仍胜原生，004 十种均能。若要保留 B0 之上的增量，需要直接比较。证据只覆盖 S0，P0、G0 或单路读出均须自己验证。[逐人比较](../../../_work/mvcnet_paper_synthesis_20261226/tables/uep_S0.csv) · [协议汇总](../../../_work/mvcnet_paper_synthesis_20261226/tables/uep_two.csv) · [可比范围](../../../_work/mvcnet_paper_synthesis_20261226/HISTORY.md)

### 先判别辅助训练能否简化

**昂贵训练确实遇到了更简单的挑战者。** 物理删支重学的 P 在 [001](view_supervision_001_20261219/CLOSEOUT.md)、[002](auxiliary_removal_002_20261218/shared_r2/CLOSEOUT.md) 对 S0 分别 +0.569、+0.156，通过相应效用容差和个人保护，训练进程峰值显存分别下降 79.16%、75.74%。计时受并发影响，保留 `TIMING_REVIEW`。关闭损失、停止梯度、删支重学、仅测推理回答不同问题。001 估计 B0 训练参数约 5,413 万，raw 推理路径 7,748，A 为 9,796。训练负担显著减轻有依据，宣称部署更小或更快仍需实测。[结构计数](../../../_work/mvcnet_paper_synthesis_20261226/tables/architecture.csv) · [资源记录](../../../_work/mvcnet_paper_synthesis_20261226/tables/resources.csv)

**是否需要增强和给定增强如何训练要分开。** 001 的 P 对 D2 +2.218，但 P 对重复 raw 的 C 在 001、002 分别 −0.559、−0.424。[新种子复核](raw_supervision_001_20261220/CLOSEOUT.md)中 C 与 M4 均比单掩码高 0.511，未达原门。C 与 M4 各改对、改错 352 次，独立 BN 分化没有额外平均收益。M4 因简洁和竞争力可作强参照，四掩码本身的优效与方法新意仍未确立。[视图析因](factorial_supervision_001_20261221/CLOSEOUT.md) · [镜像析因](reflection_factor_001_20261221/CLOSEOUT.md)

[有无辅助分支的复算](v5_20261226/source/VIEW_VALUE.md)中，原窗 001 给定增强，完整 S0 相对双 BN 的 D2 高 2.402 点，删支 P 相对删支 D2 高 2.218 点。原始输入的 M4 给出更强挑战，P 相对 M4 的十次均值 −0.791 点。D2 已为原始输入隔离统计，增强统计不直接参加原始分类，不能将分路收益简单归为推断缓存。删支后的实测训练显存下降和训练时长待核可以并存。[原始分类路径实测](v5_20261226/source/RAW_COST.md)中，Half 单条 CPU 前向在 96 个配对块里有 94 个更慢。

### 提示时钟与可用信息

**先对齐可用输入。** 001、004 可参考[同类论文与协议](co_simplify_20261228/source/PROTOCOL_COMPARISON.md)，把提示后完整四秒作为共同输入选择。旧四秒里提示后只剩两秒、一秒，保留这些位置、入口裁短、重新截取提示后四秒是三个不同问题。[V5 通用入口](../development_multidataset_v5/README.md)目前绑定原窗，换窗另核事件、滤波、标准化、划分和训练机会。[004 等长换窗](cue_004_20261224/CLOSEOUT.md)使 M4 提高 5.027 点，同窗 A 对 M4 只多 0.125 点。前者说明输入选择重要，后者才是此处整法的增量。

**同人跨会话的旧窗证据。** 下列差值按 001、004 排列。Dense 和 Fixed 同为整窗输入、64 核、每核八值且训练分工相同。把读出集中到任务时段，[同期](co_allocation_20261229/event/TABLES.md)与[另两次跨轮](co_allocation_20261229/FOUR_SEEDS.md)平均 +6.597、+3.775 点，四次库均同向，001 九人都升，004 八升、一人 B05 −0.94。已核划分、初值、批次与掩码，仍是同一批人。全窗平分并非主流强窗，不能直接外推差距。

| 哪项解释受到限制 | 判别证据和停止边界 |
|---|---|
| 越细越好 | [R153](co_allocation_20261229/extent/CLOSEOUT.md) 在同一浅层单头同训练下，提示后对全窗，细格 +5.864、+3.361，粗格 +3.800、+2.418。004 提示后细对粗仅 +0.556，第二次反向，联合实例关闭 |
| 早段可以直接删掉 | 全窗细格直接删前段 −13.175、+2.051，[换成拟合行均值](co_allocation_20261229/RESPONSE_153.md) +4.784、+2.693。重新学习的剩余收益随种子换向，普通常量也能恢复部分类别偏移。保留均值与逐条变化分开看。[交换对照](co_allocation_20261229/MATCH_OPPOSITE.md) · [损失界不保证准确率](co_allocation_20261229/OFFSET_BOUND.md) |
| 必须保留提示前输入 | [R146](mvcnet-md5-cocrop-v1_decision.yaml) 的 Dense 对入口裁窗 Crop +0.540、−0.117，未过两库各一点，NO_SIGNAL / INSUFFICIENT_JOINT_SUPPORT。[同权重](co_allocation_20261229/BOUNDARY.md)仅第一格直接受边界影响，必要上下文后主乘加差约 1.58%／0.56%。归一化和[频移相位](co_allocation_20261229/SHIFT_ORIGIN.md)也会变。有匹配后的新预测才重开 |
| 训练策略收益来自保留提示前输入 | [R146 四臂对照](co_allocation_20261229/crop/CLOSEOUT.md)中，固定裁窗后 Crop 对 RawCrop 仍高 5.112、2.024 点。换训练策略后上下文增量的差中差为 +0.945、−0.494，未见一致交互。真实视图和监督结构一起改变，只能保留整套训练的线索 |
| 两种极性值得牺牲一半位置 | [R145](mvcnet-md5-coevent-v1_decision.yaml) 的 PostPair 胜全窗 Fixed，对 Dense −2.450、+0.253，A02、A06 损失超 5 点，004 种子反向。NO_SIGNAL / RISK_STOP。[两次](co_allocation_20261229/LINEAR_145.md)[拆分](co_allocation_20261229/LINEAR_146.md)均见只读 GELU 偶分量损失类对排序，不否定单向读出的带符号信息 |
| 整体平移可校正动作时钟 | [用一半源试次选时差，另一半核对](co_allocation_20261229/LATENCY_DRIFT.md)，001、004 的动作差异轨迹在波形和幅度上的平均重复性都低于零时差，004 波形 0/9 人提高。保留固定事件时钟作对照。这个反例只限制整段模板平移，不排除逐试次或局部时变模型 |

**读出缩短不证明采集提前或部署更快。** [连续滤波](co_allocation_20261229/CLOCK_SUPPORT.md)影响可超名义窗，内层训练与验证可能共享尾部，外层会话仍独立。004 末段有视觉反馈，[生理解释受限](co_allocation_20261229/DIRECTION_EVIDENCE.md)。004 全窗[乘加](co_allocation_20261229/DB_COST.md)多于本地 DBConformer 重建配置。只算后段和卷积边界可减少算术，[紧缩推断](co_allocation_20261229/FOLD_CPU.md)只有合成计时，补零实现及[对手的池化宽度](co_allocation_20261229/DB_SHORT.md)会改变比较。

**换成另一种网络，选位置的作用仍可见。** [R153 后的取舍](co_allocation_20261229/REAPPRAISAL_153.md)引出 [R154 的问题](co_allocation_20261229/compact/RESEARCH_BRIEF.md)。[本地 EEGNet](co_allocation_20261229/HOST_CHECK_153.md) 只用原始信号训练，仍输入旧四秒。按提示选取末层 15／8 格，相对全 31 格提高 9.028／3.346 点，合计 17/18 人提高。对同参数、同初值的均匀抽点高 7.523／2.750 点，对分组平均高 7.407／2.847 点，两个种子各项均正。只靠缩小分类头解释不了这次收益。参数虽减少约三成，全窗卷积的主要计算仍在。[原判](mvcnet-md5-cocompact-v1_decision.yaml) SCREEN_POSITIVE，限两库同人跨会话开发，外审未完成。

**不改权重能恢复多少。** [R154 结案复算](co_allocation_20261229/RESPONSE_154.md)把全窗模型前段分数换成本人训练行均值，两库提高 3.897／2.939 点，18 人均升。重新学习还多 5.131／.407 点，训练均值未稳定胜过廉价常量。[跨条件复核](co_allocation_20261229/PORTABILITY.md)中，重学成绩超过原全窗只调类别偏置和共同温度的上界。先去掉前段后再调偏置，这个差距就不稳。保留完整输入而只在任务期读出[已有先例](co_allocation_20261229/READOUT_PRIOR.md)。[R154 收束](co_allocation_20261229/REAPPRAISAL_154.md)保留历史判决和未审边界。

**和直接裁窗相比还缺什么？** [R154 逐人结果](co_allocation_20261229/compact/HISTORY.csv)为 64.31%／77.03%。同样只用原始信号的 [R146 入口裁窗 RawCrop](co_allocation_20261229/crop/CELLS.csv) 已高 5.63／2.41 点。固定这个入口，改为 [Crop 的多视图训练与分组监督](co_allocation_20261229/crop/CLOSEOUT.md)又高 5.11／2.02 点。Crop 相对 R154 高 10.74／4.43 点，18 人均高。跨轮主干、训练配方和种子不同，差距只帮助选择强对照，不能归给裁窗。R154 没有在同一 EEGNet 上比较直接裁窗，也没检验提示后完整四秒内的结构增量。下一步更值得比较同窗下的学习与读出，保留[简单短窗方法](co_allocation_20261229/even/CLOSEOUT.md)作参照，暂不为重复验证同一时钟继续换主干。

保留[错配](co_allocation_20261229/PRE_CUE.md)、[损失分解](co_allocation_20261229/PRE_MEAN.md)、[解析偏置](co_allocation_20261229/NOMINAL_OFFSET.md)和[来源稳定性](co_allocation_20261229/OFFSET_SOURCE.md)反例。[半率](co_allocation_20261229/SHORT_CPU.md)与[训练复用](co_allocation_20261229/VIEW_REUSE.md)按原条件搁置。

### 同人跨会话的监督分配

**平均收益、个人风险和成本归因必须并列。** [R142 六臂](co_simplify_20261228/co2/CLOSEOUT.md)两库各九人，先在人内平均两个配对种子。PM 对同期 S0 +2.334、+2.150，库均 +2.242，14/18 人提高。对 PP、MM 分别 +1.717／+3.241 和 +2.237／+1.431。另两简化对手 P、M4 也落后，两库每种子及逐一去人仍为正。[001 去任意两人](../../../_work/independent_topics_20261229/H/REPORT.md#L239)仍胜 S0，对 PP 最低 −0.521。[按人重采样](co_simplify_20261228/co2/CLOSEOUT.md)的 001 PM−S0 描述区间跨零。

- **原判。** [NO_SIGNAL / RISK_STOP](mvcnet-co-banks-v1_decision.yaml)。足舌少错，001 的 A06、A07 手与非手混淆增加，对 S0 两次均降，平均 −6.771、−5.208。共卡干扰 001 计时，只有 004 满足全部要求。[R141 与 R142](co_simplify_20261228/FINDINGS.md) 的 S0、P、M4 各自分数完全相同，不增加独立证据。001 的 PP 对 S0 最差仅 −1.389，004 的 MM 成本更低。
- **资源。** PM 对 S0 [训练峰值](co_simplify_20261228/co2/COST_PAIRS.csv)省 80.6%、76.5%。逐人逐 seed 的 (S0−P)/(S0−PM) 中位数 98.2%、97.9%，绝大部分已由删支实现。PM 比 P 仅再省约 108、98 MiB，反比 M4 多约 152、144 MiB，进程时间比中位数 2.534、1.695。S0 也只用一次 raw 前向。[同期实测峰值](co_simplify_20261228/co2/FIT_TELEMETRY.csv) · [F 的成本核算](../../../_work/independent_topics_20261229/F/REPORT.md#L183)
- **动作。** 001 的[两类分差比较](co_simplify_20261228/co2/SUPERVISION_ERRORS.csv)各取相应两类，不能相加重构四分类。P−M4、PP−MM 在左右手 +3.125、+2.083，在足舌 −2.739、−3.858。[PM 对 PP 净增 89 次](co_simplify_20261228/co2/CLOSEOUT.md#什么时候需要不同监督)，足舌少错 107，另两类混淆多错 18。004 只有左右手，不能照搬这个解释。
- **个体与集合。** [整宽与分组的增强效应](../../../_work/mvcnet_r142_20261229/PAIRED.csv)人均同号 9/9、8/9，两种子均严格同号仅 7/9、5/9。001 的 PM 同时胜 MM 手别与 PP 足舌，按人平均 7 人，两种子各自均满足仅 2 人。PM 对[两整宽输出均值](../../../_work/mvcnet_r142_20261229/PAIRED.csv)只高 0.482、0.164。单次前向有应用价值，未证明优于集成或可为新人选策略。

**同等训练机会下的反证。** 以下均保留原比较与损害，不能按库、按人选赢家。

| 解释 | 关键反例 |
|---|---|
| 必须固定增强角色 | [R143](co_allocation_20261229/equal/CLOSEOUT.md) 对等量轮换 +2.431、+0.521，对整宽交替 +2.257、+0.347，004 随会话换向，[NO_SIGNAL / ROTATION_NOT_SEPARATED](mvcnet-co-duty-v1_decision.yaml)。001 净增 126 次中 83 次来自手与非手选组，非脑区特化证据。[源侧信号不足以选人](co_allocation_20261229/ACTION_RANK.md) |
| 合分接受监督便能改进 | [R144](co_allocation_20261229/joint/CLOSEOUT.md) RawJoint 使两半平均下降，合分补偿增加。对 Fixed 最终只 +0.019、+0.236，均随种子变号。[NO_SIGNAL / INSUFFICIENT_JOINT_SUPPORT](mvcnet-md5-cojoint-v1_decision.yaml)。[Fixed 对同期 S0](co_allocation_20261229/joint/TABLES.md#按人检查) +3.742、+1.114，A06、A07 本次改善，不推翻前次风险 |
| 裁窗后固定优于全宽 | [R147](mvcnet-md5-cotwin-v1_decision.yaml) 对 Aug、TwinAug、Switch 在 001 +0.367、+0.965、+1.601，004 −0.774、−2.078、−1.562。[A07、B09 明显受损](co_allocation_20261229/LINEAR_147.md)，NO_SIGNAL / RISK_STOP。[四次比较](co_allocation_20261229/HOMOGENEOUS.md)不都重现极端个体差距，不能只归因早选或单类偏置 |
| 反射、重组或改变极性损失 | [R148](co_allocation_20261229/quad/CLOSEOUT.md) 同人同类反射胜原样重复但双库输频移，反转停。[R150](co_allocation_20261229/even/CLOSEOUT.md) 平均符号分数再算损失，[分量排序反向变化](co_allocation_20261229/RESPONSE_150.md)，对直接反号分类 −0.984、+0.727，A07 −10.590。保留普通 PairCE（75.810%、81.062%）作对手。[R151](co_allocation_20261229/shield/CLOSEOUT.md) 仅回传共用部分相对 PairCE −1.022、+0.097，A07 对直接反号 −10.069。两条实例均停 |
| 正负读出换一种写法就新增了机制 | 同一归一化输出、聚合与共享掩码、只加一次偏置时，线性项与余项分开赋权、GELU 加线性旁路、拼接正负激活后线性分类[可表达同一组函数](co_allocation_20261229/SHARED_WEIGHTS.md)。无仿射变换槽下还要区分[平均分数与平均损失](co_allocation_20261229/PARITY.md)。若要重开，指出不同的信息或学习约束。此等价不涵盖原始 EEG 取负经过带偏置前端，也不保证独立掩码或 Adam 更新相同 |
| 特定拓扑有普遍优势 | [R149](co_allocation_20261229/compare/CLOSEOUT.md) 直接八格对 SimNeXt-EEG 移植在多视图与重组下，001 分别 +11.208、+5.131，004 −0.652、+0.159，计算和参数不利。001 多视图对重组平均 +3.839，A02、A05 各损超 5 点，停止。配方、正则、容量和进度混杂。[R147 Aug 与 Direct 同种子复现](co_allocation_20261229/REPEAT_149.md) |
| 双投影能利用电极先后 | [R152](co_allocation_20261229/lag/CLOSEOUT.md) 反转时间核时非线性分量作用增大，对单投影完整分类仅 −0.347、+0.377，普通前后半核也可产生类似作用。近两倍卷积开支未换来持续收益，停止。保留[表达限制](co_allocation_20261229/LAG_LIMIT.md)、[已有反例](co_allocation_20261229/LAG.md)和[变换约束](co_allocation_20261229/SYMMETRY.md) |

**短窗强对照的真实身份。** [逐条复算](../../../_work/mvcnet_integration_20261230/view_check/co_pairs.csv)表明，R147 Aug 与 R150 Flip 同分，R150 与 R151 重复的三种方法也各自同分。001／004 的 [PairCE](../../../_work/mvcnet_integration_20261230/view_check/co_same_recipe.csv) 为 75.810%／81.062%，TwinAug 为 74.653%／81.582%。两者的增强路径各用本批统计，无独立可学仿射与运行量，不能当作四套完整 BN 的 P。[R150](co_allocation_20261229/even/RESEARCH_BRIEF.md) 保留取负对改用同号的 Copy 为 +1.312／−0.020 点。它没有 S 的细节头，不能回答取负该不该直接监督细节。

**参照隔离。** R143 的 004 S0 中 B08 两次选点前对比损失超[余弦上界](co_allocation_20261229/equal/TECHNICAL.md)，分叉均在 2 号卡，原因未知。保留分母，暂停用该库对同期 S0 的差值提级或复用。简化臂已物理移除该路径。[R144 避开该卡后未见同类越界](co_allocation_20261229/joint/TECHNICAL.md)不能填回缺口。历史 S0／DB 比较仅供敏感性判断。

### 先前三臂复核

**区分旧窗、提示后窗与训练限制。** [专题 C](../../../_work/independent_topics_20261229/C/REPORT.md) 指出 S 的推断细节可折叠成共享滤波器约束的仿射时空模板。共享梯度与随机掩码仍影响训练。[专题 D](../../../_work/independent_topics_20261229/D/REPORT.md) 对齐 5,184 道 001 题后，普通细分解释大量互补，不能据此拼接两条跨人方法。与 R142 无关。

| 比较 | 仍成立的信号与限制 |
|---|---|
| [001 旧窗](signed_detail_001_20261222/CLOSEOUT.md) | S 对 M4 +2.035、对 F +1.418，但手报脚舌多 143 次，越过保护。[组别监督](group_anchor_001_20261222/CLOSEOUT.md)及[均值监督](coarse_recheck_001_20261222/CLOSEOUT.md)未稳定解决 |
| [提示后四秒五臂](cue_time_001_20261226/CLOSEOUT.md) | S 对 M4 +2.199，手报脚舌多 33 次、反向少 297，过原保护。对 F +0.976，6/9 人、4/5 种子正。A 对 S −0.378。[只保留首格加均值](v5_20261226/REASSESSMENT.md) S−F 仅 +0.120。后七格含早期，[后两秒的相对收益](v5_20261226/source/LATE.md)来自少丢分 |
| [同窗六臂](v5_20261226/r8/CLOSEOUT.md) | S 对 M4、F +2.145、+1.254，五种子均升，对 F_E、Fa_E 仅 +0.158、+0.255。S_E 对 S +0.664，7/9 人升，但种子净增 −4、37、40、−1、100 次，未足四次正向。删已训 S 后四格已 +0.509，早段重训额外 +0.154，仅 2/5 正。S_E 未晋级，均值仍用全窗 |
| [纠错来自哪里](v5_20261226/r8/NUMBERS.md#主分和细节各自改变多少判断) | S−F 净 +325 次中，均值 −2、细节 +327。S_E−F_E 净 +213 中，均值 +229、细节 −16。[S 对普通前四格 F4](v5_20261226/source/DIRECTION_ERRORS.md) 仅多对 7 次，少 246 次手报脚舌，却多 143 次脚舌互换。[监督改变误判方向](v5_20261226/source/TRAINING_CONTROL.md)，同权重删分不代替重训 |

**同窗仍有细节增量，位置解释不稳定。** [两轮分数分解](../../../_work/mvcnet_integration_20261230/positions.csv)按首半秒和其余七格两种加入顺序平均分摊。001 提示后完整四秒，R128、R137 的 S 相对 F，首格分别贡献 −0.021、+0.687 点，后七格 +0.882、+0.575 点。两种细节都改接各轮同一 M4 粗分数，S 仍多 +0.502、+0.965 点。两轮是同一批人。不能由此指定唯一有效时段或推断生理来源。

**为何保留普通细分与尺度控制。** [旧窗九个种子](../../../_work/mvcnet_paper_synthesis_20261226/tables/interaction_repeats.csv) A−S 在全读出 +0.517，仅提示格 +1.704，均值路 +3.301。[同窗反例](../../../_work/mvcnet_paper_synthesis_20261226/RESULTS.md)与[R128](v5_20261226/REASSESSMENT.md)均限制专属解释。[五次细节先平均](v5_20261226/source/STABILITY.md)，S−F 从 +0.976 缩为 +0.255，Zhou 的 B 段加回平均细节仍 −10.434。[S 改坏和改对都较少](v5_20261226/source/FLIPS.md)。[错配耐受差](v5_20261226/source/MATCH.md)主要由细节相对尺度解释，不足以解释整法。[重复试次](v5_20261226/source/S_REPEAT.md)和[互斥四人复算](v5_20261226/source/CUE_VARIATION.md)均非独立确认。

**提示附近能读出信息，来源未明。** 旧窗 A 全读出 62.37%，去提示格 58.06%，均值加提示格 62.70%。[早晚段重训](time_iso_20261223/CLOSEOUT.md)、[逐格](../../../_work/mvcnet_paper_synthesis_20261226/tables/surgery_scope.csv)与[眼电对照](../../../_work/mvcnet_paper_synthesis_20261226/tables/eog_concordance.csv)仍不能拆开视觉、动作准备、眼动和想象。[两窗同半秒](v5_20261226/source/WINDOW.md)的 S 分差相关 0.785，但净改错相关仅 0.242。

### 本次选题的历史依据

**旧组合失败，限制的是原来的合用方式。** 001 上把 A 的提示格分数加给 P0，25 组种子配对均正，平均 +2.546，对面错位格约 −0.005。等权集成 P0 与 A 的完整输出，四库只比两个 P0 高约 0.062。R119 的 J 将 A 的联合监督直接用于轻量 P 的四路，E 另修正取负视图的细节符号。E−J 在 001 为 +2.064，Zhou 为 −4.741，E 仍输给 001 单路 A。两种固定接法保留原判。[分数移植](../../../_work/mvcnet_paper_synthesis_20261226/tables/bridge.csv) · [同预算集成](../../../_work/mvcnet_paper_synthesis_20261226/tables/mix_scope.csv) · [联合训练](polar_views_20261223/CLOSEOUT.md) · [完整性边界](polar_views_20261223/INTEGRITY.md)

**接得上，新增价值却有限。** [原窗 LOSO 配对复算](../../../_work/mvcnet_integration_20261230/head_to_head.csv)中，001 的 9 人按种子 0、4 配对。加入同一份 A 的细节后，S0、轻量 P、M4 分别提高 3.50、3.55、3.24 点。P 接入后 62.59%，对单独 A 的 62.48% 净多判对 11 次，两种子方向相反，普通概率平均已有 62.86%。P 加 A 细节在 002、Zhou 反降 0.56、4.66 点。[五种子 P0 加 A 细节](../../../_work/mvcnet_integration_20261230/scope.csv)对 P0 四库等权 −0.18，36 人等权 +0.09。两模型交换用于定位互补，不能据此宣称单模型联合训练获益。

**哪些变换适合直接监督细节？** [R119 的 J 梯度复算](../../../_work/mvcnet_integration_20261230/view_check/gradient_summary.csv)显示，001 的 72 次抽查中，取负与原始输入对粗分类头有 69 次同向，对细节头却全部反向，Zhou 的 32 次也全部反向。频移和镜像的细节梯度合起来在 001 全部同向，在 Zhou 反向 31/32 次。把取负保留给粗分类、仅撤去它对细节的直接监督，是此后实际检验的方案。前者允许其他增强帮助细节，Zhou 正好挑战这个前提。改变直接监督仍会经共享卷积影响两路，同系数总量也不保证梯度等强。

[原批次梯度投影](../../../_work/mvcnet_integration_20261230/view_check/head_projections.csv)中，只排除取负时，细节头梯度沿原始梯度方向的投影在 104 次抽查中均高于均匀监督，低于只用原始信号。训练快照不能给重训后的准确率排序。[合成检查](../../../_work/mvcnet_integration_20261230/view_check/probe.json)只证明分配可实现。频移会改变局部相位，均值路仍含有符号响应，不能直接称为极性不变的节律包络。固定格权重若紧接自由线性头，可并入该头。若主张自适应，应说明对不同试次实际增加了什么能力。

**共同训练后的增量来自哪里？** [R155](integration_20261230/co/CLOSEOUT.md)直接检验以上问题。提示后四秒同人跨会话，均值轻量多视图 Lean 对同一主干原始四掩码 M4 在 001、004 高 3.99、2.86 点。两库两次均正，001 的 A02 低 5.21 点。对完整 S0 高 0.25、0.23 点，训练进程显存峰值配对比约 21%、25%。原始推断路径同规模。这些读数不足以证明统计等效、精度提升或推断提速。旧窗 [R141](co_simplify_20261228/co1/CLOSEOUT.md) 的保效失败和旧窗跨人 P 对 M4 的反例仍成立。

在同一题加上排除取负直接监督的细节头，完整输出相对 Lean 高 1.43、0.12 点。[分解](integration_20261230/co/READOUT.json)为已学均值路径 −0.52、−0.69，读出补回 +1.95、+0.82。001 的手类召回改善，足舌下降，去掉 A02 和 A04 后净差 −0.97。004 纠正 251、破坏 250 行次，种子方向相反。对激活后的普通差分两库均高，对均摊监督仅 001 净正。[伪迹标记核对](integration_20261230/co/BY_FLAG.json)显示两库中 Lean 对 M4 的增量主要由未标记试次贡献，不能据此推断生理来源。关闭这次整合，不再用原始分数移植或初始梯度支持继续调权。没有跨人合用结论。

**同一输入下的对手能改变整法取舍。** [R156 五臂](integration_20261230/peer/TABLES.md)各训 500 轮，Lean 在 001、004 达到 77.855%、86.989%。对同主干三组重组高 2.739、3.065 点，对混合归一化同四视图高 1.138、1.024 点。后者同时改变 BN 参数、统计和批量。对更小的 SimNeXt-EEG 加重组高 5.613、0.692 点，004 去掉 B06 反为 −0.081。重组主干却在两库都低于 CT16 约两点。相同重组并不消除其他训练配套的差异。

[原判 NO_SIGNAL / RISK_STOP](mvcnet-md5-cuepeer-v1_decision.yaml)限定整法。A02 在 001 对 CT16 两次低 19.10、3.82 点，左右手类对排序和手与非手混淆均受损。全体九人手与非手错误却减少，掩盖左右手互错增加。[逐条分解](integration_20261230/peer/ERROR_ANALYSIS.json)须分清两次都错、只改变错误类别的情形。对手优势不能全归因于时间注意力，也不能用个别旧错例选人。这项观察提出了能否移植到时间优先结构的问题。

**归一化的贡献与增强的净价值可以相反。** [R157 原判](mvcnet-md5-cuecross-v1_decision.yaml)仍为 NO_SIGNAL / RISK_STOP。CTBank 相对同结构混合四视图为 +2.411、+0.823，两库两种子同向。混合四视图相对同结构重组为 −4.205、−0.322，分路只在 004 追回这部分差距。001 的 A02 对 CT16 降 18.40 点，对 Lean 则有五人降至少五点。001 相对混合视图虽多判对，超过 99% 置信的误判仍从 67 增至 109。不能直接给这套训练加大投入。

两套骨干和配方下，“分路四视图减同类重组”的[差中差](integration_20261230/transfer/INTERACTION.json)为 −4.533、−2.564 点，两库两次及任去一人均负。[误判组成](integration_20261230/transfer/INTERACTION_ERRORS.csv)中，001 的手别、手与非手、足舌和 004 两会话左右手均有负贡献。含首矩与随机掩码差异，不归为单一注意力效应。[跨轮核对](integration_20261230/REPEATS_156_157.json)发现三种复用设计的 108 对均独立重训、得分完全相同，同人同种子不得重计。

**保住局部表示也可能损失时间信息。** [R158 原判](mvcnet-md5-cuetoken-v1_decision.yaml)为 NO_SIGNAL / RISK_STOP。001、004 中，TokenSR 对全池重组低 0.675、0.159 点，对 Lean 低 1.563、1.153，A09、B05 各降逾十点。[源侧](integration_20261230/SR_SUPPORT.md)虽见重组改变局部响应，复用同一供体时先编码再换比先换信号在 001 少 1.813 点，两种子均负，其中手与非手互错贡献 −1.23。004 差 +0.005，两种子反向。对重复原样只高 0.579、低 0.694，停止该实例。

[同批换信号](integration_20261230/tokens/TABLES.md)对四次原样在 001 九人均正，004 人均却低 0.699。对 Lean 人均 +0.251、−1.158，分别只有三人和五人正。对全池抽样还改变了是否有放回。[两轮共同对照](integration_20261230/REPEATS_157_158.json)的 72 对得分逐项相同，不能增加样本量。

**能重现段差不保证解码改善。** [早期信号](integration_20261230/ACQUISITION.md)含动作差和采集段差，按来源移动一半可更好[重现跨段频谱](integration_20261230/SHRINK.md)。[R159 原判](mvcnet-md5-cueband-v1_decision.yaml)为 NO_SIGNAL / RISK_STOP。相对 Lean 低 0.212、0.164 点，001 的 A02 对 BatchSR 低 11.81 点，两库均未胜打乱。001 段差大小与对 Lean 增量的[相关](integration_20261230/profile/BLOCK_ASSOCIATION.json)为 0.795，对 Center 和 Shuffle 接近零，004 也未重现。不据此按人选用。两套参照的[72 对重训](integration_20261230/REPEATS_158_159.json)与 R158 完全复现，停止该频谱移动实例。

**互补不保证得益。** [R158 两项独立训练](integration_20261230/PAIR.md)各取一个不同初值，Lean 与 BatchSR 等权合概率为 81.925%、87.619%，超过两份 Lean 2.180、0.645 点，超过两份 BatchSR 1.022、0.858。四项比较均无人降五点。[独有正确](integration_20261230/RECUR.md)在同人、动作和采集块内仍会跨种子重复，004 的[同结构替代](integration_20261230/SAME_GRAPH.md)却能接近异构。[R157 交叉复算](integration_20261230/CROSSING.md)中反向分配的落差可由单体强弱解释，004 两路都用整条视图还稍好。不能说重组或固定去向必需。

[两路代价](integration_20261230/PAIR_COST.md)比单路多，也需要两次选点，36 对中 20 对若限同一轮，两侧[单独验证均值](integration_20261230/SELECTION.md)至少少一点。上述成绩均为已曝光预测复算。两路、分开增强及相加决策有[近邻](integration_20261230/ROUTING.md)。若选择合用，贡献需由相同机会下的整法、分配是否必要或实测效率支撑。

**完整训练与总输入减半的结果不同。** [R160 原判](mvcnet-md5-cuepair-v1_decision.yaml)为 NO_SIGNAL / INSUFFICIENT_JOINT_SUPPORT。001 上，空间侧轮换整条变换、时间侧同批重组比轮换分配、两边都用整条变换高 0.945、0.791 点，后者仅三人正。004 对应 −0.501、+0.241，且对 Lean −0.365，两次异向。没有两库均需该分工的证据。[逐侧复算](integration_20261230/pair/COMPONENTS.json)中，合分比两侧均值高 3.318、0.751 点，独有正确可跨种子重复。相对[两套同种子完整训练](integration_20261230/REDUCTION.json)低 1.080、0.682，004 第五次会话主要少在两侧本身。[重复参照](integration_20261230/REPEATS_159_160.json)逐位相同，不增加样本量。

**两套完整训练是有力替代，却不能只靠增加输入。** [独立选点的同种子合分](integration_20261230/OPPORTUNITY.md)有 81.60%、87.31%。对两层 TCFormer 在 001 两次都 +0.77，004 为 +0.97、−1.32，B01 两次损失均超七点。对共同选点的 Split 两库四项均增，编码输入翻倍。完整方法应同时面对 [R162 的真实强参照](integration_20261230/rival_cost/TABLES.md)、[重训逐项核对](integration_20261230/REPEATS_160_162.json)以及同输入机会的替代。004 的均差不能掩盖 B01 的右手损失，也不能凭 B01 推断其他人的普遍机制。

[用分数确信度合用](integration_20261230/WITHIN_PAIR.md)已能改正一批分歧。[两侧反复共同错](integration_20261230/REPLACE.md)的 203、156 条里，[两层 TCFormer](integration_20261230/CHANGE.md)在两个种子均修复 24、14 条。相反也有 Split 稳定改好且新参照无法保住的判断。固定的[类别偏置](integration_20261230/CONFLICT.md)受其他正确次序限制。[两个骨干分路与合并对比](integration_20261230/VIEW_CHANGES.md)同向但极少重现同一批净改对。暂缓给现有组合加偏置、按人选择和第三路推断。

**减少核的数量不保证计算更省。** [同核共同调节与逐路调节](integration_20261230/gain/CLOSEOUT.md)同窗、同输入和同初值重训。相对 Lean 少 2,016 个训练参数，但[乘加相同、单条没有一致加速](integration_20261230/gain/SINGLE_TRIAL.md)。对原单路两库 −0.29、−0.18 点，001 对 BatchSR 的 A02 下降 11.11 点，原判 NO_SIGNAL / RISK_STOP。001 对单独调节只看手别排序 +0.77 点，实际左右互错反而增加。[高幅试次](integration_20261230/gain/AMPLITUDE.json)的部分改善被单独调节解释，未转化为整套解码收益。停止这项成对调节。若能在不同条件预言额外线路对实际错误的独特作用，再议。

[来源试次内有序变化](integration_20261230/ORDER_VALUE.md)未提供专属的细分次序收益。[先排序再中心化的反例](integration_20261230/ORDER_CENTER.md)显示，按幅度挑出起伏可重新引入均值信息。涉及保留早期表示时，先和简明的直接均值读出、同计算图上的普通监督比较。[两类决策相加已有近邻](integration_20261230/TWO_DECISIONS.md)。保留训练出的互补取决于早期表示的可访问性、监督和单体表现，不能由两个头或分数合并本身证明。

**局部约束的价值和宿主能力分开判断。** [R164 的五臂重学](integration_20261230/marginal/TABLES.md)用紧凑 EEG-TCNet 加局部对数能量读出。分开同类各位置的训练约束比整条供体上界多 4.90 / 1.13 点，001 九人全升。相对同图普通辅助多 4.61 / 1.35，004 第二次反向。整法却比输入重组少 3.51 / 0.43，比 Lean 少 8.68 / 1.80，001 对 Lean 九人都降、四人超 10 点。[原判](mvcnet-md5-cuemarg-v1_decision.yaml) NO_SIGNAL / RISK_STOP。保留局部训练限制改变共享模型的线索，关闭此实例。[末端单读](integration_20261230/marginal/HEAD_SUMMARY.csv)仅 45.66% / 72.90%，合分比局部单读多 2.01 / 2.99 点。不能把弱图上的改善直接当作强单路可获的收益。

**把约束搬到强单路后，001 的收益仍在。** [R165 四臂](integration_20261230/vote/TABLES.md)与[逐条核验](integration_20261230/vote/TECHNICAL.md)中，Factor 对普通交叉熵 +3.318 / +0.260 点，对整条同类供体上界 +2.701 / +0.585 点。两项均须过 0.60 的 004 都未过。001 对前者八人升、四类召回均提高，对后者九人全升。与每时段随机抽一次相比，额外 +1.003 / +0.107 点，004 第二次方向相反。保留[原判](mvcnet-md5-cuevote-v1_decision.yaml)，不把全部收益归给解析计算。[旧的 24 套比较](integration_20261230/COST_TARGET.md)中，训练参数不多于 Lean 的 14 套在 001 均低于两层 TCFormer 至少 2.97 点。[更新后的参数与正确率](integration_20261230/BOTH_165.png)和[共同纠正与损失](integration_20261230/UNANIMOUS_165.md)仍不能排除其他分组也有效或部分人受损。

**保留同一时间位置在 001 有用，二分类仍无跨会话证据。** [R166 等量交错](lean_factor_20261231/grid/TABLES.md)保持 512 项特征及分类权重成对、每组 64 项。Factor 对 Weave 提高 +2.836 / +0.097 点。001 八人升，四类召回均提高，末段源验证也稳定获益。004 种子、测试会话和两手差值均异向。无 5 点损害，原判 [NO_SIGNAL](mvcnet-md5-cuegrid-v1_decision.yaml)。[逐项复核](lean_factor_20261231/grid/REPEAT.csv)与 R165 的 36 格 Factor 实载状态和分数完全相同。两轮新增的是对照。共同时间改变的是训练中哪些响应必须一起支持分类。未区分感受野、组内协变及随机失活，未证明不可换的生理时段。

**解析上界的增量与轻量推断的来源分开。** [R167 同期实测](lean_factor_20261231/remix/TABLES.md)中，Factor 对波形重组 +1.370 / +0.184 点，对同供体读出置换 +1.620 / +0.188 点。001 两个种子均升，逐次留一均保留，舌类平均略降。004 均随种子变号，左手升、右手降。[同一试次的得失](lean_factor_20261231/remix/COMPARISONS.md)中，001 仅 Factor 相对 Lean 发生改变且另两者未同向改变的净值 −0.019 点，优先解释为共有可纠正试次上的净收益。三者[推断路径](lean_factor_20261231/remix/SINGLE_TRIAL.md)完全一样。相对 Wave 少一半训练编码，实测进程显存低约 19%，与置换相近。相对同种子双模型 LBsame 混合，A02 仍低 10.24 点。

**在最终组合里仍保留分路。** [R168 四格与交互](lean_factor_20261231/view/INTERACTION.md)匹配真实批序和失活掩码。001 普通监督下分路 +0.772，分路下加目标 +3.318，混合下加目标 +2.045，交互 +1.273，两种子同向但仅五人正。004 对应 +1.381、+0.260、+0.546，交互 −0.285 且种子反向。分路同时改变统计、仿射和统计批量，不能单独归给某一项。001 组合对混合 CE 的 18 格全部升，004 有两人均值低。[逐人重复情景](lean_factor_20261231/reappraisal/REPEAT.md)和[动作排序](lean_factor_20261231/reappraisal/CHOICE.md)限制了对强整法的解释。两项分开和组合的实验都未证明特定生理路径。

**保留完整分组监督，限制必要性的范围。** [R170 同掩码比较](lean_factor_20261231/moment/CLOSEOUT.md)对整条分差均分 +4.302 / +0.734，对分组二阶近似 +2.373 / +0.017 点。只 001 支持两项，NO_SIGNAL。001 两种子的 512 种逐人构成都胜二阶，004 对二阶改对和改错各 122 行次，左手升、右手降。[判后比较](lean_factor_20261231/moment/POSITIONS.md)显示 001 二阶仍低于波形重组和本地两层 TCFormer。[初值近似](lean_factor_20261231/reappraisal/MOMENT.md)与[任意整条重权](lean_factor_20261231/reappraisal/SPAN.md)说明分组能产生整条监督无法完全复现的更新，但初始相近没预测到最终效益。完整式未增加推断图，训练代价也未见足以改选的差距。暂不再换矩、供体或按库选目标。

**新目标允许怎样的更新。** [联合梯度](lean_factor_20261231/reappraisal/JOINT.md)在 36 批的所有可训练参数中，允许任意整条分数加权后，仍有约 28% / 29% 的目标差梯度不能解释。二阶和交错分组也会如此。[构造反例](lean_factor_20261231/reappraisal/ROTATION.md)固定整条分数、同类一二阶统计和分类器范数，完整式与真正重组的平均交叉熵仍可偏好相反方案。应写局部经验分差上界及其取舍，不能写精确边缘化或仅仅降低抽样方差。[004 错误对换](lean_factor_20261231/reappraisal/EXCHANGE.md)也不足以靠移动阈值解释。[原文近邻](lean_factor_20261231/reappraisal/PRIOR_ART.md)已有同类分段混合和同一特征重复失活。[反号计算](lean_factor_20261231/reappraisal/POLARITY.md)说明部分编码可共享，但须处理边缘和梯度，目前仅合成验证。

**为什么不能把分组收益全算成神经时间结构。** [损失与掩码](lean_factor_20261231/reappraisal/OVERLAP.md)给出完整式相对均分的非负差，来自不同位置对同类供体相对权重的分歧，独立失活本身就能产生。初值[固定分数拆分](lean_factor_20261231/PARTITION.md)时，只留掩码分配就有约 77% / 55% 的损失差，原特征分配却更接近共享卷积的更新方向。两者仍共享整条分数和信号幅值。与[真正重组](lean_factor_20261231/reappraisal/MASKED.md)对模型的偏好可以反向。[同人稳定性](lean_factor_20261231/reappraisal/ROBUST.md)也限制了对 004 的判断。

[单批复算](integration_20261230/READOUT.md)表明固定整条得分仍有局部梯度，但这种作用不专属于指数矩。上界针对重组后期望损失，[不必高于原实样损失](integration_20261230/TRAINING_MOMENTS.md)。[失活与替换](lean_factor_20261231/PARTITION.md)限制了从损失大小推断机制。[同类均衡置换](integration_20261230/DONOR_NOISE.md)与有放回 Sample 的期望相同，初值方差更低。每位置保留供体上下文、配对掩码和训练统计时，[波形与特征重组可等价](lean_factor_20261231/CUT.md)，普通波形拼接仍有区分力。轻量推断来自宿主，解析目标需单证训练价值。

[新的初值复算](lean_factor_20261231/reappraisal/MOMENT.md)中，按位置取二阶项对完整 Factor 相对普通 CE 的卷积梯度变化，方向余弦 0.980 / 0.919，残差 14.5% / 36.8%。保留每条总分并均分给八个位置却有 106.1% / 110.8% 残差。二阶近似在个别独立分差上违反单调性，初值上影响很小，完整矩是否影响解码仍未验证。[电极间时差](lean_factor_20261231/reappraisal/LAG.md)相对单独实部有额外信息，整体低于简单功率。[延长时间核的依据](lean_factor_20261231/reappraisal/REACH.md)在原参考下不足。[差分与常规带功率](lean_factor_20261231/reappraisal/SLOPE.md)都能改善源内跨段的动作排序，8–30 Hz 对两个完整任务更好。先保留可学习空间投影和短核。以上均为同一批早期行的结构反例，不替代实际训练。

**不把来源变化都归因于注意力。** [早期行重建](integration_20261230/ORIGIN.md)和[固定初值的同图干预](integration_20261230/ORIGIN_CONTEXT.md)中，输入重组对两层 TCFormer 的位置混合统计有影响。把注意力权重统一为均值仍有更大差异。未测删除注意力后重训的效用，暂缓单凭这一诊断再拆整网归一化。

**保留 S 作为对照有价值，强制让它参与每次决定要付代价。** [V5 第三轮的等权合并复算](v5_20261226/source/DOUBLE.md)中，S 与 Half 比单个 Half 在 001 高 1.63 点。与两个种子的 Half 等权平均相比只高 0.51 点。两个配对方向合计净多判对 53 次，A05 一人净多判对 54 次，另外八人合计少一次。002、004 和 Zhou 对两个 Half 分别低 0.76、0.42、5.21 点。Zhou 四人全降。固定等权融合不再投入。评估保留时序分差的价值时要区分同样数量的不同初值、不同读出及个体受损。该复算不能判定联合重训。

**换窗未消除增强收益的分歧。** [Zhou 双窗](zhou_clock_20261223/CLOSEOUT.md)没有救回固定 A。[Zhou 变换析因](zhou_temporal_20261224/CLOSEOUT.md)与[004 复核](polarity_004_20261224/CLOSEOUT.md)把真正分歧指向取负训练。按各自对齐条件，SN 相对匹配控制 U 在 Zhou +7.016，在 004 −0.344。旧 T 的单格梯度复查异常仍保留，[极值界限](zhou_temporal_20261224/SUPPLEMENT.json)不改变其处置。

**奇偶分解能描述差别，现有规则选不准哪些决定该改。** [EV](ev_pair_20261224/CLOSEOUT.md)相对 SN 在 004 +0.224、Zhou −3.044。[G 对 65 个已训 EV 状态的无训练回放](odd_support_20261225/CLOSEOUT.md)相对 EV 为 −0.539、+3.283，相对 SN 为 −0.315、+0.238。对事后等次数匹配控制只余 +0.069、−0.036，该控制不能部署。关闭本次固定监督和逐试次门，仅靠改阈值不足以重开。[分库比较](../../../_work/mvcnet_paper_synthesis_20261226/tables/latest_contrasts.csv) · [逐人解释](../../../_work/mvcnet_odd_to_time_20261226/NEXT.md)

### 已暴露错分与可纠正性

002 的 S0 从 T 到 E 脚召回平均降 8.87 点，人的手脚排序有升有降。旧两种子都错的 144 条 E 脚中，135 条未被所审五轮任一臂双种子稳定纠正。这个交集漏掉分数变化和单次错误，不能据此断言不可解码。001 的 S 能改对部分旧错例，也会破坏旧正确。优先同时检查正确与错误之间的双向变化。旧错例可形成假设，不按审计标签挑选个体、训练路由或样本。[阶段复算](../../../_work/mvcnet_scientific_retrospective_20261213/EVIDENCE.md#stages) · [旧例分层](signed_detail_001_20261222/RESIDUAL_TRANSFER.json) · [旧总览](UNDERSTANDING_CHRONICLE_20261226.md#已暴露错分与可纠正性)

### 跨带信息与整体效用

002 的[跨带 CSP 森林](joint_band_csp_002_20261205/CLOSEOUT.md)对 S0 +0.938，对同树数分带森林 +0.357，排序覆盖和 E 脚保护未支持原实例。随后[整窗跨带门控](mvcnet-cross-band-conditional-readout-002-development-v1_decision.yaml)对 S0 −1.004，对同输入同参数的本带门控 −0.871。一种分类器可以读取信息，不保证另一种结构能在联合训练中利用它。

### 跨阶段与跨人类别方向

002 在源人的正交残差中能读到 T/E 类别方向，两个种子各 14/14 折通过，联合训练对 S0 仅 +0.045，两个种子异向。[原判](mvcnet-within-person-stage-class-direction-002-development-v1_decision.yaml)与 [001 跨日教师收尾](serial_selection_v42_20261130/14_CLOSEOUT.md)都要求区分源内重复性、跨人效用和简单平滑。若新问题依赖此类信息，先说明它在目标推理中怎样可用。

### 共享参照与个体风险

002 七轮 196 条 S0 记录仅有 28 个不同的 seed × 人坐标，同坐标预测相同。九个平均损失至少 5 点的候选×人位置集中在 3、4 号。旧 M99 对控制 +1.205，但控制对 S0 −1.071，候选对 S0 只 +0.134。重复使用同一参照不会增加独立证据。旧选模的批均 CE 在尾批会改变权重，源样本构成也会随种子改变。对新入口检查原主选和样本加权旁路各选了什么，不能事后换点。[七轮研究](../../../_work/screening_methods_20261213/REPORT.md) · [选模复核](../../../_work/mvcnet_reliability_20261213/REPORT.md#training) · [002 复用资格](../development_utility/README.md#s0-精确复用)

## 已检验解释和关闭边界

- **完整 Lean + Factor 的适用范围。** [R175 原判](mvcnet-md5-cuescale-v1-cost1_decision.yaml)关闭当前双库保效实例。停止靠追加种子、延长训练或弱化未标记保护救判。对微型对手有条件的容量增量不解除强对照风险。保留[成文复盘](lean_factor_20261231/PAPER_CASE.md)与[扩大前总览](lean_factor_20261231/CU_before_175.md)。一次 [agy 方案反驳](lean_factor_20261231/performance/review/DISPOSITION.md)已使用，未审结果，其余暂停，无正式 Claim。

- **逐试次训练分配。** [径向实例](mvcnet-raw-ce-radius-002-development-v1_decision.yaml)失败，旧控制的局部优势促成了后续比较。[001 与 Zhou](allocation_transfer_20261216/CLOSEOUT.md)一度有组合信号，随后[新种子复核](allocation_rms_20261217/CLOSEOUT.md)对 S0、统一倍率、输入逆 RMS 分别 −0.145、−0.424、−0.241。停止固定逆范数与分配机制。[CVC 梯度](raw_cvc_ce_conflict_002_20261209/CLOSEOUT.md)还表明方向可变时实际传到卷积的量可能很小。
- **源侧筛除。** [X0 交换](development_v43_20261204/X0_WEB_REVIEW_DISPOSITION_20261205.md)覆盖不足，[P8 选轴](development_v43_20261204/P8_SOURCE_CLOSEOUT.md)未胜必要控制，均未测联合训练效用。近邻插值、时间格风险、困难加权、频移等关到各自实例。[原关闭范围](UNDERSTANDING_CHRONICLE_20261226.md#已检验解释和关闭边界)
- **保留历史结论。** 原判决中的优效、风险、技术失败、计时待核、对照观察与外审状态按原件解释。局部反证约束已检验的宿主和条件。只有能导出不同可观测预测且旧对照不能回答的问题才值得重访。

**跨人原窗的共同限制。** 去重后 [15 种实现](v5_20261226/source/TRANSFERABILITY.md)中 Half 四库等权 71.74%，高于 Free 1.001 点，在 004 却低 0.513。[Half 对 Signed](v5_20261226/r3/CLOSEOUT.md) 四库均正，仅 002 同时达到对必要参照的完整要求，原判 NO_SIGNAL。[对历史 DSAINet](v5_20261226/r11/FRONTIER11.png) 的 BNCI 三库 +0.293、−0.540、−0.961，Zhou 左右手对 P0 −1.939，训练与验证未完全匹配。重复的 Half 不算新证据。

| 被挑战的解释 | 实测、反例与关闭条件 |
|---|---|
| 只靠时间方向或纯方差 | [Signed 对 Var](v5_20261226/r1/ORTHOGONAL.md) 在 001 九人均升，Zhou 四人均降，002 纯方差略好。001 DirVar 有一个初值异常单元，保留 [REVIEW 与隔离](v5_20261226/r1/CLOSEOUT.md)。[Basis 对 Free](v5_20261226/r2/CLOSEOUT.md) 各库随种子换向，停止固定方向压缩。[旧强参照](v5_20261226/source/COMMON_GAP.md)仍暴露 Zhou 两人集中损失、004 普遍小损失 |
| 空间校正普遍去偏 | [001 Half 对不校正](v5_20261226/r3/PEOPLE.png) +1.84，排序九人升，中点绝对值略增，A05 仍比 S 低 9.64。002 受一人影响，004 两次降，Zhou 变号。[专题 A](../../../_work/independent_topics_20261229/A/REPORT.md) 仅支持参考附近的一阶对应，远端可反向。保留 Free 判断增量，涉及特定形式时普通 Q 也有竞争力 |
| 保住逐轴幅度即可 | [Axis 对 Half](v5_20261226/r4_repair1/CLOSEOUT.md) 四库 −1.18、−1.74、−0.35、−2.48，两种子均降，002 三人至少损失 5 点。[BN 后](v5_20261226/r4_repair1/POWER_REFERENCE.md)原方向占比从 88.35%–97.46% 降到 24.21%–46.39%。关闭本例，不继续调强度。[资格失效](mvcnet-md5-axisgain-v1_decision.yaml)和[修复结案](mvcnet-md5-axisgain-v1-repair1_decision.yaml)分列 |
| 固定时钟或局部手工关系可替代学习 | [Clock](v5_20261226/r5_pack1/CLOSEOUT.md)、[Order](v5_20261226/r6/CLOSEOUT.md) 在 001 各有五人、三人损失至少 5 点。004 的 Clock 胜 Uniform 却仅比旧 Free 高 0.017。002 的 Order 胜 Even，而 Even 本身落后 Half。均触发个人风险 |
| 旧模型局部收益可直接迁移 | [旧 S 只保留提示后前两秒细节](v5_20261226/source/SUPPORT.md)四库同权重重计分均升，普通 F 也能受益。[Focus 对 Half](v5_20261226/r7/CLOSEOUT.md) 重训 −0.694、−0.603、+0.079、−1.504，未过。[原来能纠正的错误](v5_20261226/r7/TRANSFER.md)有 53%–78% 已由 Half 做对 |
| 分支专业化等于净收益 | [R138](v5_20261226/r9/CLOSEOUT.md) 功率核重心在 36 人两次训练均提升，相对 Half 仅 004 +0.388。002 对同容量分时对照两人至少降 5 点，一人超 10。停止分核实例。[固定分数的上限](v5_20261226/source/ATTENUATION.md)不覆盖重学 |
| 按错路分配监督 | [R139](v5_20261226/r10/CLOSEOUT.md) 相对普通训练只 002 +0.20，种子反向。004 对错配 −1.26，两人超 5 点损失。[1,029 条稳定错路](v5_20261226/r10/INTERPRETATION.md)合分多对 25 次，8,825 条原本两次都对的反而净少 289。NLL 和宏 F1 同降，004 验证尖峰原因未明。停止 |
| 让 8–13 Hz 直通 | [源侧代理量](v5_20261226/source/REFERENCE_PATH.md)改善，[R140](v5_20261226/r11/CLOSEOUT.md) 却在四库都落在 Half 与 Free 之间。004 的[分歧部分](v5_20261226/r11/INTERPRETATION.md)多对 123 次，共同判断净少 114 次。关闭固定频带实例，不据该代理继续挑带 |

## 当前未决问题

**用以下问题重估下一步投入。** [整合分析](../../../_work/mvcnet_integration_20261230/README.md)和[视图监督复核](../../../_work/mvcnet_integration_20261230/view_check/README.md)提供假设与反例。模型、对照和次序由新证据决定，沿用原判与关闭边界。

1. **同一推断成本下，额外的训练目标是否值得？** [同人复算](lean_factor_20261231/performance_cost/SOURCE_LATE.md)中，旧 0、1 的 001 普通 Lean 对两层原配方低 2.97 点，加 Factor 后比普通 Lean 多 3.32 点，对强参照只多 0.35 点。004 依次为 −0.49、+0.26、−0.23。对波形重组只有 +1.37 / +0.18。新三次并未重做这两个同图对照。若有新的可区分证据，先检验固定四视图、分路归一化及读出的条件下，局部分差训练能否超过同图实际重组并保住个人表现。把训练编码成本与主干参数分别解释。不能重新按单库过线。
2. **哪些条件会改变论文竞争力？** [扩大验证](lean_factor_20261231/performance_cost/TABLES.md)已经比较强、小对手及其增强配方。[TCFormer 公开实现](integration_20261230/TCFORMER_REFERENCE.md)的重组池、次数、验证和调度仍有差异。不能跨论文排名。[同窗跨人划分](integration_20261230/SCOPE_COST.md)能扩展协议，不能恢复未见人员。当前把 001 的结果作为四类条件下的研究线索，004 的反例并列。换核、加宽或延长训练须能解释现有证据不能区分的瓶颈。 PM 对历史 B0 +4.22、+4.50，对[同编号两种子 DBConformer](co_simplify_20261228/co1/CO_HISTORY.csv) +4.09、−0.36。[004 的 DB](../../../_work/independent_topics_20261229/F/REPORT.md#L217) 两种子 77.941%、五种子 77.530%，分处 PM 77.584% 两边。[Fixed](co_allocation_20261229/joint/HISTORY.json) 对历史五次仅 +4.306、+0.035。[90 个划分重建](co_allocation_20261229/CO_SPLIT_CHECK.md)与原日志能解释摘要排序差，但旧 DB 无实际下标，批量、增强及更新机会不同。需同协议、同窗和训练机会匹配，[原四秒窗](co_simplify_20261228/source/PROTOCOL_COMPARISON.md)不能对标提示后四秒排名。
3. **什么设计值得写成贡献？** 用普通细分、简单增强或简化归一化挑战相应解释，查个体代价能否事前预测。 [A06、A07](../../../_work/mvcnet_r142_20261229/PAIRED.png) 在整宽与分组的增强差值都为正，PM 对 S0 却受损，参照不同，病因未定。[近邻](../../../_work/independent_topics_20261229/G/REPORT.md#L80)已有部分参数接受重增强与分支监督。若重新投入，应说明 EEG 变换、标签和约束怎样同时影响最终动作、个人损害与实测资源。[专题 B](../../../_work/independent_topics_20261229/B/REPORT.md)、[专题 E](../../../_work/independent_topics_20261229/E/REPORT.md)只提供对照与分析思路。禁止按已见测试挑人或调权。

### 现有特征能否联合判别

**跨人路线重估时先查这些反例。** 已有证据不支持固定融合或继续调同骨架，但不排除能事前识别得失、改变实际学习能力的新方案。

- [Half 和 Free 两次均错的 2,663 条](v5_20261226/source/DISAGREEMENT.md)中 S 与方差模型都能两次纠正的仅 24 条。001、004 仅方差稳定正确且 S 两错有 72、104 条，直接换掉 Half 却 −10.233、−2.309。[读出导数正交](v5_20261226/source/PROJECTION_GRAD.md)仍留约 60%–65% 共享时间卷积重叠。[004 共同错误](v5_20261226/source/RAW_ALIGNMENT.md)中，单修复特定 26 条至多 +0.398，真值交集不能部署。
- [源行](v5_20261226/source/MOMENT.md) 8–13 Hz 方差类差跨人有一致性，[最终多类竞争](v5_20261226/source/PAIR_READOUT.md)却能反向。001 足舌 Var 对 S 排序低 14.01 点，九人均降。[持续与局部](v5_20261226/source/FINDINGS.md)、[空间相对项](v5_20261226/source/TEMPLATE.md)和[有限波包](v5_20261226/source/REVERSAL.md)是表示线索。[同条与异配](v5_20261226/source/PAIR_ORIGIN.md)、[共享错误](v5_20261226/source/COUPLING.md)、[留一估计](v5_20261226/source/SHRINK.md)及[卷积构造](v5_20261226/source/SIGNED_SPACE.md)限制相位、固定波形权重和精确保真解释。
- [Free 的 A05](v5_20261226/r2/OFFSET.md) 类对排序约 90%，四分类 41.67%。[A05、A06 的单类误报](v5_20261226/r2/RIVALS.md)不能推出普遍限幅。[避开其他源人类差的扰动](v5_20261226/source/NUISANCE.md)在 004 有 6/8 人反而更扰动本人类差。[002 的大幅值](v5_20261226/source/AMPLITUDE.md)不能剔除。[截距预报](cross_class_score_center_002_20261206/CLOSEOUT.md)与[全白化](CURRENT_UNDERSTANDING_before_20261208.md#u94-同试次宽带参照未过双向留人门)已有反例。
- [765 条轨迹](v5_20261226/source/TRANSFER.md)中 002、Zhou 前十轮验证与最终 S−M4 五个种子均相反。[八次去重、1,080 组拟合](v5_20261226/source/TRANSFERABILITY.md)，56 个分库比较源验证命中 43，固定猜 Half 胜命中 44。不能用早期源内排名替代正式训练和原选点。[种子枚举](v5_20261226/source/REPEAT.md)中 Zhou 的 S−M4 风险持续，002 的 P0−B0 则有不复现的个体大损。[Zhou B 段](v5_20261226/source/SEGMENT.md)应分段看排序与决定。
- [同主干本机实测](v5_20261226/r1/latency/RESULTS.md)少参数未必更快。[远隔时段乘积](remote_interval_002_20261217/CLOSEOUT.md)、[八窗空间重合](window_overlap_002_20261218/CLOSEOUT.md)和[八维比例](v5_20261226/source/TREE_SOURCE.md)等固定解释不足以继续原实例。要能说明哪里丢了哪类信息，简单读出为何也拿不到，什么结果会推翻。

### 哪些情况下应换问题

1. **紧凑模型能在代表性条件上胜过简单读出。** 优先巩固一个方法，说明收益、实际资源和损害分布。旧 001 的 A 对本地 DSAINet +0.316，三项 BNCI 均值却低约 1.17 点。强方法需要同协议核对。文献中的时间趋势、多尺度、分视图统计和多掩码均有近邻，新意要落在能检验的区别上。[论文与近邻](../../../_work/mvcnet_paper_synthesis_20261226/LITERATURE.md) · [本地对照](../../../_work/mvcnet_paper_synthesis_20261226/tables/strong_paired.csv)
2. **简单方法保住收益。** 收回固定分组、特殊监督或指定读出的必要性解释，核对更简单的整法是否值得成文。若只在特定条件受益，就说明适用边界。R142 [原实例](mvcnet-co-banks-v1_decision.yaml)保持停止，不再调联合系数。
3. **强对照仍能解释主要收益，其他改动又不能增加实际效用。** 当前四库原窗跨被试的连续微调到此收束。保留简单对照、不同窗口和训练的反例，暂不再对相同主干调位置、频带、强度或种子。若有可观测条件能事先区分何时该改判，或有真正不同的训练应用及可验收代价，再评估投入。DSAINet 的进展本身不构成停止理由。

成文时让主结果说明完整方法在预定应用里的净价值，让消融解释各设计的必要性，保留反向条件和逐人风险。无需每库大涨、每个辅助指标获胜或完整解释脑机制。已冻结的保护、可比性和正式主张要求仍按各自记录执行。更详细的[研究取舍与论文蓝图](../../../_work/mvcnet_paper_synthesis_20261226/NEXT.md)是建议，具体排期和数值由新 brief 与授权确定。

## 历史查找

[2026-12-30 调整前原文](UNDERSTANDING_CHRONICLE_20261230.md)（SHA-256 `59c1fb9b3836879b5275c6e5bfa71f1c4c68f736216e08461ff5ba4493f4a488`） 展开全部逐项推导和当时的 341 个链接。按原标题查找，旧排序不替代当前判断。[全量复盘](../../../_work/mvcnet_paper_synthesis_20261226/REPORT.md)截至 R127，另见 [V5 早期九条记录](v5_20261226/CONCLUSION.md)、[R140 前后判决对照](v5_20261226/r11/DECISION_MAP.png)及 [R141／142](co_simplify_20261228/FINDINGS.md)。后续 CO 直接沿本页时段和监督主题进入原报告。

[2026-12-26 重整前逐字节快照](UNDERSTANDING_CHRONICLE_20261226.md)（SHA-256 `bbd01974346ad2f243a07517fd83fddb5790192e8ec8f705b8bb33a46bf8d4be`）保留各轮细节和原优先级。旧方案另见[第一批](CANDIDATE_RESERVE_20261212.md)、[第二批](CANDIDATE_RESERVE_20261212_BATCH2.md)、[第三批](CANDIDATE_RESERVE_20261213_BATCH3.md)。[复算入口](../../../_work/mvcnet_paper_synthesis_20261226/REPRODUCE.md) · [历史资产路线](../../../_work/mvcnet_paper_synthesis_20261226/HISTORY.md) · [逐项追溯](../../../_work/mvcnet_paper_synthesis_20261226/CATALOG.md)

[重整前完整总览](CURRENT_UNDERSTANDING_before_20261208.md)与原件逐字节一致（SHA-256 `fbe8a38768101ab7d9da97456bcf048b568972a23e6a8a9ec2db0632f1e43ebb`）。旧轮次可按原候选名或标题在快照中定位。已有文档直接引用的历史段落如下。

- <a id="u101-c0-正式收束s0-梯度同向筛选未支持训练投入"></a>[C0 与 S0 梯度筛选](CURRENT_UNDERSTANDING_before_20261208.md#u101-c0-正式收束s0-梯度同向筛选未支持训练投入)
- <a id="u102-自主轮依用户纠正继续时段协方差读出关闭"></a>[时段协方差读出](CURRENT_UNDERSTANDING_before_20261208.md#u102-自主轮依用户纠正继续时段协方差读出关闭)
