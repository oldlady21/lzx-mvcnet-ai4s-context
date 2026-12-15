# MVCNet 三臂研究身份冻结

冻结标识 `MVCNet-S8B-r8-three-arm-20261118`。本记录将三个身份与已经产生的源码、配置、结果、选模和权重绑定，适用于复现、引用与资产恢复。不同执行包、数据范围和试次合同保留各自版本。未来实现变更使用新身份。

| 身份 | 冻结定义 |
| --- | --- |
| B0 · 原生 MVCNet | 原 S8B r8 adapter 和 runner，使用原有增强与损失设置，保留原生 BN 路径，其余配置按对应冻结合同。 |
| S0 · VCN-P1 | 在同一 MVCNet/IFNet stem 的 BatchNorm1d 按 raw、flip、freq、cr 路由，分别维护 running state 和 affine。训练按实际视图路由，验证和测试固定 raw。 |
| P0 · VCN-P1＋ACM-R1 | 保留 S0 的前向、BN 路由与 CE/CVC 路径，在 CMC 的 IFNet 特征输入端使用 `detach()`，辅助端保留 CMC 梯度。三臂 LOSO 的模块 ID 为 `mvcnet.s8_loso.acm_r1.v1`。 |

S8B r8 原 adapter SHA-256 为 `c41df835aafc39df328993729672ca3f752494611bbf0590a19af38ede498cec`，原 runner 为 `b60a3504d355f57a8b55583820be7e6addb0eadd5697c759d4269ea8595063b7`。两份原始 r8 运输包及其配置、当前工作树实现、四臂析因源包和六个 LOSO 执行源包分别封装，各自可按成员哈希复查。冻结的 LOSO 设置为 seed 0–4、100 epochs、B64、FP32、Adam 0.001、源侧分层 80/20、源训练 Z-score、源验证最佳 checkpoint。预处理、任务范围、逐折划分与数据哈希以相应合同为准。历史 CO、CV、N1 和开发轮保留自己的设置。

## 四套 LOSO 结果

| 数据集 | B0 ACC | S0 ACC | P0 ACC | P0−B0，百分点 [95% CI] | P0−S0，百分点 [95% CI] |
| --- | ---: | ---: | ---: | ---: | ---: |
| BNCI2014001 | 56.408% | 58.692% | 58.951% | +2.542 [1.400, 3.704] | +0.258 [−0.305, 0.806] |
| BNCI2014004 | 70.744% | 71.114% | 71.180% | +0.436 [−1.091, 1.852] | +0.066 [−0.706, 0.939] |
| Zhou2016 | 80.589% | 82.025% | 82.551% | +1.963 [0.200, 4.638] | +0.527 [−0.090, 0.920] |
| BNCI2014002 | 67.268% | 69.188% | 69.857% | +2.589 [0.277, 5.072] | +0.670 [−0.071, 1.438] |

组合总效应门通过 3/4，ACM 增量门通过 0/4。两轮原 `NO_SIGNAL / STOP` 保留。四臂析因的组合对原生 +3.144 点及交互未过门亦保留，独立 ACM-R1、VBR、XSN、`sealfix2` 和其他负结果按原记录解释。历史技术失败、补跑及预算记录由原 Run、[证据索引](../EVIDENCE_INDEX.yaml)与[研究理解](../CURRENT_UNDERSTANDING.md)保留。

[原 VCN-P1 锚点](../../../../archive/programs/mvcnet/research/VCN_P1_ANCHOR.md) · [001/004 合同](../mvcnet-acm-s8-loso-stability.yaml) · [Zhou/002 合同](../mvcnet-acm-s8-loso-extension-gpu10-pack1-checkfix1.yaml) · [析因收尾](../acm-r1/factorial/FINAL_CLOSEOUT_20261116.md) · [原 ACM-R1 判决](../mvcnet-acm-r1-screen-lab10-checkrepair2_decision.yaml)
