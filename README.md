# 成中医智能医学｜硕士论文与选题指南

面向成都中医药大学智能医学学院同学的学生共建仓库。查往届论文、看前人怎么做实验，再按自己能拿到的数据选题。非学院官方平台。

**20 条本校中医药信息学题录 · 6 篇本校摘要级拆解 · 22 条外校题录**

[本校论文](#cdutcm) · [本校拆解](#thesis-teardowns) · [外校论文](#other-schools) · [选题与前沿](#research-tracks)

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

先问自己：**我手上有什么？我的对照是谁？什么结果会让我放弃原假设？**

### 小方向速查

| 方向 | 可以往下做什么 | 先看哪一步 |
|---|---|---|
| **[算法](topics/subfields.md#algorithm-subfields)** | 舌象分割、舌色／齿痕识别、医学影像、医案证型、古籍问答、方剂配伍 | 舌体掩膜、舌象属性、证型是三种标签，先决定手头数据能回答哪个。 |
| **[硬件与信息系统](topics/subfields.md#system-subfields)** | 舌象采集装置、康复信号、居家健康网关；舌象质控标注系统、中医病历质控、古籍检索、慢病随访 | 硬件先做台架；系统先选一个有对照的流程任务，别只交页面截图。 |
| **[生信](topics/subfields.md#bioinformatics-subfields)** | 人类疾病跨队列表达复核、单细胞定位、方药注释复核、组学数据可比性 | 先比组织和供者再分析；没有证型或干预标签，不下证型或药效结论。 |
| **[公共卫生信息学](topics/subfields.md#public-health-subfields)** | 传染病月报质控、流感公开监测回顾、防疫科普资料检索 | 用公开汇总，核对口径、缺报和修订；报告病例数不等于真实感染数。 |

### 算法：有数据和标签，再决定换不换模型

- **古籍问答**：从[罗基的图谱拆解](teardowns/cdutcm/classical-knowledge.md)出发，先比关键词检索与图谱扩展，看谁能找齐两条原文证据。可读 [MedRAG](https://aclanthology.org/2024.findings-acl.372/)；检索稳定后再试 Agent。
- **舌象或证型**：分割先用 U-Net，看换设备后掉多少分；证型先看标注能否达成一致，再问 LoRA 有没有增益。[实验题和推荐文章](topics/research-tracks.md#algorithms)

### 硬件：有手机或开发板，先做台架对照

- **舌象采集**：用手机、色卡和受控光路，把「拍摄条件」和「算法校正」拆成两个变量。先测色差与重复性，不着急做自动辨证。可读 [IEEE 舌象色彩校正研究](https://ieeexplore.ieee.org/abstract/document/10805748)。
- **居家健康网关**：接[杨涛的 FreeRTOS 论文](teardowns/cdutcm/home-health.md)，用合成信号测掉线或断电后漏了多少、多久恢复；也可做手机端推理的速度与精度对照。[设备清单与验收指标](topics/research-tracks.md#hardware)

### 生信：有公开数据，先证明换队列还能复现

- **糖尿病肾病**：在 [GSE30528](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE30528) 定下表达分析口径，到 [GSE96804](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE96804) 核对方向；做单细胞时按供者而非细胞数算样本。公开表达数据不回答中医证型或方药疗效。[数据、论文与实验路线](topics/research-tracks.md#bioinformatics)

```mermaid
flowchart TD
    A["确认现有条件"] --> B["定一个研究问题"]
    B --> C["跑最小对照"]
    C --> D["查失败与适用范围"]
```

**没专属数据，优先古籍检索；有设备但没病例，优先台架实验；想走生信，先做跨队列复核。**

[小方向完整索引](topics/subfields.md) · [三篇经典论文怎么迁到中医](frontier/classics-to-tcm.md) · [古籍证据核查启动包](schools/cdutcm/classics-evidence/README.md) · [8 个选题与阅读清单](topics/research-tracks.md) · [更多方剂配伍等应用选题](topics/README.md) · [技术路线](methods/README.md) · [前沿阅读](frontier/README.md)

## 共建

[贡献规范](CONTRIBUTING.md) · [论文拆解模板](templates/thesis-teardown.md) · [选题卡模板](templates/topic-card.md) · [路线图](ROADMAP.md) · [跨校扩展计划](docs/cross-university-expansion-plan.md)

只整理可复查的题录和原创笔记，不转传受限全文、病历或未公开材料。仓库原创内容沿用 [MIT 许可](LICENSE)，不授权第三方内容，不作临床诊疗建议。
