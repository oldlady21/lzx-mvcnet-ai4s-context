# BNCI2014002 统一评估协议

协议 ID 为 `mieeg-uep-bnci2014002-v1`。2026-11-17 用户确认全量数据、划分和预处理。本协议沿用 [mieeg-uep-v1.0](UNIFIED_EVALUATION_PROTOCOL.md) 的测试边界、指标和汇总规则，冻结 BNCI2014002 的数据与划分。001/004 继续使用其原有协议。

## 数据和预处理

- 输入为 `data/raw/BNCI2014002/` 下来自 [BNCI Horizon 2020](https://bnci-horizon-2020.eu/database/data-sets) 的 28 个 MAT 文件。生成与核验时均复算 MAT 和说明 PDF 的 SHA-256，并对照下载清单。
- 共 14 名被试、2,240 个试次。同一个 session 内，`T` 为 5 个无反馈 run，每名被试 100 个试次。`E` 为 3 个有反馈 run，每名被试 60 个试次。每个 run 右手和双脚各 10 个试次。类别映射为右手 `0`、双脚 `1`。
- 保留 15 路 EEG 的原始列顺序及 MAT 数值尺度。按 512 Hz 对每个连续 run 施加 MNE 零相位 0.5–40 Hz FIR 带通。原始 MATLAB 标记转零基后加 1,536 个样本得到 cue 索引，依据 [MOABB 的 002 时间窗定义](https://github.com/NeuroTechX/moabb/blob/develop/moabb/datasets/bnci/bnci_2014.py#L710-L717)。
- 以 cue 为零点，取 `[-1,5)` 秒并用 SciPy `resample_poly(up=125, down=256)` 重采样到 250 Hz。保留目标数组的 `[250:1250]`，即 cue 后 `[0,4)` 秒。最终 `X.npy` 为 float32，形状为 `(2240, 15, 1000)`。
- 行按被试、阶段 T→E、文件内 run、试次排序。`meta.csv` 记录一基被试号、零基被试 ID、session 0、原始阶段、CO 角色、run、trial、512 Hz 原始标记和 cue 样本位置。EA 关闭。训练所需的归一化统计由各折内层训练集拟合。

## 划分和汇总

公共 seeds 为 `[0,1,2,3,4]`。本次保存的内层索引沿用 `tp-dsainet100-v1` 的 20% 分层验证及相同 seed。更换训练 profile 时遵守相同外层索引，单独登记实际内层索引及其指纹。

| 评估 | 外层训练池 / 测试 | 参考 train / validation / test | 索引行数 |
| --- | --- | --- | ---: |
| CO | 每名被试 T 100 / E 60 | 80 / 20 / 60 | 70 |
| CV | 每名被试 T+E，`StratifiedKFold(n_splits=5, shuffle=True, random_state=seed)`，每折 128 / 32 | 102 / 26 / 32 | 350 |
| LOSO | 13 名源被试 T+E 共 2,080 / 留出被试 T+E 共 160 | 1,664 / 416 / 160，先逐源被试做内层划分，再按被试顺序拼接 | 70 |

测试数据只用于冻结 checkpoint 后的最终评价。主指标为 ACC 和 Cohen's Kappa，F1 标注 averaging。CV 先等权平均 5 折，得到每个 `(subject, seed)` 的结果。每个 seed 再等权平均 14 名被试，汇报 seed 均值的均值与标准差。配对推断以被试为单位，在共同 seeds 内先平均差值。

## 生成与核验

从仓库根目录使用 `mieeg` 环境执行以下命令。本机 MNE 如需读取全局配置，可在执行前用 PowerShell 设置 `$env:MNE_LOGGING_LEVEL = 'ERROR'`。

```powershell
python -B scripts/prepare_bnci2014002_uep.py
python -B scripts/prepare_bnci2014002_uep.py --verify
```

产物位于 `data/processed/dsainet/BNCI2014002_official_preproc/`。首次生成会先在同级临时目录核验，再发布到该路径。已有目录可通过 `--verify` 只读复核。

- `preprocess_config.json` 记录滤波与重采样参数、原始文件哈希、生成代码哈希和软件版本。
- `split_indices.npz` 保存实际索引，以 CSV 同行的 `index_key` 加 `_outer_train`、`_train`、`_validation` 或 `_target` 取出数组。CSV 的 SHA-256 计算对象为排序后的零基行索引，按小端 int64 序列化。NPZ 保留训练和验证索引的原始顺序。
- `SHA256SUMS.txt` 对七项产物计算文件级哈希，涵盖数组、元数据、配置和两份划分产物。本次清单本身的 SHA-256 为 `b6bc78122fdd38e4d965baa03acd13ea6caf715b7ecd260ce3e222af273d249c`。

本地验收已通过。29 项原始归档哈希和 7 项产物哈希复算一致。490 个划分单元的 1,960 个索引指纹复算一致。逐折确认训练、验证和测试索引互斥，CO 测试集固定为 E，CV 中每个试次在给定 seed 下恰好测试一次，LOSO 被留出者的试次全部且仅在测试集。尚无模型结果。
