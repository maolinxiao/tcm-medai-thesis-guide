# 前沿｜舌象、U-Net 与方剂图学习

[返回推荐总览](README.md) · [本校拆解](../teardowns/README.md)

<a id="tongue"></a>

## 舌象：分割、外观属性和证型是三件事

| 来源 | 可复用的想法 | 数据限制 |
|---|---|---|
| [U-Net 原论文，2015](https://arxiv.org/abs/1505.04597) | 编码器—解码器和跳连，作为基础对照，不算前沿论文。 | 需要自己的授权舌体掩膜与划分。 |
| [TUMamba，Digital Health 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11526409/) | 在 U-Net 内对跳连／特征融合做改动，实验包含 [TongueSAM 的公开入口](https://github.com/cshan-github/tonguesam)。 | 先核原图、标注、许可与划分，不承诺作者训练代码可复现。 |
| [SSC-Net，Digital Health 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12099091/) | 一起做舌体分割和五类外观属性，如舌色、苔色、裂纹。 | 外观属性不是证型；其团队自采数据不默认可得。 |
| [TR_Unet，Complex & Intelligent Systems 2026](https://link.springer.com/article/10.1007/s40747-026-02250-2) | 残差式 U-Net 处理复杂背景舌体分割，可读对照和失败场景。 | 部分图片为团队补标，合作医院原始集不公开；不能直接比较封丽摘要的数值。 |

**建议题目：**「跨设备舌体分割中的性能下降及轻量颜色增强」。按人分组，保留完整外部设备测试集，用相同训练预算比较 U-Net 和一个可重现对照，报 Dice、mIoU、边缘失败。无独立设备时改题为拍摄条件鲁棒性；只有框标注时做检测，不伪造成掩膜。

<a id="formula"></a>

## 方剂配伍：共现、检索和药效不能混为一谈

| 来源 | 做的是哪种任务 | 为什么读／不应外推 |
|---|---|---|
| [GraphAI，Journal of Pharmaceutical Analysis 2025](https://doi.org/10.1016/j.jpha.2025.101342) · [代码](https://github.com/ZENGJingqi/GraphAI-for-TCM) · [图谱数据入口](https://zenodo.org/records/13763953) | 在方剂图中用 GNN 和性味归经虚拟节点表征组方；阅读其分类、注意力和机制讨论。 | 适合检查图结构及虚拟节点是否有增益。注意力权重不是因果协同证据，代码许可不代替数据许可。 |
| [PRDAGE，PeerJ Computer Science 2025](https://doi.org/10.7717/peerj-cs.2974) | 组合症状–药味、症状–症状、药味–药味多图嵌入做药味推荐。 | 读建图使用了哪些记录；新实验应只用训练记录构图，不让测试处方参与共现计数。 |
| [PresRecRF，Phytomedicine 2024](https://www.sciencedirect.com/science/article/pii/S0944711324007736) · [作者仓库](https://github.com/2020MEAI/PresRecRF) | 融合结构化图与语义信息，预测药味和剂量。 | 完整临床数据未公开；不能承诺复现原结果，历史处方吻合也不证明药效。 |
| [TCMEval-PA，Scientific Data 2026](https://www.nature.com/articles/s41597-025-06387-6) · [数据 v3](https://doi.org/10.6084/m9.figshare.29651261.v3) | 处方审查评测，检验规范性和适宜性，不生成处方。 | 可做规则核对练习；题库成绩不等于真实处方审查效果。 |

**建议题目：**「方剂家族留出时，图结构能否改进候选药味排序」。药名先归一，同名方、近重复与同系列加减同组；只用训练集构图，对照频次、共现／PMI、GNN。报告 Precision@K、Recall@K、冷门药味表现和家族内外的差异。获得的是排序和历史组方一致性证据，不用于诊疗。
