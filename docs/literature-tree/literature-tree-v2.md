# GNN→SNN 转换方向文献树

- 版本：v2（Claude，2026-11-21）。取代 v1（`literature-tree-v1.md`，只读，保留作对照）。
- 依据（2026-12-07 按 Gemini 在 PR #6 的交叉核查意见修订一轮）：
  - Gemini 的文献收集与核查，即 `literature/` 下五条脉络、`questions.md`（Q1–Q11）与 `audit-of-claude-v1.md`。这部分大多读过全文，核对深度在各条目里逐篇标明。
  - Claude 本次抽查原文：
    - One-Spike SNN 的 GCN 转换结论；
    - InkStream 利用 max 聚合的选择性；
    - Lan 等（ICCV 2023）的发表信息；
    - DCGS 的式 (13)(14)(20)(21)(94)–(99)。
  - Claude 本次补搜（2026-11-21）：没有发现 2026-11-16 之后新出的视觉图网络转换工作。
- 写法：每处结论标明是**事实**（有出处）、**判断**（Claude 的推断，要用实验检验）还是**未知**。数字的出处写在括号里；更细的证据在 `literature/` 对应文件中，按论文名查找。

这份文献树回答一个问题：把训练好的视觉图网络免训练地转成事件驱动推理，哪些问题别人已经解决，哪些还空着。

**v2 的结论（判断）**：空白比 v1 说的窄，但更确定，主要有三处。

1. **动态拓扑加有符号 max 聚合的免训练转换。** 每层按特征重算 kNN，再对 $x_j-x_i$ 这种可正可负的差值取最大，ViG、DGCNN 都是这样。这一处最确定：被引排查、点云转换先例都指向它。
2. **流式视觉图上的近似差分推理。** 具体是逐层阈值化，加上截断误差缓冲，并且要研究阈值对邻居选择和 max 胜者的影响。v1 说的“图上多跳扩散未解”不对：精确增量推理已有大量工作。
3. **图网络上的公平能耗对照。** 要与同等精度的量化网络成对比较，量化基线必须用强的免训练量化方法。

“固定图、线性聚合的转换”已有先例，不再是选题，只作组件。

## v1 → v2 改了什么

| v1 的说法 | v2 的说法 | 依据 |
| --- | --- | --- |
| 检索中没有图网络免训练转换 | 有一篇：One-Spike SNN 免训练转换了文本图上的 2 层 GCN，平均掉 0.90%；PMSM 转换了 3 层 GCN，但要重训量化源网络 | 事实。One-Spike：IEEE TETC 2025，13(1):162–172，Table V；PMSM：arXiv 2508.14520v2（v1 不含触觉图实验），Table IV、V |
| 图网络没进入转换主线 | 视觉图（ViG、DGCNN）确实没进入；文本图、触觉图、点云都有零星转换 | 事实。Q1–Q3 |
| Spiking PointCNN 是点云转换先例 | 它是替代梯度从头训练；真正的点云转换先例是 Lan 等（ICCV 2023），而且要先把 MaxPool 换成 AvgPool 重训源网络 | 事实。Q4；Lan 等第 4.1 节 |
| max 聚合已有多种解法，不再算空白 | 现有解法要么假设输入非负、率编码、时间步长，要么靠“把 MaxPool 挪到神经元之前”的层序交换；ViG 的有符号差值之后没有 ReLU，这些都不能直接套。空白至少是“中” | 事实加判断。Q10；Bu 等（CVPR 2025）Theorem 2 |
| 图上多跳扩散未解 | 精确增量已大量研究（AEGNN、DAGr、InkStream、RIPPLE++、NeutronRT）；图上近似的只有线性传播里的残差阈值（InstantGNN）和按预算重算（Reforge）。缺的是多层非线性消息传递里的逐层阈值 + 截断缓冲 | 事实加判断（“缺的”指有限检索范围内未见）。`04-event-driven-inference.md` 第一节 |
| 门控、注意力聚合属于“已有解法，换题” | Transformer 转换仍靠浮点补偿或很长时间步；可变邻域上的 Softmax、边上的 sigmoid 门没有现成事件化方案。改成第三种情况 | 事实加判断。审查第一节 M2 行 |
| 视觉图只有骨架识别有人做，且都直接训练 | 点云（Spiking PointNet、Spiking Point Transformer、NI-SGCN、AMP2 等）和超像素图（SpikingGCN）也有人做，都是直接训练 | 事实。`02-spiking-gnn.md` |
| 非脉冲对照用同比特均匀量化 | 朴素低比特量化在图上会崩（Reddit 上 GCN 的朴素 INT4 只有 3.79%），要加 TopGQ 这类强免训练量化。但 TopGQ 只针对固定图，动态图上的强量化基线还要另找 | 事实（TopGQ，DAC 2026，Table 6）加未知 |
| 元数据：AEGNN“最多降 200 倍”、EvGNN 2024、ETHEREAL 为 ESSERC 2026 | AEGNN arXiv 更新版改成 11 倍，引用须注明版本；EvGNN 正式发表于 IEEE TCASAI 2025；ETHEREAL 有两份 arXiv 预印本，会议归属无法确认 | 事实。审查第四节 |

