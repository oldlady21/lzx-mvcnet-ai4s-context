# MVCNet: Multi-View Contrastive Network for Motor Imagery Classification — 中文精读笔记

<a id="reading-top"></a>

[三篇导读](<../astra-20261223/README.md>) · **综合笔记** · [设计精读](<../astra-20261223/mvcnet/MVCNet-paper-xray.md>) · [研究卡片](<../astra-20261223/mvcnet/MVCNet-paper-card.md>) · [原文 PDF](<Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf>) · [跨篇分析](<../astra-20261223/DBCONFORMER_CROSS_ANALYSIS.md>) · [离线阅读](<../astra-20261223/index.html#mvcnet-note>)

> **[先分开三个数](#reading-section-04)**　一条试次产生四份视图、八个分支表示。推理保留下来的路径更少。

| 阅读路线 | 跳到章节 |
|---|---|
| 先读背景 | [01 先读结论](#reading-section-01)　·　[02 概念](#reading-section-02)　·　[03 研究问题](#reading-section-03) |
| 再读方法 | [04 四个视图](#reading-section-04)　·　[05 算例](#reading-section-05)　·　[06 公式](#reading-section-06) |
| 回看证据 | [07 实验](#reading-section-07)　·　[08 复现缺口](#reading-section-08)　·　[09 认识](#reading-section-09) |
| 回查来源 | [10 原始记录](#reading-section-10) |

> 文件名沿用本任务明确使用的论文简称：`MVCNet-note.md`。作者：Ziwei Wang、Siyang Li、Xiaoqing Chen、Dongrui Wu；版本：arXiv:2502.17482v4，2025-07-31；综合日期：2026-10-15。
>
> 本笔记完成已有材料的中文综合。流程覆盖为**部分完成**：旧 Reader 是双语证据摘要，尚非全文逐段双语 Reader；其余主要事实有本地原始 PDF 与 X-Ray 全文阅读支撑。本文不声称全文翻译阶段已完成。下文页码均指该版本的 12 页 PDF 文件页序。

<a id="reading-section-01"></a>

## 一段话读懂

MVCNet 想解决的问题是：同一类运动想象 EEG 会因时间、频谱、空间分布的变化而呈现不同样子，单一网络或单一增强未必能应对这些变化。

作者为每条训练试次构造三种增强，连同原始试次一起送入 CNN 和 Transformer 两条分支；一项损失约束同一分支在不同视图上的表示，另一项约束不同分支对同一视图的表示，最后以分类标签共同训练。

完整组合在五个二分类数据集的 CO、CV、LOSO 设置下，平均准确率分别为 84.26%、87.61%、78.72%。

这些结果支持组合方法在作者设置下有效，但不能确定所有组件都必要，也不能把“联合平均最好”写成“每个数据集都最好”。[PDF pp. 4–10，Figure 2，Tables IV、VI][pdf04]

<a id="reading-section-02"></a>

## 先把几个容易混在一起的概念分开

一条 **trial（试次）** 是一次运动想象对应的一段多通道 EEG。设它有 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi></mrow><annotation encoding="application/x-tex">C</annotation></semantics></math> 个通道、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi></mrow><annotation encoding="application/x-tex">T</annotation></semantics></math> 个采样点，则输入是矩阵 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>X</mi><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>C</mi><mo>×</mo><mi>T</mi></mrow></msup></mrow><annotation encoding="application/x-tex">X&#92;in&#92;mathbb R^{C&#92;times T}</annotation></semantics></math>。本文的任务标签描述想象哪一种动作，例如左手或右手。[PDF p. 7，Table III][pdf07]

**视图（view）** 是同一输入经过一种变换后的版本。小幅缩放改变振幅，频移改变频谱位置，通道镜像改变空间排列。本文没有要求额外采集一种模态；这些视图由训练数据生成。[PDF pp. 4–5，Table II][pdf04]

**分支（branch）** 是处理输入的模型路径。CNN 通过卷积提取局部时空模式；Transformer 用注意力建模时间位置之间的关系。视图是“输入怎样变化”，分支是“用什么模型处理它”。因此，四个视图乘两条分支会产生八组表示，而不是八种 EEG 模态。[PDF pp. 4–7，Figure 2，Algorithm 1][pdf04]

**对比学习（contrastive learning）** 先指定哪些表示应靠近，哪些应远离，再通过损失训练模型。

前者叫正对，后者叫负对。MVCNet 的正对主要按“同一来源试次”与“同一视图”组织，不是把所有同类试次都当作正对；标签主要通过分类交叉熵进入训练。不能把它直接当作 SupCon 的同类正对规则。[PDF pp. 3、5–6][pdf03]

<a id="reading-section-03"></a>

## 问题从哪里来：网络结构与数据变化没有自动对应

作者的起点是 EEG 低信噪比、非平稳、被试差异明显。他们认为，CNN 的局部处理、串行 CNN–Transformer 的全局处理、多频带网络的谱信息，各自只覆盖了问题的一部分。Figure 1 因而提出：通过时间、频率、空间增强，把领域先验也写进训练数据。[PDF pp. 1–3，Figure 1][pdf01]

这里的“先验”可以理解为：研究者预先判断某种变化应该如何影响任务。例如，如果小幅振幅变化不改变运动想象类别，那么训练模型在缩放前后保持预测稳定就有理由。但这个判断必须逐种变换成立，不能仅凭它叫“数据增强”就默认正确。

基于论文证据，一种合理的设计解释是：只做增强与分类监督，模型可能在不同视图上都预测正确，却用完全不同的特征；作者因此加入表示对齐。随后，两种编码器虽然并行读取相同输入，其表示也可能不协调，于是再加入跨模型约束。论文没有公开研发时间线或失败方案，所以这只是对成稿设计逻辑的重建。[PDF pp. 4–6][pdf04]

<a id="reading-section-04"></a>

## 方法主线：四个视图、两条分支、三类训练信号

主实验按任务采用指定组合。BNCI2014001、Zhou2016、Blankertz2007 使用 Scale、FShift、CR；BNCI2014002、BNCI2015001 使用 Flip、FShift、HS。

应区分“增强操作内含随机性”与“每次从七种操作中随机挑选策略”：原文主实验明确列出了组合，旧 Reader 对随机选策略的表述不宜直接沿用。[PDF p. 8，Section IV-C][pdf08]

![MVCNet 原论文 Figure 2：网络与训练目标](<assets/figure-02-mvcnet-architecture.png>)

*原论文 Figure 2，[PDF 第 4 页][pdf04]。左侧是输入及增强，中间是 CNN/Transformer，右侧是分类与对比训练关系。这是结构图，不是模块贡献的消融证据。*　[放大原图](<assets/figure-02-mvcnet-architecture.png>) · [PDF 第 4 页][pdf04]

每个视图分别经两分支提取特征，再拼接送入共享分类器。三类训练信号回答三个问题：

| 训练信号 | 比较什么 | 希望模型学到什么 |
|---|---|---|
| 分类交叉熵 | 预测与任务标签 | 分清运动想象类别 |
| CVC，跨视图对比 | 同一分支的 raw 与增强表示 | 对所选视图变化保持一致 |
| CMC，跨模型对比 | 同一视图的 CNN 与 Transformer 表示 | 让两种编码器的表示兼容 |

这也解释了一个设计取舍。作者引入双分支是为了互补，CMC 却让表示更相似；适度对齐可能减少无关差异，过强对齐也可能压缩有用差异。论文没有直接测量两分支的独有信息，所以“对齐保留互补性”仍是解释，而非被单独证实的机制。[PDF pp. 4–6][pdf04]

测试时，只把原始试次送入两分支并拼接分类；三种增强及对比损失属于训练过程。推理仍需要两分支，不能把 raw-only 推理理解成只剩一个模型。[PDF p. 7，Algorithm 1，第 25 行][pdf07]

[回到导航 ↑](#reading-top)

<a id="reading-section-05"></a>

## 跟着一个小例子走到预测

以下全部为**教学示例，非论文实验数据**。取 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>N</mi><mo>=</mo><mn>2</mn></mrow><annotation encoding="application/x-tex">N=2</annotation></semantics></math> 条试次，每条 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi><mo>=</mo><mn>2</mn></mrow><annotation encoding="application/x-tex">C=2</annotation></semantics></math> 个通道、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mo>=</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">T=4</annotation></semantics></math> 个采样点。原始 batch 形状是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mo>×</mo><mn>2</mn><mo>×</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">2&#92;times2&#92;times4</annotation></semantics></math>；分别生成时间、空间、频率增强后，得到四组同形状 batch。

假设每条分支最终把一条试次映射成 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>d</mi><mi>p</mi></msub><mo>=</mo><mn>2</mn></mrow><annotation encoding="application/x-tex">d&#95;p=2</annotation></semantics></math> 维向量。一条 raw 试次的 CNN 表示为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>z</mi><mi>c</mi></msup><mo>=</mo><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">z^c=(1,0)</annotation></semantics></math>，Transformer 表示为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>z</mi><mi>t</mi></msup><mo>=</mo><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">z^t=(0,1)</annotation></semantics></math>，则拼接得到 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>h</mi><mo>=</mo><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">h=(1,0,0,1)</annotation></semantics></math>。这里的维度仅用于演示，实际论文没有给出所有维度的统一具体值。[形状依据：PDF p. 5，Table I][pdf05]

分类器把 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>h</mi></mrow><annotation encoding="application/x-tex">h</annotation></semantics></math> 变成 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>N</mi><mi>c</mi></msub></mrow><annotation encoding="application/x-tex">N&#95;c</annotation></semantics></math> 个 logits；<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>N</mi><mi>c</mi></msub></mrow><annotation encoding="application/x-tex">N&#95;c</annotation></semantics></math> 为类别数。对于二分类，令权重两行为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo separator="true">,</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(1,0,0,1)</annotation></semantics></math> 和全零，偏置为零，则 logits 是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(2,0)</annotation></semantics></math>。softmax 得到类别 0 概率

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>p</mi><mn>0</mn></msub><mo>=</mo><mfrac><msup><mi>e</mi><mn>2</mn></msup><mrow><msup><mi>e</mi><mn>2</mn></msup><mo>+</mo><mn>1</mn></mrow></mfrac><mo>=</mo><mn>0.8808.</mn></mrow><annotation encoding="application/x-tex">p&#95;0=&#92;frac{e^2}{e^2+1}=0.8808.</annotation></semantics></math>

若标签是 0，交叉熵为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>−</mo><mi>log</mi><mo>⁡</mo><mn>0.8808</mn><mo>=</mo><mn>0.1269</mn></mrow><annotation encoding="application/x-tex">-&#92;log0.8808=0.1269</annotation></semantics></math>。训练还会对三个增强视图走同一条分类路径，并对中间表示计算 CVC、CMC；推理则在 raw 预测处结束。[PDF pp. 6–7，Eqs. (5)–(6)，Algorithm 1][pdf06]

<a id="reading-section-06"></a>

## 关键公式：先知道它在约束什么，再看符号

### 1. 对比距离衡量正对相对于负对有多接近

<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>z</mi><mi>i</mi></msub><mo separator="true">,</mo><msubsup><mi>z</mi><mi>i</mi><mi>v</mi></msubsup><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><msub><mi>d</mi><mi>p</mi></msub></msup></mrow><annotation encoding="application/x-tex">z&#95;i,z&#95;i^v&#92;in&#92;mathbb R^{d&#95;p}</annotation></semantics></math> 分别表示试次 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi></mrow><annotation encoding="application/x-tex">i</annotation></semantics></math> 的原始与增强特征；<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>v</mi><mo>∈</mo><mo stretchy="false">{</mo><mi>T</mi><mo separator="true">,</mo><mi>S</mi><mo separator="true">,</mo><mi>F</mi><mo stretchy="false">}</mo></mrow><annotation encoding="application/x-tex">v&#92;in&#92;{T,S,F&#92;}</annotation></semantics></math> 是时间、空间、频率视图。<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">sim</mi><mo>⁡</mo></mrow><annotation encoding="application/x-tex">&#92;operatorname{sim}</annotation></semantics></math> 为余弦相似度，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>τ</mi></mrow><annotation encoding="application/x-tex">&#92;tau</annotation></semantics></math> 为温度，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>N</mi></mrow><annotation encoding="application/x-tex">N</annotation></semantics></math> 为 batch 中原始试次数。论文印出的式 (1) 是：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>d</mi><mo stretchy="false">(</mo><msub><mi>z</mi><mi>i</mi></msub><mo separator="true">,</mo><msubsup><mi>z</mi><mi>i</mi><mi>v</mi></msubsup><mo stretchy="false">)</mo><mo>=</mo><mo>−</mo><mi>log</mi><mo>⁡</mo><mfrac><mrow><mi>exp</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi mathvariant="normal">sim</mi><mo>⁡</mo><mo stretchy="false">(</mo><msub><mi>z</mi><mi>i</mi></msub><mo separator="true">,</mo><msubsup><mi>z</mi><mi>i</mi><mi>v</mi></msubsup><mo stretchy="false">)</mo><mi mathvariant="normal">/</mi><mi>τ</mi><mo stretchy="false">)</mo></mrow><mrow><munderover><mo>∑</mo><mrow><mi>j</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><msub><mn mathvariant="bold">1</mn><mrow><mi>i</mi><mo mathvariant="normal">≠</mo><mi>j</mi></mrow></msub><mi>exp</mi><mo>⁡</mo><mo stretchy="false">(</mo><mi mathvariant="normal">sim</mi><mo>⁡</mo><mo stretchy="false">(</mo><msub><mi>z</mi><mi>i</mi></msub><mo separator="true">,</mo><msubsup><mi>z</mi><mi>j</mi><mi>v</mi></msubsup><mo stretchy="false">)</mo><mi mathvariant="normal">/</mi><mi>τ</mi><mo stretchy="false">)</mo></mrow></mfrac><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">d(z&#95;i,z&#95;i^v)=-&#92;log&#92;frac{&#92;exp(&#92;operatorname{sim}(z&#95;i,z&#95;i^v)/&#92;tau)}{&#92;sum&#95;{j=1}^{N}&#92;mathbf1&#95;{i&#92;ne j}&#92;exp(&#92;operatorname{sim}(z&#95;i,z&#95;j^v)/&#92;tau)}.</annotation></semantics></math>

注意分母的 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi><mo mathvariant="normal">≠</mo><mi>j</mi></mrow><annotation encoding="application/x-tex">i&#92;ne j</annotation></semantics></math>：正对没有放入分母。教学例子取 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>N</mi><mo>=</mo><mn>2</mn><mo separator="true">,</mo><mi>τ</mi><mo>=</mo><mn>0.2</mn></mrow><annotation encoding="application/x-tex">N=2,&#92;tau=0.2</annotation></semantics></math>，anchor 为单位向量 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(1,0)</annotation></semantics></math>，正对为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.8</mn><mo separator="true">,</mo><mn>0.6</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.8,0.6)</annotation></semantics></math>，唯一负对为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0,1)</annotation></semantics></math>。相似度分别为 0.8 与 0，得到

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>d</mi><mo>=</mo><mo>−</mo><mi>log</mi><mo>⁡</mo><mfrac><msup><mi>e</mi><mrow><mn>0.8</mn><mi mathvariant="normal">/</mi><mn>0.2</mn></mrow></msup><msup><mi>e</mi><mrow><mn>0</mn><mi mathvariant="normal">/</mi><mn>0.2</mn></mrow></msup></mfrac><mo>=</mo><mo>−</mo><mi>log</mi><mo>⁡</mo><msup><mi>e</mi><mn>4</mn></msup><mo>=</mo><mo>−</mo><mn>4.</mn></mrow><annotation encoding="application/x-tex">d=-&#92;log&#92;frac{e^{0.8/0.2}}{e^{0/0.2}}=-&#92;log e^4=-4.</annotation></semantics></math>

出现负值是该印式的数学结果。若把正对加入分母，则为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>−</mo><mi>log</mi><mo>⁡</mo><mo stretchy="false">(</mo><msup><mi>e</mi><mn>4</mn></msup><mi mathvariant="normal">/</mi><mo stretchy="false">(</mo><msup><mi>e</mi><mn>4</mn></msup><mo>+</mo><mn>1</mn><mo stretchy="false">)</mo><mo stretchy="false">)</mo><mo>=</mo><mn>0.01815</mn></mrow><annotation encoding="application/x-tex">-&#92;log(e^4/(e^4+1))=0.01815</annotation></semantics></math>；两种定义不能混用。论文称其为 NT-Xent，并不允许读者自动把公式替换成自己熟悉的形式。这是原文描述需核对之处，不代表本轮已经发现实际代码错误。[PDF p. 6，Eq. (1)，X-Ray 已目视核验][pdf06]

正文还把负样本描述为其他试次的全部四视图，而该式只显式枚举固定视图的 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>N</mi><mo>−</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">N-1</annotation></semantics></math> 项。式 (3) 的跨模型距离有相同问题。实际负样本集合、是否双向计算，需要匹配代码版本才能确定。[PDF pp. 5–6][pdf05]

### 2. CVC 与 CMC 汇总不同关系

<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>c</mi><mo separator="true">,</mo><mi>t</mi></mrow><annotation encoding="application/x-tex">c,t</annotation></semantics></math> 分别指 CNN、Transformer，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msubsup><mi>z</mi><mi>i</mi><mrow><mi>c</mi><mi>v</mi></mrow></msubsup></mrow><annotation encoding="application/x-tex">z&#95;i^{cv}</annotation></semantics></math> 是试次 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi></mrow><annotation encoding="application/x-tex">i</annotation></semantics></math> 在视图 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>v</mi></mrow><annotation encoding="application/x-tex">v</annotation></semantics></math> 下的 CNN 表示。CVC 在每个分支内比较 raw 与三个增强：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>L</mi><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">V</mi><mi mathvariant="normal">C</mi></mrow></msub><mo>=</mo><mfrac><mn>1</mn><mrow><mi>N</mi><mi>V</mi></mrow></mfrac><munderover><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><munder><mo>∑</mo><mrow><mi>v</mi><mo>∈</mo><mo stretchy="false">{</mo><mi>T</mi><mo separator="true">,</mo><mi>S</mi><mo separator="true">,</mo><mi>F</mi><mo stretchy="false">}</mo></mrow></munder><mo stretchy="false">&#91;</mo><mi>d</mi><mo stretchy="false">(</mo><msubsup><mi>z</mi><mi>i</mi><mi>c</mi></msubsup><mo separator="true">,</mo><msubsup><mi>z</mi><mi>i</mi><mrow><mi>c</mi><mi>v</mi></mrow></msubsup><mo stretchy="false">)</mo><mo>+</mo><mi>d</mi><mo stretchy="false">(</mo><msubsup><mi>z</mi><mi>i</mi><mi>t</mi></msubsup><mo separator="true">,</mo><msubsup><mi>z</mi><mi>i</mi><mrow><mi>t</mi><mi>v</mi></mrow></msubsup><mo stretchy="false">)</mo><mo stretchy="false">&#93;</mo><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">L&#95;{&#92;mathrm{CVC}}=&#92;frac1{NV}&#92;sum&#95;{i=1}^{N}&#92;sum&#95;{v&#92;in&#92;{T,S,F&#92;}}&#91;d(z&#95;i^c,z&#95;i^{cv})+d(z&#95;i^t,z&#95;i^{tv})&#93;.</annotation></semantics></math>

CMC 在 raw 及三个增强视图上分别比较两分支：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>L</mi><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">M</mi><mi mathvariant="normal">C</mi></mrow></msub><mo>=</mo><mfrac><mn>1</mn><mrow><mi>N</mi><mi>V</mi></mrow></mfrac><munderover><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><mrow><mo fence="true">&#91;</mo><mi>d</mi><mo stretchy="false">(</mo><msubsup><mi>z</mi><mi>i</mi><mi>c</mi></msubsup><mo separator="true">,</mo><msubsup><mi>z</mi><mi>i</mi><mi>t</mi></msubsup><mo stretchy="false">)</mo><mo>+</mo><munder><mo>∑</mo><mrow><mi>v</mi><mo>∈</mo><mo stretchy="false">{</mo><mi>T</mi><mo separator="true">,</mo><mi>S</mi><mo separator="true">,</mo><mi>F</mi><mo stretchy="false">}</mo></mrow></munder><mi>d</mi><mo stretchy="false">(</mo><msubsup><mi>z</mi><mi>i</mi><mrow><mi>c</mi><mi>v</mi></mrow></msubsup><mo separator="true">,</mo><msubsup><mi>z</mi><mi>i</mi><mrow><mi>t</mi><mi>v</mi></mrow></msubsup><mo stretchy="false">)</mo><mo fence="true">&#93;</mo></mrow><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">L&#95;{&#92;mathrm{CMC}}=&#92;frac1{NV}&#92;sum&#95;{i=1}^{N}&#92;left&#91;d(z&#95;i^c,z&#95;i^t)+&#92;sum&#95;{v&#92;in&#92;{T,S,F&#92;}}d(z&#95;i^{cv},z&#95;i^{tv})&#92;right&#93;.</annotation></semantics></math>

论文没有在这些公式附近清楚消除归一化用的 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>V</mi></mrow><annotation encoding="application/x-tex">V</annotation></semantics></math> 究竟计三个增强还是四个视图的歧义。为手算先约定 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>V</mi><mo>=</mo><mn>3</mn><mo separator="true">,</mo><mi>N</mi><mo>=</mo><mn>2</mn></mrow><annotation encoding="application/x-tex">V=3,N=2</annotation></semantics></math>。若每个 CVC 配对在 CNN、Transformer 中的距离分别为 −4、−3，总和是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mo>×</mo><mn>3</mn><mo>×</mo><mo stretchy="false">(</mo><mo>−</mo><mn>4</mn><mo>−</mo><mn>3</mn><mo stretchy="false">)</mo><mo>=</mo><mo>−</mo><mn>42</mn></mrow><annotation encoding="application/x-tex">2&#92;times3&#92;times(-4-3)=-42</annotation></semantics></math>，除以 6 得 −7。

另取独立的 CMC 例子：每条试次四个距离为 −4、−3、−2、−1，则总和 −20，除以 6 得 −3.3333；若归一化按 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>V</mi><mo>=</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">V=4</annotation></semantics></math>，则为 −2.5。两个例子独立演示求和方式，不声称来自同一个完整特征矩阵。[PDF p. 6，Eqs. (2)–(4)][pdf06]

### 3. 分类给出任务方向，总损失决定三种要求如何折中

用 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msubsup><mi>p</mi><mi>i</mi><mi>v</mi></msubsup><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><msub><mi>N</mi><mi>c</mi></msub></msup></mrow><annotation encoding="application/x-tex">p&#95;i^v&#92;in&#92;mathbb R^{N&#95;c}</annotation></semantics></math> 表示分类概率，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>y</mi><mi>i</mi></msub></mrow><annotation encoding="application/x-tex">y&#95;i</annotation></semantics></math> 为类别索引，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">E</mi></mrow><mo stretchy="false">(</mo><mi>p</mi><mo separator="true">,</mo><mi>y</mi><mo stretchy="false">)</mo><mo>=</mo><mo>−</mo><mi>log</mi><mo>⁡</mo><msub><mi>p</mi><mi>y</mi></msub></mrow><annotation encoding="application/x-tex">&#92;mathrm{CE}(p,y)=-&#92;log p&#95;y</annotation></semantics></math>。论文统一以原始标签写出：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>L</mi><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">L</mi><mi mathvariant="normal">S</mi></mrow></msub><mo>=</mo><munderover><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><mrow><mo fence="true">&#91;</mo><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">E</mi></mrow><mo stretchy="false">(</mo><msubsup><mi>p</mi><mi>i</mi><mn>0</mn></msubsup><mo separator="true">,</mo><msub><mi>y</mi><mi>i</mi></msub><mo stretchy="false">)</mo><mo>+</mo><munder><mo>∑</mo><mrow><mi>v</mi><mo>∈</mo><mo stretchy="false">{</mo><mi>T</mi><mo separator="true">,</mo><mi>S</mi><mo separator="true">,</mo><mi>F</mi><mo stretchy="false">}</mo></mrow></munder><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">E</mi></mrow><mo stretchy="false">(</mo><msubsup><mi>p</mi><mi>i</mi><mi>v</mi></msubsup><mo separator="true">,</mo><msub><mi>y</mi><mi>i</mi></msub><mo stretchy="false">)</mo><mo fence="true">&#93;</mo></mrow><mo separator="true">,</mo></mrow><annotation encoding="application/x-tex">L&#95;{&#92;mathrm{CLS}}=&#92;sum&#95;{i=1}^{N}&#92;left&#91;&#92;mathrm{CE}(p&#95;i^0,y&#95;i)+&#92;sum&#95;{v&#92;in&#92;{T,S,F&#92;}}&#92;mathrm{CE}(p&#95;i^v,y&#95;i)&#92;right&#93;,</annotation></semantics></math>

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>L</mi><mrow><mi mathvariant="normal">a</mi><mi mathvariant="normal">l</mi><mi mathvariant="normal">l</mi></mrow></msub><mo>=</mo><msub><mi>L</mi><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">L</mi><mi mathvariant="normal">S</mi></mrow></msub><mo>+</mo><mi>λ</mi><msub><mi>L</mi><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">V</mi><mi mathvariant="normal">C</mi></mrow></msub><mo>+</mo><mi>γ</mi><msub><mi>L</mi><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">M</mi><mi mathvariant="normal">C</mi></mrow></msub><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">L&#95;{&#92;mathrm{all}}=L&#95;{&#92;mathrm{CLS}}+&#92;lambda L&#95;{&#92;mathrm{CVC}}+&#92;gamma L&#95;{&#92;mathrm{CMC}}.</annotation></semantics></math>

教学例子中，两条试次各自在四视图上给正确类别概率 0.8、0.7、0.9、0.6。单条分类损失约为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1.196005</mn></mrow><annotation encoding="application/x-tex">1.196005</annotation></semantics></math>，两条共 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2.392009</mn></mrow><annotation encoding="application/x-tex">2.392009</annotation></semantics></math>。再假设某一步的两个对比标量分别是 1.2、0.6，按论文 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>λ</mi><mo>=</mo><mi>γ</mi><mo>=</mo><mn>0.1</mn></mrow><annotation encoding="application/x-tex">&#92;lambda=&#92;gamma=0.1</annotation></semantics></math>，总损失为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2.392009</mn><mo>+</mo><mn>0.12</mn><mo>+</mo><mn>0.06</mn><mo>=</mo><mn>2.572009</mn></mrow><annotation encoding="application/x-tex">2.392009+0.12+0.06=2.572009</annotation></semantics></math>。这只是加权示例，不承接上一节的负值例子。[PDF pp. 6、8][pdf06]

分类公式采用求和，对比公式带平均因子，因此 sum/mean 的实现约定会影响实际权重。同样写“权重 0.1”，在不同归一化实现下并不意味着相同训练强度。

### 4. 一个最值得停下来想的例子：镜像之后，标签变了

<a id="L136"></a>

Table II 中 CR 把左右半球通道交换，并令 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mi>y</mi><mo mathvariant="normal" lspace="0em" rspace="0em">′</mo></msup><mo>=</mo><mn>1</mn><mo>−</mo><mi>y</mi></mrow><annotation encoding="application/x-tex">y&#x27;=1-y</annotation></semantics></math>。设 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>X</mi><mi>L</mi></msub><mo>=</mo><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><msub><mi>X</mi><mi>R</mi></msub><mo>=</mo><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mi>y</mi><mo>=</mo><mn>0</mn></mrow><annotation encoding="application/x-tex">X&#95;L=(2,1),X&#95;R=(0,1),y=0</annotation></semantics></math>；镜像后 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msubsup><mi>X</mi><mi>L</mi><mo mathvariant="normal" lspace="0em" rspace="0em">′</mo></msubsup><mo>=</mo><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><msubsup><mi>X</mi><mi>R</mi><mo mathvariant="normal" lspace="0em" rspace="0em">′</mo></msubsup><mo>=</mo><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><msup><mi>y</mi><mo mathvariant="normal" lspace="0em" rspace="0em">′</mo></msup><mo>=</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">X&#x27;&#95;L=(0,1),X&#x27;&#95;R=(2,1),y&#x27;=1</annotation></semantics></math>。若预测为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.1</mn><mo separator="true">,</mo><mn>0.9</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.1,0.9)</annotation></semantics></math>，使用变换后的标签，损失是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>−</mo><mi>log</mi><mo>⁡</mo><mn>0.9</mn><mo>=</mo><mn>0.105361</mn></mrow><annotation encoding="application/x-tex">-&#92;log0.9=0.105361</annotation></semantics></math>；使用旧标签则是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>−</mo><mi>log</mi><mo>⁡</mo><mn>0.1</mn><mo>=</mo><mn>2.302585</mn></mrow><annotation encoding="application/x-tex">-&#92;log0.1=2.302585</annotation></semantics></math>。

因此，CR 要求标签随变换交换，这叫等变；小幅 Scale 通常被设计为保留标签，这叫不变。两者不能用同一条“增强后类别都不变”的话概括。

式 (5) 与 Algorithm 1 没有显式写增强标签的变化，CVC 又在拉近原始与增强特征，形成需要实现解释的接口缺口。

它不证明方法无效，但提示读者：正确理解 MVCNet 必须同时追踪输入、标签和正对关系。[PDF pp. 5–7，Table II，Eq. (5)，Algorithm 1][pdf05]

<a id="reading-section-07"></a>

## 实验究竟支持了哪些判断

### 主结果支持的是完整组合

五个数据集均采用本文列出的二分类任务，不能把 BNCI2014001 的结果直接当成四分类成绩。CO 用时间顺序前 80% 训练、后 20% 测试；CV 是按时间组织且类别平衡的五折；LOSO 留出一个被试，其他被试训练。

LOSO 中还在线更新目标被试的 Euclidean Alignment（EA，欧氏对齐）参考矩阵，即使用已到达的无标签目标信号统计。[PDF pp. 6–8，Table III][pdf06]

| 协议 | MVCNet 平均准确率 | 最强平均基线 IFNet | 差值 |
|---|---:|---:|---:|
| CO | 84.26% | 81.15% | +3.11 个百分点 |
| CV | 87.61% | 84.90% | +2.71 个百分点 |
| LOSO | 78.72% | 76.16% | +2.56 个百分点 |

来源为 Table IV（[PDF 第 9 页][pdf09]）。Average 是数据集级平均，不是把全部试次混合后的准确率。论文重复种子 1–5；主表有均值与波动，但没有给出完整配对显著性检验。排名较高和统计显著是两层判断。

CV 可能使用测试时间块之后的数据训练，不能与只用过去预测未来的 CO 等同。在线 EA 利用目标信号分布，也不能等同于完全不接触目标分布的 source-only 泛化；这本身不等于测试标签泄漏。[PDF pp. 7–8][pdf07]

### 消融支持平均贡献，但没有证明每一项都必要

Table VI 报告：无 CVC/CMC 为 76.84，仅 CVC 为 78.29，仅 CMC 为 77.90，两者同时为 78.72。

对应单项增益为 +1.45、+1.06 个百分点；联合比仅 CVC 高 0.43。去掉两项后模型仍有相当表现，因此对比约束是有平均数值贡献的组件，不能直接叫作不可缺少的唯一原因。[PDF p. 10，Table VI][pdf10]

最关键的反例在 D4，对应 BNCI2014002：仅 CVC 为 75.86，联合为 75.24，下降 0.62 个百分点；仅 CMC 也有 75.29。正文“所有五个数据集联合都最好”的说法需要收窄为“联合平均最好、四个数据集最高”。消融表没有给出方差，无法判断这些差异是否稳定。[PDF pp. 9–10，Section IV-H，Table VI][pdf09]

并行双分支、拼接融合、第三视图及 EA 没有各自完整的参数匹配移除对照。故这些设计的独立必要性尚未确立。Table IV 只能评价完整组合，不能把整模型增益自动分配给每个模块。

### 增强可能帮助，也可能严重伤害

Table V 中，SCNN 使用 FSurr 的四数据集均值从 72.46 降到 64.97；DCNN 使用 HS 从 73.63 降到 55.20。

IFNet 在 Blankertz2007 上，CR 为 79.36，高于对应 MVCNet(IFNet) 的 77.53。这些例子说明增强效果依赖任务和骨干，不能由“更多视图”推导“更高性能”。[PDF p. 10][pdf10]

![原论文 Figure 6：两两增强组合准确率](<assets/figure-06-pairwise-augmentations.png>)

*Figure 6，[PDF 第 10 页][pdf10]，EEGNet 骨干、LOSO。横纵轴是第二/第一增强，格内数字为准确率百分比；四个面板对应四数据集，对角线表示单增强。*　[放大原图](<assets/figure-06-pairwise-augmentations.png>) · [PDF 第 10 页][pdf10]

Zhou2016 最佳两增强值 87.01 与文中 87.20 相差 0.19 个百分点；后者是 Table V 的 EEGNet 骨干 MVCNet，不能与 Table IV 主模型 86.96 混用。该比较也没有完全隔离第三视图的作用。

图表还有两处需保留的差异：BNCI2014002 的 FSurr 对角线为 73.40，Table V 的 EEGNet/Surr 为 72.21；BNCI2015001 两者为 71.56 与 73.21。原文没有解释是否运行设置不同或有排版问题，不能在综合时自行选一个覆盖另一个。[PDF p. 10，Figure 6、Table V][pdf10]

### 可视化和敏感性分析提供的是局部支持

Figure 7 的 t-SNE 显示不同增强视图在 MVCNet 表示中的排列更一致，但二维图不能单独证明原空间更可分，也不能隔离 CVC 的因果作用。

Figure 8 在另一个权重固定为 0.1 时逐项扫描，展示 Zhou2016、Blankertz2007 的均值与标准差；它支持所示扫描范围内较平稳，不覆盖整个二维权重空间。

Figure 9 在 BNCI2014001 上支持浅层、少头的选择，但没有证明所有数据集统一最优，也没有零 Transformer 分支对照。[PDF pp. 9–11][pdf09]

[回到导航 ↑](#reading-top)

<a id="reading-section-08"></a>

## 复现与解释仍缺什么

所有模型训练 100 epochs，使用 Adam、学习率 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mn>10</mn><mrow><mo>−</mo><mn>3</mn></mrow></msup></mrow><annotation encoding="application/x-tex">10^{-3}</annotation></semantics></math>；基线 batch size 32，增强方法/MVCNet 为 64。

若有 640 条原始试次，一轮分别是 20 步与 10 步，且 MVCNet 每条试次处理更多视图与分支。

相同 epoch 不能说明步数、计算或负样本预算相同。论文说明基线结构超参数沿用各自原论文，但没有报告相同调参预算、完整训练成本或增强组合选择的验证流程。[PDF p. 8][pdf08]

原文还有若干具体复现歧义：正文时间卷积核为 63，Table I 为 64；正文投影 MLP 提到 BatchNorm，表中为 LayerNorm；CNN 池化输出如何对应最后 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>d</mi><mi>p</mi></msub></mrow><annotation encoding="application/x-tex">d&#95;p</annotation></semantics></math> 维向量没有完整列清；HS 如何选择源试次、赋予标签也没有充分交代。它们影响逐行复现，但不能仅凭文字缺口断言实际运行错误。[PDF pp. 4–7][pdf04]

作者没有列出正式局限章节，只在讨论中提出更深注意力结构“可能”过拟合或难以优化，并在结论建议探索 Mamba 混合模型。前述机制并未被单独诊断，不能把“可能”改写成已经证明的原因。[PDF pp. 9–11][pdf09]

<a id="reading-section-09"></a>

## 值得带走的认识

可以迁移的认识是：先写清楚什么关系应该保持，再选择对应的损失。CVC 约束视图变化，CMC 约束模型差异，分类监督规定任务目标；这比笼统增加一个“对比学习模块”更方便解释和检查。同时，标签变换必须与正对定义一起设计，训练预算必须与效果一起比较。

尚待验证的启发是：对不同增强分别处理可靠性，或在跨分支对齐时保留互补信息，可能改变收益；把源域泛化与在线目标适配分开，也可能改变结论范围。这些来自现有材料的开放问题，没有经过独立查新或新实验，不是新颖性结论。具体候选和失败条件可进一步读 [Paper Card 第 16 节](MVCNet-paper-card.md#16-研究想法)。

<a id="reading-section-10"></a>

## 来源与本轮记录

> **版本说明**　下列记录属于原综合稿，表内卡片和精读链接保留当时版本。本次只整理展示，首读新稿见篇首。[排版前笔记](<history/20261223-2352-before-layout/MVCNet-note.md>)

主来源：[Wang 等，MVCNet 原始 PDF](Wang%20等%20-%202025%20-%20MVCNet%20Multi-view%20contrastive%20network%20for%20motor%20imagery%20classification.pdf)。标题、四位作者、arXiv:2502.17482v4 与封面 2025-07-31 相符；未混入正式发表版。SHA-256：`1766FA99D49E586E8131E0665AD2A4ED02E202B76459A3E2C84686414963738B`。

本轮复用上一阶段已完成的 12 页原始 PDF 阅读与重点页面图像核验，综合时核对关键结果、公式含义及条件；原文件没有独立附录，未提供补充材料。原文中未报告的代码行为继续保留为待核验，未执行外审或实验。

| 阶段 | 实际路径 | 状态 | 覆盖、检查及缺口 |
|---|---|---|---|
| Reader | [MVCNet-paper.md](MVCNet-paper.md) | reused / partial | 双语证据摘要，18 个 S001–S018 锚点；不是全文逐段翻译。随机选增强的旧表述由本 Note 按 p. 8 纠正使用，原文件保留 |
| Card | [MVCNet-paper-card.md](MVCNet-paper-card.md) | reused | 保留 01–16 节；沿用 [既有审计](audit-report.json)：11 passes、1 warning、0 errors；警告为自动图表/公式覆盖未审计。此次不重建 Card、不把旧审计当成新科学核验 |
| X-Ray | [MVCNet-paper-xray.md](MVCNet-paper-xray.md) | reused | 全文阅读与关键原页核验；设计解释、手算、原文矛盾与证据边界；未核验实际代码版本 |
| Note | MVCNet-note.md | generated | 独立可读的中文综合，带定位、教学例子与负结果；Reader 全文双语契约仍未完成 |
| DeepXiv | 无 | skipped | 已有完整本地原文，无需检索或安装工具 |

来源辅助材料：[source_map.json](source_map.json)、[translation_notes.md](translation_notes.md)。source map 可解析，18 个证据块 ID 齐全；其历史结构定位不自动升级为 PDF 页定位，本文页码来自已核验的原始 PDF。旧材料“图片不可审计”等描述反映早期转写状态，不作为本次图片可用性的判断。

实际适配阶段：`wait-what-adapted: 中文重述、背景补全、术语核对；原 Skill 未被自动调用`。项目根目录未发现 GLOSSARY-MAP.md 或 GLOSSARY.md，因此沿用原文与 Reader 的术语。CVC、CMC、CR、CO、LOSO 的含义保持一致，明确区分不变与等变、视图与分支。教学例子不当作实验数据。

本轮只生成本 Note，保留三个中间产物及历史审核文件。来源身份、文件链接、主要事实回查与格式核对不等同于独立科学审查；补齐全文双语 Reader 是尚未完成的阶段。

---

[论文底稿](<MVCNet-paper.md>) · [首读逐页记录](<../astra-20261223/mvcnet/_work/READING.md>) · [排版前原稿](<history/20261223-2352-before-layout/MVCNet-note.md>) · [最初卡片](<MVCNet-paper-card.md>) · [最初精读](<MVCNet-paper-xray.md>) · [回到导航 ↑](#reading-top)

[pdf01]: <Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf#page=1>
[pdf03]: <Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf#page=3>
[pdf04]: <Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf#page=4>
[pdf05]: <Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf#page=5>
[pdf06]: <Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf#page=6>
[pdf07]: <Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf#page=7>
[pdf08]: <Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf#page=8>
[pdf09]: <Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf#page=9>
[pdf10]: <Wang 等 - 2025 - MVCNet Multi-view contrastive network for motor imagery classification.pdf#page=10>
