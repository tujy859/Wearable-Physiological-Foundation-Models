# 智能手表与腕戴生理基础模型深度解析

![可穿戴与生理基础模型的输入、表征与应用](../../assets/taxonomy_overview.png)

腕戴设备（智能手表、智能手环）已成为普及度最高的消费级生理监测终端。本专题深入解构针对光电容积脉搏波（PPG）、三轴加速度计（ACC/IMU）及微弱体表心电（ECG）研发的专用时序基础模型，梳理其对抗运动伪影、多速率对齐、跨模态生成以及端侧轻量化部署的底层技术演进。

部分跨信号域的通用生理编码器也收录在本专题，例如同时覆盖 PPG、ECG、EEG 与 EMG 的 [LingSante-Pulse](#lingsante-pulse)。这类小节重点分析腕戴可用的输入条件和 PPG、ECG 评测，其他信号域的结果只作简述，睡眠等相关专题以摘要链接回主小节。

## 目录

- [PPG 深度学习范围综述](#ppg-深度学习范围综述)
- [无袖带血压估计](#无袖带血压估计)
  - [从 PPG 到血压](#从-ppg-到血压)
  - [袖带校准](#袖带校准)
  - [PulseDB 跨人评测](#pulsedb-跨人评测)
  - [临床验证](#临床验证)
- [1. 腕戴生理时序的独特性与核心技术挑战](#1-腕戴生理时序的独特性与核心技术挑战)
- [2. 经典多模态与波形形态基础模型](#2-经典多模态与波形形态基础模型)
  - [SensorFM](#sensorfm)
  - [PaPaGei](#papagei)
  - [Pulse-PPG](#pulse-ppg)
  - [xMAE](#xmae)
  - [HiMAE](#himae)
  - [UniCardio](#unicardio)
  - [PPGFlowECG](#ppgflowecg)
  - [AnyPPG](#anyppg)
  - [LingSante-Pulse](#lingsante-pulse)
  - [SigmaPPG](#sigmappg)
- [3. 端侧轻量化、生物年龄与大一统评测基准](#3-端侧轻量化生物年龄与大一统评测基准)
  - [PPG-Distill](#ppg-distill)
  - [PpgAge](#ppgage)
  - [开源脉搏基础模型生物年龄横评](#开源脉搏基础模型生物年龄横评)
  - [PPG-Bench](#ppg-bench)
- [4. 空间运动与跨专题基模索引](#4-空间运动与跨专题基模索引)
  - [NormWear](#normwear)
  - [LIMU-BERT](#limu-bert)
  - [Mantis](#mantis)
  - [SleepFM](#sleepfm)
- [5. 大规模开源生态与时序语言多模态基座](#5-大规模开源生态与时序语言多模态基座)
  - [OpenMHC](#openmhc)
  - [PPG-LM](#ppg-lm)
  - [SensorLM](#sensorlm)
- [临床筛查应用](#临床筛查应用)
  - [AI-PPG-ACC-HTN](#ai-ppg-acc-htn)
- [6. 核心基础模型横向对比矩阵](#6-核心基础模型横向对比矩阵)
- [7. 对自建手表大模型 (Watch-LSM) 的工程架构启示](#7-对自建手表大模型-watch-lsm-的工程架构启示)
- [8. 核心文献与资源汇总](#8-核心文献与资源汇总)

---

## PPG 深度学习范围综述

北京大学 / HeartVoice Medical Technology · Health Data Science 2026，6:0474 · [论文](https://doi.org/10.34133/hds.0474) · [全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC13724833/) · [作者文献清单](https://github.com/Ngk03/DL_PPG_Review)

![PPG 深度学习的任务、模型与数据版图](../figures/ppg-dl-scoping-review/overview.png)

图源：Nie et al., *A Scoping Review of Deep Learning Methods for Photoplethysmography Data*，Fig. 1（[arXiv:2401.12783v3](https://arxiv.org/abs/2401.12783v3)），直接裁剪原论文。

范围综述（scoping review）通过系统检索与分类描述研究覆盖面、方法特点和证据空白。这篇综述纳入 2017 年 1 月至 2025 年 12 月发表的 **460 篇接触式 PPG 深度学习研究**，按任务、模型与数据三个视角组织。检索覆盖 Google Scholar、PubMed 和 Dimensions；研究对象包括临床监护与腕戴设备，不包含非接触式视频 rPPG。[论文 Methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC13724833/)

| 视角 | 主要内容 | 阅读用途 |
| :--- | :--- | :--- |
| 任务 | 11 类任务，包含血压、心血管监测、睡眠、心理健康、呼吸、血糖、信号处理、身份识别、ECG 重建、活动识别及其他应用 | 按目标任务定位研究；一篇论文可归入多个类别 |
| 模型 | CNN、循环网络、Transformer、自编码器、生成模型，以及自监督与基础模型路线 | 比较输入表示、训练目标和迁移方式，而非按架构名称排名 |
| 数据 | 临床指端、腕戴与睡眠等采集场景；数据规模、设备、预处理及质量筛选差异 | 识别训练与实际佩戴条件之间的分布差异 |

综述讨论了 [PaPaGei](#papagei)、[Pulse-PPG](#pulse-ppg)、[AnyPPG](#anyppg) 等预训练工作，并强调真实环境数据、跨人群泛化和预处理透明度。其范围比[心电与脉搏开源基础模型综述](ecg_models.md#1-领域综述导读心电与脉搏波开源基础模型及数据集全景)更广，包含大量单任务模型；文献覆盖数不代表基础模型数量。文中未在共同数据划分下重跑各模型，性能比较仍需回到原始研究的队列与协议。

**评注**

该综述适合作为 PPG 任务导航和数据选型入口。信号质量筛选尤其值得与下游结果一起阅读：过滤规则可能改变病理波形的保留比例，临床指端数据上的结果也需要腕戴场景验证。作者 GitHub 提供按任务整理的文献清单；其用途是检索和阅读，不是模型训练实现。统计检索截止 2025 年，讨论部分另引用了后续工作。

---

## 无袖带血压估计

Min、An、Lee 等，*Wearable blood pressure sensors for cardiovascular monitoring and machine learning algorithms for blood pressure estimation*。KAIST / 西北大学 / 加州大学圣迭戈分校等 · Nature Reviews Cardiology 2025，22:629–648。 [综述](https://doi.org/10.1038/s41569-025-01127-0) · [全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC13200057/)

综述涵盖机械电传感、光学、超声和心电四类采集原理，并梳理脉搏波分析、脉搏波速度和动脉壁动力学三条估压路线。它汇集了不同设备和模型的研究，性能数据来自各原始研究的队列与协议。本节聚焦腕戴光电容积脉搏波（photoplethysmography，PPG），并结合后续基准讨论跨人泛化。

### 从 PPG 到血压

- **脉搏波分析（pulse wave analysis，PWA）**：从单点 PPG 提取上升时间、峰值和斜率等特征，用线性回归、支持向量回归或随机森林估计收缩压（SBP）与舒张压（DBP）。PPG 反映局部搏动性血容量变化，血管张力、局部灌注和传感器的接触压力也会改变波形。
- **基于传播时间的估计**：同步 ECG 与外周 PPG 可以估计脉搏到达时间（pulse arrival time，PAT）。从 ECG R 峰计时的 PAT 包含射血前期与脉搏传导时间（pulse transit time，PTT）。PTT 可由两个动脉位置的脉搏测得，再结合路径长度估算脉搏波速度。射血前期本身也会变化，因此以 PAT 代替 PTT 会引入额外变异。 [PAT 原始研究](https://doi.org/10.1152/japplphysiol.00980.2011)
- **深度学习**：综述图 4 用 LSTM 与时频 CNN 展示直接回归血压数值的路线，用 KD-Informer、U-Net 和 CycleGAN 展示从 PPG 重建动脉血压波形（arterial blood pressure，ABP）的路线。从重建波形可进一步计算 SBP、DBP 和平均动脉压（MAP）。评估时应同时看波形形态和以 mmHg 表示的压力误差。 [综述图 4](https://pmc.ncbi.nlm.nih.gov/articles/PMC13200057/) · [U-Net 原始研究](https://doi.org/10.3390/s21051867)

![一维 U-Net 将指尖 PPG 映射为动脉血压波形](../figures/cuffless-bp-review/unet-architecture.png)

图源为 Athaya 与 Choi 的指尖 PPG 波形重建研究图 8，Min 等在综述图 4d 中改编了这张图。 [原论文](https://doi.org/10.3390/s21051867) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 袖带校准

无袖带设备可以在采集期间连续输出估计值，部分设备仍需用参考袖带读数拟合个体映射，并按设备规定复校。Min 等在综述图 5 引用的压电腕戴原型先用三次袖带读数标定线性回归，随后在 35 人、175 对读数上报告相对袖带的平均偏差 ± 标准差，SBP 为 −0.89 ± 6.19 mmHg，DBP 为 −0.32 ± 5.28 mmHg。该原型用机械脉搏波估压，结果对应这套校准协议。 [压电腕戴原型](https://doi.org/10.1002/adma.202301627)

评测需要记录允许使用的参考读数数量、校准与测试的时间间隔，以及测试时的体位和活动。用最近一次袖带读数或仅用校准值与时间等变量构建基线，可以检验波形对后续变化的额外贡献。Aurora-BP 研究中，实验室听诊参考下，光学模型和不使用波形的静态基线的 SBP 误差标准差分别为 10.0 和 10.2 mmHg。 [Aurora-BP，表 V](https://doi.org/10.1109/JBHI.2022.3153259)

### PulseDB 跨人评测

[**PulseDB**](../datasets/wearable_datasets.md#pulsedb) 来自 MIMIC-III 重症监护数据与 VitalDB 围术期数据，含 5,361 人的约 524.5 万段 10 秒记录，包含指尖 PPG、ECG 与有创 ABP。Moulaeifard 等比较五种深度网络，下表为其正式发表版本报告的单 PPG 模型 XResNet1d101 的平均绝对误差（mean absolute error，MAE）。 [PulseDB 论文](https://doi.org/10.3389/fdgth.2022.1090854) · [独立基准](https://doi.org/10.1088/3049-477X/ae01a8)

| 评测协议 | SBP MAE（mmHg） | DBP MAE（mmHg） |
| :--- | ---: | ---: |
| PulseDB `Calib`（同人跨片段） | 9.0 | 5.8 |
| PulseDB `CalibFree`（受试者独立） | 13.9 | 8.5 |
| 外部数据集（无个体校准） | 10.0–18.6 | 5.9–10.3 |

`Calib` 允许模型训练时接触测试受试者的其他片段。`CalibFree` 的训练和测试受试者完全独立。两组结果的差值包含跨人泛化的影响。估计少量袖带读数带来的收益，需要先留出新受试者，再从其记录中划出专用于校准的参考读数，使用之后独立采集的数据测试。按人划分应先于切窗，预处理参数也应只用训练集拟合。 [基准评测协议](https://pmc.ncbi.nlm.nih.gov/articles/PMC12435175/#sec3) · [数据泄漏实验](https://doi.org/10.1038/s41598-024-68862-1)

### 临床验证

PulseDB 的指尖 PPG 和有创参考适合离线评测。日常腕戴还涉及佩戴松紧、运动伪影、腕部相对心脏的高度、睡眠与长期校准漂移。腕戴研究应同时报告 SBP/DBP 偏差及误差分布、个体内血压变化的跟踪误差，以及剔除低质量片段后的有效读数覆盖率。高血压概率筛查的证据可参见 [AI-PPG-ACC-HTN](#ai-ppg-acc-htn)，该研究使用多日佩戴数据估计个体状态。

欧洲高血压学会（ESH）针对间歇式无袖带设备提出六类验证，覆盖静息绝对值、设备位置、治疗引起的血压下降、清醒与睡眠变化、运动引起的血压上升和复校前稳定性。连续自动测量设备另有 ISO 81060-3 的临床验证要求。2025 年 AHA/ACC 指南建议在精度和可靠性得到充分验证之前，避免将无袖带设备用于诊断或管理高血压。 [ESH 验证建议](https://doi.org/10.1097/HJH.0000000000003483) · [ISO 81060-3](https://www.iso.org/standard/71161.html) · [AHA/ACC 指南](https://doi.org/10.1161/CIR.0000000000001356)

---

## 1. 腕戴生理时序的独特性与核心技术挑战

与抽象的通用单变量时序（如金融气象）不同，智能手表采集的生理流具备强物理与生物先验：

1. **异构采样率与多模态物理对齐 (Multi-Rate Heterogeneity)**：
   - **PPG (光电脉搏)**：常见采样率 25 Hz、50 Hz、64 Hz 或 100 Hz，波形由微血管收缩期充血与舒张期弹性回缩构成，包含收缩峰（Systolic Peak）、重搏切迹（Dicrotic Notch）及舒张峰（Diastolic Peak）；
   - **ACC (三轴加速度计)**：常见采样率 25 Hz 或 50 Hz，记录人体在空间三维的正交加速度矢量 $(a_x, a_y, a_z)$；
   - **ECG (偶发心电)**：250～1000 Hz，用户主动按压表冠或电极时触发；
   - **低频慢速指标**：皮肤温度（Skin Temp, 0.1 Hz）、皮电反应（EDA, 4 Hz）、气压高度计（1 Hz）。
2. **严重的运动伪影与频域碰撞 (Spectral Collision)**：
   - 手臂摆动、跑步落足引起的微小形变与静脉血液惯性流动，使光学传感器接收到的漫反射光被剧烈调制；
   - **致命碰撞**：日常跑步步频谐波（1.0～3.5 Hz，即 60～210 SPM）与人体运动心率主频（1.2～3.2 Hz，即 70～190 BPM）完全重叠。传统经验带通滤波或峰值拾取（Peak-Picking）极易把步频误当心率，导致误差超过 50 BPM。
3. **极度受限的端侧计算资源**：
   - 智能手表电池通常仅 200～500 mAh，运行在 ARM Cortex-M 或低功耗 Cortex-A 核心上，要求模型参数小（<5M）、推理延迟低（<5 ms）且满足整型定点量化。

---

## 2. 经典多模态与波形形态基础模型

### SensorFM

Google Research 及合作团队 · arXiv 2026 · [论文](https://arxiv.org/abs/2605.22759) · [系列专题](longitudinal_wearable_models.md#sensorfm)

![SensorFM 架构与评测流程](../figures/sensorfm/overview.png)

图源为 SensorFM 论文 Fig. 1，arXiv 2605.22759。

SensorFM 使用五类传感器派生的 **34 个分钟级聚合特征**，以 24 小时窗口预训练 ViT-1D MAE。它延续 LSM-2 的 Adaptive and Inherited Masking（AIM），同时处理真实缺失和人工遮挡，重构损失仅计算于原本可观测的遮挡区域。

论文报告 500 万参与者、超过 20 亿多模态数据小时，并另报超过 1 万亿传感器分钟。两项时长的换算口径在原文中未充分解释，不能直接相互换算。模型配置从约 0.139M 到 110.763M 参数，包含编码器与解码器。

在 35 项判别任务中，34 项优于工程特征监督基线。这里的比较对象应保留，不能扩大为所有专用模型。论文还评估少样本迁移、缺失数据填补和健康 Agent 工具调用。[论文第 2 节与方法 M.3](https://arxiv.org/html/2605.22759v3)

LSM-1、LSM-2、SensorFM 与 Apple WBM 的输入粒度、训练规模和结果边界见 [纵向可穿戴与行为基础模型](longitudinal_wearable_models.md)。

---

### PaPaGei

Nokia Bell Labs / 剑桥大学 / 达特茅斯学院 · ICLR 2025 · [论文](https://arxiv.org/abs/2410.20542) · [代码](https://github.com/Nokia-Bell-Labs/papagei-foundation-model) · [权重](https://zenodo.org/records/13983110)

![PaPaGei 架构总览](../figures/papagei/overview.png)

图源：PaPaGei 论文 Fig. 1（*PaPaGei: Open Foundation Models for Optical Physiological Signals*, ICLR 2025）

PaPaGei 是面向光学脉搏波（PPG）微观形态研发的经典开源生理基础模型。

#### 1. 核心架构：ResNet1D-MoE

- **输入设定**：10 秒长度的单通道 PPG 信号，统一重采样至 125 Hz（单样本 1,250 点），并经过自适应 Z-score 标准化；
- **网络结构**：
  - 18 个 1D 残差卷积块（ResNet Blocks），基础特征通道 32；
  - 引入 3 个混合专家（Mixture of Experts, MoE）分支，基于瞬态脉搏形态动态路由特征；
  - 全局平均池化输出 **512 维**潜空间表征，参数量仅约 **1.5M**。

#### 2. 形态感知对比学习 (Morphology-Aware Pretraining)

- **破除经典对比学习在生理信号上的缺陷**：
  - 传统 SimCLR / BYOL 若将“同一用户不同时刻”视作正样本，会强制拉近该用户的平静心率波形与剧烈运动波形，从而抹杀血管阻抗、瞬时搏动的微形态特征；
- **形态引导配对采样 (Morphology-Guided Pair Sampling)**：
  - 提取波形收缩期上升斜率、舒张期凹槽深浅等生理先验，构建连续动态对比正负样本对，迫使模型保留心血管动力学特异性。

#### 3. 下游评测

- 整合 10 个公开数据集（VitalDB、MIMIC、CAPNO、WESAD、PPG-DaLiA 等），覆盖 20 项下游任务：
  - 心率回归（HR Regression，MAE 约 1.2～3.5 BPM）；
  - 血压估计（收缩压 / 舒张压 MAE 约 5～8 mmHg）；
  - 血管弹性生理年龄（Vascular Age）；
  - 睡眠呼吸暂停检测（Sleep Apnea，F1 > 0.82）。

---

### Pulse-PPG

孟菲斯大学 / UIUC · UbiComp 2025 · [代码](https://github.com/maxxu05/pulseppg)

![Pulse-PPG 架构总览](../figures/pulse-ppg/overview.png)

图源：Pulse-PPG 论文 Fig. 1（*Pulse-PPG: An Open-Source Field-Trained PPG Foundation Model for Wearable Applications Across Lab and Field Settings*, UbiComp 2025）

Pulse-PPG 聚焦于真实野外非受限生活场景下的手腕脉搏波建模，攻克了临床平躺数据向真实手腕迁移时的领域漂移问题。

#### 1. 解决临床数据到手表的域漂移 (Clinical-to-Field Domain Shift)

- **临床数据的虚假干净**：MIMIC、VitalDB 中患者多处于麻醉或静卧状态，探头紧贴指尖，波形几乎无运动伪影；而在真实手腕上，受试者跑步、洗手、打字时信号信噪比急剧恶化；
- **大规模真实野外语料**：采集 120 名受试者连续 100 天自由生活（Free-living）的真实腕戴数据，有效野外 PPG 数据量达 **2 亿秒（约 5.5 万小时）**。

#### 2. 相对对比学习 (Relative Contrastive Learning, RelCon)

- 放弃离散的 Positive / Negative 二元分类损失；
- 引入连续相似度衰减机制：将**时序物理间隔**与**三轴加速度计测算的受试者瞬时运动量**联合编码为连续权重，构建具备自适应温度调节的连续对比损失：
  $$
  \mathcal{L}_{\text{RelCon}} = - \sum_{i} \log \frac{\sum_{j} w(i, j) \cdot \exp(\text{sim}(z_i, z_j)/\tau)}{\sum_{k} \exp(\text{sim}(z_i, z_k)/\tau)}
  $$
- **架构**：12 层 1D ResNet，采用大卷积核（Kernel Size = 11）以充分覆盖跨心动周期的长程时间依赖。在野外跨域生物年龄与高噪心率追踪中显著胜过仅在临床数据上训练的对比基线。

---

### xMAE

Samsung Research America / UCLA · ICML 2024

![xMAE 跨模态预训练流程](../figures/xmae/overview.png)

图源：xMAE 论文 Fig. 2（ICML 2024）

xMAE 探索了将全天候手腕 PPG 映射为高临床价值心电图（ECG）表征的跨模态虚拟传感（PPG → 虚拟 ECG）方案。

- **临床矛盾**：心电图（ECG）具备极高的心脏电生理诊断价值，但智能手表要求用户另一手长按表圈电极形成回路，无法做到全天候被动连续监测；而背部光学 PPG 可 24 小时被动采集，但信息维度较低、噪声剧烈；
- **训练方案**：
  - 基于 9,400 小时配对同步采集的 ECG-PPG 数据集；
  - 将高精度 ECG 信号大比例掩码（如 75%），以配对的腕部 PPG 为上下文条件，训练 Cross-Modal Transformer 重建被掩码的 ECG 潜表征；
- **落地效果**：推理期无需用户触碰表圈，仅凭日常 PPG 即可连续提取富含心脏电生理（如 QRS 复合波间期、心肌缺血特征）的高阶潜表征。

---

### HiMAE

Samsung Research America / UCLA · ICLR 2026 · [论文](https://arxiv.org/abs/2510.25785) · [代码](https://github.com/Simonlee711/HiMAE)

![HiMAE 分层掩码自编码与多尺度流程](../figures/himae/overview.png)

图源：HiMAE 论文 Fig. 1（*HiMAE: Hierarchical Masked Autoencoders Discover Resolution-Specific Structure in Wearable Time Series*, ICLR 2026）

HiMAE 是专为智能手表 CPU 研发、实现**亚毫秒级（<1 ms）纯腕上端侧实时推理**的分层 1D 卷积掩码自编码器基础模型，提出并严密验证了生理表征学习的“时间分辨率假说”。

#### 1. 核心立论：归纳偏置反思与“时间分辨率假说 (The Resolution Hypothesis)”

1. **反思通用 ViT 在生理时序上的盲目应用**：
   - 计算机视觉与通用时序领域常默认采用 Transformer 骨干，假定“全局自注意力和巨量参数能够解决一切”。然而，腕戴生理信号（PPG、ECG）本质上是由心脏搏动、自主神经系统调节与外周血管舒缩等少数生物物理潜在过程驱动的**低维、强局部性、高节律性**物理时序；
   - 扁平的 ViT / Transformer 强制全局 token 交互，不仅需要动辄上百兆（110M+）参数容易过拟合，更会破坏生理时序固有的局部形态结构与时间层次性，且无法常驻手表端芯片（超出手表内存与功耗门槛）；
2. **分辨率假说（The Resolution Hypothesis）**：
   - **时间分辨率（Receptive Field / Effective Temporal Context）不是一个单纯的模型超参数，而是生理表征学习的基本轴（Fundamental Axis）**；
   - 不同的临床与行为健康指标依赖于完全不同尺度的时序结构：从毫秒级单心拍几何形态，到数秒级多心跳心率变异性（HRV），再到跨周期节律。基础模型应显式解耦并保留多尺度层级表征，而非粗暴折叠为单一全局向量。

#### 2. 核心架构：1D 卷积 U-Net 与物理时间尺度严格映射

- **输入设定**：固定长度 $T = 10\text{ s}$ 的单通道绿光 PPG 信号，采样率 $f_s = 100\text{ Hz}$（单样本序列长度 $L = 1000$ 采样点，每个点严格对应 $10\text{ ms}$）。10 秒窗口是临床心电 / 脉搏诊断的金标准跨度；
- **5 级残差卷积 U-Net 骨干**：
  - 编码器采用 5 级残差块，每级通过 Stride-2 卷积进行时间维度 2 倍下采样，通道维度逐步扩增：$[16, 32, 64, 128, 256]$；
  - 随着层级加深，特征图点数从 $1000 \to 500 \to 250 \to 125 \to 62 \to 31$，有效感受野按指数级扩张；
  - 解码器采用对称的转置卷积逐步上采样，并通过 **Skip Connections** 直接拼接编码器对应的浅层高分辨率特征，最终通过 `tanh` 输出归一化重构信号。
- **层级深度与物理时间尺度的数学映射表**：

| 网⁠络⁠层⁠级 (Stage) | 特⁠征⁠点⁠数 ($L_\ell$) | 感⁠受⁠野⁠点⁠数 ($R_\ell$) | 物⁠理⁠时⁠间⁠跨⁠度 ($R_\ell \times 10\text{ ms}$) | 对⁠应⁠时⁠间⁠尺⁠度 | 生⁠理⁠学⁠物⁠理⁠意⁠义⁠与⁠对⁠应⁠事⁠件 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Enc 1 (浅⁠层)** | 500 点 | $5 \sim 13$ 点 | **$50 \sim 130\text{ ms}$** | **毫秒级 (ms)** | **心拍微观瞬态形态**：收缩期上升支斜率、收缩峰顶点、重搏波切迹 (Dicrotic Notch) |
| **Enc 2 (中⁠浅⁠层)** | 250 点 | $21 \sim 37$ 点 | **$210 \sim 370\text{ ms}$** | **亚秒级 (数百 ms)** | **单次心室射血与充盈期**：局部脉搏波传导与血管顺应性响应 |
| **Enc 3 (中⁠层)** | 125 点 | $53 \sim 85$ 点 | **$530 \sim 850\text{ ms}$** | **约 1 秒级** | **完整单心动周期 (Cardiac Cycle)**：对应正常人单个完整心跳（60～100 BPM） |
| **Enc 4 (中⁠深⁠层)** | 62 点 | $117 \sim 181$ 点 | **$1.17 \sim 1.81\text{ s}$** | **秒级 (多心拍)** | **跨心搏间期交互**：2～3 跳相邻搏动差异、偶发早搏后的代偿间歇 |
| **Enc 5 (深⁠层/瓶⁠颈)** | 31 点 | $245 \sim 373+$ 点 | **$2.45 \sim 3.73\text{ s+}$** | **多秒级宏观** | **宏观血流动力学包络**：呼吸性窦性心律不齐 (RSA)、自主神经低频节律、基线包络漂移 |

#### 3. 自监督预训练目标：高掩码率与混合掩码机制

- **Patch 划分**：划分为无重叠的 Patch，长度 $P = 5$（总计 200 个 Patches）；
- **极高掩码率**：掩码比例 $r = 0.8$（高达 80% 的信号被遮盖）；
- **随机掩码与连续跨度掩码交替 (Hybrid Masking)**：
  - **均匀随机掩码 (Random Masking)**：迫使模型基于周围局部相关性推理丢失点；
  - **连续块掩码 (Contiguous Masking)**：连续遮蔽大块相邻区域，专门逼真模拟智能手表在日常晃动、传感器滑动及汗液干扰下的瞬态丢信号与伪影遮挡；
- **损失函数**：仅在被遮盖区域计算均方误差损失 $\mathcal{L}_{\text{MSE}}$，迫使模型利用多尺度分层先验进行高阶时序推断。

#### 4. 8 万小时工业级数据与三道严苛 SQI 质控防线

- **数据语料**：涵盖 7 款三星智能手表（Galaxy Watch Active 2、Watch 3、Gear S3 等），收集自 **47,644 名**真实用户，总计约 **80,000 小时**的手腕绿光 PPG 时序，覆盖美、韩、巴西、孟加拉国 4 个国家；
- **三道严苛信号质量控制 (SQI) 过滤网**：
  1. **振幅偏度修剪 (Amplitude Skewness Trimming)**：计算 Z-score 幅度绝对值的偏度 $\gamma$。若 $\gamma > 2$（代表存在重尾的剧烈手腕甩动伪影冲击），执行迭代削峰截断，若仍无法正态化则从根本上丢弃；
  2. **自相关周期散度检验 (Autocorrelation Dispersion)**：计算样本自相关函数 $r[k]$ 零交叉点的离散度 $\sigma_{\text{zc}}$。真实的生理搏动具有强准周期性，该机制能精准识别并剔除因表带松脱或脱手引起的无周期杂波；
  3. **形态模板契合度 (Canonical Template Matching)**：经过 0.1～2 Hz 带通滤波后，与标准脉搏波模板比对，计算有效覆盖率 $p$ 与契合度 $a$ 的调和平均数 $H(a, p) = \frac{2ap}{a+p}$，仅保留高一致性生理片段。

#### 5. 核心评测发现：多尺度探针证实“尺度-疾病严格对齐”

HiMAE 在预训练后冻结骨干，通过对 5 个不同层级的隐空间特征分别训练线性分类器（Linear Probes），在 12 项分类任务上系统证实了“分辨率假说”：

1. **心血管急症与血管阻抗偏好“浅层毫秒级 (Enc 1～2)”**：
   - **室性早搏 (PVC Detection)** 与**高血压分类 (Hypertension)** 在第 1～2 层（50～370 ms）达到最高 AUROC；
   - **机理**：早搏由心室异位起搏点触发，表现为心拍内部的单点几何畸形；高血压表现为外周小动脉阻力增高导致反射波提前叠加切迹变形。两类任务本质由**局部波形微形态**主导；
2. **睡眠分期与生化异常偏好“深层多秒级 (Enc 4～5)”**：
   - **4 分类睡眠分期 (DREAMT 黄金 PSG 标注)** 以及 **7 种临床化验血液指标异常 (Tulane 大学数据集)** 均在第 4～5 层（2～4 秒以上）达到最高 AUROC；
   - **机理**：血液检验指标（HbA1c 糖化血红蛋白、血小板、白细胞 WBC、血红蛋白等）以及深浅睡眠并非单拍即时形态，而是通过全身微循环床顺应性改变、交感 / 副交感神经张力调制，体现在**多心拍间的瞬态统计变异与包络波动**上。

#### 6. 智能手表 CPU 真机基准对比 (Samsung Galaxy Watch 8 实测)

研究直接在 **Samsung Galaxy Watch 8（搭载 Exynos W1000 手表 CPU，FP32 未量化）** 上进行了实机全量评测，对比主流穿戴基础模型基准：

| 评⁠测⁠维⁠度 | LSM-Base (1D-ViT) | 1D Swin-Transformer | EfficientNet-B1 | Samsung [**HiMAE**](#himae) (本文) | 优⁠势⁠收⁠益 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **参⁠数⁠量 (Parameters)** | 110.0 M | 110.0 M | 7.8 M | **0.31 M (编码器) / 1.2M (全网)** | **参数量缩减约 355×** |
| **计⁠算⁠复⁠杂⁠度 (FLOPs/10s)** | 15.94 G | 11.90 G | 0.85 G | **0.065 G** | **计算量降低约 246×** |
| **常⁠驻⁠内⁠存 (RAM 占⁠用)** | 441.3 MB | 423.0 MB | 31.2 MB | **3.6 MB** | **内存缩小约 123× (<10 MB 门槛)** |
| **手⁠表 CPU 推⁠理⁠延⁠迟** | 3.93 ms | - | 1.42 ms | **0.99 ms (亚毫秒级)** | **速度提升约 4×** |
| **手⁠表⁠端⁠吞⁠吐⁠量** | 255 samples/s | - | 704 samples/s | **1,200 samples/s** | **每分钟可处理约 2.8 小时信号** |

- **综合性能**：在参数缩小超 300 倍的前提下，HiMAE 在下游 12 项分类任务和多项生成式插补任务上**全面逼平或超越 110M 的 LSM-Base**。

#### 7. 腕部 PPG 血压回归结果

HiMAE 论文在实验室诱发血压变化和日常佩戴数据上比较了多个模型。图 15 的血压回归 MAE 在 **10 mmHg 量级**，图 16 显示微调降低了偏差并收窄一致性界限，但仍有误差超过 20 mmHg 的样本。这个结果对应论文的信号、队列与评测设置。跨人划分、校准和其他设备的验证见[无袖带血压估计](#无袖带血压估计)。 [HiMAE 附录 G.6–G.7](https://arxiv.org/html/2510.25785#A7.SS6)

---

### UniCardio

清华大学 / 北京安贞医院 / 帝国理工学院 · Nature Machine Intelligence 2025/2026 · [论文](https://doi.org/10.1038/s42256-025-01147-y) · [代码](https://github.com/chen-zehua/UniCardio)

![UniCardio 扩散模型架构与训练范式](../figures/unicardio/overview.png)

图源：UniCardio 论文 Fig. 2（*Versatile cardiovascular signal generation with a unified diffusion transformer*, Nature Machine Intelligence 2025/2026）

#### 1. 核心突破：统一生成范式 (Many-to-Any Generative Modeling)

传统穿戴模型将信号处理任务机械割裂：去噪（Denoising）、插补（Imputation）与模态翻译（Translation，如 PPG → ECG）往往需要针对性训练完全独立的特定模型。**UniCardio 提出了首个多模态心血管扩散 Transformer (Diffusion Transformer, DiT) 统一生成基座**：
- 联合建模光电脉搏（PPG）、心电（ECG）与连续动脉血压波（BP）的多模态联合条件分布；
- **全任务统一处理**：在统一的无条件前向加噪与条件反向去噪框架下，同时实现低信噪比滤波去噪、间歇性丢点填补、以及任意“条件模态组 → 目标模态组”的连续信号生成（例如腕部 PPG 虚拟生成诊断级 ECG，或 PPG+ECG 无创推断连续血压波）。

#### 2. 核心架构设计与轻量化增量

1. **多尺度 1D 卷积分块编码器**：
   - 针对不同生理模态配置专用 1D-CNN 编码器，内置多组不同尺度的卷积核，自适应提取逐拍微形态与长程心血管节律；
2. **任务特异性注意力掩码 (Task-Specific Attention Masks)**：
   - 在统一 DiT 主干中，引入任务导向的注意力掩码，精确约束从“条件 Token”到“目标 Token”的信息流向，防止跨任务跨模态的信息穿透与负迁移；
3. **极低端侧增量开销 (仅 0.3M / 模态)**：
   - 核心 Transformer 骨干完全共享；当穿戴设备新增一种物理传感器（例如从 PPG 拓展到 ECG 或袖带压）时，仅需接入对应的一对轻量 Encoder 和 MLP Decoder（单模态增量参数仅约 **0.3M**），大幅降低了智能手表的端侧存储与部署压力。

#### 3. 持续学习机制 (Continual Learning) 破解组合爆炸

- **穿戴动态组合困境**：现实中传感器频繁断连与切换（例如白天单 PPG、运动时加 ACC、睡眠时偶发 ECG），可能存在成倍的条件组合。直接联合训练会导致训练样本失衡与灾难性遗忘；
- **阶段式持续学习范式**：
  - 由王立元教授等引入持续学习策略，按“单条件 → 双条件 → 多条件”阶段式递进学习；
  - 配合学习率退火（LR Scheduling）、回放缓冲区（Replay Composition）与任务注意力隔离，使模型能够终身动态接入新传感器，不仅无遗忘，而且先修模态能显著正向迁移促进复杂多模态任务的表现（两条件 / 三条件任务 RMSE 分别降低 31.7% 与 36.0%）。

#### 4. 临床病理保真度与实证表现

- **安贞医院临床专家验证**：由腕部 PPG 虚拟翻译出的 ECG 波形，精准再现了**心肌缺血 ST 段位移、双相 P 波、T 波倒置、房性期前收缩 (APC) 及心房颤动 (AF)** 等危急病理微形态；
- **下游跨域零样本迁移**：
  - 在 PTB-XL 数据集上实现高保真度心电去噪与异常分类；
  - 在 MIMIC PERform AF 队列上实现基于腕部 PPG 的高灵敏度房颤筛查；
  - 在 WESAD 数据集上，将手环脉搏心率（HR）估计误差大幅降低；
  - 在 MIMIC 队列上，利用 PPG / ECG 无创推断连续收缩压（SBP）与舒张压（DBP）表现稳健；
- **超快推断延迟**：通过高效一阶 ODE 采样器加速，4 秒时序切片的推断延迟在端侧仅需 **< 0.4 秒**，满足日常实时生命体征监测需求。

---

### PPGFlowECG

北京大学数字健康实验室 · arXiv:2502.14856 / 2025-2026 · [代码](https://github.com/PKUDigitalHealth/PPGFlowECG)

![PPGFlowECG 潜空间整流流生成架构](../figures/ppgflowecg/overview.png)

图源：PPGFlowECG 论文 Fig. 2（*PPGFlowECG: Latent Rectified Flow with Cross-Modal Encoding for PPG-Guided ECG Generation and Cardiovascular Disease Detection*, arXiv:2502.14856）

#### 1. 临床背景与核心痛点

- **可穿戴健康监测的“模态鸿沟”**：智能手表等腕戴设备普及了光电容积脉搏波（PPG）的日常全天候采集，但临床心血管疾病（CVD）的确诊金标准依然是体表心电图（ECG）；
- **PPG → ECG 跨模态翻译的两大核心壁垒**：
  1. **跨模态物理与语义未对齐**：PPG 测量末梢血管容积波动阻抗，ECG 记录心肌除极与复极的电生理向量传导，二者物理起源异质，传统时序转换模型易产生严重的语义错位与相位伪影；
  2. **高维时序细粒度保真度难以兼顾**：传统 GAN 模型极易发生模式崩溃（Mode Collapse），而常规像素 / 信号级扩散模型（DDPM）反向去噪采样步数过多（数十至上百步），无法满足端侧与近线实时生成需求。

#### 2. 两阶段生成架构设计 (CardioAlign + Latent Rectified Flow)

1. **Stage 1: CardioAlign 编码器与潜空间生理对齐**：
   - 采用参数绑定（Parameter-Tied）的双分支 Encoder-Decoder 结构，将 PPG 与 ECG 统一映射至低维紧凑的生理潜空间 $\mathcal{Z}$ 中；
   - 编码器输出变分高斯参数 $\mu$ 与 $\sigma$，通过重参数化采样潜向量 $z = \mu + \sigma \odot \epsilon$；
   - **潜空间分布对齐损失 ($\mathcal{L}_{\text{align}}$)**：同时联合最小化均值欧氏距离 $||\mu_{\text{PPG}} - \mu_{\text{ECG}}||_2^2$ 与潜分布对称 KL 散度 $\mathcal{D}_{\text{KL}}$，促使潜空间过滤掉外周光电伪影，仅保留纯净的心肌电动力学生理不变量。
2. **Stage 2: Latent Rectified Flow（潜空间整流流 / 流匹配）**：
   - 摒弃了传统扩散模型曲折反向 SDE 路径，Rectified Flow 学习沿**直线轨迹（Straight-line Trajectory）** 将标准高斯噪声分布 $X_0 \sim \mathcal{N}(0, I)$ 传输至目标 ECG 潜分布 $X_1 \sim q(z_{\text{ECG}})$：
     $$
     \frac{\mathrm{d}X_t}{\mathrm{d}t} = v_\theta(X_t, t, z_{\text{PPG}})
     $$
   - 以 PPG 潜向量 $z_{\text{PPG}}$ 作为强条件引导速度场网络；
   - **常微分方程（ODE）极速采样**：得益于直线矢量场，模型仅需 **1～4 步**数值积分（Euler 或 RK45 求解器）即可完成确定性潜表征生成，推理速度相比多步扩散模型提升一个数量级以上。
3. **高保真 ECG 波形还原**：
   - 生成的潜向量 $z_{\text{ECG}}^*$ 输入专用 1D 卷积心电解码器，还原出连续的诊断级体表心电波形。

#### 3. 评测体系与临床 CVD 筛查实证

- **超大规模急诊级真实评测集**：
  - **MC-MED 数据集**：洪申达教授团队首次在该任务中引入涵盖 **11.8 万名急诊患者、超 1,000 万对真实 PPG-ECG 配对样本**的临床急诊库，具有明确的专家 CVD 确诊标签；
  - **VitalDB / MIMIC-AFib / BIDMC**：跨中心、多硬件域的泛化性能全面领跑。
- **基于心电基座模型 ECGFounder 的高阶特征评估**：
  - 引入心电基座模型 **ECGFounder** 作为特征提取器，计算生成波形的 Fréchet Inception Distance（FID），在特征保真度与形态结构指标（Pearson 峰值相关系数 $r$、SNR、RMSE）上显著超越现有基线。
- **临床医生双盲图灵测试与疾病辅助筛查**：
  - 联合心内科临床医生进行波形盲测，生成的 ECG 在 P 波、QRS 波群宽度及 ST-T 改变上具备高可读性；
  - 在房颤（AFib）、房性 / 室性期前收缩（APC/PVC）、室上性心动过速（SVT）等急性心律失常与心肌缺血检测中，下游分类 AUC 逼近临床真实 ECG 上限。

---

### AnyPPG

北京大学数字健康实验室 · ACM SIGKDD 2026 · [论文](https://arxiv.org/abs/2511.01747) · [代码](https://github.com/Ngk03/AnyPPG)

![AnyPPG 心电引导预训练框架](../figures/anyppg/overview.png)

图源：AnyPPG 论文 Fig. 2（*AnyPPG: A PPG Foundation Model*, ACM SIGKDD 2026）

#### 1. 核心定位与范式跃升：从“心率脉搏”迈向“全身画像”

- 过去的穿戴脉搏基座模型（如 PaPaGei、Pulse-PPG）大多局限于单一心血管下游任务（如心率追踪、血压回归、血管弹性年龄）；
- **AnyPPG 系统性论证了：PPG 可以作为多器官整体健康画像（Holistic Multi-Organ Health Profiling）的通用数字生物标志物**。通过深度跨模态预训练，使单模态手腕 PPG 具备了对心血管系统以外的全身系统性慢性疾病进行早期无创筛查的能力。

#### 2. 心电引导的跨模态对比预训练 (ECG-Guided Pretraining)

- **数据资产规模**：聚合了超 **100,000 小时**的高精度同步 PPG-ECG 配对时序数据，涵盖 MC-MED、MIMIC、VitalDB 等多中心临床与生理波形库；
- **为什么必须由 ECG 引导对比学习？**
  - 单模态自监督（如纯粹的 PPG 掩码重建 MAE 或数据增强对比学习）极易走入局部极小值——模型会倾向于拟合受试者的皮肤静态色泽、探头接触压力或手臂运动高频伪影；
  - 同步采集的 ECG 是反映心脏中枢电生理活动的金标准，不存在外周光吸收伪影。AnyPPG 采用**深层对比学习（Contrastive Learning）**，强制拉近时间同步的 PPG 与 ECG 在高维潜表征空间中的距离，迫使 PPG 编码器学会过滤表面运动噪声，自适应提取与心室除极、血管顺应性及自主神经中枢调控相关的深层生理动力学本质。

#### 3. 核心网络架构

- **Net1D 1D-ResNet 双分支编码器**：
  - 为 PPG 与 ECG 模态分别配置专用的 1D-ResNet 骨干网络（单模态分支参数量约 **5.85M**）；
  - 包含 7 个卷积阶段（Convolutional Stages），层层抽取微血管收缩峰、重搏切迹及脉冲波传导时间（PWTT）多尺度特征；
  - 经过全局平均池化（Global Mean Pooling）后输出 **1024 维**的高阶特征向量。
- **轻量投影头与对比表征**：
  - 双层 MLP 投影头依次使用 1024 → 512 的线性层、GELU 和 512 → 256 的线性层。
  - 输出 $\ell_2$ 归一化的 256 维潜表征用于跨模态 InfoNCE 对比损失计算。在端侧推理时仅需保留 PPG 单分支（约 5.85M），即插即用。

#### 4. 突破性多器官表型评测 (Beyond Cardiovascular)

AnyPPG 经冻结表征（Frozen Representation）与极简线性探针（Linear Probe）微调，展现出全身多器官疾病跨域泛化能力：
1. **心血管中枢核心任务**：心力衰竭（Heart Failure）、原发性高血压（Hypertension）、心律失常等分类指标全面刷新 SOTA；
2. **突破心血管界限的非心血管系统表型**：
   - **慢性肾脏病 (Chronic Kidney Disease, CKD)**：敏锐捕捉到微血管重塑、硬化与水钠潴留对外周脉搏微形态的微弱时域调制；
   - **帕金森病 (Parkinson's Disease)**：识别由于中枢神经退行导致的自主神经功能紊乱（Autonomic Dysregulation）在末梢血管舒缩节律中的特异性反映；
   - 证明了智能手表光电脉搏波在日常慢病长程管理与神经退行性疾病早筛中的科研与应用价值。

---

### LingSante-Pulse

蚂蚁集团 inclusionAI · Linxiao Yang 等 · arXiv 技术报告，2026 年 11 月 · [论文](https://arxiv.org/abs/2611.27206) · [推理代码](https://github.com/inclusionAI/LingSante-Pulse) · [编码器权重（MIT）](https://huggingface.co/inclusionAI/LingSante-Pulse-1.0)

在病房或睡眠实验室里，心电、呼吸和脑电可能同步记录；到了手腕上，可用的往往只有一路光电脉搏波（PPG）。LingSante-Pulse 研究如何利用这些只有部分通道重叠的记录，使一个编码器在多导联监测和单传感器推理中都能复用。[AnyPPG](#anyppg) 用同步心电指导 PPG 预训练，Pulse 将配对监督扩展到多个信号域，并让配对两端共用骨干。它在蚂蚁阿福的 LingSante 医疗模型家族中承担生理信号与风险预测，发布背景见文末。[论文第 3 节](https://arxiv.org/html/2611.27206v1#S3) · [官方技术介绍](https://developer.ant-ling.com/zh-CN/blogs/lingsante-pulse/)

预训练规模「超过 15 万小时多场景生理时序」来自蚂蚁百灵的技术博客。论文正文和附录 A 只说明各消融版本共用同一「pretraining data mixture」，没有列出来源数据集、各信号域时长或腕部 PPG 的占比；模型卡同样未列训练数据。[论文附录 A](https://arxiv.org/html/2611.27206v1) · [模型卡](https://huggingface.co/inclusionAI/LingSante-Pulse-1.0)

![LingSante-Pulse 预训练框架，同步通道各自经过共享编码器，接受跨通道对齐、随机特征预测和波形重建三类监督](../figures/lingsante-pulse/overview.png)

图源：Yang 等，LingSante-Pulse 论文 Fig. 3（arXiv:2611.27206v1）。随机教师读取完整波形，学生只看到保留的片段；只有配对对齐这一项需要另一条同步信号。

#### 输入与时间尺度

| 输入问题 | 论文与公开权重的处理方式 |
| :--- | :--- |
| 采样率如何进入模型？ | 接口分别接收真实采样率和通道身份。原始波形先重采样到 128 Hz，再送入编码器。例如同样 30 秒的 25 Hz 与 256 Hz PPG，各自从 750 点和 7,680 点转换为 3,840 点。升采样后的时间网格相同，低频设备没有采到的形态细节仍然缺失。 |
| 一个样本有多长？ | 常规监测波形预训练窗口为 30 秒，每 32 点形成一个 0.25 秒的 patch，共 120 个。诊断 ECG 最长 10 秒，涉及血氧的配对使用 60 秒。心率、血氧等低频数值使用单独的通道身份与物理尺度，以零阶保持对齐时间网格。 |
| 多路信号怎样融合？ | 约 16.7M 参数的 12 层 Transformer 逐物理通道独立编码，所有通道共享权重。表示模态和导联的描述向量通过 FiLM 调节每层的注意力与前馈子层。每路可输出 256 维窗口向量，也可保留有序 patch 序列；窗口任务将可用通道按固定顺序拼接，再训练预测头。 |
| 新设备可以直接用吗？ | 不同原始采样率的已知通道可按各自频率输入，同一多通道样本须覆盖相同的物理时段。1.0 版列有 57 个通道身份，包含通用 ECG 和多个具体导联。三轴加速度 ACC／IMU 不在名单内。 |

这套骨干与 PatchTST 都沿单个通道的时间轴做注意力计算。Pulse 额外告诉模型「这个通道测量什么」，并在训练时利用同步通道建立联系。论文另有一个保留原采样率的迁移实验：NinaPro DB8 直接输入 2,000 Hz 肌电，32 点对应 16 毫秒，作者用未池化的 patch 序列预测连续手部轨迹。该设置与公开接口默认的 128 Hz 预处理有别。[论文附录 A、F](https://arxiv.org/html/2611.27206v1) · [通道清单](https://huggingface.co/inclusionAI/LingSante-Pulse-1.0/blob/main/channels.json) · [输入接口](https://github.com/inclusionAI/LingSante-Pulse) · [PatchTST](https://arxiv.org/abs/2211.14730)

#### 同步监督与通道内信息

预训练同时使用三类目标，只有其中一类需要同步配对。同步对齐拉近同一时窗内两路信号的摘要表征；结构化随机特征预测（RFP）从**本通道**的完整波形生成目标；掩码重建则恢复被遮住的波形采样值。RFP 的教师在每次训练更新时更换随机权重，三个测量分支分别关注局部形态与事件位置、时频变化、自相关节律。学生表征先在一组样本上拟合线性映射，再到另一组样本上预测同一个教师的输出。推理时只保留共享编码器。[论文第 3 节，Fig. 3–4](https://arxiv.org/html/2611.27206v1#S3)

训练时多看到一路信号，能给单路推理带来什么？作者做了一个以 ECG 为中间通道的实验：训练时分别提供 EEG–ECG、ECG–胸带呼吸配对，测试睡眠分期时只提供胸带呼吸。保持各组看到的波形相同，启用正确的 EEG–ECG 对齐后，从摘要词元（CLS）读出的 Macro-F1 从 0.3965 升至 0.4386，增加 4.21 个百分点。改用 patch 均值读出，增量为 0.56 个百分点，患者级 bootstrap 的 95% 区间为 −0.32 至 1.49。跨信号监督学到的信息，在不同读出方式下可见程度也不同。[论文表 6、附录表 E1](https://arxiv.org/html/2611.27206v1#S5)

#### 腕戴、心电、脑电与肌电评测

四个信号域的平均名次都排在所比较模型之首，单项第一则是 38 项中的 15 项。作者冻结编码器，在 38 个非睡眠任务配置上按任务训练读出层，比较来自论文内部协议：每个数据集先对本组任务名次求平均，再给不同数据集相同权重。[论文第 4 节与附录 F](https://arxiv.org/html/2611.27206v1#S4)

| 信号域 | 域内平均名次（越低越好） | 单项第一 | 一项代表性任务 |
| :--- | ---: | ---: | :--- |
| PPG | 2.32 | 9/22 | PPG-DaLiA，8 秒腕部 PPG 估算心率，MAE 为 5.68 bpm，AnyPPG 为 7.59 bpm |
| ECG | 3.08 | 2/6 | PTB-XL 的 12 导联心律分类，Macro-F1 为 0.5890，ECGFounder-12L 为 0.5772 |
| EEG | 3.00 | 2/7 | EEGMMIDB 的 64 通道运动想象分类，Macro-F1 为 0.5150，NormWear 为 0.5124 |
| EMG | 1.33 | 2/3 | NinaPro DB8 连续手部轨迹，MAE 为 14.31，TinyMyo 为 14.55（数据集手套坐标单位） |

表中数字均为冻结编码器加线性探针的结果。以 PPG-DaLiA 为例，输入是 8 秒腕部 BVP 窗口，各基线保留各自的原生采样率与通道映射；端到端训练的专用心率算法属于另一种设置，不宜与这一列直接比较。[论文附录 F.1–F.2.1](https://arxiv.org/html/2611.27206v1)

腕戴心率的消融结果有助于解释第一行：保留相同骨干、去掉跨通道对齐，MAE 从 5.68 升至 7.26 bpm；仅去掉 RFP，MAE 为 5.58 bpm。运动中仅从 PPG 恢复心率，受益较明确的是同步配对训练。单项选型还需看任务：在 NinaPro DB5 的 53 类手势识别上，Pulse 的 patch 均值读出 Macro-F1 为 0.0840，NeuroRVQ-EMG 为 0.2662。[论文表 5 与附录 F.2.4](https://arxiv.org/html/2611.27206v1)

#### 训练视图决定能读出什么

![合成波形实验的误差热图，每行一种训练配置，每列一种信号属性，左右两图分别用 patch 均值和 CLS 读出](../figures/lingsante-pulse/temporal-structure.png)

图源：Yang 等，LingSante-Pulse 论文 Fig. 8（arXiv:2611.27206v1）。每行是一种预训练配置：前四行对比两个完整视图（full/full）与完整视图加裁剪片段（full/crop），其后为正则化、固定目标蒸馏、RFP、重建及其组合；每列是一种合成信号属性。数值为三次训练的归一化均方误差（NMSE）均值，越低越好。左图固定用 patch 均值读出，右图固定用 CLS 读出。

裁剪视图保留节律，完整视图保留事件位置。在左图的 InfoNCE 两行中，用裁剪片段替换一个完整视图后，平均搏间期的 NMSE 从 0.187 降至 0.059；瞬态事件中心的误差却从 0.322 升至 0.949。短片段足以观察相邻脉搏的重复，但缺少定位事件所需的时间参照。读出方式相同、只改训练视图，下游能恢复的时间信息就会变化；作者报告在 InfoNCE 与 LeJEPA 的各配置中，没有一种视图构造能稳定保留全部六项属性。[论文第 5.2 节，Fig. 8–9](https://arxiv.org/html/2611.27206v1#S5)

#### 从整夜睡眠到疾病风险

整夜上下文主要由下游时序模型提供。在 HMC 睡眠分期中，EEG、EOG、下颏 EMG 和 ECG 的逐窗表征经线性头得到 Macro-F1 0.7784；将相同特征交给读取整夜序列的双向 LSTM，结果为 0.7859。Apnea-ECG 则用单导联 ECG 的 10 秒窗口表征做逐分钟呼吸暂停筛查，AUROC 为 0.9183。[论文第 4.3 节](https://arxiv.org/html/2611.27206v1#S4)

百灵的技术博客还报告了一项长期风险研究：将整夜九路睡眠信号与年龄、性别结合，六年 IPCW AUROC 为 0.745，移除年龄和性别后为 0.741；150 项疾病表型的 IPCW AUROC 和 Harrell’s C-index 同时超过 0.75。这里的六年是结局随访跨度。该结果出自官方技术博客，公开的 Pulse 1.0 权重输出波形表征，各疾病的风险预测头未随权重提供。[官方风险评估](https://developer.ant-ling.com/zh-CN/blogs/lingsante-pulse/) · [模型卡](https://huggingface.co/inclusionAI/LingSante-Pulse-1.0)

#### 在阿福产品线中的位置

2026 年 11 月 23 日，蚂蚁阿福在广州医疗健康生态大会上集中介绍了 LingSante 家族五项成员。Pulse 对应生理信号与健康风险预测；air-VL、flash、Live 和 MedGuard 分别用于医学多模态理解、复杂医学推理、实时音视频交互和医疗安全防护。集团通稿说明权重分阶段开放，首批为 air-VL 和 flash。[蚂蚁集团大会通稿](https://www.antgroup.com/en/news-media/press-releases/1795402800000) · [大会报道](https://www.infoq.cn/article/V7VOeFvEPLrHAN2EFmUa)

![广州阿福医疗健康生态大会现场，大屏在预测模型一栏列出 LingSante Pulse 和预测预警](../figures/lingsante-pulse/afu-launch.jpg)

图源：[InfoQ 大会报道](https://www.infoq.cn/article/V7VOeFvEPLrHAN2EFmUa)。大屏将 Air 和 Flash 并列于大语言模型一栏，Pulse 单列于「预测模型」一栏。

---

### SigmaPPG

米兰理工大学 / 浙江大学 / Emory University · ICML 2026 · [论文](https://arxiv.org/abs/2601.21031) · [代码](https://github.com/ZonghengGuo/SigmaPPG) · [权重](https://huggingface.co/zonhengu/sigmappg)

SigmaPPG（*Rethinking the Paradigm of Masked Autoencoders for Photoplethysmography Representation Learning*）针对可穿戴光电脉搏波（PPG）高噪声、强准周期冗余的物理特性，重构了掩码自编码器（MAE）的自监督预训练范式。

#### 1. 核心动机：破解均匀随机掩码的“噪声拟合陷阱”

- **传统 MAE 在 PPG 上的两大结构性缺陷**：
  1. **均匀随机掩码的无效重建**：常规 MAE 对所有时间片无差别执行均匀随机遮蔽。在真实穿戴场景下，高幅值运动伪影与基线漂移片段往往占据大量重建损失权重，迫使编码器消耗模型容量去记忆运动噪声，而非提炼心血管动力学特征；
  2. **跨心动周期的简单插值捷径**：由于静息 PPG 具有较强的相邻周期重复性，均匀小块掩码极易被解码器通过邻近未遮蔽区域的低阶线性插值拟合，难以习得重搏切迹（Dicrotic Notch）与反射波时延等高阶生理语义。

#### 2. 核心架构与自监督机制

1. **强化学习先验引导对抗掩码（Prior-Guided Adversarial Masking）**：
   - 引入基于策略梯度（Policy Gradient）的掩码生成器与形态质量先验（Signal Quality Prior），构建动态对抗训练机制：掩码策略主动定位并优先遮蔽高信噪比、富含血管形态特征的关键心动相位（如收缩期主峰与重搏波切迹区域），同时抑制对纯伪影噪声区段的无效重建；
   - 配合由易到难的课程学习（Curriculum Learning）调度，使编码器逐步从局部波形补全过渡到跨周期血流动力学推断。
2. **向量量化语义一致性（Vector Quantization Semantic Consistency）**：
   - 摒弃单纯依赖时域逐点均方误差（MSE）的低阶重建目标，引入离散生理形态码本（Codebook）将连续 PPG 时间片映射为高阶形态原语（Morphological Primitives）；
   - 在潜空间施加跨视角向量量化语义一致性约束，促使模型对轻微相位抖动和接触压力变化保持表征不变性。

#### 3. 12 万小时预训练与下游泛化评测

- **预训练规模**：在超过 **120,000 小时**的多源公开 PPG 语料上完成自监督预训练；
- **下游评测表现**：在心率估计、无袖带血压回归、呼吸率监测及心律失常筛查等多项基准任务中，以及在 [PPG-Bench](#ppg-bench) 的 9 数据集 26 任务独立评测套件中，SigmaPPG 均展现出良好的跨设备表征鲁棒性与特征迁移效率。

---

## 3. 端侧轻量化、生物年龄与大一统评测基准

### PPG-Distill

Emory University · 2025 · [代码](https://github.com/LingFengGold/PPG-Distill)

![PPG-Distill 框架流程图](../figures/ppg-distill/overview.png)

图源：PPG-Distill 论文 Fig. 3（*PPG-DISTILL: Efficient Photoplethysmography Signals Analysis via Foundation Model Distillation*, 2025）

- **研发团队**：Emory University（Juntong Ni, Wei Jin 教授团队）联合医学院；
- **技术突破**：针对大型脉搏基础模型（如 PaPaGei、Pulse-PPG）难以常驻端侧嵌入式 MCU 的瓶颈，提出**三级多尺度知识蒸馏体系**：
  1. **预测级蒸馏 (Prediction-Level)**：迁移下游多任务软标签分布；
  2. **特征级蒸馏 (Feature-Level)**：在潜空间拉近紧凑学生网络与大模型教师网络的表示距离；
  3. **形态与节律蒸馏 (Morphology & Rhythm Distillation)**：专门保留局部脉搏收缩峰微形态与长程心拍周期性结构。
- **实测表现**：在心率估计与心房颤动分类中，学生模型推理加速 **7 倍**，内存开销骤降 **19 倍**，性能较直接训练提升达 **21.8%**。

---

### PpgAge

Apple Health · Nature Communications 2025 · [论文](https://doi.org/10.1038/s41467-025-64275-4)

- **数据规模**：依托 **213,593 名 Apple Health Study** 真实世界佩戴者手腕 PPG；
- **临床核心发现**：
  - 训练深度模型从手表日常 PPG 预测受试者实际年龄（MAE = 2.43 年）；
  - **血管年龄差 (PPG Age Gap)**：若模型预测年龄显著高于受试者生理年龄（提示微血管弹性硬化与内皮衰退），其未来罹患重大心脑血管事件的风险显著激增（**风险比 Hazard Ratio = 1.46**）；
  - 确立了可穿戴光电脉搏大模型作为**全生命周期血管老化数字标志物**的科学地位。

---

### 开源脉搏基础模型生物年龄横评

Nabil Brag · arXiv 2026 · [论文](https://arxiv.org/abs/2603.14030) · [代码](https://github.com/Misterbra/ppg-age-benchmark) · [AI-PPG 权重](https://huggingface.co/Ngks03/PPG-VascularAge)

![生物年龄预测曲线对照图](../figures/ppg-age-benchmark/overview.png)

图源：PPG 生物年龄横评论文 Fig. 1（*Benchmarking Open-Source PPG Foundation Models for Biological Age Prediction*, arXiv:2603.14030）

#### 1. 核心破局动机：开源大模型能否打破 Apple 闭源壁垒？

Apple PpgAge（21.3 万人）与 UK Biobank AI-PPG（21.2 万人）确立了光电脉搏波在心血管与全身衰老评估中的重要价值。然而，Apple 模型与数据完全闭源，而单中心大队列监督模型又面临泛化瓶颈。**该工作在独立临床基准 PulseDB（VitalDB 临床指端 PPG，906 位手术患者，41,104 个 10 秒片段，125 Hz，受试者年龄跨度 18～92 岁）上，首次系统性评测主流开源通用生理基础模型（Pulse-PPG、PaPaGei-S）在完全未接触过年龄标签的情况下，能否通过潜空间表征实现对血管生物年龄的高精度零样本与线性探测。**

#### 2. 全景实验结果横评表（906 例 VitalDB 患者，5 折受试者级分层交叉验证）

| 模⁠型 / 特⁠征⁠配⁠置 | 模⁠态⁠与⁠特⁠征⁠维⁠度 | MAE (年) | $R^2$ | 相⁠关⁠系⁠数 $r$ |
| :--- | :--- | :---: | :---: | :---: |
| **Baseline** | 盲猜训练集受试者年龄均值 | 11.91 | - | - |
| **HR only** | 单一平均心率 (1 维) | 11.83 | - | - |
| **HR + HRV** | 传统时域心率变异性 (7 维: SDNN, RMSSD, pNN50 等) | 11.49 | - | - |
| **Demographics** | 全套人口学+血流动力学 (6 维: 性别, 身高, 体重, BMI, SBP, DBP) | 10.04 | - | - |
| **HR/HRV + Demographics** | 传统特征联合建模 (13 维) | 9.59 | - | - |
| **AI-PPG Age (Zero-shot)** | 21.2 万人 UKB 监督训练模型直接推理 | **11.50** | 0.043 | 0.313 |
| [**PaPaGei-S**](#papagei) (Linear Probe) | 冻结 512 维潜表征 + 岭回归 | 9.80 ± 0.34 | 0.313 | 0.583 |
| **AI-PPG Age (Linear Probe)** | 提取倒数第二层 192 维卷积激活 + 岭回归 | 9.72 ± 0.37 | 0.310 | 0.563 |
| [**Pulse-PPG**](#pulse-ppg) (Linear Probe) | 冻结 512 维潜表征 + 岭回归 | **9.28 ± 0.44** | **0.388** | **0.645** |
| [**PaPaGei-S**](#papagei) + Demographics | 512 维潜表征 + 6 维人口学特征拼接 | 8.56 ± 0.22 | 0.477 | 0.696 |
| **AI-PPG Age + Demographics** | 192 维潜表征 + 6 维人口学特征拼接 | 8.58 ± 0.25 | 0.440 | 0.664 |
| [**Pulse-PPG**](#pulse-ppg) + Demographics (最优) | 512 维潜表征 + 6 维人口学特征拼接 | **8.22 ± 0.25** | **0.517** | **0.725** |

#### 3. 关键技术洞察与“两大反转”机理解构

1. **反转一：21 万人专用监督大模型的“跨域预测崩溃（Prediction Collapse）”**：
   - 在 UK Biobank（212,231 人）健康门诊队列上训练的 AI-PPG Age，Zero-shot 迁移至手术室 VitalDB 时出现严重退化（MAE = 11.50 年）；
   - **根因剖析**：手术患者在全身麻醉状态下使用了血管活性药（如去甲肾上腺素）、麻醉剂（丙泊酚）及机械通气，外周阻力与脉搏形态严重异于门诊常态。端到端强监督网络遇到分布外（OOD）生理态产生防御性收缩，**全部预测值被压缩在 38～67 岁这一狭窄区间**（而受试者实际年龄为 18～92 岁），退化为记忆训练集的先验均值。
2. **反转二：无监督自监督大模型（Pulse-PPG）线性探测实现越级超越**：
   - Pulse-PPG 仅通过相对对比学习（RelCon）预训练，完全无年龄标签监督，线性探测取得 **MAE = 9.28 年**；
   - 不仅战胜了重训探测头的 AI-PPG Age（9.72 年），**仅凭 10 秒原始脉搏波提取的 512 维形态表征，直接击败了“HR/HRV + 全套人口学（身高 / 体重 / BMI / 血压）”组合（9.59 年）**；
   - 表明多源高噪预训练赋予了通用基础模型优良的形态不变性（Morphological Invariance），比单一大队列任务过拟合模型更鲁棒。

#### 4. 心血管物理学思辨：单心拍 100 点重采样 vs. 10 秒连续时序

为什么 AI-PPG Age 在特征提取模式下依然逊于 Pulse-PPG？关键在于两派处理哲学的根本分歧：
- **AI-PPG 的人工先验假说（借鉴经典脉搏波分析 PWA）**：为避免受试者走动、情绪激动带来的即时心率（HR）干扰，算法将单心拍机械重采样拉伸到固定的 **100 个采样点（0%～100% 相对心动周期）**，并对 10 秒内的所有拍取相干平均（Average Beat）；
- **付出的沉重代价**：
  1. **破坏了主动脉脉搏波传导速度（PWV）的物理真实性**：动脉硬化程度由脉搏反射波绝对时延（$\Delta T$, ms）决定。相对百分比拉伸使得慢心率下 1 点代表 10 ms、快心率下 1 点代表 6 ms，扭曲了反射波传播的物理量纲；
  2. **丢失了自主神经老化核心指标（HRV）**：衰老伴随窦房结衰退与迷走神经张力减弱，心动周期变异性（SDNN / RMSSD）随衰老显著下跌。单心拍平均模板将多心拍节律波动全部抹杀；
  3. **丢失心肺耦合（Cardiorespiratory Coupling）**：连续 10 秒时序（Pulse-PPG 接收的形式）完整保留了呼吸性脉压起伏（PPV）与呼吸性心律不齐（RSA）。

#### 5. 临床有效性复现与 Apple PpgAge 差距归因

1. **PPG Age Gap 与血管硬化的病理生理映射**：
   - 论文计算了预测年龄减去实际年龄的残差（PPG Age Gap）。在消除日历年龄混杂后，**PPG 年龄差与舒张压（DBP）呈现极显著负相关（$r = -0.188, p = 1.2 \times 10^{-8}$）**；
   - **生理学机理**：大动脉管壁弹性纤维退变与胶原增生（动脉硬化）导致血管顺应性降低，脉压差进行性增大（收缩压 SBP 升高、舒张压 DBP 下降）。PPG 预测表征偏“老”的个体，舒张压明显偏低。这复现了 Apple 关于 PPG 形态蕴含全身血管衰老表型的医学假说。
2. **与 Apple 闭源 PpgAge（MAE = 2.43 年）的差距根因**：
   - **236 倍样本量悬殊**：评测集仅 906 人，而 Apple 达 213,593 人。学习曲线分析显示，在 906 人规模下性能尚未触及平台期（No Plateau），增加临床数据规模仍有提升空间；
   - **生理干扰与探针范式**：Apple 采集自由生活静息手表波形，本研究为术中麻醉监护指端波形；且 Apple 为端到端深度调优，本研究仅为冻结特征线性探测（Frozen Linear Probe）。

---

### PPG-Bench

Mannas AI · arXiv 2026 · [论文](https://arxiv.org/abs/2610.13435) · [代码](https://github.com/mannas-ai/ppg-bench)

PPG-Bench 将 PPG 表征放入统一的数据预处理、下游头和受试者隔离交叉验证协议中比较。预训练语料与评测数据的重叠仍需单独核对，统一下游切分本身不能保证不存在预训练泄漏。[论文](https://arxiv.org/abs/2610.13435)

- **评测体系与覆盖面**：
  - **参评基模**：AnyPPG、PaPaGei-S、PaPaGei-P、PulsePPG 与 SigmaPPG；
  - **评测规模**：跨越 9 个公开数据集（PPG-DaLiA、DREAMT、WESAD、ECSMP、PPG-BP、BIDMC、BUT-PPG、RealWorldPPG、WildPPG），涵盖 26 项下游任务（心率回归、体动识别、睡眠分期、压力情绪、抑郁筛查、年龄 / 血压估计及身份识别）；
  - **4 级递进适配协议**：线性探测（Linear Probing）、随机森林（Random Forest）、冻结 MLP 探针、端到端全量微调（End-to-End Finetuning）；
  - **严苛对照组**：随机 / 常数基线、无训练参数的脉搏率变异性特征集（PRV）、通用时序大模型（MOMENT）。
- **论文结果**：
  - 在全部 68 组“任务-适配策略”配置中，有 **35.3%** 的组合相比最简单的随机 / 常数基线未展现出统计学优势；
  - 在高达 **83.8%（57/68）** 的任务组合中，无任何一个专用 PPG 基础模型能同时战胜“确定性 PRV 特征”与“通用时序大模型 MOMENT”；
  - 增加下游头容量通常改善结果，但在表征表现接近随机或常数基线的任务中也可能退化。选型应同时比较简单特征、通用时序模型和不同适配预算。

**版本口径**：论文报告 26 项任务与 68 组任务-适配组合；截至 2026-11-04，官方代码 README 以 17 项 primary tasks 描述公开框架。复现实验需固定代码版本和任务配置，不能把两种计数直接视为相同。[官方实现](https://github.com/mannas-ai/ppg-bench)

---

## 4. 空间运动与跨专题基模索引

除了以心血管 PPG 为核心的模型外，针对手腕运动加速度（ACC）与多器官睡眠耦合的基础模型同样是智能手表算法体系的重要支柱：

### NormWear

马萨诸塞大学阿默斯特分校 (UMass Amherst) · ACM HEALTH 2026（作者模型卡标为 In Press） · [论文](https://arxiv.org/abs/2412.09758) · [代码](https://github.com/Mobile-Sensing-and-UbiComp-Laboratory/NormWear) · [权重](https://huggingface.co/mosaic-laboratory/normwear)

![NormWear 架构概览](../figures/normwear/overview.png)

图源：NormWear 论文 Fig. 2（*Toward Foundation Models for Multivariate Wearable Sensing of Physiological Signals*, arXiv:2412.09758）

**方法**：针对多模态可穿戴设备（PPG、ECG、EEG、EDA/GSR、三轴 IMU）采样率异构、通道数量随穿戴配置动态变化的问题，NormWear 在整合自 15 个公开可穿戴数据集的 **10.6 万段多变量生理记录（约 1.48 万小时）** 上进行了统一自监督预训练：
1. **连续小波变换（CWT）时频词元化**：结合信号一阶与二阶导数对每个通道执行连续小波变换，将一维非平稳生理波形映射为多尺度时频尺度图（Scalogram），再经二维卷积块投影为词元序列；
2. **任意通道感知融合（[CLS]-Attention Channel Fusion）**：各传感器通道共享底层 Intra-channel Transformer 权重，并通过每隔数层插入的跨通道 [CLS] 注意力融合块（在通道汇总词元之间执行注意力）支持任意通道组合热插拔；
3. **时空-尺度混合掩码重建与语义对齐**：结合时间轴与小波频率尺度轴的结构化掩码自编码（Temporal + Scale MAE），并引入受记忆流启发的时间融合表征对齐机制。

**结果**：在 11 个下游公开数据集的 18 项生理与健康评估任务（涵盖 WESAD 情绪压力、PPG-DaLiA 心率、无创血压、肌电手势及脑电认知负荷）上，NormWear 在零样本、线性探测与微调设定下均显著优于单模态自监督模型及通用时序基座（MOMENT、Chronos）。此外，针对单通道 PPG 的离散词元自回归预训练模型请参阅心电与电生理专题中的 **[HeartGPT (PPG-PT)](ecg_models.md#heartgpt)**。

**评注**：NormWear 开源了支持任意通道数与采样率输入的统一可穿戴权重，其基于 [CLS] 词元的轻量跨通道融合设计避免了多通道拼接导致的二次方注意力膨胀。

### LIMU-BERT

南洋理工大学 (NTU) · ACM SenSys 2021 · [代码](https://github.com/dapowan/LIMU-BERT-Public)

- **核心定位**：针对三轴加速度计与陀螺仪的空间 IMU 自监督表征模型；
- **机制原理**：借鉴 BERT 的掩码传感器建模（Masked Sensor Modeling, MSM），将三轴运动矢量分片掩码后重构，有效剥离受试者个体身份生物特征（跨用户泛化），提炼通用的高阶步态动力学表征。在走路、跑步、骑行的人体活动识别（HAR）线性探测中达到 **92.1%** 的准确率。

### Mantis

华为诺亚方舟实验室 / Inria · ICML 2026 · [代码](https://github.com/vfeofanov/mantis)

- **核心定位**：时序领域专注于**分类与判别性表征**的轻量级基础模型（参数量约 8M）；
- **核心组件**：
  - **Token Generator Unit (TGU)**：自适应多尺度卷积与差分分块，解决固定 Patch 丢失局部波峰波谷的问题；
  - **多变量通道适配器 (Multichannel Projectors)**：原生支持手环三轴 ACC 或多导联生理信号；
- **手环端侧实测优势**：在 CPU 上单次前向仅需 **19.8 ms**，在日常运动状态识别中线性探测准确率高达 **99.7%**，是手环端侧防误计步与心律失常快速判别的利器。完整架构剖析与实验对比请参阅专题文档：[通用时间序列基础模型 (General TSFM)](general_tsfm.md#mantis)。

### SleepFM

斯坦福大学 / DTU 等 · [Nature Medicine 2026 临床版](https://doi.org/10.1038/s41591-025-04133-4) · [SleepFM-2 预印本](https://arxiv.org/abs/2609.06849v2) · [临床版代码与权重](https://github.com/zou-group/sleepfm-clinical)

SleepFM 临床版利用超过 58.5 万小时 PSG 学习多模态表征；SleepFM-2 将开发与评测语料扩展到超过 200 万小时，其中预训练使用 235,865 份记录。二代论文提供的代码地址在 2026-11-04 返回 404，临床版可获取的代码与权重不对应二代模型。

二代迁移至腕部 PPG 时冻结编码器并训练预测头，睡眠分期 macro-F1 为 0.531。在 UK Biobank 腕部 ACC 疾病预测中，加入年龄、性别和 BMI 后平均 C-index 为 0.687，专用 ACC 预训练对照为 0.688，配对差异置信区间包含零。这些结果支持特定任务下的表征迁移，不能直接用于宣称腕部设备已经达到临床 PSG 的微觉醒检测能力。输入代理通道、分期评测和事件级微觉醒评测应分别验证。[完整系列分析与迁移限制](sleep_models.md#sleepfm-2)

---

## 5. 大规模开源生态与时序语言多模态基座

### OpenMHC

Stanford / Imperial College London 等 · arXiv 2026 · [论文](https://arxiv.org/abs/2607.16235) · [代码](https://github.com/AshleyLab/OpenMHC) · [参考模型权重](https://huggingface.co/MyHeartCounts/models)

![OpenMHC 数据与评测概览](../figures/openmhc/overview.png)

图源：OpenMHC 原论文总览图，arXiv 2607.16235。

OpenMHC 包含 11,894 人、超过 6,000 万小时穿戴记录，统一健康/行为预测、缺失插补与未来预测评测。19 个传感通道主要是心率、步数、睡眠、活动等派生时序，最多关联 169 项健康与生活方式变量。基准提供 LSM-2 与 WBM 的复现或适配实现，使用条件需与工业原模型区分。[论文](https://arxiv.org/abs/2607.16235)

截至 2026-11-04，官方已发布评测代码与参考模型检查点，数据集发布清单仍注明论文接收后开放。Full 约 38 GB，XS 为 593 人、约 1.9 GB 的开发子集；实际访问及 DUA 条件以官方数据页为准。[发布状态](https://github.com/AshleyLab/OpenMHC#release-plan) · [数据专题](../datasets/wearable_datasets.md#openmhc)

评注。该基准适合统一评估输入缺失、表征迁移与时序预测。官方疾病标签是自报且缺少诊断日期，不能直接将分类表现当作前瞻临床风险证据。[官方用途说明](https://github.com/AshleyLab/OpenMHC#intended-use)


### PPG-LM

Emory University / UCLA / Google / Stanford · arXiv 2026 · [论文](https://arxiv.org/abs/2609.33516)

![PPG-LM 架构设计与流程](../figures/ppg-lm/overview.png)

图源：PPG-LM 论文 Fig. 1（*PPG-LM: A Photoplethysmography–Language Model with Multi-Level Clinical Alignment*, arXiv:2609.33516）

PPG-LM 是在 **73,700 小时**连续 PPG 波形（来自 Stanford 成人急诊多模态队列 MC-MED，36,430 名患者、53,473 次就诊）上通过多层级临床自然语言弱监督训练的 PPG–Language 基础模型家族。

#### 1. 核心动机：打破纯波形自监督孤岛，迈向多时间尺度临床语言对齐

在以往的脉搏波基础模型（如 PaPaGei、Pulse-PPG、AnyPPG、SIGMA-PPG）中，研究范式几乎全部局限于“基于波形的自监督学习（对比学习或掩码自编码）+ 下游固定任务 Head”。这种范式面临两大根本瓶颈：
1. **波形表征与临床语义脱节**：模型仅能输出特征向量，无法使用自然语言进行零样本问答、按临床概念检索或直接生成解释性生理报告；
2. **多时间尺度（Multi-level Temporal Scales）无法兼顾**：临床生理监护横跨多种时间跨度——从秒级（30 s 局部脉搏形态与质量）、分钟级（急诊给药事件前后的生理急性波动），到小时至天级（整场就诊的既往病史、分诊危重度与长程心率趋势）。以往模型只看短窗口，丢失了宏观临床上下文。

PPG-LM 既不盲目外挂参数昂贵且易产生医学幻觉的通用大语言模型（LLM），也不局限于单一分类头，而是构建了轻量级双塔对齐与多模态生成架构。

#### 2. 自动化多层级临床文本构建管线 (Clinically Grounded Caption Generation)

由于医院病历中没有现成的“波形-医生注释”微观对齐语料，作者设计了全自动的规则弱监督生成管线，自底向上构建三层语料金字塔：
1. **片段级（Segment-level, 30 s）**：
   - 利用 `pyPPG` 与 `NeuroKit2` 从 30 s 窗口中提取 8 项形态与生理指标（脉率、心率趋势、心律规律性、搏动幅度、信号质量指数 SQI、重搏切迹增强形态、血管反应指数、搏动间变异性）；
   - 提取 300 秒内病历记录的同步生命体征（SpO2、血压、呼吸率）及同步心电节律，填入 10 套语言模板中生成标准生理描述。
2. **事件级（Event-level, 分钟至小时级）**：
   - 从 EHR 中抽取 10 类急危重症用药记录（升压药、血管扩张剂、降心率药、利尿剂、补液、阿片类、镇静剂等）；
   - 以给药时间戳 $a$ 为锚点，抓取前 30 分钟（最多 3 个窗口）与后 60 分钟（最多 5 个窗口）的连续波形；
   - 在同一次就诊的无给药安全时段中均匀采样非用药对照组（Controls），迫使模型学习药物诱发的生理因果变化而非个体底色。
3. **就诊级与时序逻辑陈述（Visit-level, 数小时至数天）**：
   - 整合急诊分诊危重度（ESI）、主诉、年龄、性别、首测体征、ICU 转归、既往病史 ICD-10 及长期处方；
   - 提取整场就诊的**时序逻辑陈述**（如“心动过速占据总时程 30%”、“在后半程心率呈进行性阶梯式上升”）。

#### 3. 核心技术思辨：为什么不用“DSP 规则提取 + 通用 LLM”，以及文本塔为何从零训练？

##### 疑问 1：既然 Stage 1 的文本是用 `pyPPG` 算的，为什么不直接运行 `pyPPG` 得到数值后交给 GPT-4 做临床分析？
- **规则算法在真实生理噪声下的崩溃（Garbage In, Garbage Out）**：`pyPPG` 等经典数字信号处理（DSP）依赖数学一阶 / 二阶求导与硬阈值寻找收缩峰和重搏切迹。在真实世界穿戴与监护中，患者运动伪影、微循环灌注不良（低灌注波形扁平）会导致规则算法频繁波峰找错、甚至直接报错崩溃。把错误的数字交给大模型，会导致严重的幻觉推断；而端到端波形编码器观测整段信号，具备格式塔整体形态感知（Gestalt perception）与强抗噪力；
- **信息瓶颈（丢失 99% 未定义形态）**：把 30 秒 3,750 个连续采样点压缩成 8 个数值，抹杀了尚未被医学公式完全定量的心室-动脉耦合、微血管顺应性变异、自主神经高频涨落等微细几何模式。论文实验显示：仅凭 8 个数值无法有效预测肾衰、糖尿病与心衰，而 PPG-LM 提取的深层波形表征在 32 项临床预测上显著优于基线，证实其学到了超越规则本身的深层物理先验；
- **无法捕捉长程因果动态**：静脉推注升压药或降率药后数十分钟的连续波形演变是高度非线性的生理过程，静态数字表格无法抽象这种时序动力学；
- **经典的“脚手架（Scaffold）效应”**：类似 CLIP 利用弱监督 Alt-text 预训练，`pyPPG` 规则只是**低成本启动波形与语言对齐的“脚手架”**，海量数据（73,700 小时）浸润让神经网络表征能力完成了对规则脚手架的跨越。

##### 疑问 2：文中的“LM”为什么完全从零随机初始化（Random Init），不直接微调现成的 7B+ 大语言模型？
论文附录 C.1 明确指出：**文本塔是一个 8 层因果 Transformer，完全从零随机初始化，仅借用了 CLIP 词表与 Tokenizer**。这一设计的核心权衡包括：
1. **根除医疗“数字与概念幻觉”**：论文在表 3 中实证，通用超大模型在阅读波形数字时存在明显幻觉；而 PPG-LM 将文本空间严格限制在客观生理指标和真实病历中，**事实准确率高达 92.3%**，心率误差低至 3.9 bpm；
2. **紧凑与对称的表征对齐空间**：波形编码器仅 12.7M。若文本端挂载 7B+ 模型，结构严重不对称，在对比学习与双向检索时会导致优化失衡，且大模型的开放语义会引入噪声；
3. **极速推理与端侧监护仪部署**：波形塔 12.7M + 文本塔数千万参数，可在单张 GPU 或床旁监护仪上实现毫秒级低延迟推理，免除部署 7B 大模型的昂贵硬件负担。

#### 4. 两阶段多尺度对齐网络架构 (Two-Stage Alignment Architecture)

##### Stage 1: 片段-语言预训练 (Segment–Language Pretraining)
- **波形编码器**：轻量设计（仅 **12.7M** 参数），1D 卷积将 30 s 信号切分为 150 个 0.2 s Patch，接 6 层 Transformer（宽 384，6 头），输出 512 维波形表征；
- **文本塔**：采用 CLIP 词表（49,408），8 层因果 Transformer（宽 512），完全从零随机初始化；
- **CoCa 联合目标**：
  - **对称 InfoNCE 对比损失**：设计了 **Content Key 机制**，当 batch 内不同样本的量化生理数值相同时将其从负样本集中剔除，避免惩罚生理状态相同的真实波形；
  - **条件自回归 Captioning 损失**：4 层多模态解码器交叉注意力于波形 Memory（32 个可学习 Query），自回归输出生理报告。

##### Stage 2: 宏观时空与长程时序聚合 (Multi-Level Alignment)
Stage 2 冻结 / 微调 Stage 1 骨干，引入长程时序动力学聚合模块：
1. **给药事件聚合（带符号时间偏移）**：引入带符号时间偏移嵌入 $\phi(t_i - a)$（单位为**真实物理分钟**，负数表示给药前，正数表示给药后），通过注意力池化聚合给药前后波形；
2. **整场就诊聚合（Perceiver 锚点探针 + 连续时间 RoPE）**：
   - 面对最多 256 个窗口的长程监护，引入 8 个可学习潜变量 Query（1 个全局探针 + 7 个预设参考时间的局部探针：$0, 15, 30, 60, 120, 240, 480$ 分钟）；
   - **连续时间旋转位置编码（Continuous-time RoPE）**：放弃传统的离散 Token 序号，将 RoPE 旋转角度直接绑定在物理流逝的真实分钟差上（旋转周期跨越 2 分钟至 14 天），从根本上解决了临床不规则采样与数据断流（Gap Token 标记）问题；
3. **时序逻辑陈述匹配（Late-Interaction 与扰动排序）**：
   - 借鉴 ColBERT 的迟交互机制，每个时序句子动态挑选 8 个探针中内积最大的一个匹配，无需人工对齐；
   - 引入**句子找茬（Corrupted Statement Ranking）**，随机篡改句子中的时间或趋势事实（如“上升”篡改为“下降”），迫使模型深度理解时序逻辑因果；
4. **特征缓存与余弦蒸馏保护**：
   - 针对 256 窗口反向传播显存开销问题，采用 **Feature Cache** 机制（每场就诊仅对 8 个实时窗口反向传播梯度，其余读取缓存）；
   - 引入 Stage 1 冻结权重的余弦距离蒸馏损失（$\mathcal{L}_{\text{dst}}$），防止在学习宏观上下文时遗忘微观脉搏形态表征。

#### 5. 输入时间组织与跨模型对照

不同模型的时间组织应结合输入与骨干理解。SensorFM 的输入是分钟级特征日窗口，AIM 会移除部分掩码词元并使用注意力掩码。WBM 将指标按小时聚合，以 168 个小时词元输入 Mamba-2。两者的序列长度和计算方式应分别报告。[系列比较](longitudinal_wearable_models.md)

PPG-LM 的临床波形窗口与这些派生特征属于不同输入层次。评价连续时间编码的收益，需要在相同数据、观察窗口和缺失条件下做消融，直接按理论词元数推算跨模型的实测速度并不充分。

#### 6. 全面评测与下游临床能力越级

1. **零样本生理理解与高保真数值提取**：
   - 在 MC-MED、MIMIC-III、VitalDB 三大独立数据库的 11 项任务中（心律不齐、信号质量、灌注强度、波形增强形态等），PPG-LM 在 **10 项上斩获全场最高 Macro-F1**，显著优于通用超大模型；
   - 从生成的报告中反解生理数值，**心率 MAE 仅 3.90～4.27 bpm**（以独立金标准心电图为准），事实准确率高达 **92.3%**。
2. **高精度双向跨模态检索 (Cross-Modal Retrieval)**：
   - 100 候选池中，MC-MED 上“以波形搜病历描述 (S2T)”达 **97.5% R@1**，“以病历搜波形 (T2S)”达 **96.5% R@1**；在 2,000 候选池中 R@10 仍高达 99.8%。
3. **急危重症事件与慢性病史推断**：
   - 零样本区分 10 类急危重症药物注射波形响应（升压药 AUROC 达 0.860，降率药达 0.803）；
   - 仅凭整场就诊的 8 个 PPG 窗口，即可零样本识别高血压、房颤、心衰、糖尿病及慢性肾病等既往病史（Balanced Acc 达 0.58～0.78）。
4. **32 项冻结表征临床预测全胜**：
   - 在 32 项横跨急诊、ICU 和围手术期的临床分类与回归任务中（心血管疾病、化验生化指标、ICU 转归），PPG-LM 的冻结特征**显著优于了 PaPaGei-S、Pulse-PPG、AnyPPG、SIGMA-PPG 等脉搏基座模型及 MOMENT、Chronos-2 等通用时序大模型**，证明了“多尺度临床语义对齐”学到的生理表征比纯波形自监督更具深层泛化力。

#### 7. 对智能手表可穿戴系统建模的启示

1. **摆脱单一预测 Head，拥抱统一语言接口**：通过轻量级语言对齐，可让模型同时具备分类、测算、检索和自回归报告生成能力；
2. **连续时间 RoPE 是处理真实穿戴非规则采样的利器**：用户摘表、洗澡、充电导致的严重缺失与不规则采样，通过物理时间 RoPE + 锚点潜变量 Query 可实现优雅的长程时序聚合；
3. **弱规则启动与自我提纯**：无需百万级人工医生标注，先用成熟开源 DSP（`pyPPG`）提取形态先验启动第一阶段，再依靠海量真实数据端到端自我提纯，是穿戴生理大模型的高效孵化路径。

---

### SensorLM

Google Research / Google DeepMind / 剑桥大学 · NeurIPS 2025 · [论文](https://arxiv.org/abs/2506.09108) · [代码](https://github.com/Google-Health/consumer-health-research/tree/main/sensorlm)

![SensorLM 架构图](../figures/sensorlm/overview.png)

图源为 SensorLM 论文 Fig. 1，arXiv 2506.09108。

SensorLM 将分钟级可穿戴特征与语言描述对齐。输入为五类传感器派生的 26 个特征，以 1,440 分钟构成一天的窗口。论文报告 103,000 余名参与者和约 5,970 万小时数据。

**方法**

通过统计、结构和语义三个层次生成配对描述，再使用传感器编码器、文本编码器和多模态解码器训练。统一目标包含对比与描述生成损失，可形成 CLIP、Cap 和 CoCa 变体。模型支持文本标签零样本分类、双向检索和描述生成。

**结果**

论文 Table 2 的 20 类活动零样本识别 AUROC 为 0.84，Macro-F1 为 0.29，平衡准确率为 0.31。测试来自论文定义的 Activity 队列，结果应结合该队列与标签构造方式解读。文本生成示例也包含错误内容。[论文第 3-5 节](https://arxiv.org/html/2506.09108v1)

**评注**

SensorLM 提供与语言连接的建模路线。其关系应与 [LSM-1、LSM-2 和 SensorFM](longitudinal_wearable_models.md) 的数值表征路线分别讨论。迁移到原始波形或其他设备，需要重新定义特征提取与文本配对过程。

---

## 临床筛查应用

### AI-PPG-ACC-HTN

Google Research / Beth Israel Deaconess Medical Center / Harvard Medical School · Nature 2026 · [论文](https://doi.org/10.1038/s41586-026-11336-3) · [作者介绍](https://research.google/blog/detecting-signs-of-hypertension-using-wearable-sensors/)

![AI-PPG-ACC-HTN 的波形编码、跨日汇聚与高血压分类](../figures/ai-ppg-acc-htn/overview.png)

图源：Di Achille et al., *Opportunistically Detecting Signs of Hypertension on a Consumer Smartwatch*，Fig. 1A（[medRxiv v1，2025-12-15](https://www.medrxiv.org/content/10.64898/2025.12.10.25341972v1)），直接裁剪预印本。

该研究利用消费级手表的原始 PPG 与加速度计（ACC）波形，识别多日佩戴数据反映的高血压状态。预测输出为个体高血压概率，无需个人袖带校准；监督标签与临床验证仍依赖袖带测量。论文于 2026 年 11 月 5 日以 Nature 接受稿发表，之前的 [medRxiv 版本](https://doi.org/10.64898/2025.12.10.25341972)为同一研究。

**方法**

- **波形预训练**：在多个自由生活研究汇集的 2,109 人、492,347 小时无标签数据上训练一维 CNN。输入为同步的 15 秒 PPG 与 ACC 模长片段，输出 256 维表示。同一人不同时刻的联合片段作为正样本，不同人的片段作为负样本，采用受试者对比学习；PPG 与 ACC 本身不是一对跨模态正样本。预印本实现采用约 5.1M 参数的 EfficientNet-B1。[预印本 Methods](https://www.medrxiv.org/content/10.64898/2025.12.10.25341972v1)
- **个体汇聚**：先按日内小时跨天平均有效片段表示，再平均小时表示，得到个体向量；拼接标准化身高后形成 257 维输入，以 L2 正则化逻辑回归分类。ACC 同时提供运动和心冲击图（BCG）相关信息。
- **参考标签**：以 24 小时动态血压监测（ABPM）的平均收缩压 ≥130 mmHg 或舒张压 ≥80 mmHg 定义高血压。该任务是状态筛查，输出不包含逐时刻的收缩压或舒张压估计。[方法与伪代码](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11336-3/MediaObjects/41586_2026_11336_MOESM1_ESM.pdf)

**临床结果**

美国五中心独立前瞻研究招募 296 人，最终分析 196 人；参与者无已知心血管疾病且未服用降压药。使用 Pixel Watch 3 进行约 7 天自由生活佩戴，以 ABPM 为参考。独立验证 AUROC 为 0.856；初筛工作点结果如下，括号内为 95% 置信区间。[Nature 论文](https://doi.org/10.1038/s41586-026-11336-3) · [研究报告](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11336-3/MediaObjects/41586_2026_11336_MOESM2_ESM.pdf)

| 指标 | [**AI-PPG-ACC-HTN**](#ai-ppg-acc-htn) | 初次诊室血压筛查 |
| :--- | :--- | :--- |
| 敏感性 | 65.8%（54.0%-76.3%） | 55.3%（43.4%-66.7%） |
| 特异性 | 90.0%（83.2%-94.7%） | 90.0%（83.2%-94.7%） |
| 阳性预测值 | 80.6%（68.6%-89.6%） | 77.8%（64.4%-88.0%） |

七天观察下仍有约三分之一的 ABPM 阳性者未被模型检出；阳性预测值还随目标人群患病率变化。招募者与最终分析者之间的差额涉及 ABPM、手表数据缺失或记录不足。作者在同行评议回复中报告，验证队列仅 58.3% 的被动片段达到 SQI >0.5；该数值为片段有效率，不是受试者覆盖率，也不适用于换算预训练时长。[同行评议与作者回复](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11336-3/MediaObjects/41586_2026_11336_MOESM3_ESM.pdf)

**与 WavesFM 的关系**

[WavesFM](longitudinal_wearable_models.md#wavesfm) 与该研究有多位共同作者，并连接到同一 Health Guardian 血压趋势功能：Google 产品介绍明确链接 WavesFM，同段的临床验证链接指向这篇高血压预印本；Nature 作者介绍也说明该研究帮助形成该功能。高血压预印本发表于 2025 年 12 月，早于 2026 年 5 月公开的 WavesFM。[产品介绍](https://blog.google/products-and-platforms/products/google-health/pixel-watch-health-guardian/) · [作者介绍](https://research.google/blog/detecting-signs-of-hypertension-using-wearable-sensors/)

| 比较项 | [**AI-PPG-ACC-HTN**](#ai-ppg-acc-htn) | [**WavesFM**](longitudinal_wearable_models.md#wavesfm) |
| :--- | :--- | :--- |
| 局部编码与目标 | 预印本为 EfficientNet-B1，约 5.1M 参数；15 秒 PPG＋ACC，受试者对比学习 | EfficientNet-B7，15 秒 PPG＋ACC；第一阶段受试者对比学习 |
| 跨日处理 | 按日内小时跨日取均值，再汇为个体表示；身高加逻辑回归 | 5 分钟表示组成一周序列；6 层 Transformer，第二阶段掩码预测被遮挡的表示 |
| 预训练规模 | 2,109 人、492,347 小时 | 第一阶段约 32.4 万人、680 万小时；第二阶段为其中约 1 万人的纵向子集、530 万小时 |
| 评测对象与结果 | ABPM 标签；独立前瞻验证 196 人，AUROC 0.856 | 58 项个体级二分类任务，主要为自报信息；平均 AUROC 0.766 |
| 论文与复现资源 | [论文](https://doi.org/10.1038/s41586-026-11336-3)及补充伪代码；临床汇总数据可申请 | [论文](https://arxiv.org/abs/2605.09173)；官方代码与权重获取方式尚不明确 |

两者共享短波形对比预训练思路，WavesFM 另学习跨日时间结构。其第一阶段从约 32.4 万人中每人抽取 5,000 个 15 秒片段；第二阶段使用纵向子集，两阶段时长不能相加为独立数据总量。相近的输入规格与不同的数据池并不矛盾。论文没有报告两项研究之间的权重继承关系，也没有固定数据、标签与评测队列比较预训练扩容和时序编码各自的收益。[WavesFM 第 3-4 节与附录 B](https://arxiv.org/html/2605.09173v1)

**评注与资源**

这项工作的价值在于把自监督波形表征、跨日汇聚与 ABPM 参考的前瞻验证连接起来。它提供特定筛查任务的证据；治疗中的血压变化监测与其他疾病迁移仍需各自评测。补充中的 UK Biobank 分析使用另训的 PPG 单模态模型和指端波形，属于不同模型、输入及结局分析，应与腕部 PPG＋ACC 筛查结果分别阅读。

研究报告说明临床人口学信息、各方法的平均血压、模型分数和预测可申请获取，UK Biobank 数据按其申请流程访问。补充提供伪代码，完整训练实现、原始手表波形与预训练权重的公开获取方式尚不明确。[数据与代码说明](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11336-3/MediaObjects/41586_2026_11336_MOESM2_ESM.pdf)

---

## 6. 核心基础模型横向对比矩阵

以下分别比较脉搏波模型与其他穿戴多模态模型：

### 表 1：脉搏波与心血管多模态基础模型

| 维⁠度 / 特⁠征 | [**PaPaGei**](#papagei) | [**Pulse-PPG**](#pulse-ppg) | [**AnyPPG**](#anyppg) | [**PPGFlowECG**](#ppgflowecg) | [**UniCardio**](#unicardio) | Samsung [**xMAE**](#xmae) / [**HiMAE**](#himae) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **机⁠构⁠团⁠队** | Nokia Bell Labs | UIUC / 孟菲斯大学 | 北京大学数字健康实验室 | 北京大学数字健康实验室 | 清华大学 / 安贞医院 | Samsung Research / UCLA |
| **核⁠心⁠模⁠态** | 单通道 PPG | 腕部高噪 PPG | PPG (心电引导) | PPG → 诊断级 ECG | PPG + ECG + 动脉血压 (BP) | PPG → 虚拟 ECG / 绿光 PPG |
| **预⁠训⁠练⁠规⁠模** | 5.7 万小时 (10 个公开集) | 5.5 万小时 (野外 100 天) | >100,000 小时同步数据 | 千万级配对 (MC-MED 11.8 万人) | 339 小时三模态全时程 | xMAE 9.4k h / HiMAE 8 万 h (4.7 万人) |
| **网⁠络⁠骨⁠干** | ResNet1D-MoE | 12 层 1D-ResNet | Net1D 1D-ResNet 双分支 | CardioAlign + Rectified Flow | 多模态扩散 DiT | xMAE 跨模态 / HiMAE 1D U-Net (0.31M) |
| **自⁠监⁠督⁠目⁠标** | 形态引导对比学习 | 连续相对对比 (RelCon) | 跨模态深层 InfoNCE 对比 | 潜空间分布对齐 + 整流流生成 | 条件扩散去噪 + 持续学习 | 跨模态重构 / 混合掩码 (80% MAE) |
| **抗⁠伪⁠影⁠机⁠制** | 形态过滤配对 | 结合运动强度的软对比 | 中枢心电无伪影电信号锚定 | 参数绑定潜空间生理不变量 | 多模态互信息互补生成 | 严格三道 SQI (偏度 + 散度 + 模板) |
| **部⁠署⁠延⁠迟** | 端侧轻量 (约 1.5M) | 端侧中等 (约 2M) | 端侧单分支 (约 5.85M) | 1～4 步极速 ODE (<0.1 s) | 极低增量 (约 0.3M / 模态) | 极低 (HiMAE 手表 CPU 0.99 ms) |
| **开⁠源⁠状⁠态** | 代码 + Zenodo 权重 | 代码 + Zenodo 权重 | 代码开源 (GitHub) | 代码开源 (GitHub) | 论文公开 / 代码开源中 | xMAE 闭源 / HiMAE 代码开源 |

### 表 2：全传感器、空间运动与时序语言多模态基础模型

| 维⁠度 / 特⁠征 | [**SensorFM**](#sensorfm) | [**SensorLM**](#sensorlm) | [**OpenMHC**](#openmhc) (WBM/LSM) | [**PPG-LM**](#ppg-lm) | [**PPG-Distill**](#ppg-distill) | [**SleepFM-1**](sleep_models.md#sleepfm) / [**SleepFM-2**](sleep_models.md#sleepfm-2) | Huawei [**Mantis**](general_tsfm.md#mantis) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **机⁠构⁠团⁠队** | Google Research | Google Research / DeepMind | 斯坦福大学 / 帝国理工 | Emory / UCLA / Google | Emory University | 斯坦福大学医学院 | 华为诺亚方舟实验室 |
| **核⁠心⁠模⁠态** | 五类传感器派生的 34 个分钟级特征 | 五类传感器派生的 26 个分钟级特征 | 19 通道腕部 + 169 维变量 | PPG + 结构化临床语言 | 腕戴 PPG | PSG + 腕部 PPG/ACC 代理桥 | 多变量 (ACC / 生理) |
| **预⁠训⁠练⁠规⁠模** | 500 万人，超 20 亿多模态数据小时 | 5,970 万小时 (10.3 万人) | >6,700 万小时 (1.2 万人) | 73,700 小时 (MC-MED 3.6 万人) | 多任务穿戴语料 | 200+ 万小时 (23.5 万人) | 多领域通用分类语料 |
| **网⁠络⁠骨⁠干** | ViT-1D MAE + AIM | ViT 编码器 + CoCa | WBM / LSM-2 / Chronos-2 | Patch-Conv1D + 6 层 Trans (12.7M) | 紧凑 1D 学生网络 | 2.57M LLaMA Transformer | 8M ViT-1D + TGU |
| **自⁠监⁠督⁠目⁠标** | AIM 缺失感知重构 | CoCa 对比对齐 + 自回归生成 | 多任务表征 + 自回归预测 | CoCa 对称对比 + 物理 RoPE 聚合 | 多尺度三级知识蒸馏 | LOO-CL 对比 + 局部 MAE | 几何自监督对比学习 |
| **抗⁠伪⁠影⁠机⁠制** | 显式建模真实缺失 | 多特征与文本联合建模 | 真实野外全生命周期滤波 | 严格 SQI 分层 + Content-Key 过滤 | 结构化节律形态迁移 | 多器官互信息 + 物理代理桥 | 多尺度差分局部卷积 |
| **部⁠署⁠延⁠迟** | 部署延迟尚不明确 | 端侧实测延迟尚不明确 | 端云协同评测基准 | 极轻量 (波形塔 12.7M，单卡极速) | 极低 (内存降 19×) | 冻结编码器 (轻量 2.57M) | 端侧极低 (约 19.8 ms) |
| **开⁠源⁠状⁠态** | 原作者代码与权重获取方式尚不明确 | 代码开源 (GitHub) | 代码 + 权重 + 基准开源 | 论文公开 (arXiv:2609.33516) | 代码开源 (GitHub) | 临床版代码与权重可得；二代代码入口在 2026-11-04 返回 404 | 代码与权重开源 (HF) |

---

## 7. 对自建手表大模型 (Watch-LSM) 的工程架构启示

本文提炼的端侧生理表征架构与抗伪影工程实现已落地于开源实验子仓库：[**Watch_LSM**](https://github.com/tujy859/Watch_LSM)。基于上述顶会与工业界成果，构建生产级智能手表生理基础模型应遵循以下八条准则：

1. **物理时序等长分块 (Physical-Time Patch Tokenization)**：
   - 避免使用任意重采样抹平采样率。定义固定物理时长（例如 $\Delta t = 0.25\text{ s}$），PPG 采 16 点、ACC 采 8 点，分别通过模态专用 Conv1d 投影为等长的 Patch Token 序列。
2. **双流交叉消除运动伪影 (Dual-Stream Cross-Attention)**：
   - 将 ACC 流作为强抗噪的“运动参考基准”，通过交叉注意力（Cross-Attention）自适应指引 PPG 流衰减由手臂甩动引起的同频步频谐波。
3. **复合损失约束**：
   - 单纯依赖 MAE 容易重建出平滑模糊波形，必须结合频域保真损失（$\mathcal{L}_{\text{Spectral}}$）以保全脉搏重搏切迹与心跳间期微形态。
4. **两阶段多尺度解耦 (Hierarchical Decoupling)**：
   - 吸收 HiMAE 的强生物物理局部偏置：采用轻量 1D 卷积 U-Net（<1M 参数、<1 ms 延迟）充当秒级底层生理 Tokenizer，将 10 秒原始高频波形提炼为紧凑的生理表征，再在外层级联长程状态空间（Mamba / Transformer）建模分钟至昼夜节律，实现兼顾手表端侧部署与长时程生理表征的平衡。
5. **吸收 PPG-LM 的连续时间 RoPE 与多时间尺度对齐**：
   - 用户佩戴智能手表存在大量洗澡、充电、运动暂停导致的断流与不规则采样。借鉴 PPG-LM 的**连续物理时间 RoPE**（将旋转角度绑定在真实物理分钟差上）与 **Perceiver 时间锚点潜变量探针**，可在不进行插值伪造数据的前提下实现优雅的 24 小时任意长度时序聚合。
6. **吸收 SensorLM 的全传感器异构接入与自底向上分层打标流水线**：
   - 参考 SensorLM 对分钟级派生特征的分块编码，先明确设备侧特征定义与时间聚合方式。
   - 复用其统计级 → 结构级 → 语义级三层语料自动化生成流程，在无标注海量手表数据上低成本构建用于多模态对齐的高质量指令语料。
7. **吸收 UniCardio 的动态模态接入与防遗忘思想**：
   - 采用轻量化模态独立编码器结合任务注意力掩码，让用户在增删传感器（如外接胸带、贴片或脱下表带）时免于全模型重训。
8. **判别与生成解耦**：
   - 端侧日常活动分类与心律失常筛查优先采用 Mantis 式判别骨干；而高精度连续生命体征（实时心率、血压波形、虚拟心电）追踪则采用双流生成式重构或扩散骨干。

---

## 8. 核心文献与资源汇总

| 项⁠目 / 论⁠文⁠名⁠称 | 主⁠要⁠机⁠构 | 发⁠表⁠情⁠况 | 核⁠心⁠定⁠位⁠与⁠资⁠源 |
| :--- | :--- | :--- | :--- |
| [**PPG 深度学习范围综述**](#ppg-深度学习范围综述) | 北京大学 / HeartVoice | Health Data Science 2026 | 460 篇接触式 PPG 研究的任务、模型与数据梳理 · [论文](https://doi.org/10.34133/hds.0474) · [文献清单](https://github.com/Ngk03/DL_PPG_Review) |
| [**无袖带血压估计综述**](#无袖带血压估计) | KAIST / 西北大学 / UC San Diego 等 | Nat Rev Cardiol 2025 | PPG 估压、袖带校准、跨人评测与临床验证 · [论文](https://doi.org/10.1038/s41569-025-01127-0) |
| [**AI-PPG-ACC-HTN**](#ai-ppg-acc-htn) | Google / BIDMC / Harvard | Nature 2026 | 自监督波形表征与多日高血压筛查，独立前瞻验证 196 人 · [论文](https://doi.org/10.1038/s41586-026-11336-3) |
| [**SensorFM**](#sensorfm) | Google / Fitbit Health AI | arXiv 2026 | 1 万亿分钟消费级穿戴多模态基座 · [论文](https://arxiv.org/abs/2605.22759) |
| [**PaPaGei**](#papagei) | Nokia Bell Labs | ICLR 2025 | 开源形态感知脉搏波基础模型 · [论文](https://arxiv.org/abs/2410.20542) · [代码](https://github.com/Nokia-Bell-Labs/papagei-foundation-model) |
| [**Pulse-PPG**](#pulse-ppg) | 孟菲斯大学 / UIUC | UbiComp 2025 | 野外非受限生活场景脉搏基座 · [代码](https://github.com/maxxu05/pulseppg) |
| [**HiMAE**](#himae) | Samsung Research / UCLA | ICLR 2026 | 手表端侧亚毫秒级分层掩码自编码基座 · [论文](https://arxiv.org/abs/2510.25785) · [代码](https://github.com/Simonlee711/HiMAE) |
| [**UniCardio**](#unicardio) | 清华大学 / 安贞医院 | Nat Mach Intell 2025/2026 | 统一心血管多模态扩散基础模型 · [论文](https://doi.org/10.1038/s42256-025-01147-y) · [代码](https://github.com/chen-zehua/UniCardio) |
| [**PPGFlowECG**](#ppgflowecg) | 北京大学健康医疗大数据国家研究院 | arXiv 2025-2026 | 潜空间整流流 PPG 转 ECG 跨模态生成 · [论文](https://arxiv.org/abs/2502.14856) · [代码](https://github.com/PKUDigitalHealth/PPGFlowECG) |
| [**AnyPPG**](#anyppg) | 北京大学健康医疗大数据国家研究院 | ACM SIGKDD 2026 | 心电引导预训练的光电多器官基座大模型 · [论文](https://arxiv.org/abs/2511.01747) · [代码](https://github.com/Ngk03/AnyPPG) |
| [**LingSante-Pulse**](#lingsante-pulse) | 蚂蚁集团 inclusionAI | arXiv 2026 | 同步信号对齐与通道条件化波形编码 · [论文](https://arxiv.org/abs/2611.27206) · [代码](https://github.com/inclusionAI/LingSante-Pulse) · [权重](https://huggingface.co/inclusionAI/LingSante-Pulse-1.0) |
| [**SigmaPPG**](#sigmappg) | 米兰理工大学 / 浙江大学 / Emory | ICML 2026 | 统计先验引导强化学习对抗掩码与向量量化 PPG 基座 · [论文](https://arxiv.org/abs/2601.21031) · [代码](https://github.com/ZonghengGuo/SigmaPPG) · [权重](https://huggingface.co/zonhengu/sigmappg) |
| [**PPG-Distill**](#ppg-distill) | Emory University | 2025 | 脉搏波基础模型多层次端侧知识蒸馏 · [代码](https://github.com/LingFengGold/PPG-Distill) |
| [**PpgAge**](#ppgage) | Apple Health | Nat Commun 2025 | 21.3 万人腕部脉搏波血管生物年龄研究 · [论文](https://doi.org/10.1038/s41467-025-64275-4) |
| [**OpenMHC**](#openmhc) | 斯坦福大学医学院 | arXiv 2026 | 6,700 万小时真实世界穿戴基础模型基准与生态 · [论文](https://arxiv.org/abs/2607.16235) · [代码](https://github.com/AshleyLab/OpenMHC) |
| [**PPG-LM**](#ppg-lm) | Emory / UCLA / Google | arXiv 2026 | 多时间尺度临床对齐脉搏-语言基础模型 · [论文](https://arxiv.org/abs/2609.33516) |
| [**SensorLM**](#sensorlm) | Google Research / DeepMind | NeurIPS 2025 | 5,970 万小时智能手表传感器-语言多模态基座 · [论文](https://arxiv.org/abs/2506.09108) · [代码](https://github.com/Google-Health/consumer-health-research/tree/main/sensorlm) |
| [**NormWear**](#normwear) | UMass Amherst | ACM HEALTH 2026（In Press） | 连续小波变换与任意通道融合可穿戴多模态基座 · [论文](https://arxiv.org/abs/2412.09758) · [代码](https://github.com/Mobile-Sensing-and-UbiComp-Laboratory/NormWear) |
| [**LIMU-BERT**](#limu-bert) | 南洋理工大学 (NTU) | ACM SenSys 2021 | 手腕三轴 IMU 空间运动表征模型 · [代码](https://github.com/dapowan/LIMU-BERT-Public) |
| [**PPG-Bench**](#ppg-bench) | Mannas AI | arXiv 2026 | 9 数据集 26 任务脉搏大模型大一统评测套件 · [论文](https://arxiv.org/abs/2610.13435) · [代码](https://github.com/mannas-ai/ppg-bench) |
| [**PPG 生物年龄横评**](#开源脉搏基础模型生物年龄横评) | Nabil Brag | arXiv 2026 | 脉搏基础模型血管生物年龄跨域评测基准 · [论文](https://arxiv.org/abs/2603.14030) · [代码](https://github.com/Misterbra/ppg-age-benchmark) |