## 长远目标与路线图

长远目标：训练好的视觉图模型，免训练地变成省电的事件驱动推理。

| 里程碑 | 内容 | 现状（事实） | 判断 |
| --- | --- | --- | --- |
| M0 固定图 · 线性聚合 | 固定邻接上的 GCN 类模型 | 有免训练先例（One-Spike SNN，文本图）和重训先例（PMSM，触觉图）。本项目自己的 GatedGCN 结果在仓库里没有可复查的数据；GatedGCN 的边门控是 sigmoid，严格说不是线性聚合 | 已有先例，只作组件 |
| M1 动态拓扑与有符号 max | ViG、DGCNN 这类逐层按特征选邻居、对差值取最大的模型 | 检索范围内未见转换工作：ViG 的 552 篇被引里没有，DGCNN 也没找到。点云转换都把 max 改掉再重训（Lan 等、Adaptive Calibration）；唯一脉冲化 EdgeConv 的 NI-SGCN 也把 max 换成了 mean，而且是直接训练 | 最确定的空白 |
| M2 非线性聚合事件化 | 门控、可变邻域注意力 | Transformer 转换靠浮点补偿（SpikeZIP-TF、ECMT、DCGS），或要很长时间步（STA 要 T=64～256）；图上检索范围内未见方案 | 中等空白，可放在 M1 之后 |
| M3 流式视觉图 | 骨架序列、事件相机、点云流 | 精确增量很成熟；视频 CNN 和 ViT 上有逐层阈值 + 截断缓冲（DeltaCNN、EvNets、Eventful Transformers）；图上检索范围内未见这种做法 | 空白收窄后仍成立 |
| M4 公平能耗评估 | 与同等精度的量化网络成对比较 | Yan 等（IEEE TCAD 2026）只在 VGG、ResNet、RepVGG、BERT（GLUE）和 Spiking Llama-2 上做过；图上未见。多篇硬件研究表明，静态输入下脉冲网络很难赢 INT8 | 空白；结论很可能是“静态图不省电”，这本身就是可发表的结论 |
| M5 硬件实测 | 事件图芯片、支持分级脉冲的类脑芯片 | ETHEREAL 跑需量化感知训练的 4/8 位量化图网络，EvGNN 用免重训的 INT8 训练后量化，两者都不是脉冲网络；Loihi 2、SENECA、SpiNNaker 2 支持分级脉冲 | 较远，可作论文里的部署讨论 |

## 时间线一：ANN→SNN 转换

十年里这条线做了两件事：把时间步从几百降到个位数，把适用网络从 CNN 扩到 Transformer。代价是三者难以兼得：时间步低、不改源网络、能处理复杂的非线性算子。逐篇细节见 `01-ann2snn-conversion.md`。

