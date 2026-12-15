# MVCNet 002 开发效用入口

收尾按 [L2 训练健康分析](../../../prompts/LEVEL2_EXECUTION_v4.5.md#每轮收尾的训练健康分析)读判决中的 `round_result.development_review.training_health`。新组包记录每轮首个参数组起始学习率、末批保留的梯度 L2 范数和原生目标分量的批均值。分类项为视图分类总项，CVC、CMC 为加权贡献。仅对已识别的原生 training_step 自动分解，未识别的自定义训练步骤仍调用其原实现。分量缺失时只解释可核实部分。旧包不补字段。

适用 MVCNet v4.7 新立的 002 未见被试 LOSO 研究。冻结合同的 `mvcnet_002_development.purpose` 决定任务闭集和判定。

| 目的 | 臂 | 资格／拟合／检查单元 | 判定 |
|---|---|---|---|
| `utility` | S0、P | 2／56／56 | P 相对 S0 的均值、双 seed 方向和逐人风险 |
| `mechanism` | S0、P、C | 3／84／84 | 上述条件与 P 相对 C 的均值及双 seed 方向 |

资格仅使用源侧数据，保留原有预算和资格约束。拟合完成全部闭集并封存后才释放检查。主选模仍为源样本准确率与原次级 CE。记录每轮按样本加权 CE 的影子选点，回传只评分主选中的 checkpoint。两条路线都复算干净 raw 准确率及 P 相对 S0 的个人平均回撤。至少 5 pp 至多两人，至少 10 pp 无人。事前冻结适用的效用均值与对照均值，常见起点为 +0.60 和 +0.30 pp。阶段和影响点继续作诊断。当前官方划分工件覆盖 seed 0/4，新增 seed 先核验划分来源。该入口只做优效筛查，物理删支等效用容差与训练耗时比较另立入口。

## 准备和验证

以现有 brief 和候选代码为输入。适配模块提供 `install_candidate(runner, *, arm, bundle)` 上下文管理器，并在退出时恢复生产函数。S0 直接沿冻结原法。候选对 runner 的修改须保留合法数据角色、共同选模规则及相同的输出语义。共同初值、实际训练批序和 RNG 指纹用于核对配对声明，结构变化使状态不同或不可比较时，在 brief 说明。

本地适配检查确认精确候选和对照的活跃路径后，保存含 `passed`、`brief_sha256`、`adapter_sha256`、`arms` 与 `dependencies` 的回执。依赖指纹为相对仓库路径到 SHA-256 的映射。候选适配模块和依赖必须进入冻结 Bundle。

从仓库根运行 `prepare.py`。输入设计 JSON 的字段在函数 `build_contract` 中完整列出。任务计划放新候选目录，组包输出用尚未存在的目录。沿工作流原流程记录授权和验收，准备器只写本地计划、合同及可选 Bundle。

```powershell
python -B ai4s/programs/mvcnet/development_utility/prepare.py --design <设计JSON> --plans-directory <候选研究目录> --contract-output <新冻结合同> --bundle-output <空闲Bundle目录>
```

用以下命令捕获并检查实际 qualification、fit 和 check 入口。

```powershell
python -B ai4s/programs/mvcnet/development_utility/capture_commands.py --bundle <Bundle目录> --commands-output <命令记录JSON> --run-output <计划运行输出目录>
python -B scripts/ai4s/check_bundle_commands.py --bundle <Bundle目录> --commands <命令记录JSON>
```

两臂和三臂的生产函数贯通测试见 [离线验收](../../../tests/test_mvcnet_development_utility.py)。分析消费验收过的 manifest、预算、完整任务封存、权重载入和按格预测，控制器仅接收冻结 Run 的身份字段，重算后的判定进入原登记路径。
