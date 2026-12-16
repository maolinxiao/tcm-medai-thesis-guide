# 按技术找路线

| 技术 | 何时值得用 | 第一条基线 | 验收怎样做 |
|---|---|---|---|
| Agent / LangGraph | 知识任务需要拆成检索、核查、生成多个步骤 | 单次文本 RAG、固定调用顺序 | 证据命中、无据断言、失败恢复、时间与成本 |
| U-Net | 要对舌体、舌苔或其他影像做像素级分割 | 原版 U-Net | Dice、IoU；按患者分组、按设备留出 |
| 知识图谱 | 要表示明确的实体、关系和来源 | 文本检索、规则或路径查询 | 关系抽取 F1、路径核验、来源正确率 |
| 图神经网络（GNN） | 图上邻居信息可能有助于节点或连边预测 | 度数/共现、矩阵分解、MLP | PR-AUC、Hits@K；隔离需预测的边，防反向边泄漏 |
| LLM / LoRA | 有足量授权数据，且要改善格式、分类或依据约束 | 原模型零样本、少样本、同样的 RAG | Macro-F1／证据一致性；按来源分组，固定提示和解码 |

工具和原始文献：[LangGraph](https://github.com/langchain-ai/langgraph)、[U-Net 原论文](https://arxiv.org/abs/1505.04597)、[Neo4j Graph Data Science](https://neo4j.com/docs/graph-data-science/current/)、[PyTorch Geometric](https://pytorch-geometric.readthedocs.io/)、[Hugging Face PEFT](https://huggingface.co/docs/peft/)。
