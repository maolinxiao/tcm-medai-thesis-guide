# 成中医智能医学｜硕士论文与选题指南

面向成都中医药大学智能医学学院同学的学生共建仓库。查往届论文、看前人怎么做实验，再按自己能拿到的数据选题。非学院官方平台。

**20 条本校中医药信息学题录 · 6 篇本校摘要级拆解 · 34 条外校题录**

[本校论文](#cdutcm-catalog) · [本校拆解](#thesis-teardowns) · [对读示例](#paired-reading) · [外校论文](#other-schools) · [选题与前沿](#research-tracks)

<a id="cdutcm"></a>

## 🎓 成都中医药大学

### 先读这几篇：从论文到实验

<a id="thesis-teardowns"></a>

以下为摘要级拆解；原论文发现与建议的新实验分开。每篇完整拆解都可点开查看，另有[四篇横向对照](teardowns/comparison.md)和[拆解总目录](teardowns/README.md)。

- **古籍图谱｜[罗基：从《伤寒论》条文到事理图谱](teardowns/cdutcm/classical-knowledge.md)**  
  先识别事件及论元，再抽取事件关系。摘要中 F1 0.764 属于事件及论元识别，不是问答成绩。
- **舌象影像｜[封丽：舌体分割与舌象特征识别](teardowns/cdutcm/tongue-imaging.md)**  
  U-Net 的 84.00% 是分割 mIoU。要把它做成新题，可用独立设备测试，看看换设备后还能不能分准。
- **疗效分级｜[段茹茜：糖尿病肾病疗效评价](teardowns/cdutcm/clinical-grading.md)**  
  先定义疗效标签，再比较机器学习模型。想改做疗前预测，先排除疗后才知道的变量。
- **健康物联网｜[杨涛：居家健康设备网关](teardowns/cdutcm/home-health.md)**  
  用 FreeRTOS 汇集异构设备数据。可以先用模拟设备检验掉线后是否漏传、重复或无法恢复。

**本校跨专业参考**（不计入下方 20 条）

- **方剂配伍｜[孙子雅：中药复方的数据挖掘与系统评价](teardowns/cdutcm/cross-discipline.md#formula-cooccurrence)**  
  同一篇研究分别做药味共现和疗效证据评价，适合读清两类结论为什么不能互换。
- **影像与证型｜[刘璐萍：OCT 影像特征与中医证型](teardowns/cdutcm/cross-discipline.md#oct-syndrome)**  
  回顾性研究，对照临床证型组的影像及相关指标，不是训练自动证型分类模型。

<a id="paired-reading"></a>

### 把两篇论文放在一起读：同一种病，选方和评效差在哪？

[郭富强的辨证选方题录](theses/catalog/README.md#cdutcm-2024-08)和[段茹茜的疗效分级拆解](teardowns/cdutcm/clinical-grading.md)都研究糖尿病肾病。把一份医案按初诊、处方、复诊三个时点展开，先判断手里的数据能回答什么。下面是选题练习，不是两篇论文的实验结果。

- **只有初诊与处方记录**：把方名、药味和医嘱从模型输入中去掉，用症状检索相似医案。按患者划分数据，对照相似医案检索和高频方排序，看历史用方进入前三的比例。命中只说明与历史记录相符。
- **还有复诊记录**：先定随访时间窗和疗效分级标准。如果要做疗前预测，输入只用初诊时已知的信息。没有复诊记录的病例单列，不按无效处理。

打开[选题卡](templates/topic-card.md)，先填三项：**什么时候做判断、当时能看到什么、拿什么结果对照。**

<a id="cdutcm-catalog"></a>

### 本校硕士论文目录 · 20 条

按学位年度排列（2019–2024）。点击下方题名可直接打开对应的知网论文详情与摘要；知网可能要求登录或安全验证。[本校专页与检索范围](schools/cdutcm/README.md)：本目录基于中国知网公开可查的毕业论文题录整理。

#### 2024

- 卜鹏志｜[基于中医经络理论的家用面部抗衰美容仪功效评价体系构建](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2024.000424)
- 吴昊坪｜[糖尿病人呼出气体指纹图谱研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2024.000184)
- 谭雅文｜[基于腧穴电特性检测的焦虑抑郁评估研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2024.000479)
- 杨涛｜[一种基于FreeRTOS处理多源异构居家健康数据的物联网智能终端管理器嵌入式系统的研发](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2024.000761)
- 罗基｜[基于《伤寒论》事理图谱构建及应用研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2024.000478)
- 段茹茜｜[基于机器学习的中西医糖尿病肾病疗效评价分级模型构建研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2024.000552)
- 朱芷姗｜[基于meta分析和网络药理学探讨淫羊藿苷抗阿尔茨海默病的作用及机制研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2024.000432)
- 郭富强｜[基于因位性势编码构建糖尿病肾病辨证选方的算法模型优化研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2024.000778)
- 孔繁菁｜[基于数据挖掘和网络药理学探讨中药治疗阿尔茨海默病的组分配伍及作用机制](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2024.000449)

#### 2023

- 樊霞霞｜[基于数字化方法开展冬虫夏草菌饮品改善失眠的临床研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2023.000732)
- 翟振威｜[基于中药调控内源性褪黑素改善睡眠障碍的数据挖掘和靶点预测](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2023.000345)
- 萧文科｜[基于胃肠生理信息的中成药体外吸收模拟系统开发与应用](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2023.000172)
- 张鲁｜[基于便携式电解质分析仪的中医辅助诊疗系统的设计与研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2023.000240)
- 封丽｜[基于深度学习的舌象特征识别算法研究与应用](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2023.000406)
- 杨启城｜[基于物联网的中医居家健康场景搭建](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2023.000605)

#### 2022

- 马艺艺｜[基于因位性势编码的痛经辨证算法优化研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2022.000743)
- 钟燕梅｜[基于机器学习的寻常型银屑病证型数据补全及可视化图谱构建研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2022.000373)
- 黄宗海｜[基于深度学习的移动端开放环境虚实舌象辨识算法研究及应用](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2022.000485)

#### 2021

- 胡远樟｜[基于可视化知识图谱的一种2型糖尿病辨证论治算法编码优化研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2021.000215)

#### 2019

- 尹泽玲｜[原发性失眠病辨证算法优化研究](https://link.cnki.net/doi/10.26988/d.cnki.gcdzu.2019.000636)

<a id="other-schools"></a>

## 📚 外校硕士论文 · 34 条

校名直达学校页；短标题直达完整题名和可核出处。收录中医药信息学，也收与中医药数字化、医疗信息系统、医学 AI 有直接关系的跨专业硕士论文。期刊、博士及待核线索不计数。

### [北京中医药大学](schools/bucm/README.md)

- 杨锦潮｜[非哺乳期乳腺炎用药数据挖掘](theses/catalog/README.md#bucm-2024-01)
- 赵心源｜[中医体质健康综合评价](theses/catalog/README.md#bucm-2023-01)
- 陈紫薇｜[针刺治疗痤疮的影像颜色量化](theses/catalog/README.md#bucm-2023-02)

### [南京中医药大学](schools/njucm/README.md)

- 朱金阳｜[肝病知识图谱问答](theses/catalog/README.md#njucm-2023-2024-01)
- 王欣宇｜[肺癌用药规律知识图谱](theses/catalog/README.md#njucm-2023-01)
- 陈燕｜[图神经网络与诊疗规则推荐](theses/catalog/README.md#njucm-2022-01)
- 沈丹丽｜[肠鸣音监测与术后康复](theses/catalog/README.md#njucm-2022-02)
- 李敏｜[糖尿病视网膜病变风险预测](theses/catalog/README.md#njucm-2022-03)
- 严玲｜[中医健康状态与心脑血管风险](theses/catalog/README.md#njucm-2021-01)
- 杨文敏｜[医疗数据共享服务](theses/catalog/README.md#njucm-2024-audit-01)
- 周亚茹｜[脂肪性肝病与多组学研究](theses/catalog/README.md#njucm-2024-audit-02)
- 赖昱宇｜[糖尿病合并高脂血症经验挖掘](theses/catalog/README.md#njucm-2024-audit-03)

### [广州中医药大学](schools/gzucm/README.md)

- 骆文｜[阿尔茨海默病转化风险预测](theses/catalog/README.md#gzucm-2022-01)
- 王思棋｜[表面肌电与上肢康复评估](theses/catalog/README.md#gzucm-2025-review-01)
- 张欣欣｜[肺纤维化组方、数据挖掘与网络药理学](theses/catalog/README.md#gzucm-2025-review-02)

### [上海中医药大学](schools/shutcm/README.md)

- 孙天爱｜[温度采集与静息态脑功能影像](theses/catalog/README.md#shutcm-2015-01)

### [天津中医药大学](schools/tjutcm/README.md)

- 冯可欣｜[慢性疲劳综合征用药规律](theses/catalog/README.md#tjutcm-2025-01)
- 杨超博｜[舌脉面色、体质与罐斑显色](theses/catalog/README.md#tjutcm-2023-01)
- 李静琳｜[哮喘用药规律与网络药理学](theses/catalog/README.md#tjutcm-2025-02)
- 温馨｜[儿童哮喘膏方配伍与体质](theses/catalog/README.md#tjutcm-2023-02)

### [浙江中医药大学](schools/zcmu/README.md)

- 吴亮｜[ICU 患者感染或定植风险模型](theses/catalog/README.md#zcmu-2019-01)
- 蔡燕吉｜[养老机构营养不良风险建模](theses/catalog/README.md#zcmu-2024-01)

### 综合大学及其他高校 · 12 条

这里既有直接做中医舌脉、方药、医案的研究，也有能借鉴实验方法的医学影像、设备和组学论文。[逐篇看可借鉴的做法](schools/other-universities.md)。

#### [清华大学](schools/other-universities.md#thu)

- 杨绚｜[舌象处理与体质问答](theses/catalog/README.md#thu-2025-01)
- 龚广宇｜[多模态脾胃病处方研究](theses/catalog/README.md#thu-2025-02)
- 张青｜[社区远程诊疗系统](theses/catalog/README.md#thu-2025-03)
- 张宗锟｜[肝癌知识图谱与问答](theses/catalog/README.md#thu-2024-01)
- 曾伟｜[可穿戴脉诊仪](theses/catalog/README.md#thu-2023-01)
- 汪宇通｜[中医文本实体与关系抽取](theses/catalog/README.md#thu-2022-01)

#### [安徽师范大学](schools/other-universities.md#ahnu)

- 洪宸玥｜[心血管辅助诊断与图学习](theses/catalog/README.md#ahnu-2026-01)
- 方健平｜[乳腺病理图像分类](theses/catalog/README.md#ahnu-2025-01)

#### [西安交通大学](schools/other-universities.md#xjtu)

- 邢锐｜[可穿戴心电与硬件加速](theses/catalog/README.md#xjtu-2024-01)

#### [中山大学](schools/other-universities.md#sysu)

- 程瑾瑜｜[单细胞和空间组学信号网络](theses/catalog/README.md#sysu-2022-01)
- 刘雪｜[肾纤维化超声预测](theses/catalog/README.md#sysu-2022-02)

#### [石河子大学](schools/other-universities.md#shzu)

- 卿阳｜[单细胞与 Bulk RNA 联合预后建模](theses/catalog/README.md#shzu-2024-01)

[十二校总览](schools/README.md) · [全部 54 条题录](theses/catalog/README.md) · [按方向与技术筛选](topics/catalog.md)

<a id="research-tracks"></a>

## 🧭 从论文到选题

先挑一个想解决的问题，再决定要不要用 U-Net、GNN、LoRA 或 Agent。每个小方向都附了参考工作。每个大方向先看分支导图，再往下读各小方向的参考工作和起步对照。导图整理的是选题思路，不是原论文的实验结果。

### 算法：从一个可验证的任务做起

[![算法选题导图：舌象与影像、医案与知识、方剂与药味 ](assets/topic-maps/algorithms.svg)](assets/topic-maps/algorithms.svg)

- **舌体分割与舌象属性**：读[本校封丽的舌象拆解](teardowns/cdutcm/tongue-imaging.md)与 [SSC-Net](https://doi.org/10.1177/20552076251343696)。对同一批照片，分别用人工标注和 U-Net 预测的舌体掩膜识别舌色、苔色，看看哪些属性最受分割误差影响；再用独立设备的样本测试。

  **可借鉴的工作：** [MICCAI · 2025｜Nora：跨域超声分割](https://papers.miccai.org/miccai-2025/0641-Paper1075.html)。借它把设备或中心整组留出的做法；超声分割结果不是舌象基线。
- **齿痕识别与定位**：如果只有「有无齿痕」的图像标签，可参考[弱监督齿痕识别研究](https://doi.org/10.3389/fphys.2022.847267)。比较整张舌图和舌缘局部图的分类表现，再用一小批独立样本的人工圈注，核对模型看的是齿痕还是阴影。

  **可借鉴的工作：** [AAAI · 2025｜Dr. Tongue](https://ojs.aaai.org/index.php/AAAI/article/view/32230)。借它对比原图和舌体分割图的做法，单列齿痕得分，再查裁边和阴影错例。不要只看属性平均分。
- **医案结构化**：借鉴[中医医案实体标注研究](https://doi.org/10.1186/s12911-020-1079-2)，先区分「口干」「无口干」「口干已缓解」，让两人独立标注。用少量合规医案或合成样例，对照词典匹配与加入否定、时间规则后的结果，分开统计漏抽和把既往症状误当现症的情况。

  **可借鉴的工作：** [ACL ClinicalNLP · 2023｜MEDIQA-Chat](https://aclanthology.org/2023.clinicalnlp-1.52/)。借「对话转病历」任务的分节评估，把症状、否定与既往史分别核对，不以整体文本相似度代替错漏检查。
- **证型辨识与病机推理**：先限一个病种，参考 [TCMEval-SDT](https://www.nature.com/articles/s41597-025-04772-9) 的分步评测。只输入原始病情，对照直接预测证型和先提取症状、再推断病机与证型，按步骤查错；有一致标签后再比较提示词与 LoRA。如果主要问题是标签缺失，可先读[本校钟燕梅的证型补全题录](theses/catalog/README.md#cdutcm-2022-17)。

  **可借鉴的工作：** [Nature Medicine · 2026 卷｜MedHELM](https://www.nature.com/articles/s41591-025-04151-2)。借它按任务拆评测的做法：分别查症状抽取、病机推理和最终证型。它不是中医基准。
- **方剂配伍与核心药对**：接[本校孙子雅的配伍拆解](teardowns/cdutcm/cross-discipline.md#formula-cooccurrence)，用 [SinoMedminer](https://link.springer.com/article/10.1186/s13020-025-01127-9) 做共现与关联规则的基线。对照共现次数和提升度（相对独立出现时的共现程度），设最低共现次数，再换一批方剂看前列药对是否稳定。共现不证明协同或疗效。
- **方剂加减与药味排序**：参考 [GraphAI](https://doi.org/10.1016/j.jpha.2025.101342) 和 [PRDAGE](https://doi.org/10.7717/peerj-cs.2974) 的图学习思路。在历史方中遮住一味药，比较高频药、共现排序和图模型的前五名命中率；同一底方的加减版本划到一组，避免训练、测试出现近似方。只评价历史记录的补全，不做临床开方。

  **可借鉴的工作：** [Artificial Intelligence in Medicine · 2025｜药味推荐中的文本与图学习](https://www.sciencedirect.com/science/article/pii/S0933365725000478)。借频次、文本和图模型的对照，分别看前 K 项精确率与召回率；历史用药命中不是疗效。
- **方剂审查与规则问答**：不做自动开方，先做系统能否发现审查题中的问题、给出正确依据。读 [TCMEval-PA（Scientific Data）](https://www.nature.com/articles/s41597-025-06387-6)，对照纯规则、直接问模型与带规则检索；分别看漏报和引用正确性。
- **古籍问答与知识图谱**：接[罗基的事理图谱](teardowns/cdutcm/classical-knowledge.md)，读 [MedRAG](https://aclanthology.org/2024.findings-acl.372/) 的检索对照，借 [FEVER](https://aclanthology.org/N18-1074/) 区分有据、相反和证据不足。先比文本检索与图谱扩展，看能否找齐两条原文，再决定有没有必要上 Agent。

  **可借鉴的工作：** [npj Digital Medicine · 2025｜RaR：放射学多步检索问答](https://www.nature.com/articles/s41746-025-02250-5)。可迁移单次检索与多步检索的对照，再单独核对引用的古籍原文。
- **医学影像与风险预测**：读[南京中医药大学的视网膜病变风险题录](theses/catalog/README.md#njucm-2022-03)与[本校 OCT 证型关联拆解](teardowns/cdutcm/cross-discipline.md#oct-syndrome)。有合规资料时，比较临床表格和「表格＋影像」；把换设备、换中心后的表现另报，不把相关性论文当自动诊断模型。

### 硬件与信息系统：台架先验证，系统要对照流程

[![硬件与信息系统选题导图：采集与标注、信号与部署、信息系统 ](assets/topic-maps/hardware-systems.svg)](assets/topic-maps/hardware-systems.svg)

- **舌象采集装置**：手机、支架、色卡、受控光路就能试。[IEEE 舌象色彩校正研究](https://ieeexplore.ieee.org/abstract/document/10805748)可读采集条件，[经典色彩校正迁移方案](frontier/classics-to-tcm.md#hardware)可借对照设计。先把遮光和校正拆开测色差，不采人也能起步。
- **舌象质控与标注系统**：先做上传时的模糊、过曝和舌体不完整提示，再加双人标注与复核。可参考 [SSC-Net](https://doi.org/10.1177/20552076251343696) 的掩膜和属性标签，用手工流程作对照，比较审核时间、返工率和一致性。

  **可借鉴的工作：** [JMIR mHealth and uHealth · 2020｜手机舌苔判断的一致性](https://mhealth.jmir.org/2020/7/e16018/)。同一人隔一段时间复评、不同人独立评价，两种一致性分开报。
- **康复信号与居家网关**：[广州中医药大学的上肢康复评估题录](theses/catalog/README.md#gzucm-2025-review-01)可启发肌电与动作质量研究，[本校杨涛的 FreeRTOS 网关](teardowns/cdutcm/home-health.md)可启发断网补传。先用模拟信号分别测采集质量、唯一收达率和重启恢复时间。
- **可穿戴信号质量与运动干扰**：先用 PhysioNet 的 [Wrist PPG During Exercise](https://www.physionet.org/content/wrist/1.0.0/) 回放腕部光电信号与加速度，观察走路、跑步时哪些片段不宜计算心率。以胸部心电为参照，比较加质控前后的误差与保留率。可以借这套评测设计做脉象设备质控，不能把腕部 PPG 当作中医脉象标签。

  **可借鉴的工作：** [Scientific Reports · 2026｜跨来源 PPG 质控](https://www.nature.com/articles/s41598-026-58783-6)。借按指、腕、颈等采集来源分组评测的思路，部署时再检验新设备和运动伪影，不把 PPG 当脉象标签。
- **手机端推理**：同一个舌体分割模型先比 FP32 和 INT8，固定机型与输入，分开测冷启动、热机延迟和分割误差。用 [LiteRT 官方测试工具](https://github.com/google-ai-edge/litert/blob/main/litert/tools/README.md)，不要只报模型大小。

  **可借鉴的工作：** [NeurIPS Datasets and Benchmarks · 2021｜MLPerf Tiny](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/hash/da4fb5c6e93e74d3df8527599fa62642-Abstract-round1.html)。借它分开报告精度、延迟和能耗的方式，再区分模型推理与整套手机流程；原基准不是舌象。
- **中医病历质控、医案检索与慢病随访系统**：从[南京中医药大学医疗数据共享题录](theses/catalog/README.md#njucm-2024-audit-01)看数据工程，从[医院流程挖掘案例](https://research.tue.nl/en/publications/process-mining-in-healthcare-a-case-study/)借事件日志评价。先用合成记录比较现有表格和原型的漏填、重复录入、找资料耗时，不只做页面演示。

  **可借鉴的工作：** [Nature Medicine · 2026 卷｜AI 预问诊随机试验](https://www.nature.com/articles/s41591-025-04176-7)。借与现有流程对照的设计，先定谁用、在哪一步用、怎么评价交接；不外推原试验效果。

### 生信：先把组织、供者与比较口径对齐

[![生信选题导图：队列层面、细胞层面、证据层面 ](assets/topic-maps/bioinformatics.svg)](assets/topic-maps/bioinformatics.svg)

- **疾病表达跨队列复核**：以糖尿病肾病为例，用 [GSE30528](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE30528)设口径，在 [GSE96804](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE96804)核对方向。借 [GSEA](https://doi.org/10.1073/pnas.0506580102)问通路是否比单基因榜单更容易复现，不合并两个队列后随机切分。

  **可借鉴的工作：** [Scientific Reports · 2024｜糖尿病肾病的 NHANES 与 GEO 分析](https://www.nature.com/articles/s41598-024-68347-1)。该文使用了上述两套 GEO 数据，可对照样本和平台清单；自己的发现与复核仍须分开。
- **单细胞表达定位**：用 [GSE131882](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE131882)看疾病关联信号集中在哪类肾细胞。读 [Squair 等的比较研究](https://www.nature.com/articles/s41467-021-25960-2)，按供者计独立样本，数千个细胞不等于数千个患者。

  **可借鉴的工作：** [Nature · 2023｜人肾细胞图谱](https://www.nature.com/articles/s41586-023-05769-3)可用来核对细胞注释与组织位置；[Nature Communications · 2026｜Dreamlet](https://www.nature.com/articles/s41467-026-75680-8)可借按供者和细胞类型汇总的设计。另读[iScience（Cell Press）· 2023｜小鼠肾图谱](https://doi.org/10.1016/j.isci.2023.106877)，看如何验证批次整合有没有抹掉生物信号，不作人肾独立验证。
- **方药注释与组学证据复核**：读 [Zou 等（2026）](https://doi.org/10.3390/cimb48080829)如何分别处理肾组织来源和背景基因。可问某组既有方药数据库注释与疾病表达信号的重叠是否超过背景；没有证型或干预标签，就不下证型、协同或疗效结论。

  **可借鉴的工作：** [Nucleic Acids Research · 2023｜g:Profiler](https://academic.oup.com/nar/article/51/W1/W207/7152869)。借它固定基因 ID 和数据库版本，换用「本实验可检测基因」作为背景，再检查富集是否稳定。

### 公共卫生信息学：用公开汇总做可核查的问题

[![公共卫生信息学选题导图：公开月报、监测与科普 ](assets/topic-maps/public-health.svg)](assets/topic-maps/public-health.svg)

- **传染病月报质控与可视化**：用[中国疾控中心公开月报](https://www.chinacdc.cn/jksj/jksj01/)核报告口径、缺失与更正，比较人工录入和自动抽取的准确率。不接个人病例或轨迹。

  **可借鉴的工作：** [Scientific Data · 2025｜公开疫情报告结构化数据库](https://www.nature.com/articles/s41597-025-04663-z)。借原始出处回溯、字段化与人工质检；不把报告覆盖率当实际发生率。
- **流感监测回顾与科普资料检索**：用 [WHO FluNet](https://www.who.int/tools/flunet) 的国家级历史汇总查报告完整性和趋势可比性；科普检索另测出处和过期提示。报告数不当作实际感染率。

  **可借鉴的工作：** [Scientific Reports · 2021｜FluNet 完整性审计](https://www.nature.com/articles/s41598-020-80842-9)。可按地区统计有报告的周数，把零报告和缺报分开，不套用原文对美洲的结果。

**起步怎么选：** 有古籍语料就做证据核查；有合规方剂库就先做配伍共现对照；有设备但没病例就做采集或网关质控；会处理表达矩阵再做跨队列复核。

[小方向完整索引](topics/subfields.md) · [三篇经典论文怎么迁到中医](frontier/classics-to-tcm.md) · [古籍证据核查启动包](schools/cdutcm/classics-evidence/README.md) · [8 个选题与阅读清单](topics/research-tracks.md) · [应用选题卡](topics/README.md) · [技术路线](methods/README.md) · [前沿阅读](frontier/README.md)

## 共建

[贡献规范](CONTRIBUTING.md) · [论文拆解模板](templates/thesis-teardown.md) · [选题卡模板](templates/topic-card.md) · [路线图](ROADMAP.md) · [跨校扩展计划](docs/cross-university-expansion-plan.md)

只整理可复查的题录和原创笔记，不转传受限全文、病历或未公开材料。仓库原创内容沿用 [MIT 许可](LICENSE)，不授权第三方内容，不作临床诊疗建议。
