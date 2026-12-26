# Multimodal Agentic Search & Multimodal RAG (多模态智能体搜索)

> 多模态搜索智能体（Agentic Multimodal Search）、强化学习视觉检索（RL Vision Search）、显式多模态知识图谱问答（MMKG-RAG）与文档多模态 GraphRAG 的论文清单。
>
> A curated list of papers on multimodal agentic search, RL-based visual retrieval, explicit MMKG-RAG, multimodal GraphRAG, and knowledge-intensive VQA benchmarks.

本目录整合了 `MMSearch` 文献库与《多模态搜索与 Self-Play 完备调研》核心文献，条目按首版发布日期（`YYYY-MM-DD`）倒序排列，`★` 标记代表重点精读与必比基线文献。

## 目录与专题分册

| 专题模块 | 收录规模 | 核心范围 | 入口 |
|---|---:|---|---|
| **多模态搜索智能体与基准（本页）** | **52 Methods + 26 Benchmarks** | 多轮多模态网页/百科搜索 RL 智能体、视觉裁剪搜索、过程奖励与开放域知识 VQA 基准 | [Methods](#methods) · [Benchmarks](#benchmarks) |
| **显式多模态 KG-RAG (`MMKG-RAG`)** | **22 Methods + 16 Benchmarks + 3 Conf** | 显式结构化多模态知识图谱问答、跨模态实体接地、建图与补全 | [mmkg-rag.md](mmkg-rag.md) |
| **文档多模态 GraphRAG (`MMGraphRAG`)** | **30 Methods + 8 Benchmarks** | 从长 PDF 文档或图文语料自建图/超图的多模态 GraphRAG 方法与基准 | [mmgraph-rag.md](mmgraph-rag.md) |
| **领域权威综述 (`Surveys`)** | **8 Surveys** | 多模态 KG、KB-VQA、多模态 RAG 与 GraphRAG 经典综述 | [surveys.md](surveys.md) |
| **自博弈与自演化（关联方向）** | **31 Papers** | 多模态/文本搜索自博弈与零数据自演化 | [../self-play/README.md](../self-play/README.md) |

## Contents

- [1. 方法（Methods）：多模态搜索 RL 智能体、数据合成与检索增强 VQA](#methods)
- [2. 基准（Benchmarks）：多模态搜索与开放域知识 VQA 评测集](#benchmarks)
- [3. 核心研究空白（Research Gaps）](#gaps)
- [返回仓库总览](../README.md)

---

<a id="methods"></a>

## 1. 方法（Methods）：多模态搜索智能体与检索增强 VQA

| 日期 | 论文 (arXiv) | Venue | 做了什么 | 没解决的问题 / 代码 |
|---|---|---|---|---|
| 2026-12-03 | MMSearchArt ([2612.05121](https://arxiv.org/abs/2612.05121)) | arXiv | Multimodal deep research agents extend internal knowledge with diverse external information sources. | — |
| 2026-11-15 | SAGE-VQA ([2611.19933](https://arxiv.org/abs/2611.19933)) | arXiv | 免训练自演化多模态检索智能体：结合细粒度视觉证据核验与跨样本经验库积累抑制感知误差传播 | 免训练提示框架推理调用链长，未针对结构化知识图谱拓扑做符号约束探索 |
| 2026-11-04 | ★ModalSearcher ([2611.06131](https://arxiv.org/abs/2611.06131)) | arXiv | 突破“仅首轮搜原图”限制，让智能体在长程推理中自主切换文本搜、文搜图、以图搜图并交织引入新视觉证据 | 面向非结构化开放网页搜索引擎，在线多模态搜索 API 延迟高且无结构化 KG 拓扑保证 |
| 2026-11-02 | DR Pixel ([2611.03097](https://arxiv.org/abs/2611.03097)) | arXiv | DR Pixel: a page-native deep research agent that retrieves and reasons over rendered page images (1.06M pages) instead of OCR text; introduces DRPixelBench on scientific papers. | [Code](https://github.com/StarTrail-org/DRPixel) |
| 2026-10-15 | ★MMSearch-OPD ([2610.22240](https://arxiv.org/abs/2610.22240)) | arXiv | 参数化受控扩展简单多模态题合成长程难题，并结合强化学习（RL）与在线策略蒸馏（OPD）解决稀疏过程反馈 | 蒸馏依赖强教师模型在线指导；搜索环境仍为开放网页文本/图片而非显式知识图谱 |
| 2026-10-08 | ★OneSearch-VL ([2610.12419](https://arxiv.org/abs/2610.12419)) | arXiv | OneSearch-VL: one deep research agent for single images, multiple images, and video, built around a visually grounded evidence graph used for data construction, process supervision, and evaluation (110K SFT + 10K RL data). | [Code](https://github.com/appletea233/OneSearch-VL) |
| 2026-09-29 | TAEC ([2609.37349](https://arxiv.org/abs/2609.37349)) | arXiv | 诊断多步视觉 RAG 中“检到却用丢”的上下文污染问题，提出轨迹感知证据协调与过期观察清理机制 | 侧重推理期上下文管理，未结合底层图结构关系剪枝与检索奖励联合训练 |
| 2026-09-03 | Making Every Tool Call Count ([2609.03493](https://arxiv.org/abs/2609.03493)) | arXiv | Modern vision-language models (VLMs) can directly answer many image-grounded questions, yet they often struggle with complex queries requiring fine-grained visu | — |
| 2026-08-28 | ★WeAgent-MMSearch ([2608.28062](https://arxiv.org/abs/2608.28062)) | arXiv | 指出多数搜索环境丢弃工具返回图像致轨迹退化为纯文本，构建原生图文交织交互 Harness 与容错 RL 训练管线 | 与本项目保留 `search_entity` 节点缩略图进多轮上下文理念一致，但其仅面向非结构化 Web 搜索 |
| 2026-08-25 | ★EviGraph ([2608.24667](https://arxiv.org/abs/2608.24667)) | arXiv | Agentic Web search can retrieve relevant information without establishing that the retrieved content actually supports the claims used in an answer. | — |
| 2026-08-03 | DeepVoyager-VL ([2608.01827](https://arxiv.org/abs/2608.01827)) | arXiv | Vision-in-the-loop long-horizon search: a multimodal event graph drives data synthesis so intermediate visual evidence keeps driving retrieval. | [Code](https://github.com/Halcyon-Zhang/DeepVoyager-VL) |
| 2026-07-08 | ★MMAgent-R² ([2607.07383](https://arxiv.org/abs/2607.07383)) | ECCV 2026 | 针对视觉相似实体干扰（如百科相似物种/地标），训练智能体执行细粒度重排（Rerank）与主动拒识重搜（Reject） | 检索库仍为扁平百科词条，拒识后缺乏沿显式知识图谱关系边横向/纵向导航的符号动作 |
| 2026-07-07 | ★SearchEyes ([2607.05943](https://arxiv.org/abs/2607.05943)) | arXiv | Simulates a reproducible search world over a typed knowledge graph and anchors step-level RL credit on hop metadata (HaPO); ships VisSearch-Bench. | [Code](https://github.com/Frostlinx/SearchEyes) |
| 2026-06-30 | ★SimpleSearch-VL ([2606.31504](https://arxiv.org/abs/2606.31504)) | arXiv | Simple recipe (5K SFT + 2K RL) with factorized adaptive rollout and evidence-verified reasoning; no extra tools or auxiliary models. | [Code](https://github.com/AQ-MedAI/SimpleSearch-VL) |
| 2026-06-26 | ProMSA ([2606.27974](https://arxiv.org/abs/2606.27974)) | arXiv | 拒绝采样 SFT 冷启动 + 带预算与去重约束的渐进式多模态搜索 RL 智能体（自主选图搜/文搜/停止） | 动作空间仅为扁平图像/文本段落检索，无实体链接与多跳图关系遍历 |
| 2026-06-22 | ChartWalker ([2606.23997](https://arxiv.org/abs/2606.23997)) | arXiv | Cross-Chart Retrieval-Augmented Generation (RAG) is critical for complex multi-modal analytical tasks in scientific, business, and political domains. | [Code](https://github.com/downing777/ChartWalker_Pub) |
| 2026-06-13 | Visual-Seeker ([2606.15231](https://arxiv.org/abs/2606.15231)) | arXiv | 构建复杂真实视觉场景与多模态证据轨迹，强化“主动视觉观察 → 跨模态网页深搜”原生闭环 | 依赖开放互联网搜索引擎结果质量，缺少确定性本地结构化图谱评测与精确证据覆盖度量 |
| 2026-06-05 | Struct-Searcher ([2606.07689](https://arxiv.org/abs/2606.07689)) | arXiv | Deep research agents have attracted increasing attention for their ability to collect large-scale online information to acquire target knowledge, with recent ef | — |
| 2026-06-04 | TAPO ([2606.05784](https://arxiv.org/abs/2606.05784)) | arXiv | Fixes GRPO credit misassignment for tool calls via counterfactual witnesses and confidence-gated advantage correction. | — |
| 2026-05-08 | ★HyperEyes ([2605.07177](https://arxiv.org/abs/2605.07177)) | arXiv | A parallel multimodal search agent that fuses grounding and retrieval into one atomic action (search wider, not longer), trained with dual-grained efficiency-aware RL; introduces the IMEB benchmark; HyperEyes-30B beats the best open agent by 9.9% with 5.3x fewer tool rounds. | [Code](https://github.com/DeepExperience/HyperEyes) |
| 2026-05-06 | OpenSearch-VL ([2605.05185](https://arxiv.org/abs/2605.05185)) | arXiv | 全面开源多模态深搜智能体数据构造、轨迹合成与 Agentic RL 训练完整配方 | 训练与评测均针对开放网页 QA，未触及结构化知识图谱与专业医学影像图谱排歧 |
| 2026-04-22 | ★ProMMSearchAgent ([2604.20486](https://arxiv.org/abs/2604.20486)) | arXiv | 搭建本地确定性静态沙盒解耦动态网页噪声（Sim-to-Real），并探测模型自身知识边界生成内省式过程奖励 | 内省过程奖励依赖模型自身置信度估计（易受校准偏差影响），不如显式 KG `qrels` 命中信号客观精确 |
| 2026-04-21 | DR-MMSearchAgent ([2604.19264](https://arxiv.org/abs/2604.19264)) | ICML 2026 | Agentic multimodal models have garnered significant attention for their ability to leverage external tools to tackle complex tasks. | — |
| 2026-04-15 | POINTS-Seeker ([2604.14029](https://arxiv.org/abs/2604.14029)) | arXiv | Open recipe with Agentic Seeding cold-start and V-Fold memory that folds stale context into the visual space to fight context explosion. | [Code](https://github.com/Tencent/POINTS-Seeker) |
| 2026-04-14 | ★Towards Long-horizon Agentic Multimodal Search ([2604.12890](https://arxiv.org/abs/2604.12890)) | arXiv | A long-horizon multimodal search framework (LMM-Searcher) that offloads visual assets to a file system with UID references plus on-demand image fetching; 12K distilled trajectories fine-tune Qwen3-VL-30B, scaling to 100-turn search. | [Code](https://github.com/RUCAIBox/LMM-Searcher) |
| 2026-04-10 | VISOR ([2604.09508](https://arxiv.org/abs/2604.09508)) | ACM MM 2026 | 结合精细视觉裁剪动作与跨视野状态摘要缓解长程多步视觉文档 RAG 中的证据稀疏与搜索漂移 | 面向视觉富文档页检索，不支持大规模实体-关系三元组图谱符号查询 |
| 2026-04-07 | MTA-Agent ([2604.06376](https://arxiv.org/abs/2604.06376)) | arXiv | Tool-augmented synthesis agent that builds the verified 21K MTA-Vision-DeepSearch corpus (and MTA-Test) for training multimodal deep-search agents. | [Code](https://github.com/SalesforceAIResearch/MTA-Agent) |
| 2026-03-05 | Wiki-R1 ([2603.05256](https://arxiv.org/abs/2603.05256)) | ICLR 2026 | 基于数据生成与难度采样课程强化学习（Curriculum RL），对齐 MLLM 在噪声百科检索上下文下的抗干扰推理 | 重心在给定/单次检索百科上下文后的生成端推理鲁棒性，非多轮交互式图谱搜索优化 |
| 2026-03-03 | VSearcher ([2603.02795](https://arxiv.org/abs/2603.02795)) | NeurIPS 2026 | Long-horizon multimodal search agent trained with SFT-then-RL on iteratively injected synthetic multimodal QA. | [Code](https://github.com/Ruiyang-061X/VSearcher) |
| 2026-03-01 | MM-DeepResearch ([2603.01050](https://arxiv.org/abs/2603.01050)) | arXiv | 用超图连接图文节点离线合成高难度多跳搜索 QA（`Hyper-Search`），提供简洁高效的多模态搜索 RL 基线 | 超图仅用于离线出题合成，推理期智能体仍只在非结构化搜索引擎上做扁平查询 |
| 2026-02-15 | REDSearcher ([2602.14234](https://arxiv.org/abs/2602.14234)) | arXiv | A unified framework co-designing complex task synthesis (graph-topology difficulty control), mid-training of atomic skills, and post-training; SOTA on text and multimodal search, releasing 10K text + 5K multimodal trajectories. | [Code](https://github.com/RedSearchAgent/REDSearcher) |
| 2026-01-29 | Vision-DeepResearch ([2601.22060](https://arxiv.org/abs/2601.22060)) | arXiv | 突破单次整图搜局限，支持多实体局部裁剪视觉检索与多轮数十步网页深搜 RL 训练 | 局部裁剪框搜索面向开放网页，计算与 rollout 成本高；仅靠最终结果奖励 |
| 2026-01-14 | M³Searcher ([2601.09278](https://arxiv.org/abs/2601.09278)) | arXiv | 模块化多模态信息搜寻智能体架构，缓解大规模多模态工具微调对通用视觉感知能力的遗忘退化 | 模块化分工增加推理延迟，未在结构化知识图谱环境下联合优化 |
| 2025-12-30 | ★SenseNova-MARS ([2512.24330](https://arxiv.org/abs/2512.24330)) | CVPR 2026 | Interleaves visual reasoning with search and crop tools via BN-GSPO RL, and ships the high-resolution HR-MMSearch benchmark. | [Code](https://github.com/OpenSenseNova/SenseNova-MARS) |
| 2025-12-02 | ★Skywork-R1V4 ([2512.02395](https://arxiv.org/abs/2512.02395)) | arXiv | SFT-only (<30K planning-consistent trajectories) agentic model unifying image manipulation and deep multimodal search with interleaved reasoning. | [Code](https://github.com/SkyworkAI/Skywork-R1V) |
| 2025-11-07 | ★DeepEyesV2 ([2511.05271](https://arxiv.org/abs/2511.05271)) | ICLR 2026 | 高引多模态智能体代表作：实证纯 RL 难以冷启动复杂工具调用，提出 SFT 冷启动 + RL 精炼代码裁剪与网页搜索协同 | 聚焦代码裁剪看图 + 网页搜索工具集，未涉及结构化知识图谱符号遍历接口 |
| 2025-10-14 | ★DeepMMSearch-R1 ([2510.12801](https://arxiv.org/abs/2510.12801)) | arXiv | 在 `MMSearch-R1` 基础上引入 Grounding 局部区域裁剪搜索 + 多轮自适应查询改写，结合 SFT 与 GRPO 训练 | 裁剪工具依赖外部接地模块；仍面向开放网页搜索且仅使用结果级奖励 |
| 2025-09-09 | Mini-o3 ([2509.07969](https://arxiv.org/abs/2509.07969)) | arXiv | 通过过轮掩码（Over-turn Masking）与冷启动多样探索轨迹将多模态视觉试错搜索扩展至数十轮交互 | 专注于单图内部高分辨率区域放大搜索（Visual Search in Image），不涉及外部知识库/知识图谱检索 |
| 2025-08-07 | ★WebWatcher ([2508.05748](https://arxiv.org/abs/2508.05748)) | arXiv | 视觉-语言深度研究智能体标杆：融合网页图文检索、OCR 与代码解释器，合成高质量轨迹做冷启动 + RL | 合成轨迹与网页环境封闭耦合重，未处理显式多模态知识图谱中的符号拓扑推理 |
| 2025-07-20 | WebShaper ([2507.15061](https://arxiv.org/abs/2507.15061)) | ICLR 2026 | A formalization-driven information-seeking data synthesis framework that uses set-theoretic Knowledge Projections to control reasoning structure; SOTA among open IS agents on GAIA and WebWalkerQA. | [Code](https://github.com/Alibaba-NLP/WebWalker) |
| 2025-07-03 | WebSailor ([2507.02592](https://arxiv.org/abs/2507.02592)) | arXiv | A post-training pipeline (high-uncertainty task synthesis, RFT cold start, and DUPO agentic RL) that gives open-source web agents the uncertainty-reduction reasoning of proprietary deep-research systems, closing the gap on BrowseComp. | [Code](https://github.com/Alibaba-NLP/DeepResearch) |
| 2025-06-25 | ★MMSearch-R1 ([2506.20670](https://arxiv.org/abs/2506.20670)) | ACL 2026 | **本项目 RL 范式锚点**：首个端到端多轮多模态网页搜索 GRPO 框架（以图搜图 + 文本搜索 + 搜索平衡数据与惩罚奖励） | 面向非结构化网页而非结构化 MKG（硬限最多 3 轮：首轮整图搜→次轮文搜→作答）；整图搜索难排歧相似医学影像；无中间检索奖励 |
| 2025-05-28 | ★VRAG-RL ([2505.22019](https://arxiv.org/abs/2505.22019)) | arXiv | 视觉感知文档 RAG 的早期 RL 代表作：定义从粗到细视觉区域裁剪与多轮检索动作，结合感知奖励做 GRPO | 仅针对多页视觉文档（`ViDoSeek`/`SlideVQA`）检索，无实体链接与知识图谱多跳符号遍历 |
| 2025-05-20 | Visual Agentic Reinforcement Fine-Tuning ([2505.14246](https://arxiv.org/abs/2505.14246)) | arXiv | Agentic RL fine-tuning that teaches LVLMs to browse the web and write image-processing code, plus the MAT bench (MAT-Search / MAT-Coding). | [Code](https://github.com/Liuziyu77/Visual-RFT) |
| 2024-11-22 | mR²AG ([2411.15041](https://arxiv.org/abs/2411.15041)) | TMM | 将 Self-RAG 自反思令牌推广至多模态 KB-VQA，动态判断是否需要检索并评估候选百科段落支撑度 | 特殊反思 Token 依赖微调管线，仅支持单次检索后过滤，不支持多步重搜 |
| 2024-11-05 | ★Benchmarking Multimodal Retrieval Augmented Generation... ([2411.02937](https://arxiv.org/abs/2411.02937)) | ICLR 2025 | Introduces the Dyn-VQA dataset (rapidly-changing, multimodal, multi-hop questions) and OmniSearch, a self-adaptive planning agent that decomposes multimodal questions into retrieval sub-question chains. | [Code](https://github.com/alibaba-nlp/omnisearch) |
| 2024-10-28 | Vision Search Assistant ([2410.21220](https://arxiv.org/abs/2410.21220)) | arXiv | 免训练视觉-网页协同代理：提取开放集视觉目标描述构建局部相关性图并迭代调用搜索引擎回答未知实体问题 | 纯提示驱动多步网页抓取延迟高，视觉转文本描述易丢失难以言传的细微外观特征 |
| 2024-07-31 | RAG-VL ([2407.21439](https://arxiv.org/abs/2407.21439)) | EMNLP 2025 Findings | 将 MLLM 本身训练为强多模态重排器，并通过噪声注入微调提升生成端对多粒度检索噪声的免疫力 | 单轮粗排+重排静态架构，若粗排 Top-K 未覆盖多跳桥接证据则重排无法补救 |
| 2024-07-17 | ★EchoSight ([2407.12735](https://arxiv.org/abs/2407.12735)) | EMNLP 2024 Findings | 经典两阶段百科视觉 RAG：先纯视觉搜相似百科图定位候选词条，再用多模态 Q-Former 对段落做细粒度重排 | 首阶段纯视觉全局匹配极易被背景或相似外观误导；无法根据问题语义主动调整跨跳搜索 |
| 2024-04-23 | Wiki-LLaVA ([2404.15406](https://arxiv.org/abs/2404.15406)) | CVPRW 2024 | 分层多模态百科检索管线（CLIP 图像匹配定位实体条目 → Contriever 检索条内稠密文本块）注入 LLaVA | 级联误差严重：一旦首步 CLIP 实体图匹配偏差，后续段落检索完全偏离目标 |
| 2022-12-10 | REVEAL ([2212.05221](https://arxiv.org/abs/2212.05221)) | CVPR 2023 | 将图文对、QA 对与 Wikidata 三元组统一编码进大规模多模态外部记忆库做检索增强视觉语言预训练 | 需端到端大规模预训练专用编码-融合架构，难以零成本插拔到现代开源指令 MLLM |
| 2022-10-06 | MuRAG ([2210.02928](https://arxiv.org/abs/2210.02928)) | EMNLP 2022 | 多模态 RAG 奠基工作：构建跨图文非参数外部记忆库，支持检索图像与文本片段回答 `WebQA` 与 `MultiModalQA` | 基于早期 ViT+T5 骨干单轮 Top-K 检索，缺乏多轮推理分解与符号关系导航能力 |

---

<a id="benchmarks"></a>

## 2. 基准（Benchmarks）：多模态搜索与开放域知识 VQA 评测集

| 日期 | 论文 (arXiv) | Venue | 做了什么 | 没解决的问题 / 代码 |
|---|---|---|---|---|
| 2026-11-03 | VisSearch-Bench ([2611.04894](https://arxiv.org/abs/2611.04894)) | arXiv | VisSearch-Bench: 204 human-written, visually intensive search tasks (7 domains, 25 subdomains) that test how agents manage and link visual context across long search; the best agent solves 26.47%. | [Code](https://github.com/antins-labs/VisSearch-Bench-v1) |
| 2026-10-19 | Deep Search in Real-World Web Environments ([2610.30181](https://arxiv.org/abs/2610.30181)) | arXiv | OpenDS-World: 200 human-verified deep search tasks on the live open web across modalities, file formats, and interactive pages; the best of 12 frontier models reaches 39.0%. | [Code](https://github.com/Yu-xm/OpenDS) |
| 2026-07-23 | CRAG-MM-Diagnostics ([2607.21155](https://arxiv.org/abs/2607.21155)) | ECCV 2026 | 为 `CRAG-MM` 增加分阶段（实体识别、检索召回、答案合成）细粒度诊断评测协议 | 沿用 `CRAG-MM` 受限黑盒 Mock Search API，不开放底层完整图谱拓扑结构供白盒遍历 |
| 2026-06-02 | VistaHop ([2606.03273](https://arxiv.org/abs/2606.03273)) | arXiv | 评测模型反复回看图像局部区域并串联多步外部搜索线索的长程视觉 DeepSearch 基准 | 外部知识源为动态开放网页，缺乏固定可复现的结构化三元组 `qrels` |
| 2026-05-08 | InterLV-Search ([2605.07510](https://arxiv.org/abs/2605.07510)) | arXiv | 2,061 道图文交织搜索评测题，要求中间检索到的视觉/文本证据持续作为后续搜索轮次的查询条件 | 聚焦网页图文浏览搜索，非规范化实体-关系知识图谱推理 |
| 2026-04-03 | Agentic-MME ([2604.03016](https://arxiv.org/abs/2604.03016)) | arXiv | A process-verified benchmark (418 tasks, 6 domains, 2000+ stepwise checkpoints) auditing whether multimodal agents actually invoke visual and search tools correctly and efficiently; best model Gemini3-pro 56.3%, falling to 23% at Level-3. | [Code](https://github.com/ChoS3nE11ven/Agentic-MME) |
| 2026-03-17 | VisBrowse-Bench ([2603.16289](https://arxiv.org/abs/2603.16289)) | arXiv | 169 expert-built VQA instances for visual-native search, requiring cross-validation of text-image evidence and reasoning over webpages' native visuals; best model (Claude-4.6-Opus) reaches only 47.6%. | [Code](https://github.com/ZhengboZhang/VisBrowse-Bench) |
| 2026-03-01 | MC-Search ([2603.00873](https://arxiv.org/abs/2603.00873)) | ICLR 2026 Oral | The first agentic MM-RAG benchmark with long step-wise reasoning-chain annotations (3,333 examples, avg 3.7 hops, 5 reasoning structures) plus process-level metrics; also introduces the Search-Align fine-tuning framework. | — |
| 2026-02-13 | BrowseComp-$V^3$ ([2602.12876](https://arxiv.org/abs/2602.12876)) | arXiv | A 300-question multimodal browsing benchmark with cross-modal multi-hop reasoning over publicly searchable evidence and subgoal-level process evaluation; introduces the OmniSeeker agent (SOTA models reach only 36%). | — |
| 2026-02-02 | Vision-DeepResearch Benchmark ([2602.02185](https://arxiv.org/abs/2602.02185)) | arXiv | A 2,000-instance benchmark for Vision-DeepResearch that removes cross-text answer leakage and over-idealized image matching so questions truly require visual search; proposes a multi-round cropped-search workflow. | [Code](https://github.com/Osilly/Vision-DeepResearch) |
| 2026-01-31 | Pix2Fact ([2602.00593](https://arxiv.org/abs/2602.00593)) | arXiv | 博士标注 1,000 张 4K 超高分辨率实景图专家级 VQA，强制结合极细粒度视觉感知与外部网页事实核验 | 仅 1,000 题测试集无训练划分，且依赖实时 Web 搜索验证无固定本地知识库 |
| 2025-12-15 | ★MMhops ([2512.13573](https://arxiv.org/abs/2512.13573)) | AAAI 2026 | 基于 Wikipedia 页面超链接 + 正文描述 + 属性表格构建 31.1K 多跳桥接与比较 VQA（并附 `MMhops-R1` 基线） | 底层是半结构化百科页面超链接跳转而非规范化 `(h, r, t)` 三元组知识图谱符号遍历 |
| 2025-10-30 | CRAG-MM ([2510.26160](https://arxiv.org/abs/2510.26160)) | KDD Cup 2025 | Meta 发布的第一视角穿戴实景图单轮（6.5K）与多轮对话（2K）综合 RAG 竞赛基准（配真值幻觉惩罚分） | 官方 `Image-KG` 被封装为受限黑盒函数接口，无法直接挂载三工具白盒符号遍历环境 |
| 2025-08-29 | ★MMSearch-Plus ([2508.21475](https://arxiv.org/abs/2508.21475)) | ICLR 2026 | A 311-task benchmark forcing genuine multimodal reasoning by propagating fine-grained visual cues through iterative image-text retrieval; adds a set-of-mark agent module (top system reaches 36%). | — |
| 2025-08-14 | ★MM-BrowseComp ([2508.13186](https://arxiv.org/abs/2508.13186)) | EMNLP 2026 | 224 hand-crafted multimodal browsing questions where key evidence is embedded in webpage images/videos, defeating text-only methods; even OpenAI o3 with tools reaches only 29%. | [Code](https://github.com/MMBrowseComp/MM-BrowseComp) |
| 2025-04-07 | LiveVQA ([2504.05288](https://arxiv.org/abs/2504.05288)) | arXiv | 采集最新新闻与时效视觉事件构建 107K 动态视觉知识搜寻数据集，专测预训练截止日期后的外部检索能力 | 侧重单跳时效新闻事实匹配，缺乏多跳关系结构复杂度 |
| 2025-02-20 | Benchmarking Multimodal RAG through a Chart-based Docum... ([2502.14864](https://arxiv.org/abs/2502.14864)) | arXiv | Multimodal Retrieval-Augmented Generation (MRAG) enhances reasoning capabilities by integrating external knowledge. | [Code](https://github.com/Nomothings/CHARGE) |
| 2025-02-18 | SimpleVQA ([2502.13059](https://arxiv.org/abs/2502.13059)) | arXiv | 简短静态参考答案的多模态事实性评测基准（被 `MMSearch-R1`、`MMGraph-Agent` 用于检验搜索增益） | 原生不提供配套标准本地检索语料库或检索命中指标 |
| 2024-11-05 | Dyn-VQA / OmniSearch ([2411.02937](https://arxiv.org/abs/2411.02937)) | ICLR 2025 | 构建含时效变化、多跳与多模态答案的动态 VQA 基准 `Dyn-VQA`，并提出自适应规划代理 `OmniSearch` | 规模较小，依赖实时互联网搜索 API 导致不同时间评测结果存在漂移 |
| 2024-09-19 | ★MMSearch ([2409.12959](https://arxiv.org/abs/2409.12959)) | ICLR 2025 | 300 道精标时效/长尾图文网页搜索基准，分阶段评测重查改写、网页重排与最终端到端作答（`MMSearch-R1` 主测集） | 仅 300 题规模偏小，且完全面向非结构化开放互联网网页搜索 |
| 2023-11-21 | GAIA ([2311.12983](https://arxiv.org/abs/2311.12983)) | ICLR 2024 | 466 real-world questions needing reasoning, multimodality, web browsing, and tool use; conceptually simple for humans (92%) but hard for AI (15% for GPT-4 with plugins). | — |
| 2023-06-15 | ★Encyclopedic-VQA ([2306.09224](https://arxiv.org/abs/2306.09224)) | ICCV 2023 | 221K 细粒度物种（`iNaturalist`）与地标（`GLDv2`）百科属性问答，配 200 万篇 Wikipedia 自由文本知识库 | 原生知识库为非结构化 Wiki 文本段落而非显式三元组图谱（图方法需自行跑 NER 抽图改造） |
| 2023-02-23 | ★InfoSeek ([2302.11713](https://arxiv.org/abs/2302.11713)) | EMNLP 2023 | 1.35M 视觉信息搜寻问答经典基准，严格聚焦仅靠看图与常识无法回答的细粒度百科实体事实 | 绝大多数为单跳实体属性查询，底层检索源为百万级 Wikipedia 纯文本段落 |
| 2022-06-03 | A-OKVQA ([2206.01718](https://arxiv.org/abs/2206.01718)) | ECCV 2022 | 25K 众包世界常识与推理型 VQA（配多选与自由作答及人工书写推理依据 Rationale） | 无绑定标准外部知识库，且绝大部分常识已被当前 7B+ 开源 MLLM 参数内化 |
| 2021-04-13 | MultiModalQA ([2104.06039](https://arxiv.org/abs/2104.06039)) | ICLR 2021 | 跨 Wikipedia 文本段落、表格与关联实体图像的组合多跳问答经典基准（~30K 题） | 查询本身为纯文本问句（图片仅位于候选知识库侧） |
| 2019-05-31 | OK-VQA ([1906.00067](https://arxiv.org/abs/1906.00067)) | CVPR 2019 | 开放域外部知识 VQA 奠基基准（14K 题），推动了早期 `KRISP`、`MAVEx`、`RA-VQA`、`FLMR` 全系列研究 | 无固定外部知识源与检索真值，在现代强 MLLM 上不检索也能取得较高分数（区分度饱和） |

---

<a id="gaps"></a>

## 3. 核心研究空白（Research Gaps）

1. **开放网页搜索 RL 与显式结构化多模态 KG 尚未打通**：从 `MMSearch-R1`、`VRAG-RL` 到 2026 年的 `DeepMMSearch-R1`、`OpenSearch-VL`、`ModalSearcher`、`WeAgent-MMSearch`，主流工作聚焦开放网页或文档图片检索；开放网页存在结果漂移、API 昂贵、证据不可认证等固有痛点，而结构化 MKG 天然构成确定性、具备符号拓扑与精确 `qrels` 的理想 RL 环境。
2. **原生多轮视觉证据交织与跨图核验刚起步**：`WeAgent-MMSearch`、`ModalSearcher`、`VisBrowse-Bench` 指出早期多模态搜索往往仅首轮搜原图、后续退化为纯文本；在多轮搜索中自主触发文搜图、局部裁剪重搜以及对工具返回图像做跨图核验仍是关键难点。
3. **稀疏结果奖励亟需过程级与证据级信用分配**：多数多模态搜索 RL 智能体仍依赖最终答案二值奖励，长程轨迹信用分配稀疏且易出现“猜对答案但未检到真值证据”；结合结构化路径、必要工具证据路径或 Rubric 过程奖励是核心突破方向。

[显式 MMKG-RAG](mmkg-rag.md) · [文档 MMGraphRAG](mmgraph-rag.md) · [权威综述](surveys.md) · [返回仓库总览](../README.md)
