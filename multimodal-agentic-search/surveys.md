# Surveys: Multimodal KG, Multimodal RAG & GraphRAG

> 多模态知识图谱、知识密集型 VQA、多模态 RAG 与 GraphRAG 权威综述论文清单。
>
> 用于快速梳理领域分类学（Taxonomy）、发展脉络与论文 Related Work 宏观引用。条目按 arXiv 首版发布日期（`YYYY-MM-DD`）倒序排列。

- **8** 篇高被引/近期代表性综述论文
- 最近更新：**2026-11-25**

## 综述论文列表

| 日期 | 论文 (arXiv) | Venue | 做了什么 | 没解决的问题 / 时效边界 |
|---|---|---|---|---|
| 2026-10-22 | Long-Doc VQA Survey ([2610.31385](https://arxiv.org/abs/2610.31385)) | arXiv | 以任务瓶颈为中心将长文档 VQA 解构为文档解析、证据组织与检索、生成器学习与评测四大模块 | 聚焦封闭长 PDF 文档阅读与文档 GraphRAG，未涵盖开放域显式多模态知识图谱问答（MM-KGQA） |
| 2025-04-24 | ★KB-VQA Lifecycle Survey ([2504.17547](https://arxiv.org/abs/2504.17547)) | TKDE | 按“知识获取 → 表示对齐 → 检索过滤 → 协同推理”全生命周期系统梳理 Knowledge-Based VQA 演进 | 发表节点早于 2025 下半年兴起的 GRPO 多轮多模态搜索智能体（`MMSearch-R1` 之后浪潮） |
| 2025-03-26 | Survey of Multimodal RAG ([2504.08748](https://arxiv.org/abs/2504.08748)) | arXiv | 梳理跨文本、图像、视频的多模态检索增强生成（MRAG）主流架构、数据集与评测体系（`MKG-RAG-Bench` 引用综述） | 对结构化多模态知识图谱拓扑遍历与强化学习工具调用着墨较少 |
| 2025-03-23 | RAG in Vision Survey ([2503.18016](https://arxiv.org/abs/2503.18016)) | arXiv | 从计算机视觉与视觉生成/理解双视角全面综述视觉领域 RAG 方法（`MMSearch-R1` 引用综述） | 偏重视觉特征匹配与图像生成增强，缺乏符号知识图谱多跳推理深度剖析 |
| 2025-02-12 | ★Ask in Any Modality ([2502.08826](https://arxiv.org/abs/2502.08826)) | arXiv | 配套 GitHub `Awesome-MM-RAG` 的系统性多模态 RAG 综述，覆盖文本/图像/音视频跨模态对齐检索、重排与幻觉抑制 | 收录截至 2025 年初，未覆盖 2025–2026 年的多模态 GraphRAG 与 RL 搜索智能体工作 |
| 2024-08-15 | ★GraphRAG Survey ([2408.08921](https://arxiv.org/abs/2408.08921)) | arXiv | 配套 GitHub `DEEP-PolyU/Awesome-GraphRAG`（2.6K+ Stars）的高引权威综述，定义基于图索引、图引导检索与图增强生成的统一框架 | 主体聚焦纯文本 GraphRAG，当时多模态 GraphRAG 与显式 MKG-RAG 尚处萌芽期 |
| 2024-02-08 | ★KGs Meet Multi-Modal Learning ([2402.05391](https://arxiv.org/abs/2402.05391)) | arXiv | 浙大 `zjukg` 团队 55 页长篇综述（审阅 300+ 篇文献），确立 `KG4MM`（知识图谱赋能多模态任务）与 `MM4KG`（多模态知识图谱构建与补全）双主线 | 侧重传统表示学习、MMKGC 与预训练融合，未覆盖现代 MLLM 多轮工具交互式 MKG-RAG |
| 2022-02-11 | MMKG Construction & Application ([2202.05786](https://arxiv.org/abs/2202.05786)) | TKDE 2022 | 早期多模态知识图谱奠基综述：系统归纳符号视觉接地、跨模态实体链接以及在 VQA/推荐中的应用 | 大模型时代前综述，代表传统深度学习阶段的 MMKG 研究基线 |

[返回多模态智能体搜索总览](README.md) · [返回仓库总览](../README.md)