| 年份 | 工作 | 解决了什么 | 留下什么（与本方向相关的部分） |
| --- | --- | --- | --- |
| 2026 | [MBE，AAAI 2026](https://arxiv.org/abs/2508.07710) | 免训练、纯脉冲地逼近各类非线性 | 低时间步会崩：ViT 在 T=16 时 85.31%，T=10 时 21.99%（Table 4） |
| 2025 | [DCGS，ICML 2025](https://arxiv.org/abs/2503.00301) | 差分编码 + 正负多阈值神经元，免训练、低时间步 | 官方代码遇到重叠的 MaxPool 直接退回浮点计算，没有任何图算子，仓库没有许可证（Q5）；能耗只按“加法 0.9 pJ、乘加 4.6 pJ”估，比较器和浮点补偿模块不计 |
| 2025 | [Bu 等，CVPR 2025](https://arxiv.org/abs/2409.03368) | 免训练转换推广到检测、分割；利用 $\max_j \mathrm{ReLU}(z_j)=\mathrm{ReLU}(\max_j z_j)$ 把 MaxPool 挪到神经元之前，用比较器对连续值取最大（Theorem 2） | 层序交换要求紧接 ReLU 且最大值大于 0；ViG 的差值 max 不满足 |
| 2025 | Adaptive Calibration，AAAI 2025 | 免训练校准推广到 PointNet | 源 PointNet 先把 max 换成 mean 再训练 |
| 2025 | One-Spike SNN，IEEE TETC 2025 | 单脉冲相位编码；附带免训练转换 2 层 Text GCN | 只适用于固定邻接、线性求和、ReLU |
| 2024 | ECMT（ACM MM 2024）、[SpikeZIP-TF（ICML 2024）](https://arxiv.org/abs/2406.03470) | Transformer 的 Softmax、LayerNorm 处理 | 实际是对累积输入调用浮点函数再取差（SpikeZIP-TF 式 5）；SpikeZIP-TF 还要量化训练 |
| 2024 | [STA，ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/a875c5600e933e56aad7d63439b11b35-Abstract-Conference.html) | 免浮点地处理自注意力 | ImageNet 上要 T=64～256 |
| 2023 | Lan 等，[ICCV 2023](https://openaccess.thecvf.com/content/ICCV2023/html/Lan_Efficient_Converted_Spiking_Neural_Network_for_3D_and_2D_Classification_ICCV_2023_paper.html) | 点云（PointNet、PointNet++）低时间步转换 | 原文第 4.1 节说转换中用 MaxPool 行不通，改成 AvgPool 重训源网络，ScanObjectNN 上源网络只剩 69.22% |
| 2023 | [COS，ICLR 2023](https://arxiv.org/abs/2302.10685) | 在 QCFS 基础上消除相位误差 | 每张图先跑 ρ 步再重置，标称 T=2 实际耗 6 步 |
| 2022 | [QCFS，ICLR 2022](https://arxiv.org/abs/2303.04347) | 用量化激活重训源网络，T=4 级别 | 要重训，而且训练前把 MaxPool 全换成 AvgPool |
| 2022 | 侧抑制池化（IJCAI 2022）、Loihi 脉冲 max 池化（IJCNN 2022） | 脉冲域取 max 的电路 | 只适用于非负、率编码，要 T=16～120 |
| 2021 | SNN Calibration（ICML 2021）、Deng & Gu（ICLR 2021） | 逐层校准、误差分解 | 含 MaxPool 的网络都先改成 AvgPool |
| 2017–2020 | Rueckauer 等、Sengupta 等、Han 等 | 减法复位、BN 折叠、阈值平衡 | T=300～4096 |
| 2015 | Cao 等、Diehl 等 | 发放率对应 ReLU | 不许有偏置，只用平均池化 |

**这条线给本方向的启示（判断）**：每一代方法遇到 max 都选择绕开，要么换成平均池化，要么退回浮点，要么改变层序。max 是转换的老难题；ViG 把它和有符号差值、动态邻域叠在了一起。

## 时间线二：脉冲图神经网络

这条线绝大多数是从头设计并训练脉冲图网络。图与点云上的转换先例只有四篇：One-Spike SNN、PMSM、Lan 等、Adaptive Calibration（后两篇在时间线一）。另有 P2SResLNet 报告的 KPConv-SNN 朴素转换对照。每次都停在同一个门槛前：固定图，或者把 max 改掉。细节见 `02-spiking-gnn.md`。

| 年份 | 工作 | 做了什么 | 与本方向的关系 |
| --- | --- | --- | --- |
| 2026 | AMP2（AAAI 2026）、DeNA-SGN（arXiv 2611.14775） | 点云 T=1 直接训练；节点分类中训练期用硬阈值再零失配编译 | 直接训练，可作精度上限参照 |
| 2025 | PMSM（arXiv 2508.14520） | 3 层触觉图 GCN 在 T=1 无损转换 | 要用极性量化激活重训源网络 |
| 2025 | NI-SGCN（AAAI 2025） | 唯一脉冲化 EdgeConv 的工作（点云去噪） | 直接训练，且消融显示二值脉冲下 max 聚合丢细节，被迫改成 mean |
| 2025 | SGNNBench（NeurIPS 2025 D&B） | 9 种直接训练的脉冲图网络、18 个数据集统一评测 | 评测对象都是直接训练的 |
| 2026 | MK-SGN（Neurocomputing 2026；arXiv 2024） | 骨架动作识别 | 直接训练，用 CTR-GCN 做蒸馏教师 |
| 2025 | Signal-SGN（ACM MM 2025） | 骨架动作识别 | 直接训练 |
| 2025 | [Spiking Point Transformer（AAAI 2025）](https://arxiv.org/abs/2502.15811)、E-3DSNN、Spiking Point Mamba | 点云直接训练 | 同上 |
| 2024 | P2SResLNet（AAAI 2024） | 点云直接训练 | 文中的 KPConv-SNN 朴素转换对照在 T=40 时 ScanObjectNN 只有 43.9%：几何卷积直接转换会失效的旁证 |
| 2024 | [Spiking PointCNN（Electronics 2024）](https://mdpi.com/2079-9292/13/18/3626) | 点云 | 标题叫“converted”，实为替代梯度从头训练；邻居按三维坐标固定（Q4） |
| 2024 | [SpikeGCL（ICLR 2024）](https://github.com/EdisonLeeeee/SpikeGCL)、[Dy-SIGN（AAAI 2024）](https://mlanthology.org/aaai/2024/yin2024aaai-dynamic)、[MSG（NeurIPS 2024）](https://arxiv.org/abs/2410.17941) | 节点表示、动态图 | 非视觉，直接训练 |
| 2023 | [Spiking PointNet（NeurIPS 2023）](https://arxiv.org/abs/2310.06232)、[SpikeNet（AAAI 2023）](https://arxiv.org/abs/2208.10364) | 点云、时序图 | 直接训练 |
| 2022 | [SpikingGCN（IJCAI 2022）](https://arxiv.org/abs/2205.02767) | 端到端脉冲图卷积，含 MNIST 超像素图 | 论文明确说不走转换路线，影响了后来的工作 |

## 时间线三：视觉图骨干（转换对象）

这条线提供可以拿来转换的教师。下表按“怎么建图、怎么聚合”分组，正好对应要隔离的难点。细节与许可证见 `03-vision-graph-backbones.md` 的总览表。

| 类别 | 代表 | 建图 | 聚合 | 许可证与权重（事实） |
| --- | --- | --- | --- | --- |
| 每层按特征重算 | [ViG / Pyramid ViG（NeurIPS 2022）](https://arxiv.org/abs/2206.00272) | 归一化特征上的扩张 kNN；各向同性 ViG 的 k 从 9 增到 18，Pyramid ViG 恒为 9，并加二维相对位置偏置（Q6） | 邻居减自身后逐通道取 max，再接 GELU | Apache-2.0，有权重 |
| 每层按特征重算 | DGCNN（ACM TOG 2019） | 特征 kNN，k=20 | EdgeConv 取 max | AnTao97 复现仓库为 MIT，附权重 |
| 半动态 | [GreedyViG（CVPR 2024）](https://arxiv.org/abs/2405.06849) | 轴向候选上按距离筛选 | max | 仅限非商业研究 |
| 固定图、有 max | MobileViG（CVPRW 2023） | 固定轴向平移图，只在最后一个阶段用 | 自身减邻居后与 0 取大 | Apache-2.0 |
| 固定图、无 max | MobileViGv2（CVPRW 2024）、ST-GCN（AAAI 2018） | 固定五点十字图（第 2～4 阶段）；固定骨架图 | 相对差拼接后线性映射；按分区加权求和 | Apache-2.0；BSD-2-Clause |
| 动态骨架图 | [CTR-GCN（ICCV 2021）](https://arxiv.org/abs/2107.12213) | 按样本用 Tanh 精炼的逐通道拓扑 | 加权求和；多尺度时间卷积里有 3×1 MaxPool | CC BY-NC 4.0 |
| 动态骨架图 | HD-GCN（ICCV 2023） | 层次树固定分支 + 每层按特征重算的欧氏 kNN（S-EdgeConv） | EdgeConv、Sigmoid 层次门控、MaxPool | MIT，有权重 |
| 固定几何邻域 | PointNet++、PointNeXt | 三维坐标球查询 | 邻域 MaxPool | MIT |
| 事件相机 | [AEGNN（CVPR 2022）](https://arxiv.org/abs/2203.17149)、[DAGr（Nature 2024）](https://doi.org/10.1038/s41586-024-07409-w) | 时空邻域 | SplineConv 求和；max 池化只在体素下采样层 | AEGNN 为 MIT（无公开权重）；DAGr 为 GPL-3.0 |

**判断**：这张表让难点可以成对隔离：

- ViG 对 MobileViG，只差“动态拓扑”；
- MobileViG 对 MobileViGv2，只差“有无 max”；
- DGCNN 对 PointNet++，只差“按特征还是按坐标选邻居”。

两两之间不完全是只差一处（网络结构、数据也不同），这一点写论文时要说明。

## 时间线四：事件驱动与增量推理

这条线提供“只算变化部分”的现成做法，也是 v1 误判最多的一条。细节见 `04-event-driven-inference.md`。

| 支线 | 工作 | 做法 | 是否近似 |
| --- | --- | --- | --- |
| 思想源头 | [Sigma-Delta（ICLR 2017）](https://arxiv.org/abs/1611.02024)、Delta 网络（ICML 2017） | 层间只传变化量，可套在预训练网络上 | Delta 网络用阈值 |
| 视频 CNN / ViT | CBinfer、Skip-Conv、[DeltaCNN（CVPR 2022）](https://arxiv.org/abs/2203.03996)、EvNets（ECCV 2022）、Eventful Transformers（ICCV 2023） | 逐层阈值 + 截断误差缓冲或累积状态；多数不需重训（Skip-Conv 的门要训练） | 是；但没有图 |
| 事件相机图 | AEGNN、DAGr、EvGNN（IEEE TCASAI 2025） | 只更新 k 跳子图；有向图加 max 池化截断传播 | 否，精确 |
| 大图系统 | [InkStream](https://arxiv.org/abs/2309.11071)、Ripple / [RIPPLE++](https://arxiv.org/abs/2601.12347)、NeutronRT | 精确增量；InkStream 发现 max/min 聚合下理论受影响的节点里真正变化的很少 | 否，精确 |
| 大图近似 | InstantGNN（KDD 2022）、Reforge（IPDPS 2026） | 线性传播里的残差阈值；按预算选择性重算 | 是；但不是多层非线性消息传递 |
| 骨架流式 | CoST-GCN（Pattern Recognition 2023） | ST-GCN 改成逐帧连续推理，复用时间维缓存 | 是：去掉时间卷积补零，直接搬权重在 NTU-60 X-View 掉 0.3 个点；不是脉冲网络 |

**判断**：视频那一支有阈值没有图，图那一支有图没有阈值。InkStream、DAGr 的结果提示 max 聚合本身就会大幅抑制扩散，这对 ViG、DGCNN 是有利信号，但还没有人在这类模型上测过。

## 时间线五：能耗与硬件

这一条是 v2 新增的，因为它决定了“省电”能不能写进论文。细节见 `05-energy-and-hardware.md`。

| 工作 | 结论（事实） | 对本方向的含义（判断） |
| --- | --- | --- |
| Horowitz（ISSCC 2014，Fig. 1.1.9） | 常用的 0.9 pJ / 4.6 pJ 来自 45nm 32 位浮点；同表 INT8 乘加只有 0.23 pJ，读 SRAM 要 10～100 pJ | 只拿浮点算术比，会系统性高估脉冲网络的优势 |
| Davidson & Furber（2021）、Lemaire 等（2022）、Dampfhoffer 等（2023）、Ottati 等（2023） | 计入访存和硬件开销后，静态输入下多时间步脉冲网络通常输给 INT8 加速器 | 静态图像图上不宜主打省电 |
| Bhattacharjee 等（ICASSP 2024） | 28nm 数字加速器上，按“运算数 × 时间步 × 稀疏度”公式估算会大幅高估：某模型公式称省电 80 倍，实测只有 4.9 倍（Table II） | 能耗不能只按公式估，至少要用硬件模型 |
| [Yan 等（IEEE TCAD 2026）](https://arxiv.org/abs/2409.08290) | T 步率编码脉冲网络与 $\lceil\log_2(T+1)\rceil$ 位量化网络表达能力等价；在 22nm、4 位权重、扇入 4096、量化网络激活零值比例 0.8 的条件下，T=5 时发放率要低于约 5.7% 才划算（Fig. 5） | 图上照此做成对比较，是 M4 的骨架 |
| TopGQ（DAC 2026）；EvGNN（IEEE TCASAI 2025） | 固定图上的免训练量化：Reddit 上 GCN 的 INT4 为 93.05%，朴素 INT4 只有 3.79%（Table 6）。EvGNN 对含 max 聚合的 PointNetConv 做 INT8 训练后量化，只掉 0.1 个点 | 量化对手很强；动态图上的强基线待找 |
| Loihi 2、SENECA、SpiNNaker 2 | 原生支持分级脉冲；SENECA 的单核 RTL 仿真显示，16 位分级脉冲改成二值只省约 6.1% 的电 | 多阈值差分脉冲在硬件上站得住，不必为纯二值把 T 拉长 |
| ETHEREAL（arXiv 2608.17787）、EvGNN | 事件图芯片与 FPGA：25.6 µs/事件（ETHEREAL），跑 4/8 位量化图网络 | 有硬件需求，但还没有免训练差分脉冲的方案 |

## 难点—解法树

| 难点 | 现有解法 | 来自 | 在视觉图上的空白（判断） |
| --- | --- | --- | --- |
| 低时间步下误差大 | 量化激活重训、逐层校准、差分编码加多阈值 | QCFS、SNN Calibration、DCGS | 小：DCGS 可用，但要自己补图算子 |
| 负值 | 正负对称阈值、极性多脉冲 | DCGS、PMSM | 小（单独看） |
| 注意力、门控等非线性 | 浮点补偿，或长时间步纯脉冲逼近 | SpikeZIP-TF、ECMT、DCGS、STA、MBE | 中：可变邻域 Softmax、边门控无方案 |
| 动态拓扑：逐层按特征选邻居 | 无 | — | 大。可借的分析工具：任意节点误差不超过 ε 时，第 k 与第 k+1 近邻的距离间隔大于 4ε 就不会翻转（Q9；推导见 Notion 第 10 章）；近似检索的经验：沿原方向的幅值误差更伤排序（ScaNN），查询侧约 4 位就够、1 位骤降（RaBitQ）；邻域稳定度指标 point-NSM 可预判哪层易翻转（Vecchiato & Bruch 2026） |
| 有符号差值上的 max 聚合 | 池化场景：换平均池化、侧抑制电路、层序交换 | QCFS、LIPooling、Bu 等 | 中到大：前提都不满足。可借的是两条思路：对前缀累积的连续值用比较器取最大（Bu 等），以及“选胜者与取数值分开”来消除 max 的系统性高估（k 个独立 U[−ε,ε] 误差取 max，期望高估 $\frac{k-1}{k+1}\varepsilon$，k=9 时 0.8ε；Q10） |
| 流式输入的时间冗余 | 视频上逐层阈值 + 缓冲；图上精确增量 | DeltaCNN、EvNets、InkStream、DAGr | 中：两者没结合过；阈值还会扰动 kNN 和 max 胜者 |
| 能耗比较是否公平 | 与等价量化网络成对比较 | Yan 等、Ottati 等 | 中：图上未见；要计入建图、比较器、不规则访存 |
| 硬件上的真实收益 | 事件图芯片；分级脉冲类脑芯片 | ETHEREAL、EvGNN；Loihi 2、SENECA | 中：事件图芯片跑的是量化图网络，不是脉冲网络；类脑芯片支持分级脉冲，但检索范围内未见视觉图转换后的部署 |

## 按四种情况判断选题

判据来自 [pengsida/learning_research](https://github.com/pengsida/learning_research)：

- 前两种情况（问题已有成熟解法）应换题；
- 第三种适合新手；
- 第四种适合高手；
- 让大家在新场景上看到新结论，本身也算贡献。

这些判据是 Claude 在 2026-11-16 读该仓库时的理解，没有逐句复核。

| 问题 | 属于哪种情况 | 理由 | 对应候选论文 |
| --- | --- | --- | --- |
| 固定图、线性聚合的低时间步转换 | 第二种：换题 | 图上已有先例（One-Spike SNN、PMSM），CNN、Transformer 上解法更多 | 只作组件 |
| 门控、可变邻域注意力的完全事件化 | 第三种 | Transformer 方案仍靠浮点补偿或长时间步，图上结构不同 | 不优先，放到后面 |
| 动态拓扑 + 有符号 max 的转换 | 第三或第四种 | 选邻居和有符号 max 都没有解法；有可借的分析工具（4ε 判据、max 高估偏置、比较器取最大） | **论文一的核心** |
| 流式视觉图上的近似差分推理 | 第三种 | 视频侧有阈值做法，图侧有精确增量，两者没结合；新问题是阈值对邻居选择和 max 胜者的影响 | 论文二 |
| 图网络的公平能耗对照 | 第三种 | 分析框架已有（Yan 等），图上未见；结论可能是“静态图不省电，流式图省电” | 论文三，或并入论文二 |
| 现有转换方法在各类视觉图模型上哪里失效 | 发现问题本身 | 文献侧有旁证：Lan 等、Adaptive Calibration、NI-SGCN 都因 max 改了源网络，说明失效真实存在；但视觉图上没人系统测过 | 论文一的前半部分，最先做 |

## 论文路线（判断）

**论文一：先诊断，再修。**

- **诊断**：用下面的“失效普查”测出 ViG、DGCNN 转换后到底坏在哪里：
  - 选错邻居；
  - max 胜者翻转；
  - max 的系统性高估；
  - 还是普通的数值误差。
- **修**：针对诊断结果，在神经元前用比较器对累积值做选择，把“选谁”和“取多少”分开（暂称“结构先于数值”）。
- **为什么这样排**：诊断部分成本低，单独也有发表价值（新结论）；修的部分是赌注。

**论文二：流式视觉图上的阈值化差分推理。**

- **内容**：骨架序列、点云流，用逐层阈值加截断缓冲，研究阈值、扩散与邻居翻转三者的关系。
- **基线**：CoST-GCN、DeltaCNN 式的做法。

**论文三：图网络上的脉冲与量化成对能耗对照。**

- **内容**：照 Yan 等的框架，计入建图、比较器与访存；静态图与流式图分开下结论。
- **安排**：可以独立成篇，也可以作为论文二的能耗部分。

论文一的结果决定论文二是否值得做（见下面的判据 H1、H2），所以顺序不要颠倒。

## 失效普查实验协议（v2）

普查只回答一个问题：现成的免训练转换方法用到各类视觉图模型上，哪里会坏、为什么坏。

- 所有教师用公开预训练权重，不训练。
- 下面的阈值是提议，开跑前由团队确认并写死。

### 教师

| 教师 | 数据 | 拓扑 | 聚合 | 在普查里的作用 |
| --- | --- | --- | --- | --- |
| GCN（Benchmarking GNNs） | CIFAR10 超像素 | 固定 | 线性求和 | 锚点：已知应能保真（对照 One-Spike SNN） |
| GatedGCN（现有） | CIFAR10 超像素 | 固定 | sigmoid 门控求和 | 门控非线性的单独影响 |
| MobileViGv2 | ImageNet | 固定 | 相对差拼接，线性 | 对照：无 max、无动态拓扑 |
| MobileViG | ImageNet | 固定 | 有符号 max | 对照：有 max、无动态拓扑。只有最后一个阶段用图，max 占比小 |
| ViG-Ti | ImageNet | 逐层 kNN | 有符号 max | 动态拓扑的主要考察对象 |
| PointNet++（原版 max） | ModelNet40 | 坐标固定 | MaxPool | 直接对比 Lan 等：他们只转了改成 AvgPool 的版本 |
| DGCNN | ModelNet40 | 逐层 kNN | 有符号 max | 动态拓扑在点云上是否重现 |
| ST-GCN | NTU RGB+D 60 | 固定 | 求和 | 流式输入的时间冗余；CoST-GCN 作流式基线 |

### 转换方法

- DCGS 的差分多阈值单元。图算子（kNN、gather、有符号 max）要自己实现；重叠 MaxPool 在官方代码里退回浮点，要记录这一点。仓库没有许可证：用于研究前先联系作者，或按论文公式自行实现。
- 率编码的免训练基线（阈值平衡 + 减法复位）。
- Bu 等的免训练流程，用在满足层序交换条件的位置。
- 非脉冲对照：同比特均匀量化；固定图教师加 TopGQ。动态图教师的强量化基线待查。
- QCFS 等要重训源网络的方法不在普查范围内。

### 测什么

- **精度差距**：T 取 2、4、8、16。
- **结构指标**（逐层）：
  - 邻居集合与教师的重合率；
  - max 胜者的一致率；
  - max 输出相对教师的平均偏差（检验 $\frac{k-1}{k+1}\varepsilon$ 型高估）。
- **理论对照**（逐层）：实测特征误差 ε 与教师距离间隔 $\Delta d_k$ 的分布，用“间隔大于 4ε 不翻转”预测翻转率，再和实测比。
- **成本指标**：
  - 每标量累计事件数；
  - 教师激活的非零比例；
  - 比较器次数与浮点补偿次数（单列，不并入加法）。
  - 能耗换算用硬件模型（计入访存），不只按每次运算的能耗相乘。
- **ST-GCN 额外测**：相邻帧各层激活差分的非零比例。

### 定位原因的干预

- **拓扑替换**：邻居用教师算出的，其余用转换后的值。精度回升多少，就有多少差距来自选错邻居。
- **胜者替换**：max 聚合的胜者用教师的，数值仍用转换后的。
- **数值替换**：胜者用转换后的，数值用教师的。和胜者替换对照，分开“选错”与“取值偏”。

### 数据规则

- 校准和选点只用训练集里固定种子划出的子集。
- 测试集（ImageNet 按惯例用验证集）在配置冻结后，每个设置只跑一次。
- 每次运行记录提交号、配置和随机种子；结果放进实验仓库 ZtL-sysu/gnn2snn，方便复查（v1 的 M0 结论正是因为没有可复查的数据而被判“无法核实”）。

### 判据（提议值）

| 假设 | 成立的条件 | 成立则 | 不成立则 |
| --- | --- | --- | --- |
| H1 动态拓扑会导致失效 | T=4 时 ViG-Ti 的精度差距比 MobileViG 大 1 个百分点以上，且拓扑替换能挽回一半以上 | 做论文一的“修”的部分 | 结构决策天然稳健：论文一改成解释性分析（为什么不坏），或换题 |
| H1b 有符号 max 本身会导致失效 | MobileViG 的差距比 MobileViGv2 大 1 个百分点以上，且胜者替换或数值替换能挽回一半以上 | max 部分并入论文一 | max 不是主因 |
| H2 流式输入有可用的时间冗余 | ST-GCN 帧间差分的非零比例低于逐帧激活非零比例的一半 | 做论文二 | 流式方向暂缓 |
| H3 静态输入下事件驱动难以胜过量化 | 等精度下每标量累计事件数高于盈亏线 | 论文三有明确结论 | 同样可写，结论相反 |
| H4 4ε 判据能预测翻转 | 预测翻转率与实测的秩相关在 0.7 以上 | 理论可作为论文一的分析工具 | 判据太松，改用实测间隔分布 |

### 产出

- 一张“教师 × 方法 × T”的精度与成本总表。
- 每个教师的逐层结构指标和理论对照图。
- 一份失效案例清单，每条写明现象、干预实验定位到的原因、属于四种情况的哪一种。

工作量粗估为一个人三到五周，单张高显存显卡足够。比 v1 估的两到三周多，原因是：

- DCGS 代码没有图算子，要自己实现 kNN、gather 和有符号 max 的脉冲版本；
- 多了三个教师和一组干预实验。

这是估计。

## 未核实事项与下一步

**未知 / 未核实：**

- 所有“未见”都是有限检索的结论：检索记录见 `literature/search-log.md`（截至 2026-11-16），外加 Claude 2026-11-21 的三组补搜。不是穷尽。
- 本项目自己的 GatedGCN 低时间步保真结果，仓库里没有可复查的数据。
- 动态 kNN 图上有没有强的免训练量化基线（TopGQ 只针对固定图）。
- DCGS 代码能否用于研究发表（没有许可证），要问作者。
- ETHEREAL 的会议归属。
- AEGNN 的计算量数字，两个版本冲突，引用时注明版本。
- v1 第二轮检索里关于 MSG 相关工作一节的转述没有逐句核对，v2 已不再引用。
- `literature/audit-of-claude-v1.md` 第 24 行把 Yan 等的评测模型写成“CNN、ViT、GPT-2”，原文实为 VGG、ResNet、RepVGG、BERT（GLUE）、Spiking Llama-2（Gemini 在 PR #6 核查时指出）。该文件不归 Claude 改，在此登记。

**下一步：**

- [ ] 团队确认上面的判据阈值，并写进实验仓库。
- [ ] 联系 DCGS 作者问代码许可；同时评估按论文公式自行实现图算子的工作量。
- [ ] 查动态图（或 ViT 类）上的免训练量化基线，补进对照。
- [ ] 先跑四个最便宜的教师：GCN 超像素锚点、MobileViGv2、MobileViG、ViG-Ti，验证 H1、H1b。
- [ ] 把 GatedGCN 已有实验的配置和结果整理进 ZtL-sysu/gnn2snn，让 M0 可复查。
