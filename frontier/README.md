# 前沿阅读与推荐｜从本校论文接到下一题

[三篇经典论文的迁移设计](classics-to-tcm.md) · [本校论文系统拆解](../teardowns/comparison.md) · [方向和技术索引](../topics/catalog.md) · [已有技术路线](../methods/README.md)

这里把**应用方向**和**工具**分开。比如证型是要解决的任务，LoRA 只是其中一种训练方式；知识图谱组织证据，GNN 则用图结构学习表示，可以先做图检索而不训练 GNN。

| 技术 | 首选阅读 | 先回答的问题 |
|---|---|---|
| Agent | [MedAgentBench](ai-and-knowledge.md#agent) | 在同模型、同工具下，能否比固定流程少漏步骤？ |
| U-Net | [TUMamba 与 TR_Unet](vision-and-formula.md#tongue) | 换设备后还有效吗？同一设备内刷分不回答这个问题。 |
| 知识图谱 | [罗基期刊版本、MedRAG 与 ShenNongDiet](ai-and-knowledge.md#kg) | 图检索能否找齐两个相互关联的证据，而不只是增加文本？ |
| 图神经网络 | [GraphAI、PRDAGE 与 PresRecRF](vision-and-formula.md#formula) | 按方剂家族留出后，GNN 是否仍优于共现或集合基线？ |
| LLM / LoRA | [Tianyi、ShenNongDiet 与 TCM-BEST4SDT](ai-and-knowledge.md#lora) | 固定基座、数据与测试后，微调究竟改善格式、标签还是证据使用？ |

## 推荐先做什么

1. **没临床数据：古籍证据检索。** 接[罗基论文](../teardowns/cdutcm/classical-knowledge.md)。对同一语料用文本检索和文本＋图扩展；证据找对后，再比较固定核查流程和 Agent，别在首版同时换模型。
2. **有授权图像＋掩膜＋设备信息：跨设备舌体分割。** 接[封丽论文](../teardowns/cdutcm/tongue-imaging.md)。先跑 U-Net，后加一个强对照；若只有一台设备，就只做光照或拍摄条件敏感性。
3. **有许可方剂库：方剂家族留出下的药味或药对排序。** 接[本校配伍题录](../theses/catalog/README.md#cdutcm-2024-09)。先做频率与共现，再决定 GNN 是否有必要；只评文献或历史组方一致性，不输出处方建议。
4. **有可授权训练样本、可复核证型标签：单病种证型术语归一。** 接[本校证型题录](../theses/catalog/README.md#cdutcm-2022-17)。先做词典／少样本基线，再用同基座做 LoRA-SFT；外部题集仅作测试。若标注分歧没解决，先做一致性研究。

论文开放、代码开放、原始数据开放分别核对。所有想法都是研究选题，不是临床结论。
