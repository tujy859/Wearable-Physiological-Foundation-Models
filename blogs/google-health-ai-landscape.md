# 从临床问诊到个人健康助手：Google 的健康 AI 研究脉络

> **导读**
>
> “最近白天总犯困。”在诊室里，医生需要追问症状、核对病史。在手表上，用户可能想知道，自己这两周究竟少睡了多久。沿着 Google 的几项研究看下去，同一个问题会牵涉四种不同的能力——问出缺失的信息、算清个人记录、估计未直接测量的指标，以及和用户商量一份可执行的计划。每一种能力都有自己的检验方法。

![临床与个人健康 AI 全景图，按使用场景和技术层次排列模型、智能体与产品](images/medical-personal-health-ai-landscape.webp)

*图 1　医疗与个人健康 AI 全景。沿行看同一场景中有哪些工具，沿列看同类工具如何服务不同的人。本文整理。[查看高清原图](images/medical-personal-health-ai-landscape.png)*

---

## 目录

- [两类场景与四层能力](#两类场景与四层能力)
- [临床问诊中，下一条信息从哪里来](#临床问诊中下一条信息从哪里来)
- [个人健康助手怎样读懂一份记录](#个人健康助手怎样读懂一份记录)
- [生理信号基础模型怎样接入健康助手](#生理信号基础模型怎样接入健康助手)
- [健康教练如何比较几种生活方案](#健康教练如何比较几种生活方案)
- [产品怎样连接个人端和医生端](#产品怎样连接个人端和医生端)
- [参考文献与精选开源项目](#参考文献与精选开源项目)

---

## 两类场景与四层能力

假设一位用户发现手表显示的睡眠时间少了半小时。助手可以先查最近两周的睡眠记录，看看变化集中在哪些晚上，是否恰好有几晚没戴表。如果用户又说，白天的困倦已经持续几个月，设备里最近两周的变化就只解释了问题的一部分。症状从何时开始、期间发生过什么变化，还得问本人。

图 1 上下两行的区别，首先在于**谁掌握了回答问题所需的信息**。门诊里，患者可以补充症状，医生可以查阅病历、做检查。个人健康助手能看到很长的生活记录，却未必知道上周刚开始轮夜班。能否发现这段空白，会影响系统接下来该查数据、问人，还是把问题交给医生。

再沿图的横轴看，从信号到用户手中的产品，中间有四类工作。

| 层次 | 临床中的例子 | 个人健康中的例子 | 要检验的问题 |
| :--- | :--- | :--- | :--- |
| 感知与表征 | MedSigLIP 编码医学图像，HeAR 编码呼吸等声音 | LSM、SensorFM 和 WavesFM 编码穿戴记录 | 从原始记录中能提取哪些有用信息？ |
| 领域语言模型 | Med-PaLM 回答医学问题 | PH-LLM 解读睡眠和运动数据 | 能否把专业知识用到具体个案？ |
| 智能体 | AMIE 追问病史，MAI-DxO 选择检查 | PHIA 运行代码，PHA 协调多个角色 | 能否识别缺少的信息并选择下一步？ |
| 产品 | 医生工作台支持循证检索 | 健康助手提供对话、趋势报告和计划 | 用户看到什么，谁能复核，谁来接手？ |

这些研究之间有交集。图中的 [HealthBench](https://openai.com/index/healthbench/) 就是一套跨场景的健康对话评测基准。医生为具体对话写出评分细则，评价回答是否准确、能否处理信息不足等问题。用这类量表评价解释质量时，还要另行核对回答引用的个人数据算得对不对。

## 临床问诊中，下一条信息从哪里来

### 从医学问答到模拟问诊

[Med-PaLM](https://doi.org/10.1038/s41586-023-06291-2) 研究把医学考试题、医学文献问答和消费者提出的健康问题放在一起评估。做一道选择题时，题干已经给出了可以依据的线索。到了诊室，病人往往只说了一句“最近总犯困”。问“哪天开始的”和问“昨晚睡了多久”，会引出不同的病史。

Google 的 [AMIE](https://doi.org/10.1038/s41586-025-08866-7)（Articulate Medical Intelligence Explorer）把获取线索的过程也纳入了训练。模型在模拟对话中分别扮演医生和患者，另一个角色依据病例设定审阅问诊过程，指出漏问的病史和可以改进的表达。模型再根据反馈重做这一轮问诊。

研究团队请受过训练的标准化病人按 159 个病例设定，分别和 AMIE、基层医生进行文字交流。专科医生根据对话记录与候选诊断评分，标准化病人则从自己的体验出发评价沟通。研究者由此能分开考察两件事——系统收集的线索是否足以支持判断，患者是否觉得自己的问题得到了回应。双方都通过文字交流，查体和面对面观察没有进入这场比较。

### 接诊医生看过对话后，哪些信息派上了用场

在随后发表于《柳叶刀》的[前瞻性研究](https://pubmed.ncbi.nlm.nih.gov/42849491/)中，114 名患者入组，98 人完成了与 AMIE 的对话和医生接诊。临床人员实时监督对话，接诊医生可以在看诊前阅读记录。研究者在就诊后收回了涉及 60 次就诊的医生问卷，其中有 44 次，医生在接诊前看过记录，医生认为这份记录在 **33 次就诊**中帮助自己做了准备。

![AMIE 门诊研究从 114 人入组到 44 例诊前查阅和 33 例肯定反馈的逐层人数](images/amie-visit-counts.svg)

*图 2　接诊医生在诊前查阅过记录的 44 次就诊构成了最后一项比例的分母。根据 [Brodeur 等的门诊研究](https://doi.org/10.1016/S0140-6736(26)01535-7)绘制。*

这里的 75% 来自 33 除以 44。它反映阅读记录后的使用感受。若要知道系统能为整个门诊节省多少时间，还要把医生来不及打开记录、看完需要复核、患者需要补充说明的情况都算进去。

[研究团队的访谈](https://research.google/blog/exploring-the-feasibility-of-conversational-diagnostic-ai-in-a-real-world-clinical-study/)解释了记录能帮上什么忙。部分医生可以先向患者确认已采集的信息，把更多问诊时间留给共同讨论。另一方面，医生在处置方案的可行性和成本方面表现更好。接诊时，医生能够查看病历并做体格检查，也更了解本地哪些检查和后续服务容易安排。

### 每次多查一项，都有成本

微软的 [MAI-DxO](https://doi.org/10.1126/science.aeh7930) 把这个问题进一步拆成连续决策。研究者将病例改写成可交互的[序贯诊断评测 SDBench](https://microsoft.github.io/sdbench/)。系统最初只能看到一小段病情描述，此后每一轮都要决定继续询问、申请检查，或提交诊断。评测程序按请求返回相应信息，并累计费用。

设想两套系统最终给出同一诊断。一套在问清病史后只申请一项有针对性的检查，另一套先把所有可能的检查都开一遍。只比较最终答案，两套系统得分相同。把检查项目和成本记下来，才看得出它们使用证据的方式有多大差别。

正式研究同时采用了《新英格兰医学杂志》的 304 个复杂病例和 MIMIC-IV-ED 的急诊病例。前者经过教学性筛选，后者更接近日常急诊的病种分布。阅读[论文与评测实现](https://github.com/microsoft/sdbench)时，应先确定采用了哪组病例、允许使用哪些外部资料、检查成本如何计入，再比较准确率。

## 个人健康助手怎样读懂一份记录

### PH-LLM 如何把知识用到个人记录上

Google 的[个人健康大语言模型 PH-LLM](https://doi.org/10.1038/s41591-025-03888-0) 在 Gemini 基础上微调。研究者把连续多天的睡眠和活动记录按天汇总，交给模型解读。读懂一份记录，既要知道某个指标通常代表什么，也要能在许多数值里找出跟这位用户的提问有关的变化。

![PH-LLM 的个人健康案例、专业知识题和用户自报结果预测](images/ph-llm-study.png)

*图 3　PH-LLM 的三类评测分别考察个案解读、专业知识和预测自报结果的能力。图源为 [Nature Medicine 研究简报图 1](https://doi.org/10.1038/s41591-025-03988-x)。*

在睡眠医学和体适能选择题上，PH-LLM 的准确率分别为 79% 和 88%，参与答题的专家样本分别为 76% 和 71%。换成 857 个真实穿戴案例，运动指导的表现接近专家，睡眠解读优于微调前的 Gemini，平均评分仍低于专家。第三类任务又换了一个评价对象，研究者用参与者自己报告的睡眠困扰来检验模型预测。

同一个人可能每天都睡足七小时，却觉得醒来后仍然疲惫。手表给出的睡眠时长和本人报告的恢复感回答了不同的问题。知道睡眠医学知识、看懂手表记录、预测本人感受，这三项能力需要分别检验。

### PHIA 怎样核对“最近两周”的变化

如果用户问“我的静息心率最近降了吗”，助手得先决定哪两段时间可以比较。Google 的[个人健康洞察智能体 PHIA](https://doi.org/10.1038/s41467-025-67922-y) 可以规划计算步骤，生成并执行 Python 代码，读取返回结果，再决定是否需要补算或检索文献。

![PHIA 从用户提问出发，规划查询、执行代码并根据计算结果检索资料](images/phia-workflow.png)

*图 4　顺着右侧的例子读，PHIA 先用代码比较两周的静息心率，再检索运动建议。图源为 [PHIA 预印本图 1](https://arxiv.org/abs/2406.06464)。*

下面用一组假设数据说明，为什么代码运行成功后还值得多查一步。两周里，每个工作日的静息心率都是 66 次/分，休息日都是 60 次/分。第二周周末没有戴表，连续两天没有记录。

| 比较方式 | 第一周 | 第二周 | 看起来发生了什么 |
| :--- | :--- | :--- | :--- |
| 对全部有效日取平均 | 7 天，64.3 次/分 | 5 天，66.0 次/分 | 均值升高 1.7 次/分 |
| 只比较两周都有记录的工作日 | 5 天，66.0 次/分 | 5 天，66.0 次/分 | 工作日均值持平 |

两个结果在算术上都成立。第二周恰好少了数值较低的两天，两周均值的差别完全可以由记录覆盖范围解释。此时最有帮助的回答是“能对上的五个工作日没有变化，第二周周末缺记录，暂时无法比较完整两周”。只报一个上升幅度，容易把佩戴习惯的改变读成身体状态的改变。

[PHIA 的客观题实验](https://arxiv.org/abs/2406.06464)让三种方法回答相同类型的数值问题。直接用文本推理，准确率为 21.6%。一次生成代码并执行，准确率提高到 74.4%。允许模型查看中间结果、继续执行，准确率达到 84.2%。前一步提高了 52.8 个百分点，后一步再提高 9.8 个百分点。对这组题而言，最大的一步改进来自把运算交给程序。

开放式问题的评价更细。研究者另选了 172 个问题，由标注者逐条评价推理过程和回答质量。正式论文还单独统计了代码出错后的恢复情况。程序抛出错误时，智能体可能读到报错并改写代码。像表中这样选错比较范围，程序照样会返回一个合法的均值，只有检查纳入了哪些日期，才看得出问题。

### PHA 怎样处理用户补充的信息

再回到开头那位白天犯困的用户。助手查到工作日比上月少睡了四十分钟，准备建议他提前上床。用户补充说“我现在每周有三天上晚班”。这时，应当重新按班次分组，先弄清楚睡眠缩短集中在晚班后，还是也出现在休息日。

[个人健康智能体 PHA](https://doi.org/10.1038/s41586-026-11161-8) 把这类协作交给协调器。它按当前问题选择主责和辅助角色，汇总计算与解释，检查回复并更新对话记忆。下一轮有了新的生活限制，可以再把问题交给数据分析角色。

![PHA 中的协调器、数据科学专家、领域专家和健康教练，以及各角色的评测维度](images/pha-roles.png)

*图 5　上半部分是问题分派和回答流程，下半部分列出三个角色各自接受的评测。图源为 [PHA 预印本图 1b](https://arxiv.org/abs/2508.20148)。*

| 角色 | 接到晚班信息后要做什么 | 需要留下的依据 |
| :--- | :--- | :--- |
| 数据科学智能体 | 按班次重新统计睡眠，检查跨午夜的记录算在哪一天 | 参与比较的日期、有效夜数、计算结果 |
| 领域专家智能体 | 分开解释睡眠时长、作息规律和白天困倦 | 数据能说明的变化，以及还需要询问的信息 |
| 健康教练智能体 | 了解通勤、起床时间和能调整的班次 | 用户愿意尝试的安排和下次回顾的指标 |

正式论文以 WEAR-ME 研究中 1,165 名参与者的穿戴记录、问卷和血液检查为基础，设计了 11 项评测。其中一项专门比较组织方式。研究者让三套系统获得相同的人物资料，使用同系列的 Gemini 模型。45 名用户依据给定人物的情况与系统多轮交谈，再对体验排序。

| 组织方式 | 一轮里如何协作 | 列为总体首选的人数 |
| :--- | :--- | ---: |
| 动态协作的 PHA | 由协调器选择主责和辅助角色，按需协作 | 21/45（46.7%） |
| 并行的多智能体 | 三个角色分别作答，再汇总 | 13/45（28.9%） |
| 单智能体 PHIA 基线 | 由同一个智能体分析并作答 | 11/45（24.4%） |

比较前两行就能看出协作方式的影响。两种系统都有三名专长不同的成员，相差的是谁先处理问题，以及其他成员能否根据已有结果继续工作。用户给出的排名反映了这种协作在对话中的体验。想自己试验，可以从 [PHA 官方代码](https://github.com/Google-Health/consumer-health-research/tree/main/personal_health_agent)中的合成案例入手，给同一位虚拟用户补充一条晚班信息，观察协调器会不会重新请求计算。

## 生理信号基础模型怎样接入健康助手

### 谁来估计手表没有直接测到的指标

算出两周的平均静息心率，只需要按日期筛选和求平均。要估计一个人的代谢状况，就需要一批同时具有穿戴记录和相应检查结果的人，先了解两类数据之间有哪些稳定的联系。[SensorFM](https://arxiv.org/abs/2605.22759) 的研究把这个问题分成了三步。

第一步，研究者用 500 万人的穿戴数据训练编码器。它每次处理 24 小时、34 个分钟级特征，学习根据上下文恢复被遮住的观测值。第二步，把同一人的有效特征汇总，接上针对具体任务训练的小模型，论文称为“预测头”。不同预测头可以共用一个编码器，分别估计年龄、体重指数或某种健康状态。

![SensorFM 的分钟级数据、掩码训练和多项下游任务](../docs/figures/sensorfm/overview.png)

*图 6　先从大量无标签记录中学习表征，再用有标签的样本评价具体任务。图源为 [SensorFM 图 1](https://arxiv.org/abs/2605.22759)。*

论文里有两处用到了语言模型，很容易混在一起。开发预测头时，语言模型扮演多个并行改进方案的“学生”，拿到训练和验证数据后反复编写候选建模代码、按验证集分数迭代优化。到了第三步，面向用户的健康助手拿到的是已经训练好的预测头给出的结果，再将它们和日常指标一起写进摘要。前者在做模型开发（图 7），后者在组织回答（图 8）。

![SensorFM 用大语言模型多轮编写和迭代下游预测头代码，并按验证集分数协作优化](../docs/figures/sensorfm/prediction-head-search.png)

*图 7　SensorFM 下游预测头的自动搜索流程：多个语言模型代理按验证集得分迭代生成建模代码并交换改进思路。图源：[SensorFM 论文 Fig. 2（arXiv:2605.22759v3）](https://arxiv.org/abs/2605.22759v3)。*

![SensorFM 的预测头输出年龄和多项概率，Gemini 结合用户问题撰写摘要](images/sensorfm-health-agent.png)

*图 8　图中列出的年龄和概率是作者用来说明信息如何传递的示例值。图源：[SensorFM 论文 Fig. 3a（arXiv:2605.22759v3）](https://arxiv.org/abs/2605.22759v3)。*

图中用户的实际年龄是 38 岁，预测年龄是 46 岁。模型还给出了高血压和胰岛素抵抗的概率。这里有一个容易被忽视的区别。预测头拟合的是年龄标签，两个年龄相差八岁，并不能直接解释成这个人已经“衰老了八年”。同样，模型对某项健康状态给出的概率，也不能当作一次血压测量或化验结果写进病历。

### 1,860 次医生评分是怎样得到的

研究者给同一位参与者写了三份摘要。第一份只提供人口学资料和日常穿戴指标，第二份加上可获得的实测代谢指标，第三份加上 SensorFM 的预测。医生看到的是打乱顺序、隐去生成条件的回答，手头另有用于核对的个人资料和代谢检查结果。

31 人各有 3 份摘要，共 93 份。4 名医生分别从背景理解、个性化程度、依据是否充分、相关性和潜在伤害 5 个维度打分。因此，每组有 31 × 4 × 5 = 620 个评分，三组共 1,860 个。**同一份摘要会贡献 20 个评分**，研究涉及的人数仍然是 31。

![SensorFM 健康摘要的临床医生盲评实验设计、五维雷达图以及三种输入条件下的 620 次评分分布](../docs/figures/sensorfm/clinician-ratings.png)

*图 9　上半部分展示 31 名参与者、3 组输入、4 名医生与 5 个维度的盲评流程，下方给出 5 维雷达图和每组 620 次评分的分布：加入 SensorFM 预测后，满分从 223 次增至 403 次。图源：[SensorFM 论文 Fig. 3b-c（arXiv:2605.22759v3）](https://arxiv.org/abs/2605.22759v3)。*

论文报告，加入模型预测后，五个维度的评分均高于只看日常指标的基线。预测组和实测组之间的差异没有达到统计显著。这里比较的是**医生怎样评价最后写出的摘要**。要判断某个预测头能否准确识别一种疾病，还得把每个人的预测和对应的检查结果逐一比对。即使两份摘要读起来一样有用，这两项评价也可能给出不同的答案。

## 健康教练如何比较几种生活方案

用户常常还想多问一步。“如果我只能改一件事，是多走一点，还是多睡一会儿？”前面的系统可以整理过去发生的变化。[SensorWM](https://arxiv.org/abs/2611.08568) 的研究则尝试把几份候选计划分别代入模型，推演未来 12 周的变化。

![SensorWM 从已有的周级状态和每周行为目标推演后续生理轨迹](../docs/figures/sensorwm/architecture.png)

*图 10　下方的步数、睡眠和心肺运动时长是给定的行为条件，右侧的后续状态由模型逐周推演。图源：[SensorWM 论文 Fig. 3a（arXiv:2611.08568）](https://arxiv.org/abs/2611.08568)。*

研究者先用两周的真实观测初始化模型，再让它模拟不同的行为安排。每条轨迹都对应一个健康年龄评分，还要结合这个人过往的行为波动，估计改变习惯的难度。图 11（原论文 Fig. 4d）给出了高依从性与低依从性两类用户的对比：右侧那位低依从性参与者在模型里最多可以让健康年龄下降 6.7 岁，但加入历史习惯的执行难度惩罚后，系统最终推荐的是预计下降 1.3 岁的方案。两个数字都是模拟结果，差别来自规划时对“理论收益”与“现实可行性”的权衡。

![SensorWM 反事实健康教练的轨迹模拟、可行性约束优化公式以及高低依从性用户的 12 周健康年龄曲线对比](../docs/figures/sensorwm/coaching-plans.png)

*图 11　系统先用 SensorWM 推演多条候选轨迹（a），再按历史行为波动施加可行性惩罚（b）并筛查安全性（c），在依从性较低的用户上主动放弃极端激进的方案（d）。图源：[SensorWM 论文 Fig. 4a-d（arXiv:2611.08568）](https://arxiv.org/abs/2611.08568)。*

研究者随后请五名生活方式教练盲评 49 对方案。每一对都来自同一个人，一份由常规教练系统生成，另一份结合了轨迹模拟和方案筛选。在 245 次配对评价中，教练有 175 次更喜欢后一份，占 71.4%。图 12 按五组 WEAR-ME 人群画像拆开了总体胜率与七项细粒度指标：结合轨迹模拟的方案在“轨迹可控性”（+24.0% 至 +54.0%）和“行为策略”（+18.0% 至 +42.2%）上优势最明显，但在部分画像上并非全线领先——例如 P3 组教练对“基线个性化”的评价反而低了 14.0 个百分点，P2 组医生对“12 周生理合理性”的评价也低了 6.0 个百分点。

![五组 WEAR-ME 画像下，反事实教练方案与常规方案的配对胜率及七项细粒度评测热力图](../docs/figures/sensorwm/coaching-preferences.png)

*图 12　左图展示五组画像中教练选择反事实方案的比例（P5 组共 45 次评价，其余各组 50 次），右图列出教练与医生在七项细粒度维度上的相对差值。图源：[SensorWM 论文 Fig. 5c（arXiv:2611.08568）](https://arxiv.org/abs/2611.08568)。*

教练评价中，差异较大的一项是计划有没有解释“照旧生活”和“改变习惯”可能带来的不同结果。研究者把轨迹预测、健康年龄评分和方案排序一起交给了教练系统。想知道预测模型单独贡献了多少，可以固定评分公式、候选计划和写作模型，只替换负责推演轨迹的部分。至于用户实际会坚持多久，还需要回到随访记录中寻找答案。

### 把几种评测放在一起看

| 研究 | 模型与工作方式 | 评测规模 | 结果衡量什么 | 原文与实现 |
| :--- | :--- | :--- | :--- | :--- |
| AMIE | 对话模型主动采集病史，医生监督诊前交流 | 159 个模拟病例，另有 98 名患者完成门诊流程 | 44 份诊前查阅过的记录中，33 份有助于准备问诊 | [模拟问诊](https://doi.org/10.1038/s41586-025-08866-7) · [门诊研究](https://pubmed.ncbi.nlm.nih.gov/42849491/) |
| PH-LLM | 微调 Gemini 解读按日汇总的记录 | 857 个案例，另有专业考试题 | 运动案例指导接近专家，睡眠医学选择题准确率 79% | [论文](https://doi.org/10.1038/s41591-025-03888-0) |
| PHIA | 语言模型反复运行代码并检索 | 4,000 个客观问题，另评 172 个开放问题 | 数值回答准确率 84.2% | [论文](https://doi.org/10.1038/s41467-025-67922-y) |
| [**PHA**](../docs/models/health_reasoning_llms.md#pha) | 协调器按需调用三类智能体 | 45 名用户参与三套系统的排序 | 21 人将动态协作系统列为总体首选 | [论文](https://doi.org/10.1038/s41586-026-11161-8) · [代码](https://github.com/Google-Health/consumer-health-research/tree/main/personal_health_agent) |
| [**SensorFM**](../docs/models/longitudinal_wearable_models.md#sensorfm) | 日级编码器与预测头为摘要提供额外信息 | 31 人、93 份摘要、4 名医生 | 加入预测后，620 次评分中有 403 次满分 | [论文](https://arxiv.org/abs/2605.22759) |
| [**SensorWM**](../docs/models/longitudinal_wearable_models.md#sensorwm) | 按周模拟行为方案，再交给语言模型写计划 | 49 对方案、5 名生活方式教练 | 教练在 71.4% 的比较中偏好结合模拟的方案 | [论文](https://arxiv.org/abs/2611.08568) |

## 产品怎样连接个人端和医生端

### 同一块表上的对话和月报

Google 在 Fitbit 个人健康教练的[研究说明](https://blog.google/products-and-platforms/devices/fitbit/research-behind-personal-health-coach-preview/)中列出了 PHA。用户打开 [Google Health Coach](https://blog.google/products-and-platforms/products/google-health/google-health-coach/)，可以讨论训练安排、询问睡眠变化，也能在下一轮补充自己的时间限制。这类交互适合把用户没法通过手表自动记录的信息补进来。

[Health Guardian](https://blog.google/products-and-platforms/products/google-health/pixel-watch-health-guardian/) 则持续分析数据，在月度摘要中给出趋势。Google 把血压趋势功能对应到 WavesFM，把胰岛素抵抗趋势对应到一项以 500 万人数据预训练的传感器基础模型。一个功能会用到多种时间尺度。设备可以按秒记录波形，编码器按天或按周独立处理，应用再按月展示变化。具体怎样从短片段得到长期表征，可以对照阅读[可穿戴生理时序基础模型的时间尺度与训练方法](wearable-foundation-model-time-scales.md)。

### 谁能复核个人端的回答

蚂蚁阿福提供了另一个观察角度。个人版的“拍皮肤”功能允许用户在收到 AI 回答后，[邀请医生复核并补充意见](https://xinwen.bjd.com.cn/content/s6a2f8275e4b03fa51a7fdcd5.html)。医生端的 [PC 工作台接入 UpToDate](https://www.thepaper.cn/newsDetail_forward_34534030)，帮助专业人员查询循证资料。前一个入口让医生看见具体用户的问题，后一个入口帮医生寻找可引用的证据。

![蚂蚁阿福医疗健康生态大会现场展示语言、多模态、预测和安全模型的分工](../docs/figures/lingsante-pulse/afu-launch.jpg)

*图 13　大会现场将 LingSante-Pulse 列在预测模型一栏。图片来自 [InfoQ 大会报道](https://www.infoq.cn/article/V7VOeFvEPLrHAN2EFmUa)，模型分工见[蚂蚁集团发布说明](https://www.antgroup.com/en/news-media/press-releases/1795402800000)。*

同场介绍的 [LingSante-Pulse](../docs/models/smartwatch_models.md#lingsante-pulse) 负责生理信号表征与风险预测。把它与问答、医生复核放在同一张图里，可以看清各自承担的工作。至于一份具体的手表报告会进入哪个医生工作台，仍取决于产品怎样获得授权、组织记录和安排复核。

回到开头那个例子。如果用户愿意把近况带去门诊，怎样的摘要能帮助医生尽快接着问？可以试着把下面三句话分别写清楚。

> **本人描述**　白天困倦已有数月，三周前开始轮晚班。
>
> **设备记录**　过去两周有 12 晚有效记录。睡眠缩短主要集中在晚班后，另有两晚未佩戴。
>
> **待核对**　困倦早于轮班出现。轮班前的睡眠情况怎样？休息日是否也有相同感受？

这是一份虚构的诊前摘要。最值得保留的细节是两个时间点的先后关系。只写“近期睡眠缩短，可能与轮班有关”，就会遗漏症状比轮班早了好几个月。临床问诊和个人健康助手真正能互相补充的地方，正是一个能追问这几个月的经历，另一个能把最近十二晚的记录交代清楚。

---

## 参考文献与精选开源项目

### 临床问答与诊前研究

1. **Med-PaLM** · Singhal K 等，[Large language models encode clinical knowledge](https://doi.org/10.1038/s41586-023-06291-2)，*Nature*，2023。
2. **AMIE 模拟问诊** · Tu T 等，[Towards conversational diagnostic artificial intelligence](https://doi.org/10.1038/s41586-025-08866-7)，*Nature*，2025。
3. **AMIE 门诊研究** · Brodeur PG 等，[Conversational diagnostic artificial intelligence in ambulatory primary care: a prospective feasibility study](https://doi.org/10.1016/S0140-6736(26)01535-7)，*The Lancet*，2026。[Google Research 研究解读](https://research.google/blog/exploring-the-feasibility-of-conversational-diagnostic-ai-in-a-real-world-clinical-study/)
4. **MAI-DxO** · Nori H 等，[Sequential diagnosis with language models](https://doi.org/10.1126/science.aeh7930)，*Science*，2026。[SDBench 说明](https://microsoft.github.io/sdbench/) · [评测代码和数据访问条件](https://github.com/microsoft/sdbench)
5. **HealthBench** · OpenAI，[HealthBench 健康对话评测集与评分标准](https://openai.com/index/healthbench/)，2025。

### 个人健康助手与生理模型

1. **PH-LLM** · Cosentino J 等，[A personal health large language model for sleep and fitness coaching](https://doi.org/10.1038/s41591-025-03888-0)，*Nature Medicine*，2025。[研究简报](https://doi.org/10.1038/s41591-025-03988-x)
2. **PHIA** · Merrill MA 等，[Transforming wearable data into personal health insights using large language model agents](https://doi.org/10.1038/s41467-025-67922-y)，*Nature Communications*，2026。[预印本与执行示例](https://arxiv.org/abs/2406.06464)
3. **PHA** · Heydari AA 等，[The anatomy of a personal health agent](https://doi.org/10.1038/s41586-026-11161-8)，*Nature*，2026。[系统架构](https://arxiv.org/abs/2508.20148) · [角色提示词、工具与合成案例](https://github.com/Google-Health/consumer-health-research/tree/main/personal_health_agent)
4. **SensorFM** · Narayanswamy G 等，[Towards a General Intelligence and Interface for Wearable Health Data](https://arxiv.org/abs/2605.22759v3)，arXiv，2026。第 2.5–2.6 节分别介绍预测头搜索和健康摘要实验。
5. **SensorWM** · Lee SA 等，[Personalized coaching via coachable health age and counterfactual wearable trajectories](https://arxiv.org/abs/2611.08568)，arXiv，2026。图 4–5 给出候选计划和配对评价。
6. **WavesFM** · Cao P 等，[Hierarchical Representation Learning for Longitudinal Wearable Sensor Waveforms](https://arxiv.org/abs/2605.09173)，arXiv，2026。

### 产品资料与大会报道

1. **Google 健康教练** · Google，[Fitbit 预览版背后的研究](https://blog.google/products-and-platforms/devices/fitbit/research-behind-personal-health-coach-preview/)，2025。[Google Health Coach 功能说明](https://blog.google/products-and-platforms/products/google-health/google-health-coach/)，2026。
2. **Health Guardian** · Google，[Pixel 与 Fitbit 的健康趋势功能与模型依据](https://blog.google/products-and-platforms/products/google-health/pixel-watch-health-guardian/)，2026。
3. **蚂蚁阿福** · 北京日报，[AI 回答医生把关，健康 AI 阿福试水人机协同](https://xinwen.bjd.com.cn/content/s6a2f8275e4b03fa51a7fdcd5.html)，2026。[澎湃新闻关于医生版和 UpToDate 的报道](https://www.thepaper.cn/newsDetail_forward_34534030)，2026。
4. **LingSante** · 蚂蚁集团，[医疗健康生态大会发布说明](https://www.antgroup.com/en/news-media/press-releases/1795402800000)，2026。[InfoQ 现场报道](https://www.infoq.cn/article/V7VOeFvEPLrHAN2EFmUa) · [Pulse 论文](https://arxiv.org/abs/2611.27206) · [推理代码](https://github.com/inclusionAI/LingSante-Pulse)

<small>本站收录于 <time>2026-12-06</time> · 修订于 <time>2026-12-09</time></small>

---

> **欢迎交流与共建**
> 本文由开源知识库项目 [Wearable-Physiological-Foundation-Models](https://github.com/tujy859/Wearable-Physiological-Foundation-Models) 整理策划。该项目持续追踪全球在智能手表、连续血糖监测（CGM）以及多模态生理健康基础模型领域的最新突破。如果您对可穿戴生理计算、时序健康基模与数字生物标志物有任何想法，欢迎在仓库提 Issue 交流！
