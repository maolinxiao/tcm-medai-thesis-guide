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

先挑一个想解决的问题，再决定要不要用 U-Net、GNN、LoRA 或 Agent。每个小方向下面都放了可先读的工作和一个能起步的对照。

### 算法：从一个可验证的任务做起

- **舌象分割与特征识别**：先决定是分出舌体，还是识别舌色、苔色、裂纹和齿痕。[本校封丽](teardowns/cdutcm/tongue-imaging.md)可作分割起点，[SSC-Net（2025）](https://doi.org/10.1177/20552076251343696)可读舌象属性识别。可以固定 U-Net，比较同设备与独立设备的表现；舌象属性不要直接当证型。
- **证型辨识与医案结构化**：先限一个病种，把症状、病机、证型分开标，再比较术语词典、少样本模型和 LoRA。[本校证型数据补全题录](theses/catalog/README.md#cdutcm-2022-17)提供问题入口，[TCMEval-SDT（2025）](https://www.nature.com/articles/s41597-025-04772-9)可借评测设计。标注分歧大时，先研究一致性。
- **方剂配伍与药味排序**：接[本校孙子雅的配伍拆解](teardowns/cdutcm/cross-discipline.md#formula-cooccurrence)，从药味频率和共现做起，再读 [GraphAI（2025）](https://doi.org/10.1016/j.jpha.2025.101342) 与 [PRDAGE（2025）](https://doi.org/10.7717/peerj-cs.2974) 的图学习。训练和测试按方剂家族分组，别让同方加减泄漏；排序与历史方剂吻合不等于药效。
- **方剂审查与规则问答**：不做自动开方，先做系统能否发现审查题中的问题、给出正确依据。读 [TCMEval-PA（Scientific Data）](https://www.nature.com/articles/s41597-025-06387-6)，对照纯规则、直接问模型与带规则检索；分别看漏报和引用正确性。
- **古籍问答与知识图谱**：接[罗基的事理图谱](teardowns/cdutcm/classical-knowledge.md)，读 [MedRAG](https://aclanthology.org/2024.findings-acl.372/) 的检索对照，借 [FEVER](https://aclanthology.org/N18-1074/) 区分有据、相反和证据不足。先比文本检索与图谱扩展，看能否找齐两条原文，再决定有没有必要上 Agent。
- **医学影像与风险预测**：读[南京中医药大学的视网膜病变风险题录](theses/catalog/README.md#njucm-2022-03)与[本校 OCT 证型关联拆解](teardowns/cdutcm/cross-discipline.md#oct-syndrome)。有合规资料时，比较临床表格和「表格＋影像」；把换设备、换中心后的表现另报，不把相关性论文当自动诊断模型。

### 硬件与信息系统：台架先验证，系统要对照流程

- **舌象采集装置**：手机、支架、色卡、受控光路就能试。[IEEE 舌象色彩校正研究](https://ieeexplore.ieee.org/abstract/document/10805748)可读采集条件，[经典色彩校正迁移方案](frontier/classics-to-tcm.md#hardware)可借对照设计。先把遮光和校正拆开测色差，不采人也能起步。
- **舌象质控与标注系统**：先做上传时的模糊、过曝和舌体不完整提示，再加双人标注与复核。可参考 [SSC-Net](https://doi.org/10.1177/20552076251343696) 的掩膜和属性标签，用手工流程作对照，比较审核时间、返工率和一致性。
- **康复信号与居家网关**：[广州中医药大学的上肢康复评估题录](theses/catalog/README.md#gzucm-2025-review-01)可启发肌电与动作质量研究，[本校杨涛的 FreeRTOS 网关](teardowns/cdutcm/home-health.md)可启发断网补传。先用模拟信号分别测采集质量、唯一收达率和重启恢复时间。
- **手机端推理**：同一个舌体分割模型先比 FP32 和 INT8，固定机型与输入，分开测冷启动、热机延迟和分割误差。用 [LiteRT 官方测试工具](https://github.com/google-ai-edge/litert/blob/main/litert/tools/README.md)，不要只报模型大小。
- **中医病历质控、医案检索与慢病随访系统**：从[南京中医药大学医疗数据共享题录](theses/catalog/README.md#njucm-2024-audit-01)看数据工程，从[医院流程挖掘案例](https://research.tue.nl/en/publications/process-mining-in-healthcare-a-case-study/)借事件日志评价。先用合成记录比较现有表格和原型的漏填、重复录入、找资料耗时，不只做页面演示。

### 生信：先把组织、供者与比较口径对齐

- **疾病表达跨队列复核**：以糖尿病肾病为例，用 [GSE30528](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE30528)设口径，在 [GSE96804](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE96804)核对方向。借 [GSEA](https://doi.org/10.1073/pnas.0506580102)问通路是否比单基因榜单更容易复现，不合并两个队列后随机切分。
- **单细胞表达定位**：用 [GSE131882](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE131882)看疾病关联信号集中在哪类肾细胞。读 [Squair 等的比较研究](https://www.nature.com/articles/s41467-021-25960-2)，按供者计独立样本，数千个细胞不等于数千个患者。
- **方药注释与组学证据复核**：读 [Zou 等（2026）](https://doi.org/10.3390/cimb48080829)如何分别处理肾组织来源和背景基因。可问某组既有方药数据库注释与疾病表达信号的重叠是否超过背景；没有证型或干预标签，就不下证型、协同或疗效结论。

### 公共卫生信息学：用公开汇总做可核查的问题

- **传染病月报质控与可视化**：用[中国疾控中心公开月报](https://www.chinacdc.cn/jksj/jksj01/)核报告口径、缺失与更正，比较人工录入和自动抽取的准确率。不接个人病例或轨迹。
- **流感监测回顾与科普资料检索**：用 [WHO FluNet](https://www.who.int/tools/flunet) 的国家级历史汇总查报告完整性和趋势可比性；科普检索另测出处和过期提示。报告数不当作实际感染率。

```mermaid
flowchart TD
    A["确认现有条件"] --> B["定一个研究问题"]
    B --> C["跑最小对照"]
    C --> D["查失败与适用范围"]
```

**起步怎么选：** 有古籍语料就做证据核查；有合规方剂库就先做配伍共现对照；有设备但没病例就做采集或网关质控；会处理表达矩阵再做跨队列复核。

[小方向完整索引](topics/subfields.md) · [三篇经典论文怎么迁到中医](frontier/classics-to-tcm.md) · [古籍证据核查启动包](schools/cdutcm/classics-evidence/README.md) · [8 个选题与阅读清单](topics/research-tracks.md) · [应用选题卡](topics/README.md) · [技术路线](methods/README.md) · [前沿阅读](frontier/README.md)

## 共建

[贡献规范](CONTRIBUTING.md) · [论文拆解模板](templates/thesis-teardown.md) · [选题卡模板](templates/topic-card.md) · [路线图](ROADMAP.md) · [跨校扩展计划](docs/cross-university-expansion-plan.md)

只整理可复查的题录和原创笔记，不转传受限全文、病历或未公开材料。仓库原创内容沿用 [MIT 许可](LICENSE)，不授权第三方内容，不作临床诊疗建议。
