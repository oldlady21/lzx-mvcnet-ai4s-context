# MVCNet V5 多库开发入口

适用于[活动索引](../../../PROMPT_INDEX.yaml)选择 V5 的 MVCNet 新研究。先读 [L3](../PROJECT_PROMPT_v5.0.md#3-让开发证据对应论文的适用范围)、[L2 多库前置筛查](../../../prompts/LEVEL2_EXECUTION_v5.0.md#多库前置筛查)和[研究总览](../research/CURRENT_UNDERSTANDING.md#当前研究判断)。本目录只提供工具。已有 campaign、Run 和续接仍使用各自的冻结版本。

## 先定问题，再选配置

| purpose | 同期重训 | 取舍 |
|---|---|---|
| `utility` | 参照和候选 | 判断整法，或在指定宿主上比较增量 |
| `controlled` | 上述两臂及一个或多个关键对照 | 同库同时检查候选相对参照、候选相对每个对照，并报告对照相对参照 |
| `simplify` | 待替换的参照与简化候选 | 每个所选库都须达到事前精度容差、保留种子数、实测模型总参数节省和个体保护要求 |

窗口、评价单位与选择规则共同冻结。每库独立重训，完整 LOSO。所有臂使用同一组库和配对种子，不按库挑胜者。可选库为 BNCI2014001（9 人、22 导、4 类）、BNCI2014002（14 人、15 导、右手／脚）、BNCI2014004（9 人、3 导、左右手）和 Zhou2016（4 人、14 导、第一会话左右手）。[快照](hosts.json)锁定各库原窗预处理、数据摘要、主机代码和每折身份。四库均为 1,000 个采样点，三项 BNCI 为 250 Hz 的 4 秒，Zhou2016 为 200 Hz 的 5 秒。[事件时钟与适用边界](../research/CURRENT_UNDERSTANDING.md#宿主与可比边界)需分库核对。旧窗不等于重新按提示对齐。单库只支持局部判断。不能据此声称直接跨库迁移、独立确认、同人 CO、在线性能或神经机制。

每个库每臂各一次 5 epoch 源侧资格和冷加载。正式拟合数为臂数 × 种子数 × 所选库被试总数，检查数相同。全部新训，资格权重不用作正式权重。沿用原生 100 epoch、batch 64、训练源 Z-score、源验证准确率优先及原批均 CE 破同分。独立的 Torch sampler 以配对 seed 初始化并记录实际批序，避免结构初始化改变输入顺序。此随机流与旧 Run 的逐位复现资格分开。需要共享初始权重、特定 dropout 或作用路径证据时，由相应适配器提供匹配和验证。

## 一份设计文件

在本次研究目录准备 JSON 或安全 YAML，字段及约束见 [check_design 和 derive](contract_support.py)。[离线测试的 design 函数](../../../tests/check_mvcnet_multidataset_v5.py)展示完整结构，数值、身份、空对照只供测试。没有默认科学方案。

- 身份使用 `round_id`（前缀 `mvcnet-md5-`）、`campaign_id`、`run_prefix`、`question_id`、`data_scope_id`，以及来自当前研究的 `research_identity`、`authorization_transition` 和版本化 `brief` 相对路径。遵守[合同模板](../../../prompts/TRANSACTION_CONTRACT.template.yaml)及实际授权，准备文件不能授权执行。
- 研究设计填写 `purpose`、有序 `datasets`、`seeds`（从 0 至 4 升序选 2 至 5 个，通常两个）、`reference`、`candidate` 和 `controls` 列表。臂名为字母开头的字母数字或下划线，最多 24 字符，角色独立于历史简称。
- `adapters` 逐臂指定 `{"path": "仓库相对路径", "variant": "实现分支"}`。内建 `ai4s/programs/mvcnet/development_multidataset_v5/native.py` 提供 B0 与 S0。自定义实现放在 `ai4s/programs/mvcnet/research/` 或 `src/models/ai4s/mvcnet/`，在 `dependencies` 列出额外代码和配置，空时写 `[]`。静态导入闭包也会校验。动态加载须用 Bundle 内已绑定的文件，避免依赖本机环境或其它 Run。
- 适配器按 [native.py](native.py) 提供上下文管理器 `install_candidate(runner, *, arm, bundle)`，其中 `arm` 为 variant。可替换模型构建、读出或模型内部训练目标。保持原 runner 的返回格式、训练接口、raw 前向 logits 和严格权重重载，退出时恢复原函数。资格、拟合、冷加载使用同一适配器。保持跨库同一方法，允许 brief 说明的输入维度等适配。禁止改写选模、划分、目标信息权限或从目标反馈挑方案。
- `thresholds` 以各库名为键。每库给出 `min_seeds`、`reversal_pp`、`harm_pp`、`severe_pp`、`max_harmed`、`max_severe`。降幅写正数，达到即计入。人数限额含边界，严重受损者也计入受损者。优效另给 `gain_pp`，必要对照另给 `control_pp`。简化改填 `tolerance_pp`、`saving_pct`。精度差用百分点，节省按参照总参数百分比。延迟、显存、吞吐不能用参数替代。
- 资源填写 `budget_seconds`、`local_preparation_seconds`、`timeout_seconds`、`qualification_timeout_seconds`、`closeout_seconds`、`estimate_only_lanes`、`memory_mib`（qualification、fit、check）和回传 `max_bytes`。按实际会话剩余额度、全矩阵及预测大小估计。并行度估计不预留资源。资格实测后按同机型驱动分库分臂校准拟合显存和剩余时长，超出则阻断科学阶段。

## 准备、核验与收尾

在仓库根目录的 mieeg 环境使用。以下变量由本次授权的实际路径给出。`$plans` 是已存在的独立研究子目录，`$contract` 是 research 下与 Round 同名的 YAML，`$bundle` 指向本次全新的 staging 目录，命令记录和预览输出在包外。

```powershell
$entry = "ai4s/programs/mvcnet/development_multidataset_v5"
python -B "$entry/prepare.py" --design $design --plans-directory $plans --contract-output $contract
python -B scripts/ai4s/transaction.py validate-new --contract $contract --bundle-root .
python -B scripts/ai4s/prepare_transaction_bundle.py --contract $contract --source . --destination $bundle
python -B "$entry/capture_commands.py" --bundle $bundle --commands-output $commands --run-output $preview
python -B scripts/ai4s/check_bundle_commands.py --bundle $bundle --commands $commands
```

准备器生成不可覆盖的冻结格式合同和三张任务表。可用 `--bundle-output` 合并组包步骤。共享 `validate-new` 负责通用检查，MVCNet 专项检查由准备器、控制器、组包、命令验证和节点执行入口调用。正式登记、授权、派发与接收按[运行手册](../../../prompts/TRANSACTION_RUNTIME.md)另行执行。离线通过不替代真实远端预检。

全部库、种子、被试、臂的拟合统一封存后才能评估目标。禁止读取中途效果。完整接收后用 `analyze_screen.py analyze --contract … --run-id … --verified-intake … --output …` 复算，核对回传、拟合封存、源侧选择、逐试次身份和预测。提交 `apply-decision` 的 JSON **只含** `round_id`、`run_id`、`transaction_id`、`research_stage`、`metric_unit`。控制器从登记位置重新判读，拒绝调用方传入分数。精确预测异常先复核，缺件和技术失败不能算作科学阴性。

[判决](decision.py)先在人内平均重复，再按人等权。报告每库每臂准确率、κ、宏 F1、NLL、分类别召回、参数量和训练健康，以及配对差、改对／改坏的试次种子次数和损害尾部。优效的支持库须达到增益和正向种子数，必要对照也须逐一达到同库规定。跨库须过半库相对参照同向、至少两库实质支持，任何必要比较触及反转或超出损害限额都阻止推广。简化按每库容差和节省判定。初筛只决定复核价值，不自动增加研究授权。

[离线验收记录](../../../_work/mvcnet_multidataset_v5_20261226/VERIFICATION.md)列出已测路径和边界。重跑用 `python -B ai4s/tests/check_mvcnet_multidataset_v5.py`。
