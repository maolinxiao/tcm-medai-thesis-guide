# 前沿｜Agent、知识图谱与 LoRA

[返回推荐总览](README.md) · [本校古籍问答最小实验](../schools/cdutcm/quickstart.md)

<a id="agent"></a>

## Agent：先证明能完成任务

| 来源 | 可读的核心实验 | 复用边界 |
|---|---|---|
| [MedAgentBench，NEJM AI 2025](https://doi.org/10.1056/AIdbp2500144) · [作者仓库](https://github.com/stanfordmlgroup/MedAgentBench) | 以虚拟 EHR/FHIR 环境评估 300 项任务，检查操作是否完成，而非只看语言答案。 | 适合照着写可打分的模拟工具任务；不能当作真实系统部署验证。 |
| [MedAgents，Findings of ACL 2024](https://aclanthology.org/2024.findings-acl.33/) · [作者仓库](https://github.com/gersteinlab/MedAgents) | 角色协作做医学问答，可与单模型比较。 | 选择题中的角色讨论不是执行外部工具；别拿选择题成绩证明办事成功。 |

**最小对照**：单轮 RAG、固定「找证据→核查」流程、可主动选工具的 Agent；固定生成模型、工具、总预算。用沙盒或合成记录，报任务完成率、引用命中、应拒未拒率、调用成本。流程已经稳定时，不强行上多 Agent。

<a id="kg"></a>

## 知识图谱：检索得到的证据是否更完整

- [MedRAG / MIRAGE，Findings of ACL 2024](https://aclanthology.org/2024.findings-acl.372/) · [作者代码](https://github.com/gzxiong/MedRAG)。阅读如何分开比较语料、检索器和生成器；医学考试任务不能直接外推到中医证型。引用或重用时分别检查语料与代码条款。
- [ShenNongDiet，Chinese Medicine 2026](https://link.springer.com/article/10.1186/s13020-026-01505-x)。图谱、语义检索和证据约束用于**药膳**。论文的数据声明指向正文与补充材料；未确认完整图谱、项目运行代码或适配器开放。不要把 Dify 基础工具链接当作论文代码。
- 本校承接：[罗基的学位摘要与同作者期刊精读](../teardowns/comparison.md)。优先对比纯文本和一步关系扩展，冻结生成器（或先不接生成器），测证据 Recall@K、跨条文证据齐全率以及引用有效性，而不是只看答案流畅度。

<a id="lora"></a>

## LoRA 与中医证型：固定基座，分开训练和评测

| 来源 | 为什么值得读 | 数据与评测边界 |
|---|---|---|
| [Tianyi，Information Fusion 正式刊卷 2026](https://doi.org/10.1016/j.inffus.2025.103663) · [2025 预印本](https://arxiv.org/abs/2505.13156) | 了解中医继续预训练、指令微调和 TCMEval 分别在做什么。同一工作不重复计数。 | 外部对照不是共同参与微调的多个基座；出版不意味着原训练语料与权重可用。 |
| [ShenNongDiet，Chinese Medicine 2026](https://link.springer.com/article/10.1186/s13020-026-01505-x) | 阅读基座筛选与选定 Qwen3-8B 后的 LoRA 对照；关注检索条件是否一致。 | 不把药膳评价当作诊断或处方安全验证。 |
| [TCMEval-SDT，Scientific Data 2025](https://www.nature.com/articles/s41597-025-04772-9) · [数据 v4](https://doi.org/10.6084/m9.figshare.27184596.v4) | 用结构化病例题了解症状、病机与证型评价。 | 论文技术验证使用训练分区中的抽样，与官方测试分区不是一组；使用时锁定数据版本并记录实际划分。 |
| [TCM-BEST4SDT，Scientific Data 2026](https://pmc.ncbi.nlm.nih.gov/articles/PMC13785658/) · [验证代码](https://github.com/DYJG-research/TCM-BEST4SDT) | 600 道题，覆盖基础知识、医德、内容安全与辨证论治。 | 更适合作独立评测；公开题包不授权取得原始病历。 |
| [TCM-Ladder，NeurIPS 2025 D&B](https://proceedings.nips.cc/paper_files/paper/2025/hash/cbdd26a4490f5a8dad0d732508714029-Abstract-Datasets_and_Benchmarks_Track.html) · [作者仓库](https://github.com/orangeshushu/TCM-Ladder) | 中医多模态问答基准，适合测有图与无图条件下的差异。 | 问答标签不能当舌体掩膜、证型金标准或临床结局；按子集核可用性。 |

**最小对照**：一病种、一标签表、同一基座和提示，比较无微调与 LoRA-SFT；如果加 RAG，单独设置有／无 RAG 的对照。按患者和来源去重，冻结最终测试；用 Macro-F1、各类召回、格式错误和拒答分别报告，不与训练题混算。病例授权或标注不够时，先做术语归一和一致性，不做临床自动辨证。
