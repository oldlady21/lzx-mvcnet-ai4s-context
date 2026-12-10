# MVCNet 当前研究认识

本总览按科学问题汇总可改变设计取舍的认识，原轮判断及数据角色以直接记录为准，运行状态见 [State](STATE.yaml)，新工作以 [Prompt Index](../../../PROMPT_INDEX.yaml) 为准。[重整前原文快照](CURRENT_UNDERSTANDING_before_20261208.md)

## 当前研究判断

检验 S0 上的跨人增量 M 时，以 S0（VCN-P1）为 002 开发宿主。独立完整架构可另选适用强参照与评价条件，说明多视图信息如何到达推理时可用的 raw 路径。S0 是有范围限制的开发支架，主创新资格、新颖性及完整方法比较仍需证据。原 E 脚错误是研究线索，不是每个新机制的必备晋级目标。先看候选是否回答可推广的类别判别问题，再依主张设定指标及强对照。[活动 L3](../PROJECT_PROMPT_v4.5.md) · [三臂冻结记录](identity_freeze_20261118/README.md)

## 基模设计先验

作者论文的 raw 分类使用 CNN/Transformer 特征拼接。本地 UEP 和 VCN-P1 适配的 raw 推理路径为 CNN/IFNet 与分类头，Transformer 经对比训练影响参数，不能据论文的分类连接推断本地信息流。raw、flip、freq、cr 有各自 BN 状态及 affine，各 bank 仍是普通 BN。切断 CMC 一侧梯度也可能保留 CVC 的跨支影响。原论文、源码及本地证据应按各自身份读取。[论文解析](../../../../refs/paper-cards/mvcnet/MVCNet-paper-xray.md) · [来源与实现清单](next_auxiliary_20261029/CONTEXT_MANIFEST.json) · [历史 U1 与 U7](CURRENT_UNDERSTANDING_before_20261208.md#u1视图间的状态隔离不等于视图内部的训练推理一致)

## 宿主与可比边界

S0 为 VCN-P1，raw/flip 配比 G0 是 S0 加静态 CE 权重。G0 在 001 有开发正信号，002、004 和 Zhou 的扩展没有建立稳定优势；Zhou 对反向权重更低。F0 加 ACM 在 001 对 G0 平均 −0.376 pp，不能以 F0 高于 B0 推断 ACM 增益。按数据集、seed、完整配方和留人协议比较，不把配比预设为 M 的必要宿主。[四库配比](ifnet_view_ce_balance_xdataset_20261128/SCIENCE_CLOSEOUT.md) · [F0 五臂](damvnet_001_20261128/SCIENCE_CLOSEOUT.md)

002 是已暴露开发数据，14 人、两个 seed 共享同一被试池。其现行训练在完整轮次中按源验证准确率选权重，准确率在既定容差内时比较验证损失。该选点定义与 DSAINet 的双源 NLL 不同。各候选依其事前主张、匹配控制和个体风险判断；可信 M 固定后优先复核 001，再检查加入 raw/flip 配比的边际作用与交互。[002 拟合入口](within_person_stage_class_direction_002_20261207/worker.py) · [源验证选择实现](ifnet_view_ce_balance_xdataset_20261128/source_snapshot/s8_r8/scripts/run_dsainet_bnci2014001.py)

## 按问题综合的认识

四库五 seed 的 S0−B0 ACC 分别为 001 +2.284、002 +1.920、004 +0.370、Zhou +1.436 pp。两 seed 的 G0−S0 则分别为 +1.235、+0.179、+0.292、+0.321 pp。两组数来自不同复验，应在各自矩阵内配对。四库 P0（S0 加 ACM）相对 B0 的组合效用门过了三库，ACM 对 S0 的增量门四库均未过。保留 S0 的开发价值，将新机制 M 和固定配比分开检验。[冻结三臂身份与四库表](identity_freeze_20261118/README.md) · [G0 四库对照](ifnet_view_ce_balance_xdataset_20261128/SCIENCE_CLOSEOUT.md)

在同期 raw／增强双 BN 对照下，S0−D2 在 001 为 +2.402 pp，在 004 为 +0.033 pp 且两个 seed 方向不同。这项直接对照给出了按增强分别参数化的适用边界，也说明 001 的优势不能直接成为 002 或 004 的预期增量。[001 对照](dual_bn_001/SCIENCE_CLOSEOUT_20261120.md) · [004 对照](task_evidence_selection_20261119/dual_bn_004/SCIENCE_CLOSEOUT_20261120.md)

### 视图归一化与辅助信息

VCN-P1 的视图独立状态与 affine 支持不同视图统计的明确建模，但不证明各视图内 BN 训练和推理一致，也不自动证明与新模块正交。单独增强读出虽有均值收益，seed 方向不一致及被试覆盖不足，关闭固定读出实例。后续判断区分源内可读性、相对 S0 的净收益和与简单控制的机制差。[历史 U1–U3](CURRENT_UNDERSTANDING_before_20261208.md#u1视图间的状态隔离不等于视图内部的训练推理一致) · [读出原分析](augmentation_readout/repair_resume69_oom_20261018/analysis_20261024/REPORT.md)

逐试次 raw CVC 冲突投影的原生接线可在同范数下区分方向，但在 002 的原生 B64 初始化核查中，卷积更新差仅 0.021%–0.040%，两个 seed 各 0/14 折达到 0.5% 门。关闭该固定辅助梯度实例，保留实际传入卷积的剂量核查作为后继设计约束。[源侧收束](raw_cvc_ce_conflict_002_20261209/CLOSEOUT.md)

### 已暴露错分与可纠正性

002 的 E 阶段脚类错分和 run 差异是真实现象；反馈与时间顺序共同变化，不能归因于反馈本身。原 S0 双 seed 共错的 144 条 E 脚中，135 条在所审五轮任一臂均未双 seed 稳定纠正；严格交集遗漏单 seed 错误及未翻类的连续分数改善。此结果降低围绕同一错误集合反复更换局部干预的优先级，不能推断 EEG 判别上限。[逐行审计](persistent_error_audit_002_20261207/REVIEW_DISPOSITION.md)

共同时间形变也影响大量原本正确的手和脚，改变错误试次分数本身不足以证明针对性纠错。具体机制应在独立问题下定义预测，历史亚组可作诊断或保护，成为硬门时须由当轮主张推导。[形变复核](common_clock_warp_002_20261207/REVIEW_DISPOSITION.md)

在 001，跨日教师的电极幅度响应有一定重现性，但单窗教师与四秒学生的目标不同，已有对照没有排除普通平滑或均匀混合。原教师和读出实例停于源侧。新的跨带或跨人设计需说明哪项关系能够迁移、哪个同信息控制能解释表面收益。[教师处置](serial_selection_v42_20261130/14_CLOSEOUT.md) · [均匀混合对照](serial_selection_v42_20261130/15_CLOSEOUT.md)

### 跨带信息与整体效用

固定跨带 CSP 森林对 S0 总体 +0.938 pp、对同树数分带森林 +0.357 pp，两种子均正；同时胜两项排序对照仅 3 人，E 脚召回对 S0 −1.429 pp，原实例依冻结门 STOP。它支持把跨带信息列为开发线索，不证明端到端可迁移。新结构若主张跨带交互，应比较相同合法输入下有竞争力的独立分带处理，事前定义整体效用、个体风险及自身机制预测。[跨带 CSP 收尾](joint_band_csp_002_20261205/CLOSEOUT.md)

随后训练的跨频带条件读出在 002 上对 S0 平均 −1.004 pp，对同输入、同参数的本带门控平均 −0.871 pp，两项比较在两个 seed 均负，且一人双 seed 平均下降至少 10 pp。按 `NO_SIGNAL / STOP` 关闭固定整窗跨带门控。本带门控自身均值也未超过同期 S0，暂不沿旁路门控换频段或剂量。[冻结判决](mvcnet-cross-band-conditional-readout-002-development-v1_decision.yaml)

### 跨阶段与跨人类别方向

同源人的 T/E 类别方向在原分类头正交残差中的源侧检查通过，各 seed 14/14 折。随后联合训练对 S0 的干净准确率仅 +0.045 pp，两个 seed 方向相反。对同剂量错配对照的 E 阶段手脚排序增量为 −0.897／+0.992 pp，均低于原定 +2 pp，原实例按 `NO_SIGNAL / STOP` 收束。冻结表示中的跨阶段方向可读性仍可作为有范围的观察，下一项开发优先检验不同的类别信息路径。[源侧结果与原门](within_person_stage_class_direction_002_20261207/RESEARCH_BRIEF.md) · [冻结判决](mvcnet-within-person-stage-class-direction-002-development-v1_decision.yaml)

## 已检验解释和关闭边界

- X0 002 晚段跨人交换受逐人类别阶段覆盖约束，run 约束复核后仍有两折不达门；已有设计收束，002 联合训练效用未测。[X0 收尾](development_v43_20261204/X0_WEB_REVIEW_DISPOSITION_20261205.md)
- P8 辅助路径类别基相对宽带同秩与标签置乱控制的 AUROC 增量均未达事前门，固定选轴停止，未进入联合训练。[P8 收尾](development_v43_20261204/P8_SOURCE_CLOSEOUT.md)
- 近邻插值、最坏时间格、困难度加权、正反频移和相对增益模式的 002 联合训练按各自合同 NO_SIGNAL。不同实例的负结果不能证明所有类别线索或结构改动无效。[逐行审计](persistent_error_audit_002_20261207/REVIEW_DISPOSITION.md) · [五轮指标来源](EVIDENCE_INDEX.yaml)
- 工程失败与有效科学反例分开保留，原合同、冻结比较与精确关闭范围不可通过改名或事后换门重释。[旧认识完整来源](CURRENT_UNDERSTANDING_before_20261208.md)

## 当前未决问题

1. S0 尚未利用的类别信息能否跨人、跨条件复用，并超过相同输入和训练机会的简单结构？优先区分可观测预测，而非围绕同一批 E 脚反复寻找敏感扰动。
2. 既有 S0 的总体效用、新机制的边际作用及两者交互能否在预定数据角色下分别确认？强对照追平候选时保留一般效用、收窄专属解释。
3. 若出现可信 M，001 等原优势条件能否保留收益，后加入配比是否仍有边际价值？正式未暴露对象确认及完整方法对比另依主张安排。

## 历史查找

[重整前完整总览](CURRENT_UNDERSTANDING_before_20261208.md)与原件逐字节一致（SHA-256 `fbe8a38768101ab7d9da97456bcf048b568972a23e6a8a9ec2db0632f1e43ebb`）。旧轮次可按原候选名或标题在快照中定位。已有文档直接引用的历史段落如下。

- <a id="u101-c0-正式收束s0-梯度同向筛选未支持训练投入"></a>[C0 与 S0 梯度筛选](CURRENT_UNDERSTANDING_before_20261208.md#u101-c0-正式收束s0-梯度同向筛选未支持训练投入)
- <a id="u102-自主轮依用户纠正继续时段协方差读出关闭"></a>[时段协方差读出](CURRENT_UNDERSTANDING_before_20261208.md#u102-自主轮依用户纠正继续时段协方差读出关闭)
