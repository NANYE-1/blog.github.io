---
title: "【方法论】KASSEL 半监督岩性识别：无标签数据、伪标签与两阶段 ADASYN"
date: 2026-12-11
draft: false
math: true
description: "基于 Deng 等的研究，梳理 KASSEL 的岩心与测井数据配对、KAN 集成、伪标签自训练及两阶段 ADASYN，并讨论实验结果与复现条件。"
summary: "KASSEL 以岩心标定的测井样本训练初始 KAN 集成分类器，再将高置信度的岩性预测作为伪标签纳入后续训练。本文结合 32 口井的 1296 个原始样本，说明各模块的数据输入、训练流程和评价依据。"
tags: ["方法论", "半监督学习", "岩性识别", "测井", "KAN", "ADASYN", "伪标签"]
categories: ["方法论"]
---

<style>
.post-content .kassel-math { max-width: 100%; overflow-x: auto; overflow-y: hidden; margin: 1em 0; }
.post-content .kassel-math .katex-display { margin: 0.5em 0; }
</style>

常规测井可提供连续的井深剖面，但岩心标定往往仅覆盖部分层段。与此同时，各岩性类别的标定样本量可能差异明显，少数类在监督训练中容易被低估。Deng 等（2026）在鄂尔多斯盆地致密气藏的测井岩性识别研究中提出 KASSEL，将基于 KAN 的集成分类、置信度筛选自训练和两阶段 ADASYN 纳入同一框架。自训练利用已有的无标签测井观测，ADASYN 则调整训练样本的类别分布。[论文 DOI](https://doi.org/10.1016/j.petsci.2026.09.007) · [期刊官网全文](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf)

## 1. 数据来源与样本构建

### 1.1 岩心岩性与测井曲线配对

研究区位于鄂尔多斯盆地中北部 S 致密气藏 X 区块，目标层段为石盒子组盒 8 段下亚段。作者从 32 口井整理出 1296 个样本，将岩心实验确定的岩性与相应深度的测井读数配对。建模时，每个样本由该深度点的测井特征和一个岩性类别组成。原始数据共包含粗砂岩（CS）146 个、细砂岩（FS）195 个、泥岩（M）25 个、中砂岩（MS）422 个、含砾砂岩（PS）508 个。中砂岩与含砾砂岩合计约占 72%，泥岩约占 1.9%。[论文第 3.1 节、表 1–2](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=6)

### 1.2 测井特征筛选与数据划分

作者利用雷达图比较九项归一化测井参数在不同岩性类别之间的响应差异，最终选取自然电位（SP）、自然伽马（GR）、补偿中子（CNL）、声波时差（AC）、地层真电阻率（RT）和冲洗带地层电阻率（RXO）。第 $i$ 个深度点的输入向量为

<div class="kassel-math">
$$
\boldsymbol{x}_i=
[\mathrm{SP}_i,\mathrm{GR}_i,\mathrm{CNL}_i,
\mathrm{AC}_i,\mathrm{RT}_i,\mathrm{RXO}_i].
$$
</div>

论文第 3.2 节报告，作者先按岩性类别分层，以 80%／10%／10% 划分训练、验证和测试集，随后仅在训练部分实施过采样，训练阶段采用分层五折交叉验证。正文描述的是样本层面的分层划分，未列出训练井与测试井的互斥清单。[论文第 3.1–3.2 节](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=6)

## 2. 无标签样本的构造与初始训练

### 2.1 标签缺失的模拟

论文第 4.2 节将无标签样本比例由 10% 调整至 90%，用于模拟不同程度的标注不足。结合原始数据由岩心岩性与测井读数配对构成这一描述，该实验可理解为保留已有样本的测井特征，并在训练时遮蔽其中一部分岩性标签。**无标签比例的变化反映的是标签可用性的变化。** 论文未说明各比例下的具体样本编号、各类保留标签数，以及比例分母与外层训练子集的精确对应关系。[论文第 4.2 节](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=11)

在实际测井解释中，具有可比曲线但缺少可靠岩心标定的深度点可以作为无标签样本。纳入训练前应核对曲线含义、量纲和数据质量，并关注目标井段是否包含训练数据未覆盖的岩性。

### 2.2 初始 KAN 分类器的训练数据

设 $D_L$ 为本轮可读取岩心标签的训练样本集，$D_U$ 为仅提供测井特征的样本集。

<div class="kassel-math">
$$
D_L=\{(\boldsymbol{x}_i,y_i)\},\qquad
D_U=\{\boldsymbol{x}_j\}.
$$
</div>

算法 1 首先在 $D_L$ 上执行第一阶段 ADASYN，再训练初始分类器。此时，**监督信号来自训练侧保留的岩心岩性标签**，并由 ADASYN 补充少数类合成样本。基 KAN 以六维测井向量为输入，学习预测五类岩性的概率。完成初始训练后，当前分类器才对 $D_U$ 中的点作出预测。1296 是原始样本总数，各缺标比例下首轮实际使用的岩心标定点数未单独报告。[论文算法 1、第 4.2 节](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=5)

## 3. KASSEL 的集成架构

图中展示了 KAN 基分类器、Stacking、Boosting 与伪标签更新循环之间的关系，依据原文第 2.4 节、算法 1 和图 2 绘制。

![KASSEL 架构示意图，展示训练侧重采样、KAN 集成与伪标签自训练循环](kassel-workflow.svg)

### 3.1 KAN 基分类器

科尔莫戈罗夫–阿诺德网络（Kolmogorov–Arnold Network，KAN）用可学习的一元函数建模输入特征的非线性响应，其中 B 样条分量可表示为

<div class="kassel-math">
$$
\phi(x)=\sum_{r=1}^{R}a_rB_r(x).
$$
</div>

$B_r(x)$ 为样条基函数，$a_r$ 为待学习系数。KAN 基分类器通过学习样条系数和层间组合，将六项测井特征映射为分类得分，再经 Softmax 得到各岩性类别的预测概率。论文引入批归一化、残差连接、Dropout、样条网格调整与学习率调度。表 3 列出的最优设置为 3 个基 KAN、单隐藏层、406 个隐藏单元，激活项为 tanh，Dropout 为 0.247。图 2 中另有 64／32／16 的层级示意，复现时应以作者的实现或配置进一步确认。[论文第 2.1–2.4 节、图 2、表 3](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=3)

### 3.2 Stacking 与 Boosting

Stacking 将多个基 KAN 的预测作为 XGBoost 元分类器的输入。训练元分类器所用的预测应以折外方式生成，即基 KAN 在其他折上训练，再为当前留出折计算类别概率，使第二层模型能够学习如何组合这些预测。作为维度示例，若完整拼接 3 个 KAN 各自的 5 类概率，就得到一个 15 维向量。

<div class="kassel-math">
$$
\boldsymbol{z}_i=
[\,\boldsymbol{p}^{(1)}_i,\boldsymbol{p}^{(2)}_i,
\boldsymbol{p}^{(3)}_i\,]
\in\mathbb{R}^{15}.
$$
</div>

原文图 2 标明类别概率用于构造元特征，最终拼接方式及是否附加其他特征未完整报告。论文还单独描述了 Boosting 分支，通过增加错分样本的权重，使后续基学习器在训练时更关注难分类样本。算法 1 的权重更新可写为

<div class="kassel-math">
$$
w_i^{(t+1)}
\propto
w_i^{(t)}
\exp\left(
\eta\,\mathbf{1}[\hat y_i^{(t)}\ne y_i]
\right).
$$
</div>

$w_i^{(t)}$ 表示样本权重，$\eta$ 控制错分时的增权幅度。第 2.4 节描述最终模型融合 Stacking 与 Boosting 两条分支的输出，但未给出完整的融合权重与计算规则。[论文第 2.4 节、算法 1](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=5) · [Stacking 实现参考](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.StackingClassifier.html)

## 4. 伪标签生成与迭代更新

第 4.2.1 节将伪标签的预测来源表述为 KAN 集成。算法 1 将筛选所依据的模型输出记为 $f(x)$，未明确置信度来自 XGBoost 元分类器还是两分支融合后的输出。给定当前模型对无标签样本 $\boldsymbol{x}$ 的类别概率 $p_t(c\mid\boldsymbol{x})$，选取概率最大的岩性类别及其对应概率。

<div class="kassel-math">
$$
\hat y_t(\boldsymbol{x})=
\underset{c}{\operatorname{argmax}}\,
p_t(c\mid\boldsymbol{x}),\qquad
q_t(\boldsymbol{x})=\max_c p_t(c\mid\boldsymbol{x}).
$$
</div>

只有最大类别概率严格超过当轮阈值 $\tau_t$ 的样本才进入接纳集合 $S_t$。

<div class="kassel-math">
$$
S_t=
\left\{
(\boldsymbol{x},\hat y_t(\boldsymbol{x})):\;
\boldsymbol{x}\in D_U,\quad
q_t(\boldsymbol{x})>\tau_t
\right\}.
$$
</div>

例如，若某深度点的五类概率依次为 0.02、0.93、0.01、0.03 和 0.01，则模型预测该点为细砂岩。在阈值为 0.90 的训练轮次，该点可作为细砂岩伪标签加入训练。表 3 给出的阈值由 0.90 线性降至 0.70，正文未列出每轮减量与迭代次数。阈值的作用是控制接纳范围，其对应的实际正确率需要用有岩心标定的独立样本检验。[论文算法 1、表 3、第 4.2.1 节](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=5) · [自训练与概率校准参考](https://scikit-learn.org/stable/modules/generated/sklearn.semi_supervised.SelfTrainingClassifier.html)

接纳后，算法合并岩心标定样本与带伪标签的测井样本，在训练侧再次平衡类别并更新分类器，随后使用调整后的阈值继续迭代。以一个假设的训练池为例，1000 个实测点中有 100 个保留岩心标签，另 900 个待预测。若第一轮接纳 40 个伪标签，下一轮重采样前可用的带标签记录为 100 个岩心标定点和 40 个伪标签点，待筛选点剩余 860 个。整个过程中实测点仍为 1000 个，ADASYN 合成的记录另行计数。若高置信度预测存在系统误差，后续重训和过采样可能放大该误差。

## 5. 两阶段 ADASYN 与类别平衡

### 5.1 合成样本的生成机制

ADASYN 根据少数类样本周围的类别混杂程度分配合成数量。以二分类为例，若少数类样本 $\boldsymbol{x}_i$ 的 $K$ 个近邻中包含 $\Delta_i$ 个多数类样本，而该少数类的合成目标总量为 $G$，则其局部难度 $r_i$ 和分配数量 $g_i$ 为

<div class="kassel-math">
$$
r_i=\frac{\Delta_i}{K},\qquad
g_i=G\cdot\frac{r_i}{\sum_j r_j}.
$$
</div>

随后在该样本及其同类近邻 $\boldsymbol{x}_{zi}$ 之间插值，生成带有相应类别的测井特征向量。

<div class="kassel-math">
$$
\boldsymbol{x}_{\mathrm{syn}}
=\boldsymbol{x}_i+
\lambda(\boldsymbol{x}_{zi}-\boldsymbol{x}_i),
\qquad 0\leq\lambda\leq1.
$$
</div>

由此生成的样本继承同类近邻的类别，其测井特征来自插值。算法需要已有类别信息才能识别少数类，未获得伪标签的测井点保留在候选池中。[论文第 2.3 节](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=4) · [ADASYN 实现参考](https://imbalanced-learn.org/stable/references/generated/imblearn.over_sampling.ADASYN.html)

### 5.2 全局平衡与局部重采样

第一阶段在划分验证集和测试集后，对训练侧已标注集合进行整体平衡。第二阶段在模型训练过程中应用局部重采样。正文指出折内训练子集可以进行动态重采样，算法 1 也给出了在自训练循环中对岩心标定样本与接纳的伪标签样本重新执行 ADASYN 的步骤。[论文第 2.4 节、算法 1](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=5)

表 5 报告重采样后的五类样本量依次为 342、313、311、424 和 508，合计 1898 条。以原始表 2 为参照，泥岩样本由 25 增至 311，表中差值为 286，而第 4.1.2 节正文记为增加 236。论文也未逐项给出表 5 与外层训练子集及内部各折的对应数量。复现时需要以实际划分为准，分别核算原始观测、接纳的伪标签与合成样本数。[论文表 2、表 5、第 4.1.2 节](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=10)

## 6. 对照实验、结果与井段应用

### 6.1 对照模型与评价指标

论文在相同的数据划分及评价协议下比较了 KASSEL、MLP-ADASYN-Self-training、单独 KAN、Transformer、LSTM 和 CNN。MLP 变体检验用多层感知机替换 KAN 的影响，单独 KAN 与完整框架的对比同时涉及自训练和集成结构。Transformer、LSTM 与 CNN 作为深度学习基线，正文未详细披露其输入张量组织和完整训练配置。因此，若要单独估计伪标签的贡献，应保持分类器、重采样方案和数据划分一致，仅改变是否启用自训练。[论文第 4.2.2 节](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=12)

表 4 的过采样对照中，Macro-F1 由 0.61 提高至 0.89，泥岩 F1 由 0 提高至 0.91。Macro-F1 为各岩性类别 F1 的等权平均，其中单类 F1 综合 Precision（查准率）和 Recall（召回率）。在另一项缺标比例实验中，无标签比例由 10% 增至 90%，KASSEL 的总体正确率（Accuracy）由约 0.87 降至 0.80。泥岩原始样本仅有 25 个，按论文所述划分比例，测试样本约为 2–3 个，个别样本的判别结果即可显著改变该类指标。[论文表 4、第 4.2.2 节及图 10](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=9)

### 6.2 SHAP 解释与 Y 井应用

作者在训练后使用 Kernel SHAP 分析测井特征对分类输出的贡献。总体而言，SP、AC 和 CNL 的重要性排序靠前，GR 对泥岩判别的贡献相对突出。作者据此讨论了本研究区的测井响应特征，相关参数范围应结合具体储层条件重新标定。[论文第 4.3–4.4 节](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=12)

论文将模型应用于 Y 井 2638–3076 m 井段，报告超过一半的井段缺少岩性标签。已有岩心解释的部分可用于对照预测，缺少标定的部分应作为模型推断结果解读。论文未明确交代 Y 井与建模井的互斥关系，整井泛化能力仍需采用明确留井的试验加以评价。[论文第 4.4 节](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=14)

## 7. 复现与评价设计

复现时首先需要确认原始样本划分、缺标比例的计算口径、伪标签的概率来源与阈值更新规则。第 3.2 节同时提到基于平均 Accuracy 的网格搜索，以及基于加权 F1 的 Optuna 优化。表 3 中部分最优值超出表列搜索区间，例如 XGBoost 学习率的最优值为 0.003，搜索区间标为 0.01–0.3。此外，正文关于测试集参与最终模型选择的表述有待澄清。数据可用性声明指出原始数据可按请求提供。[论文第 3.2 节、表 3、数据可用性声明](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf#page=7)

若研究目标是评价对未见井的岩性识别能力，可先固定独立测试井，再在开发井内划分交叉验证折。在缺标模拟中，应先确定各折中可见的训练标签，再利用这些标签进行特征筛选、过采样与模型拟合。生成折外预测时，拟合预处理、合成样本和更新伪标签的过程均应限制在对应训练侧，避免原始样本及其派生记录分布到不同折后影响评价。若另设使用目标井无标签曲线参与训练的实验，应明确报告这一数据条件，并保留独立的真值评价。[重采样与数据泄漏参考](https://imbalanced-learn.org/stable/common_pitfalls.html)

建议同时记录各轮新增伪标签的数量、岩性类别与置信度，并报告按井和按岩性汇总的结果。若要检验增加真实无标签观测的收益，应固定岩心标签预算与测试集，改变无标签池规模。这样的设计能够将无标签数据量的影响与标注比例、类别重采样和模型结构的影响区分开来。

## 参考文献

Deng, Y.-X., Wang, W.-D., Jia, F., et al. (2026). *A KAN-based Adaptive Self-training Semi-supervised Ensemble Learning (KASSEL) framework for lithology identification in unconventional reservoirs*. Petroleum Science, 23(11), 7001–7016. [DOI](https://doi.org/10.1016/j.petsci.2026.09.007) · [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1995822626006011) · [期刊官网开放获取全文](https://cup.edu.cn/petroleumscience/docs/2026-11/a6ff5429aaf942e28eee929ba02d5683.pdf)
