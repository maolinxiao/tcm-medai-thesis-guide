# 成中医智能医学｜硕士论文与选题指南

面向成都中医药大学智能医学学院同学的学生共建仓库。查往届论文、看前人怎么做实验，再按自己能拿到的数据选题。非学院官方平台。

**20 条本校中医药信息学题录 · 6 篇本校摘要级拆解 · 22 条外校题录**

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

按学位年度排列（2019–2024）。点击完整题名，可查来源和证据层级。[本校专页与检索范围](schools/cdutcm/README.md)：本目录基于中国知网公开可查的毕业论文题录整理。

#### 2024

- 卜鹏志｜[基于中医经络理论的家用面部抗衰美容仪功效评价体系构建](theses/catalog/README.md#cdutcm-2024-01)
- 吴昊坪｜[糖尿病人呼出气体指纹图谱研究](theses/catalog/README.md#cdutcm-2024-02)
- 谭雅文｜[基于腧穴电特性检测的焦虑抑郁评估研究](theses/catalog/README.md#cdutcm-2024-03)
- 杨涛｜[一种基于FreeRTOS处理多源异构居家健康数据的物联网智能终端管理器嵌入式系统的研发](theses/catalog/README.md#cdutcm-2024-04)
- 罗基｜[基于《伤寒论》事理图谱构建及应用研究](theses/catalog/README.md#cdutcm-2024-05)
- 段茹茜｜[基于机器学习的中西医糖尿病肾病疗效评价分级模型构建研究](theses/catalog/README.md#cdutcm-2024-06)
- 朱芷姗｜[基于meta分析和网络药理学探讨淫羊藿苷抗阿尔茨海默病的作用及机制研究](theses/catalog/README.md#cdutcm-2024-07)
- 郭富强｜[基于因位性势编码构建糖尿病肾病辨证选方的算法模型优化研究](theses/catalog/README.md#cdutcm-2024-08)
- 孔繁菁｜[基于数据挖掘和网络药理学探讨中药治疗阿尔茨海默病的组分配伍及作用机制](theses/catalog/README.md#cdutcm-2024-09)

#### 2023

- 樊霞霞｜[基于数字化方法开展冬虫夏草菌饮品改善失眠的临床研究](theses/catalog/README.md#cdutcm-2023-10)
- 翟振威｜[基于中药调控内源性褪黑素改善睡眠障碍的数据挖掘和靶点预测](theses/catalog/README.md#cdutcm-2023-11)
- 萧文科｜[基于胃肠生理信息的中成药体外吸收模拟系统开发与应用](theses/catalog/README.md#cdutcm-2023-12)
- 张鲁｜[基于便携式电解质分析仪的中医辅助诊疗系统的设计与研究](theses/catalog/README.md#cdutcm-2023-13)
- 封丽｜[基于深度学习的舌象特征识别算法研究与应用](theses/catalog/README.md#cdutcm-2023-14)
- 杨启城｜[基于物联网的中医居家健康场景搭建](theses/catalog/README.md#cdutcm-2023-15)

#### 2022

- 马艺艺｜[基于因位性势编码的痛经辨证算法优化研究](theses/catalog/README.md#cdutcm-2022-16)
- 钟燕梅｜[基于机器学习的寻常型银屑病证型数据补全及可视化图谱构建研究](theses/catalog/README.md#cdutcm-2022-17)
- 黄宗海｜[基于深度学习的移动端开放环境虚实舌象辨识算法研究及应用](theses/catalog/README.md#cdutcm-2022-18)

#### 2021

- 胡远樟｜[基于可视化知识图谱的一种2型糖尿病辨证论治算法编码优化研究](theses/catalog/README.md#cdutcm-2021-19)

#### 2019

- 尹泽玲｜[原发性失眠病辨证算法优化研究](theses/catalog/README.md#cdutcm-2019-20)

<a id="other-schools"></a>

## 📚 外校硕士论文 · 22 条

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

[七校总览](schools/README.md) · [全部 42 条题录](theses/catalog/README.md) · [按方向与技术筛选](topics/catalog.md)

<a id="research-tracks"></a>

## 🧭 从论文到选题

先挑一个想解决的问题，再决定要不要用 U-Net、GNN、LoRA 或 Agent。每个小方向都附了参考工作。点开条目下的「归纳图」，可以直接看需要什么数据、怎么做对照、最后看什么。图中是选题建议，不是原论文的实验结果。

### 算法：从一个可验证的任务做起

- **舌体分割与舌象属性**：读[本校封丽的舌象拆解](teardowns/cdutcm/tongue-imaging.md)与 [SSC-Net](https://doi.org/10.1177/20552076251343696)。对同一批照片，分别用人工标注和 U-Net 预测的舌体掩膜识别舌色、苔色，看看哪些属性最受分割误差影响；再用独立设备的样本测试。

  <details>
  <summary>归纳图｜分割误差会影响哪些舌象属性？</summary>

  ```mermaid
  flowchart TD
      A(["同一批舌照"])
      B["人工舌体掩膜"]
      C["U-Net 舌体掩膜"]
      D["同一属性识别器"]
      E["对照舌色与苔色误差"]
      F(["独立设备再测"])
      A --> B
      A --> C
      B --> D
      C --> D
      D --> E
      E --> F
  ```

  </details>
- **齿痕识别与定位**：如果只有「有无齿痕」的图像标签，可参考[弱监督齿痕识别研究](https://doi.org/10.3389/fphys.2022.847267)。比较整张舌图和舌缘局部图的分类表现，再用一小批独立样本的人工圈注，核对模型看的是齿痕还是阴影。

  <details>
  <summary>归纳图｜模型看到的是齿痕，还是阴影？</summary>

  ```mermaid
  flowchart TD
      A(["带有无齿痕标签的舌图"])
      B["整张舌图"]
      C["舌缘局部"]
      D["对照分类表现"]
      E(["独立样本人工圈注"])
      F(["核对定位和阴影误判"])
      A --> B
      A --> C
      B --> D
      C --> D
      D --> F
      E --> F
  ```

  </details>
- **医案结构化**：借鉴[中医医案实体标注研究](https://doi.org/10.1186/s12911-020-1079-2)，先区分「口干」「无口干」「口干已缓解」，让两人独立标注。用少量合规医案或合成样例，对照词典匹配与加入否定、时间规则后的结果，分开统计漏抽和把既往症状误当现症的情况。

  <details>
  <summary>归纳图｜系统能分清现症、否定和已缓解吗？</summary>

  ```mermaid
  flowchart TD
      A(["合规医案或合成样例"])
      B["词典匹配"]
      C["加否定与时间规则"]
      D["双人独立标注"]
      E(["对照漏抽和症状状态错判"])
      A --> B
      A --> C
      A --> D
      B --> E
      C --> E
      D --> E
  ```

  </details>
- **证型辨识与病机推理**：先限一个病种，参考 [TCMEval-SDT](https://www.nature.com/articles/s41597-025-04772-9) 的分步评测。只输入原始病情，对照直接预测证型和先提取症状、再推断病机与证型，按步骤查错；有一致标签后再比较提示词与 LoRA。如果主要问题是标签缺失，可先读[本校钟燕梅的证型补全题录](theses/catalog/README.md#cdutcm-2022-17)。

  <details>
  <summary>归纳图｜直接辨证和分步辨证，分别错在哪？</summary>

  ```mermaid
  flowchart TD
      A(["同病种原始病情"])
      B["直接预测证型"]
      C["提取症状"]
      D["推断病机"]
      E["分步预测证型"]
      F["对照证型并定位错误"]
      G(["标签一致后再比提示词和 LoRA"])
      A --> B
      A --> C
      C --> D
      D --> E
      B --> F
      E --> F
      F -.-> G
  ```

  </details>
- **方剂配伍与核心药对**：接[本校孙子雅的配伍拆解](teardowns/cdutcm/cross-discipline.md#formula-cooccurrence)，用 [SinoMedminer](https://link.springer.com/article/10.1186/s13020-025-01127-9) 做共现与关联规则的基线。对照共现次数和提升度（相对独立出现时的共现程度），设最低共现次数，再换一批方剂看前列药对是否稳定。共现不证明协同或疗效。

  <details>
  <summary>归纳图｜哪些高排名药对换一批方还找得到？</summary>

  ```mermaid
  flowchart TD
      A(["历史方剂"])
      B["设最低共现次数"]
      C["按共现次数排序"]
      D["按提升度排序"]
      E["换一批方检验前列稳定性"]
      F(["共现不等于协同或疗效"])
      A --> B
      B --> C
      B --> D
      C --> E
      D --> E
      E -.-> F
  ```

  </details>
- **方剂加减与药味排序**：参考 [GraphAI](https://doi.org/10.1016/j.jpha.2025.101342) 和 [PRDAGE](https://doi.org/10.7717/peerj-cs.2974) 的图学习思路。在历史方中遮住一味药，比较高频药、共现排序和图模型的前五名命中率；同一底方的加减版本划到一组，避免训练、测试出现近似方。只评价历史记录的补全，不做临床开方。

  <details>
  <summary>归纳图｜哪种方法更能补回历史方里的药味？</summary>

  ```mermaid
  flowchart TD
      A(["同底方的加减版本按组划分"])
      B["遮住历史方中的一味药"]
      C["高频药"]
      D["共现排序"]
      E["图模型"]
      F["比较前五名补全命中率"]
      G(["只评历史记录补全"])
      A --> B
      B --> C
      B --> D
      B --> E
      C --> F
      D --> F
      E --> F
      F -.-> G
  ```

  </details>
- **方剂审查与规则问答**：不做自动开方，先做系统能否发现审查题中的问题、给出正确依据。读 [TCMEval-PA（Scientific Data）](https://www.nature.com/articles/s41597-025-06387-6)，对照纯规则、直接问模型与带规则检索；分别看漏报和引用正确性。

  <details>
  <summary>归纳图｜规则检索能少漏报，还能引对依据吗？</summary>

  ```mermaid
  flowchart TD
      A(["同一批方剂审查题"])
      B["纯规则"]
      C["直接问模型"]
      D["模型加规则检索"]
      E["对照漏报与引用正确性"]
      F(["不做自动开方"])
      A --> B
      A --> C
      A --> D
      B --> E
      C --> E
      D --> E
      E -.-> F
  ```

  </details>
- **古籍问答与知识图谱**：接[罗基的事理图谱](teardowns/cdutcm/classical-knowledge.md)，读 [MedRAG](https://aclanthology.org/2024.findings-acl.372/) 的检索对照，借 [FEVER](https://aclanthology.org/N18-1074/) 区分有据、相反和证据不足。先比文本检索与图谱扩展，看能否找齐两条原文，再决定有没有必要上 Agent。

  <details>
  <summary>归纳图｜图谱能帮检索找齐两条原文吗？</summary>

  ```mermaid
  flowchart TD
      A(["同一批古籍问题"])
      B["文本检索"]
      C["文本加图谱扩展"]
      D["核对两条原文能否找齐"]
      E(["区分有据、相反和证据不足"])
      A --> B
      A --> C
      B --> D
      C --> D
      D --> E
  ```

  </details>
- **医学影像与风险预测**：读[南京中医药大学的视网膜病变风险题录](theses/catalog/README.md#njucm-2022-03)与[本校 OCT 证型关联拆解](teardowns/cdutcm/cross-discipline.md#oct-syndrome)。有合规资料时，比较临床表格和「表格＋影像」；把换设备、换中心后的表现另报，不把相关性论文当自动诊断模型。

  <details>
  <summary>归纳图｜加入影像后，换设备或中心还有增益吗？</summary>

  ```mermaid
  flowchart TD
      A(["同批合规病例"])
      B["只用临床表格"]
      C["临床表格加影像"]
      D["对照预测表现"]
      E(["另报跨设备结果"])
      F(["另报跨中心结果"])
      A --> B
      A --> C
      B --> D
      C --> D
      D --> E
      D --> F
  ```

  </details>

### 硬件与信息系统：台架先验证，系统要对照流程

- **舌象采集装置**：手机、支架、色卡、受控光路就能试。[IEEE 舌象色彩校正研究](https://ieeexplore.ieee.org/abstract/document/10805748)可读采集条件，[经典色彩校正迁移方案](frontier/classics-to-tcm.md#hardware)可借对照设计。先把遮光和校正拆开测色差，不采人也能起步。

  <details>
  <summary>归纳图｜色差改善来自遮光，还是色彩校正？</summary>

  ```mermaid
  flowchart TD
      A(["手机、支架、色卡"])
      B["同一色卡反复拍摄"]
      C["无遮光与受控光"]
      D["不校正与色卡校正"]
      E["交叉组合做四组对照"]
      F(["量色差与重复性"])
      A --> B
      B --> C
      B --> D
      C --> E
      D --> E
      E --> F
  ```

  </details>
- **舌象质控与标注系统**：先做上传时的模糊、过曝和舌体不完整提示，再加双人标注与复核。可参考 [SSC-Net](https://doi.org/10.1177/20552076251343696) 的掩膜和属性标签，用手工流程作对照，比较审核时间、返工率和一致性。

  <details>
  <summary>归纳图｜上传时提醒，能减少人工返工吗？</summary>

  ```mermaid
  flowchart TD
      A(["同批舌象图"])
      B["人工检查"]
      C["自动提示模糊、过曝或缺损"]
      D["两组均双人独立标注后复核"]
      E(["审核耗时与返工率"])
      F(["复核前的一致性"])
      A --> B
      A --> C
      B --> D
      C --> D
      D --> E
      D --> F
  ```

  </details>
- **康复信号与居家网关**：[广州中医药大学的上肢康复评估题录](theses/catalog/README.md#gzucm-2025-review-01)可启发肌电与动作质量研究，[本校杨涛的 FreeRTOS 网关](teardowns/cdutcm/home-health.md)可启发断网补传。先用模拟信号分别测采集质量、唯一收达率和重启恢复时间。

  <details>
  <summary>归纳图｜断网或重启后，网关漏了多少数据？</summary>

  ```mermaid
  flowchart TD
      A(["模拟康复信号"])
      B["采集并编号"]
      C(["先查采集质量"])
      D["正常联网"]
      E["断网后重启并补传"]
      F["按原始编号查漏传与重复"]
      G(["统计唯一收达率与恢复时间"])
      A --> B
      B --> C
      B --> D
      B --> E
      D --> F
      E --> F
      F --> G
  ```

  </details>
- **可穿戴信号质量与运动干扰**：先用 PhysioNet 的 [Wrist PPG During Exercise](https://www.physionet.org/content/wrist/1.0.0/) 回放腕部光电信号与加速度，观察走路、跑步时哪些片段不宜计算心率。以胸部心电为参照，比较加质控前后的误差与保留率。可以借这套评测设计做脉象设备质控，不能把腕部 PPG 当作中医脉象标签。

  <details>
  <summary>归纳图｜质控后心率更准，会丢掉多少片段？</summary>

  ```mermaid
  flowchart TD
      A(["腕部 PPG 与加速度"])
      B["分活动回放走路与跑步"]
      C["直接估计心率"]
      D["剔除干扰段后再估计"]
      E["以胸部心电为参照"]
      F["同时看误差和片段保留率"]
      G(["不把腕部 PPG 当作脉象标签"])
      A --> B
      B --> C
      B --> D
      C --> E
      D --> E
      E --> F
      F -.-> G
  ```

  </details>
- **手机端推理**：同一个舌体分割模型先比 FP32 和 INT8，固定机型与输入，分开测冷启动、热机延迟和分割误差。用 [LiteRT 官方测试工具](https://github.com/google-ai-edge/litert/blob/main/litert/tools/README.md)，不要只报模型大小。

  <details>
  <summary>归纳图｜INT8 有多快，又损失多少分割精度？</summary>

  ```mermaid
  flowchart TD
      A(["同一舌体分割模型"])
      B["固定手机与输入"]
      C["FP32 推理"]
      D["INT8 推理"]
      E(["对照冷启动和热机延迟"])
      F(["对照分割误差"])
      A --> B
      B --> C
      B --> D
      C --> E
      D --> E
      C --> F
      D --> F
  ```

  </details>
- **中医病历质控、医案检索与慢病随访系统**：从[南京中医药大学医疗数据共享题录](theses/catalog/README.md#njucm-2024-audit-01)看数据工程，从[医院流程挖掘案例](https://research.tue.nl/en/publications/process-mining-in-healthcare-a-case-study/)借事件日志评价。先用合成记录比较现有表格和原型的漏填、重复录入、找资料耗时，不只做页面演示。

  <details>
  <summary>归纳图｜原型比现有表格少漏填、好查找吗？</summary>

  ```mermaid
  flowchart TD
      A(["同一组合成病历"])
      B["安排相同录入、检索或随访任务"]
      C["现有表格"]
      D["信息系统原型"]
      E["按事件日志核对任务结果"]
      F(["对照漏填、重复和查找耗时"])
      A --> B
      B --> C
      B --> D
      C --> E
      D --> E
      E --> F
  ```

  </details>

### 生信：先把组织、供者与比较口径对齐

- **疾病表达跨队列复核**：以糖尿病肾病为例，用 [GSE30528](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE30528)设口径，在 [GSE96804](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE96804)核对方向。借 [GSEA](https://doi.org/10.1073/pnas.0506580102)问通路是否比单基因榜单更容易复现，不合并两个队列后随机切分。

  <details>
  <summary>归纳图｜跨队列更容易重复的是单基因，还是通路？</summary>

  ```mermaid
  flowchart TD
      A(["GSE30528：发现队列"])
      B["固定组织口径与分析方案"]
      C["锁定单基因方向"]
      D["锁定 GSEA 通路方向"]
      E(["GSE96804：独立复核"])
      F(["核对两类信号的方向一致性"])
      A --> B
      B --> C
      B --> D
      C --> F
      D --> F
      E --> F
  ```

  </details>
- **单细胞表达定位**：用 [GSE131882](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE131882)看疾病关联信号集中在哪类肾细胞。读 [Squair 等的比较研究](https://www.nature.com/articles/s41467-021-25960-2)，按供者计独立样本，数千个细胞不等于数千个患者。

  <details>
  <summary>归纳图｜疾病表达信号主要出现在哪类细胞？</summary>

  ```mermaid
  flowchart TD
      A(["GSE131882：肾组织单细胞"])
      B["区分细胞类型和供者"]
      C["按细胞类型及供者汇总"]
      D["比较疾病组与对照组"]
      E(["定位信号所在细胞类型"])
      F(["供者才是独立样本"])
      A --> B
      B --> C
      C --> D
      D --> E
      C -.-> F
  ```

  </details>
- **方药注释与组学证据复核**：读 [Zou 等（2026）](https://doi.org/10.3390/cimb48080829)如何分别处理肾组织来源和背景基因。可问某组既有方药数据库注释与疾病表达信号的重叠是否超过背景；没有证型或干预标签，就不下证型、协同或疗效结论。

  <details>
  <summary>归纳图｜观察到的重叠，有没有超过背景？</summary>

  ```mermaid
  flowchart TD
      A(["已有方药数据库注释"])
      B(["肾组织疾病表达信号"])
      C["统一基因标识和注释版本"]
      D["算实际重叠"]
      E["用可检测基因估计背景重叠"]
      F["对照实际重叠与背景"]
      G(["重叠不等于协同或疗效"])
      A --> C
      B --> C
      C --> D
      C --> E
      D --> F
      E --> F
      F -.-> G
  ```

  </details>

### 公共卫生信息学：用公开汇总做可核查的问题

- **传染病月报质控与可视化**：用[中国疾控中心公开月报](https://www.chinacdc.cn/jksj/jksj01/)核报告口径、缺失与更正，比较人工录入和自动抽取的准确率。不接个人病例或轨迹。

  <details>
  <summary>归纳图｜自动抽取月报，最容易读错哪些项？</summary>

  ```mermaid
  flowchart TD
      A(["疾控中心公开月报"])
      B["人工录入并复核"]
      C["自动抽取与整理"]
      D["逐项核对地区、月份和报告数"]
      E["统计错录、缺失与口径变化"]
      F(["趋势图标记更正与不可比月份"])
      A --> B
      A --> C
      B --> D
      C --> D
      D --> E
      E --> F
  ```

  </details>
- **流感监测回顾与科普资料检索**：用 [WHO FluNet](https://www.who.int/tools/flunet) 的国家级历史汇总查报告完整性和趋势可比性；科普检索另测出处和过期提示。报告数不当作实际感染率。

  <details>
  <summary>归纳图｜如何把报告趋势与科普答案分开核查？</summary>

  ```mermaid
  flowchart TD
      A(["FluNet 国家级历史汇总"])
      B(["有出处和日期的科普材料"])
      C["检查缺报与统计口径"]
      D["检索答案及对应出处"]
      E["标出不可比区段"]
      F(["检查引用和过期提示"])
      G(["报告数不等于实际感染率"])
      A --> C
      B --> D
      C --> E
      D --> F
      E -.-> G
  ```

  </details>

**起步怎么选：** 有古籍语料就做证据核查；有合规方剂库就先做配伍共现对照；有设备但没病例就做采集或网关质控；会处理表达矩阵再做跨队列复核。

[小方向完整索引](topics/subfields.md) · [三篇经典论文怎么迁到中医](frontier/classics-to-tcm.md) · [古籍证据核查启动包](schools/cdutcm/classics-evidence/README.md) · [8 个选题与阅读清单](topics/research-tracks.md) · [应用选题卡](topics/README.md) · [技术路线](methods/README.md) · [前沿阅读](frontier/README.md)

## 共建

[贡献规范](CONTRIBUTING.md) · [论文拆解模板](templates/thesis-teardown.md) · [选题卡模板](templates/topic-card.md) · [路线图](ROADMAP.md) · [跨校扩展计划](docs/cross-university-expansion-plan.md)

只整理可复查的题录和原创笔记，不转传受限全文、病历或未公开材料。仓库原创内容沿用 [MIT 许可](LICENSE)，不授权第三方内容，不作临床诊疗建议。
