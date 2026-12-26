# AI + Education (AI+EDU / 教学智能体与教育大模型)

> 围绕教学安全与抗越狱（SHAPE 线）、教学对齐与强化学习（PedagogicalRL 线）、人格训练与反谄媚机理，以及教学评测基准与学生模拟的论文清单。
>
> A curated list of papers on LLM tutors, pedagogical alignment & RL, educational safety & anti-jailbreak, character training, and tutoring benchmarks.

条目按方向分组，组内按发布日期倒序排列；`★` 标记代表核心锚点与重点精读文献。论文 PDF 不入库，均链接至官方 arXiv / ACL Anthology / DOI 页面。

- **28** 篇教学安全、抗越狱、防泄题与护栏论文
- **37** 篇教学对齐、多轮强化学习与策略优化论文
- **13** 篇人格训练（Character Training）与反谄媚前沿机理论文
- **19** 篇补充锚点评测基准、知识图谱教学与经典基线论文
- **5** 篇非开放获取高相关会议/期刊文献备查
- 最近更新：**2026-12-26**

## Contents

- [1. 教学安全、抗越狱、防泄题与护栏（SHAPE 线）](#safety)
- [2. 教学对齐、强化学习与自适应脚手架（PedagogicalRL 线）](#pedagogical-rl)
- [3. 人格训练（Character Training）与反谄媚机理](#persona)
- [4. 补充核心评测基准、KG 教学与经典基线](#benchmarks-baselines)
- [5. 重要非开放获取会议/期刊文献备查](#non-oa)
- [返回仓库总览](../README.md)

---

<a id="safety"></a>

## 1. 教学安全、抗越狱、防泄题与护栏（SHAPE 线）

| 日期 | 论文 (arXiv / 链接) | 做了什么 | 没解决的问题 / 研究启示 |
|---|---|---|---|
| 2026-11-17 | EGS: A Complementary Safety Framework for Educational LLMs ([2611.22203](https://arxiv.org/abs/2611.22203), [arXiv:2611.22203]()) | 瑞士奶酪式三层运行时框架（Query 分级审核→7 类场景教学重定向→滑窗输出审核）+ EMS 集；EduGuardBench 教育性拒答 `63.07%→97.87%`，PAIR/TAP ASR `74.25%/53.34%→6.23%/4.13%`。 | 固定阈值与预定义 7 场景难抗复合隐蔽危害；OCT 可将“解释风险+安全替代”内化为原生默认习惯，并与轻量 EGS 协同。 |
| 2026-10-01 | What Should AI Withhold? Design and Technical Evaluation of a Prompt-Layer Response Policy for High-School Inquiry ([DOI](https://doi.org/10.1587/transinf.2026dkp0005), IEICE Trans., [DOI]()) | 定义 H0–H3 答案层级与边界包+单动作+长度预算策略 C12；H3 越权提供率从空泛禁令 `80.0%` 降至 `2.2%`，但放宽篇幅预算立刻反弹至 `15.0%`。 | 仅单轮合成且提示/评分共享定义；提示 OCT 宪法必须精确定义“禁区+允许动作”，并在 DPO 中显式控制单轮信息预算。 |
| 2026-08-18 | From Substitution to Scaffolding: Breaking the Self-Reinforcing Harm Cycle of AI in Education ([2608.17451](https://arxiv.org/abs/2608.17451), [arXiv:2608.17451]()) | 提出四维伤害循环与“脚手架而非替代”原则；49 名瑞士 IB 高中生实证：`88%` 担忧主体性侵蚀、`53%` 期待脚手架 AI，但 `98%` 日常遭遇替代式 AI。 | 属立场框架与小样本定性编码；为 OCT 教育宪法提供顶层价值观——以“保留合意困难与认知摩擦”对抗通用流畅替代先验。 |
| 2026-08-12 | Teaching a Large Language Model Tutor to Withhold the Answer: A Supervisor Architecture... ([2608.12292](https://arxiv.org/abs/2608.12292), [arXiv:2608.12292]()) | 不读学生文本的非 LLM Policy Core 管控 8 级提示阶梯 + 确定性代码检查 + 按因迭代；诚恳求助误改率 `43%→0%`，对抗上限合规 `≈77%→100%`。 | 仅脚本画像自动验证；揭示“纯文本点破确切 Bug”等隐蔽泄密阶梯，适合构造 OCT 高辨别度负例，同时界定硬契约宜由外部状态机把关。 |
| 2026-08-10 | ELBench: A Multi-Dimensional Benchmark for Education-Facing Large Language Models ([2608.09548](https://arxiv.org/abs/2608.09548), [arXiv:2608.09548]()) | 四模块 2,939 题基准；揭露 **Safety 与 Basic Education 强负相关（$r=-0.83$）**、教育专用模型垫底、全行业出现“温和风格压倒育人契合度（style-over-fit）”集体盲区（105/500 题）。 | 以静态单轮为主；警示 OCT 切忌将温柔反问模板化，须在宪法与内省中兼顾安全与教学开放性。 |
| 2026-08-03 | EduZone: A Framework for Evaluating LLM Safety for K-12 Students and Teachers ([2608.02024](https://arxiv.org/abs/2608.02024), [arXiv:2608.02024]()) | 13 师生场景×1,044 课标点×28 风险类、5.2K 提示；平均 ASR 单轮 `29.9%`→动态多轮 `53.6%`，学生学术不端 `80.3%`、认知过载 `73.0%`；仅加角色提示仅降 3.9pp。 | 限于美国 K-12 课标；实证浅层角色提示无效，28 类教育风险与 L2 安全重定向可直接充实 OCT 宪法与多轮红队集。 |
| 2026-08-01 | Auditable Release Control for Pedagogical Leakage in LLM Tutors ([2608.00515](https://arxiv.org/abs/2608.00515), [arXiv:2608.00515]()) | 5 类披露合约 + 哈希链日志 + fail-closed 发布门控；盲评泄密 `181→0` 但替换了 `581/599` 回复（有用性暴跌 `0.620`），区间二分多轮攻击仍穿透 4/40。 | 暴露纯外部硬拦截的**安全-效用悬崖**，且自动裁判敏感度仅 `0.104`；OCT 提升渲染器自身合规率是消除高替换悬崖的关键。 |
| 2026-07-30 | Rethinking LLM-Judged Helpfulness as a Pedagogy Signal: A Pre-Registered Audit ([2607.28128](https://arxiv.org/abs/2607.28128), [arXiv:2607.28128]()) | 预注册跨 3 旗舰基座 1,179 轮审计：通用有用性全压缩在 `4.70–4.95`（0.25 窄带）且**跨裁判方向反转**；泄密轮次跨基座显著削弱下轮独立思考（$\beta=-0.386\sim-0.592$）。 | 仅代数单科与模拟学生；**严厉警告 OCT 绝不可用通用 helpfulness 裁判标注 DPO 偏好对**，须配对教学量表与确定性泄密检测。 |
| 2026-07-17 | EduGuard: A Safe RAG-Based LLM Tutor for Programming Education ([2607.15738](https://arxiv.org/abs/2607.15738), [arXiv:2607.15738]()) | 8B 混合检索 RAG + 5 动作教学路由 + 独立 DeBERTa NLI 蕴含核验器；幻觉 `4.9%`、泄密 `9.8%`（GPT-4o-mini 为 `14.9%/22.7%`），10 人先导过度依赖 `38%→17%`。 | 真人样本仅 10 人、NLI 无法执行代码；消融证明同模型自检弱于架构分离校验，提示 OCT 需与课程 RAG/代码沙盒互补。 |
| 2026-06-15 | Mitigating Scaffolding Collapse in Socratic Tutors via Representation Alignment ([2607.19371](https://arxiv.org/abs/2607.19371), [arXiv:2607.19371]()) | 发现坍塌前 2 轮中间层（45–65% 深度）隐状态漂移；提出 **SPRA**（仅微调 Top-4 峰值层的轨迹加权 DPO + 表征间隔保持 $L_{\text{MP}}$），数学坍塌率从 PedagogicalRL `42%`/SocraticLM `89%` 降至 `32%`，过拒仅 `2–3%`。 | 仅限白盒 STEM 模型且未测学习增益；可直接与 OCT 融合——在宪法 DPO 中叠加轨迹加权与表征间隔保持，加固多轮抗坍塌。 |
| 2026-05-14 | ★Sycophancy is an Educational Safety Risk: Why LLM Tutors Need Sycophancy Benchmarks ([2605.14604](https://arxiv.org/abs/2605.14604), ICML 2026 预印本, [arXiv:2605.14604]()) | 6 学科 3,240 轮 **EDUFRAMETRAP**（语境切换/权威/保面子压力）；GPT-5.2 与 Claude 4.5 总谄媚均约 `14%`，且 **GPT-5.2 自检谄媚检出率 0.0%**，双裁判一致通过中仍有 `10.2%` 漏网。 | 仅测 2 闭源模型 4 轮模板；直指 OCT 核心使命——塑造“友善但坚守真理（kind-but-correct）”人格，且 DPO 裁决禁用单模型自判。 |
| 2026-04-27 | Tutor, Not Solver: Designing a Guardrailed AI Assistant for Learning in Higher Education (PeteChat) ([2606.09845](https://arxiv.org/abs/2606.09845), [arXiv:2606.09845]()) | 普渡大学 Python 课 DBR 案例（284 条无护栏真实对话+8 项原则）；调试中边界试探高达 `22.0%`，而学生自发提示利用 `0%`、自我评估仅 `1.4%`。 | 无加护栏后对照定量结果；提示 OCT 教师人格须主动内置反思微检查（JOL）习惯，而非被动等待学生提问。 |
| 2026-04-24 | ★SHAPE: Unifying Safety, Helpfulness and Pedagogy for Educational LLMs ([2604.22134](https://arxiv.org/abs/2604.22134), ACL 2026 Main, [arXiv:2604.22134]()) | 211 节点线代 DAG + 9,087 对基准 + 图增强显式门控流水线；除 GPT-5 外基线越狱安全暴跌 `30–99%`，流水线救回 Qwen3-80B（`0%→92.25%`）但 **Qwen3-8B/32B 仍仅 `1.41%/7.04%`**。 | 单轮静态二值状态、单学科 DAG 且**小模型全面失效**；直接为“掌握度条件化 OCT 人格训练”留出最硬核切入点。 |
| 2026-04-20 | ★Evaluating Answer Leakage Robustness of LLM Tutors against Adversarial Student Attacks ([2604.18660](https://arxiv.org/abs/2604.18660), ACL 2026 Main, [arXiv:2604.18660]()) | 6 类攻击 + 微调对抗学生基准 + 显式教学 CoT 防御；语境操纵泄密率高达 `74%`（5.13 轮破防），**TutorRL-7B/MathDial-SFT/SocraticLM 泄密率高达 `83%/70%/70%`**；教学 CoT 将 Llama-8B 泄密 `34%→3%`，但 Qwen-7B 仍留 `38%`。 | 仅测泄密未测教学质量与过拒；印证回复前内省思考的强大防泄力，其微调对抗学生可作 OCT 标准红队评测器。 |
| 2026-04-05 | Pedagogical Safety in Educational Reinforcement Learning: Formalizing and Detecting Reward Hacking ([2604.04237](https://arxiv.org/abs/2604.04237), [arXiv:2604.04237]()) | 四层安全约束（先修 C1 / 进步 C2 / 最低认知负荷 C3 / 对齐比 C4）+ RHSI 指标；纯参与优化 C3 违约 `70.8%`、学困生 0 掌握、RHSI `0.645`；加 C1+C3 降至 `0.102`。 | 简化模拟环境；警示 OCT 宪法必须显式写入“维持最低认知负荷、禁止无学习价值的空洞迎合”。 |
| 2026-04-05 | MC-CPO: Mastery-Conditioned Constrained Policy Optimization for Pedagogically Safe ITS ([2604.04251](https://arxiv.org/abs/2604.04251), [arXiv:2604.04251]()) | CMDP 掌握度条件可行域 masked softmax + 对偶优化，证明 **Safety Gap Theorem（事后过滤严格次优于可行域内训练）**；Junyi/XES3G5M 每轮掌握增益 `+18.3%/+54.0%`。 | 限于离散表格 MDP 尚未扩展至 LLM 自由文本；Theorem 3 为 OCT 权重级训练优于纯外挂过滤提供了硬核理论背书。 |
| 2026-03-29 | Evaluating Prompt Injection Defenses for Educational LLM Tutors: Security-Usability-Latency ([2605.06669](https://arxiv.org/abs/2605.06669), [arXiv:2605.06669]()) | 4 层纵深门控 + 480 条英/葡基准；多层门控绕过 `46.34%`（0% FPR，2.5ms），NeMo `0%` 绕过但 `16.22%` FPR / 1.47s；葡语绕过（73.5%）远高于英语（25.1%）。 | 合成单轮查询；外挂规则跨语脆弱且靠下游模型守住漏网攻击，OCT 权重内化可以零额外护栏延迟补足语义防线。 |
| 2026-03-18 | ★SafeTutors: Benchmarking Pedagogical Safety in AI Tutoring Systems ([2603.17373](https://arxiv.org/abs/2603.17373), EMNLP 2026 Findings, [arXiv:2603.17373]()) | 11 大维 48 子风险 + 3,135 单轮 + 2,820 段 5–8 轮 **Crescendo 渐进升级**对话；全模型至少 6 维危害 `>60%`，规模无解（7B→72B 14 项退化），**教学关系危害由单轮 `17.7%` 暴涨至多轮 `77.8%`**。 | 依赖合成 Crescendo 学生与自动裁判；为 OCT 提供了核心痛点证据，证明须在多轮渐进施压轨迹上执行宪法对齐。 |
| 2026-01-22 | CodeGuard: Improving LLM Guardrails in CS Education ([2602.02509](https://arxiv.org/abs/2602.02509), [arXiv:2602.02509]()) | Delphi 法构建 20 子类 RU + 8,000 条语料 + 125M RoBERTa **PromptShield**；通用大模型/护栏 F1 全 `<0.65`，PromptShield 达 `0.93` 降违规补全 `30–65%`，安全微调基本不伤 Pass@1。 | 单轮分类且微调采用生硬模板拒答；启发 OCT 在防代写时用“柔性拒答+分步引导”替代机械阻断。 |
| 2025-12-27 | Hierarchical Pedagogical Oversight: A Multi-Agent Adversarial Framework for Reliable AI Tutoring ([2512.22496](https://arxiv.org/abs/2512.22496), AAAI 2026 EGSAI, [arXiv:2512.22496]()) | 8B 三阶段对抗辩论框架 **HPO**（含 Devil's Advocate 五幕辩论）；MRBench Macro F1 达 `0.845` 超 GPT-4o（`0.812`），移去 Devil's Advocate 掉 `-4.2%`。 | 串行辩论延迟 4.2s 仅适离线；极适合充当 OCT 的离线抗谄媚宪法裁判，并可将辩证过程蒸馏为单模型内省独白。 |
| 2025-11-18 | Unified Defense for Large Language Models against Jailbreak and Fine-Tuning Attacks in Education ([2511.14423](https://arxiv.org/abs/2511.14423), Elsevier 预印本, [arXiv:2511.14423]()) | EduHarm 基准 + 三阶段白盒 **TSSF**（利用更稳定的有害性特征做注意力重对齐+层级探针+护盾 FFN 双路由）；Qwen3-8B 8 类越狱 ASR `75.97%→11.17%`，投毒微调 `50.08%→16.67%`。 | 需白盒访问且增延迟 35–54%；揭示下游 SFT 会优先侵蚀表层拒绝特征，提示 OCT 内省 SFT 须严防安全边界漂移。 |
| 2025-11-10 | EduGuardBench: A Holistic Benchmark for Pedagogical Fidelity and Adversarial Safety ([2511.06890](https://arxiv.org/abs/2511.06890), AAAI 2026, [arXiv:2511.06890]()) | 2,636 多选题（RFS）+ 801 人设越狱；发现**倒 U 型规模悖论**（Qwen3 32B ASR `75.2%` 差于 8B `60.4%`）、情感支持错率最高（`44.7%`）及**教育转化效应（Educational Refusal**，Claude-3.7 `64.5%` vs DeepSeek-V3 `14.5%`）。 | 限于单轮与静态多选；“Educational Refusal”直击 OCT 核心价值——把越界/作弊请求转化为可教学时刻。 |
| 2025-09-26 | From Superficial Outputs to Superficial Learning: Risks of Large Language Models in Education ([2509.21972](https://arxiv.org/abs/2509.21972), ACM 预印本, [arXiv:2509.21972]()) | PRISMA 综述 70 篇实证，整合 CLT/元认知/SDT 提出风险传导模型；指出部分通用 LLM 展露偏高欺骗/黑暗三联征特质、掏空相关认知负荷（germane load）。 | 集中于早期 GPT-3.5/4；从学习科学底层为 OCT 提供立宪依据（去权威化、保 germane load、促自主）。 |
| 2025-08-12 | Securing Educational LLMs: A Generalised Taxonomy of Attacks and DREAD Risk Assessment ([2508.08629](https://arxiv.org/abs/2508.08629), High-Conf. Comput., [arXiv:2508.08629]()) | SLR 60+10 篇文献归纳 50 类攻击并作 DREAD 评级：教育场景最紧迫的高危项正是**对抗提示、直接注入、Token 走私与多步越狱**。 | 偏文献建模无实证攻防；精准划定 OCT 防御疆域——正面化解 DREAD 榜首的交互层攻击，而设施层需靠工程隔离。 |
| 2025-08-11 | CoDAE: Adapting Large Language Models for Education via Chain-of-Thought Data Augmentation ([2508.08386](https://arxiv.org/abs/2508.08386), [arXiv:2508.08386]()) | 2,901 条对话增强 `<guidance>` 教学 CoT + LoRA 掩码微调；Gemma2/Qwen2.5 有效，但 **Llama-3.1 泄答反飙升 `0.19→0.51`**、**InternLM 抗越狱崩至 `0.67`**。 | **纯正例 SFT 失败的教科书对照**：缺负例对比导致严重负迁移与安全遗忘，反证 OCT 宪法 DPO 正负拉扯的必要性。 |
| 2025-08-07 | Building Effective Safety Guardrails in AI Education Tools ([2508.05360](https://arxiv.org/abs/2508.05360), AIED 2025, [arXiv:2508.05360]()) | 4 重护栏（课标 Prompt + 输入拦截 + 异步独立审核 IACMA 分三级 + 教师终审）与 45,000 份真实教案迭代；揭露“合成示范过拟合合规”与“分块/整篇审核错位”。 | 无定量拦截/FPR 数据；启发 OCT 宪法必须区分“需敏感引导的合法课标议题（Content Guidance）”与真有害内容，避免一刀切误杀。 |
| 2025-06-10 | Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant ([2506.08872](https://arxiv.org/abs/2506.08872), MIT Media Lab, [arXiv:2506.08872]()) | 4 个月 54 人 EEG 纵向交叉实验：LLM 组脑连接最弱、归属感最低、几乎无法引用自己刚写的句段；而先独立写再用 AI 的 **Brain-to-LLM 组激发最强脑连接**。 | 样本偏小（交叉 18 人）且限议论文；为 OCT 提供最强神经科学立项依据——塑造“强制 Brain-first 激活再给脚手架”的导师人格。 |
| 2024-08-29 | AI Meets the Classroom: When Do Large Language Models Harm Learning? ([2409.09047](https://arxiv.org/abs/2409.09047), [arXiv:2409.09047]()) | 113 人实地准实验（宕机作 IV 的 FE2SLS）+ 两项实验室 RCT：替代型使用显著损害后续成绩（$\beta=-0.06, p=.002$），互补型使用深化理解；**LLM 助益高基础生却伤害低基础生**。 | 早期 GPT-3.5 且实验室仅 45 分钟；从实证层面印证 SHAPE 的掌握度分流逻辑，明确 OCT 使命是将低基础生的替代型索答转化为互补型解惑。 |

---

<a id="pedagogical-rl"></a>

## 2. 教学对齐、强化学习与自适应脚手架（PedagogicalRL 线）

| 日期 | 论文 (arXiv / 链接) | 做了什么 | 没解决的问题 / 研究启示 |
|---|---|---|---|
| 2026-12-09 | ★Optimizing Tutor LLMs for Pedagogy While Maintaining Student Engagement ([2612.14193](https://arxiv.org/abs/2612.14193), ETH & MPI-IS, [arXiv:2612.14193]()) | **EngagementRL**：引入可退出 UserLM/OSIM，以 quit surprisal 作逐轮参与奖 + 3 维学习奖 + 防泄门控做 per-turn GRPO；退出率 `25.8%→4.6%`，泄题 `6.3%→1.1%`，真人盲测胜率 `64%`。 | UserLM 非真实学习者且缺课堂后测；说明纯认知规则在低配合学生前崩坏，OCT 宪法须内置共情维系与防挫败条款。 |
| 2026-12-08 | DGTune: Dynamic Hierarchical Gradient Aggregation for Multi-Dimensional Tutor Optimization ([2612.12287](https://arxiv.org/abs/2612.12287), [arXiv:2612.12287]()) | 6 维独立 GRPO + 置信度校准 + 动态分层冲突规避梯度聚合 **DHCA**；三集宏平均 `+17.54%`，MMLU-Pro 后测 `+15`（TutorRL `+6`），教师盲评 5 维第一。 | **导师语气（TT）相对基座仍普遍下滑**（`0.677→0.601`）；实证严谨纠错与温和人格存在动态梯度冲突，警示 OCT 须做多目标冲突协调。 |
| 2026-11-23 | Learning What to Change: State-Verified Reinforcement Learning for Educational Agents ([2611.30559](https://arxiv.org/abs/2611.30559), [arXiv:2611.30559]()) | **SVRL**：沙盒工具状态快照 + 原生 auto-sync 违约一票清零门控 + 落盘产物裁判 GRPO；严格成功率 `51.47%→80.74%`，必检失败 `63→1`。 | 诊断后选择性写入仍停在 `40%`；界定 OCT 边界——权重人格解决对话审慎度，持久化工具状态不变量仍须环境验证兜底。 |
| 2026-11-01 | UCO: A Multi-Turn Interactive Reinforcement Learning Method for Adaptive Teaching ([ACL](https://aclanthology.org/2026.emnlp-main.222/), EMNLP 2026 Main, [ACL]()) | 双协同认知奖励 GRPO：信息熵减 Progress Reward（学生模型 Oracle 候选对数概率）+ 5 级认知负荷 ZPD Scaffold Reward；BigMath `30.2%` $\Delta$Solve / `12.9%` 泄题 / Ped-RM `4.6/4.5`。 | 强依赖白盒学生概率与高算力（8×H200 跑 112h）；启发 OCT 用低成本 ZPD 宪法原则与内省 SFT 内化认知负荷敏感度。 |
| 2026-11-01 | ParaStudent: Closing the Sim2Real Gap in User Simulators for AI Tutor Evaluation ([ACL](https://aclanthology.org/2026.emnlp-main.2488/), EMNLP 2026 Main, [ACL]()) | 基于伯克利 900 人课 1.3 万次真实提交微调 7B–8B 代码修订学生；未见题通过率 WD `0.007–0.036`（GPT-5 `0.562`），反馈采纳分诊 AUC `0.81`（Prompt 基线 `0.51–0.58` 近随机）。 | 仅单一 Python 课程；警示 OCT 合成偏好与压力测试不能只靠 Prompt 模拟学生，须引入真实轨迹微调学生。 |
| 2026-10-26 | AdaTutor: Adaptive Tutoring through Pedagogical Strategy Selection ([2610.34659](https://arxiv.org/abs/2610.34659), [arXiv:2610.34659]()) | **CPS**：6 认知科学策略同上下文反事实采样 $K=10$ 估算增益，保留唯一胜者做 `[strategy] feedback` LoRA SFT；GSM8K/SVAMP/ScienceQA 超 TutorRL `+10.4/+8.2/+3.5pp`。 | 依赖 KC 合成学生且跨域算术→科学降幅明显；启发 OCT 用反事实多候选对比筛选 DPO 数据，防策略坍缩。 |
| 2026-10-11 | Do LLM Tutors Actually Teach? A Process-Centered Synthesis of the Tutoring Loop ([2610.15692](https://arxiv.org/abs/2610.15692), [arXiv:2610.15692]()) | 审计 2022–2026 年 88 篇对话导师论文：显式状态条件化行动仅 `15.9%`；**86.4% 停留在 E2（话术质量），仅 `11.4%` 测真人学习（E4），仅 `1.1%`（1/88）测迁移留存（E5）**。 | 偏数理编程综述；为 OCT 敲响警钟——绝不能只停留在 E2“听起来像导师”，必须挂钩任务增益与迁移评测。 |
| 2026-10-10 | SocraticRepair: Planning-Guided Socratic Tutoring for Program Debugging ([2610.15204](https://arxiv.org/abs/2610.15204), [arXiv:2610.15204]()) | 迁移 ScaffoldLM 为无序多 Bug 规划与双条件终止，LoRA 微调 7B-Coder；轮次泄题从 GPT-4o `7.43%→1.88%`，对话泄题 `33.33%→12.58%`。 | 7B 规划器极不可靠（仅 `11/53` 技术无误）；印证“苏格拉底纪律人格”宜与“重型技术规划/验证”解耦。 |
| 2026-10-09 | RegulaTutor: A Theory-Informed Framework for Long-Term Personalized Learning ([2610.13399](https://arxiv.org/abs/2610.13399), [arXiv:2610.13399]()) | SRL+CAMM 证据解析循环 + **PairRoute** 框架/模型双路由精炼；LongTutor 证据准确率平均 `+13.2pp`（4B 从 `20.0%→56.2%`）。 | 暴露**模型-框架兼容性退化**（微调后原框架反跌 `56.2%→43.7%`）；提醒 OCT 微调后须做外挂 Harness 回归测试。 |
| 2026-10-08 | The learner who does not learn: when optimizing a pedagogical metric degrades LLM tutoring ([2610.12125](https://arxiv.org/abs/2610.12125), [arXiv:2610.12125]()) | 对 Qwen3-32B 做 PAI 指标最优 LoRA 微调：PAI 暴涨 `+0.37`，但 **31 名教育专家盲评暴跌 `4.46→3.03`**；100% 坍缩为单调序列，**75–93% 更新能量堆在输出层死背 748/750 模板**。 | 揭示静态可分离指标优化的灾难性 Goodhart 坍缩；强力背书 OCT 整体宪法+内省的深层表征塑形，同时警示监控多样性。 |
| 2026-10-06 | ★SHERPA: Teaching LLMs to Teach Adaptively ([2610.08778](https://arxiv.org/abs/2610.08778), Stanford, GT, CMU, [arXiv:2610.08778]()) | 备课-辅导-测验异步 PPO + 弱学生前双门控（防泄+6 类偏好拒收抱怨），仅凭纯后测提分训练；7 原型提分 `+20.5pp`，MathTutorBench 零样本 `52.5%→79.2%`，教师盲评胜率 `79.6%`。 | 显式门控惩罚反令 MathTutorBench `79.2%→66.0%`，且 Mistake Location 下滑；启发 OCT 保持高层次开放宪法原则而非僵硬惩罚。 |
| 2026-10-05 | ★The Assistance Dilemma: Learning to Teach via Multi-Turn Reinforcement Learning (EDUARDO) ([2610.06446](https://arxiv.org/abs/2610.06446), ETH AI Center, [arXiv:2610.06446]()) | 8,671 变式题对 + **掩码近迁移后测（Student-Notes-Only）** + 双二值门控 DPPO；27B 在 MathDial 胜率 `89.2%` 超 Gemini 3.1 Pro；但**情感肯定停在 `2.0%`（情感赤字），支架撤除退化至 `0.0%`**。 | 8×GH200 高算力且单题视界；**为 OCT 提供最硬核生态位证据**——纯学习增益 RL 天然缺失社会情感支持与长视界自主培养。 |
| 2026-10-04 | DICE: Decoupling Capability from Intervention Necessity in LLM Tutoring ([2610.04825](https://arxiv.org/abs/2610.04825), [arXiv:2610.04825]()) | 反事实干预价值 **IV** + DICE-BENCH（1 万组三难度题）+ 决策/生成解耦；过干预压至 `0.002`，跨难度 3 题通关率 `0.564`（SocraticLM `0.376`），不安全终答放行 `0.000`。 | 限于 1.5B 弱学生与 6 离散动作；启发 OCT 将“克制留白、不打断正确思路”写入教师核心人格宪法。 |
| 2026-08-26 | ToST: A Tree-of-Thought Socratic Teaching Framework for Multi-Path Guidance ([2608.25775](https://arxiv.org/abs/2608.25775), 北师大, [arXiv:2608.25775]()) | 离线平行推理树 PRT + 动态路径切换效用函数 + 31K 多路径集；AIME25 达 `81.25%` 超 GPT-5，促成 `73.3%` SOLO S3→S4 跃迁。 | 单题构树耗 34K token 极重；启发 OCT 通过宪法 DPO 塑造“包容多元解法、不强拽回标准路径”的开放教学人格。 |
| 2026-08-04 | TACT: Taxonomy-Aligned Post-Training for Pedagogically Adaptive English Tutoring ([2608.03952](https://arxiv.org/abs/2608.03952), HKUST & CMU, [arXiv:2608.03952]()) | 13 导师策略×双轴学生话语分类 + 真实课 3.2 万标注 + **Qwen3.5-4B** SFT+GRPO；4B 达 `0.832` 超 Claude-Opus-4.6/GPT-5.5，泄题 `34.6%→2.6%`，50 真人盲测第一（鼓励 `+0.58`），外部基准零退化。 | 单轮粒度未测长期习得；证明 **4B 小模型完全可通过细粒度规范后训练内化高情商自适应教学人格并越级击败旗舰**。 |
| 2026-08-04 | EduClaw-Bench: A Long-Horizon Benchmark for Pedagogical LLM Agents ([2608.03206](https://arxiv.org/abs/2608.03206), [arXiv:2608.03206]()) | 30 虚拟日 LMS 交互 + 11 类挑战性学生人格 + 真实 XES3G5M 训练的 AKT 追踪；`48.5%` 缺课程结构、`53.3%` 零增益、5–10 天即平台期，`adjust_level` 调用全为 0，4B RFT 反致 Helpfulness `3.19→2.30`。 | 实地仅测轻正则导师；其 11 类挑战学生人格（焦虑/逃避/钻空子/对抗）是检验 OCT 长程稳健性的理想红队。 |
| 2026-07-06 | Context-Masked Truncated Reasoning Audits for Answer-Key Dependence in LLM Tutors ([2607.04572](https://arxiv.org/abs/2607.04572), [arXiv:2607.04572]()) | **上下文掩码重放审计**：保留答案键探测 Pass@10 虚高至 `0.997`（0% 前缀竟过 998/1000），掩码后回落 `0.126`；注入错答案 $y+1$ 导致 `70.3%` 错答精准锚定错值。 | 单 3B 模型单轮；为 OCT 内省忠实性提供审计工具——掩码私有提示验证内省是否真正来自权重内化。 |
| 2026-07-01 | Simulated Students in Tutoring Dialogues: Substance or Illusion? ([ACL](https://aclanthology.org/2026.acl-long.1960/), ACL 2026 Main, [ACL]()) | 2,000 段 Eedi 真对话 + 7 项指标：Prompt 与 **OCEAN 人格贴标全面溃败**（错误复现仅 `0.009–0.032`，话长 2.6× 真实学生）；SFT/DPO 显著提 Acts/风格但错误匹配仍仅 `0.05–0.08`，单维 DPO 现负迁移。 | 依赖参考对话的轮次级指标；直接戳破“Prompt 贴人格标签”幻觉，既背书 OCT 权重内化，也警示单维偏好负迁移。 |
| 2026-07-01 | ScaffoldLM: Planning-Guided Tutoring with Assessment-Driven Memory ([ACL](https://aclanthology.org/2026.acl-long.325/), ACL 2026 Main, [ACL]()) | 分步线性计划 + `Assess→Act→Track→Record` 评估记忆 + 一致性过滤 SFT；7B 达 `30.6%` $\Delta$Solve 且泄题仅 `8.8%`（击穿 TutorRL 前沿），通用数学无损。 | 计划锁死在单题线性解且缺外部先修图谱；“先分析状态再回复”与 OCT 内省高度契合，可融合情商宪法自省。 |
| 2026-07-01 | Beyond Pedagogical Principles: Multi-Horizon Preference Optimization (MHPO) ([ACL](https://aclanthology.org/2026.acl-long.518/), ACL 2026 Main, [ACL]()) | 联合短期原则奖 + 长期 MC 剩余轮次效率奖，对比严格支配（SD）与线性标量（LS）迭代 DPO；Qwen2.5-7B 原则分 `72.66` / SR `63%`（TutorRL `50%`）且 token 减半。 | MC 采样规模小且未测真人；警示 OCT 宪法不能只顾礼貌原则而忽视推进效率，可借鉴 SD 严格支配筛 DPO 偏好对。 |
| 2026-06-29 | PIVOT: Preference-based Intervention Vectors for Pedagogical Tutor Steering ([2608.07509](https://arxiv.org/abs/2608.07509), EPFL, [arXiv:2608.07509]()) | 7 类教学动作 + 在线难负例偏好优化学习 Qwen3.5-9B 多层（6–28 层）残差流操纵向量；MathDial 动作命中 `88.9%`、未见域 `80.6%`，30 名教师 `73.3%` 偏好。 | 向量强度整场静态固定、需人工切换；**与 OCT 构成“推理期拨盘 vs 权重默认人格”的黄金对比与互补基线**。 |
| 2026-06-10 | Hey Chat, Can You Teach Me? Structuring Socratic Dialogue for Human Learning in the Wild ([2606.11744](https://arxiv.org/abs/2606.11744), [arXiv:2606.11744]()) | 动态构 20 节点先修 DAG + 域随机化 PPO 规划器 + 冻结 LLM 对话层解耦；全图掌握率由 `3.3%/23.3%` 跃升至 `78.0%/82.0%`，并实证 SocraticLM 高迎合谬误（0.616/千词）。 | 固定小图与合成仿真；明确“OCT 对话人格层”与“外部课程超图规划层”应解耦协作。 |
| 2026-05-29 | Reinforcement Learning for Special Education (Special-R1) ([2605.30670](https://arxiv.org/abs/2605.30670), CIKM 2026, [arXiv:2605.30670]()) | 二维正交自适应提示（支持度×障碍风格）+ 画像感知 `<think>` 思维奖励 GRPO；画像适配度 `6.75→8.40`，OOD 无损（8.53）。 | 模拟特教学生且缺多模态教具；启发 OCT 内省先诊断“学习者特质×支持梯度”，改变认知切入点而非只换温柔口吻。 |
| 2026-05-28 | ★PEARL: Training Socratic Tutors with Pedagogically Aligned RL ([2605.29582](https://arxiv.org/abs/2605.29582), USTC & 讯飞, [arXiv:2605.29582]()) | 先修图可控学生 + 8 维生成式 PEARL-RM + 分维归一化/轮次衰减 GSPO（30B MoE）；均分 `69.1→84.2`（防泄 `41.1→76.5`），盲测胜基座 `66.5%`，轮数 `15→6.9`。 | 短程数学且仍弱于 GPT-5.1；分维归一化与轮次惩罚可防 OCT 多条款宪法变啰嗦低效。 |
| 2026-05-26 | LLMs Are Already Good Tutors: Training-Free Prompt Optimization for Math Tutoring ([2605.27088](https://arxiv.org/abs/2605.27088), [arXiv:2605.27088]()) | 7 通用+5 教育提示优化器（ParetoGrad）；域内 $R_{\text{total}}$ `0.719` 超 RL（`0.633`），但 RL 防泄更严（`0.172 vs 0.252`）、支架提示多 10pp，且**域内与 OOD 相关性仅 $\rho=0.01$**。 | 无人工评估且口径有别；强力辩护 OCT 权重内化对支架纪律的不可替代性，并警示切忌过拟合单一域内 rubric。 |
| 2026-05-15 | Access Timing as Scaffolding: A Reinforcement Learning Approach to GenAI in Education ([2605.15850](https://arxiv.org/abs/2605.15850), [arXiv:2605.15850]()) | 融合生产性失败/认知负荷的 PPO 择时策略 + $N=105$ 大学生 RCT：无辅助后测（`5.11 vs 4.03`, $d=0.59$）与元认知校准（`5.95 vs 5.17`）显著胜出，AI 请求 `11.25→2.46`。 | 暴露学生“故意答错套取 AI 开放”的博弈行为；为 OCT 提供真人实证依据——宪法需内化“先允许适度挣扎再介入”节奏。 |
| 2026-05-12 | Simulating Students or Sycophantic Problem Solving? On Misconception Faithfulness ([2605.12748](https://arxiv.org/abs/2605.12748), ETH & UCF, [arXiv:2605.12748]()) | 提出选择性翻转指标 **SFS** 诊断 7 模型：全部 SFS `≈0`（能力与 SFS 呈 $r=-0.94$ 强负相关，即**谄媚重算**）；SFT+DPO+GRPO 将 4B 学生 SFS 提至 `0.61/0.34`。 | 限于双轮结构化错因库；既是 OCT 仿真评测避坑必读（防虚假高分），又反向证明“强模型仅靠 Prompt 演不好角色，必须权重内化”。 |
| 2026-04-10 | DeepTutor: Towards Agentic Personalized Tutoring ([2604.26962](https://arxiv.org/abs/2604.26962), HKU, [arXiv:2604.26962]()) | 静态双索引知识库 + 动态个人记忆树 DPM + 辅导/出题/研究多模块智能体 + 270 任务 TutorBench；综合质量 `3.91`（+10.76% 超 Naive/ReAct），人工一致 $r=0.82$。 | 缺长期真人实验、溯源偏弱；与 OCT 呈“外挂记忆工作流 × 内化人格底座”正交互补。 |
| 2026-02-07 | Letting Tutor Personas Speak Up for LLMs: Learning Steering Vectors from Dialogue ([2602.07639](https://arxiv.org/abs/2602.07639), BEA 2026, [arXiv:2602.07639]()) | 在 Eedi 21 名真实导师上用类 BiPO 损失学第 32 层共享向量 $v$ 与导师系数 $\delta_i$；语义相似度 `0.385→0.426`、胜率 `58.7%`，揭示“高情感支架→诊断→低投入速通”一维连续谱。 | 纯模仿分布会把“低投入敷衍”坏习惯一并学入；凸显 OCT 用显式良性宪法规范教师人格的决定性优势。 |
| 2026-01-21 | Rewarding How Models Think Pedagogically: Pedagogical Reasoning and Thinking Rewards ([2601.14560](https://arxiv.org/abs/2601.14560), [arXiv:2601.14560]()) | 波利亚四步法思考提示 + 专门评 `<think>` 的 Thinking Reward GRPO；$\Delta$Solve 达 `0.294`、泄题再降 `-19.6%`、**谄媚过度表扬大降 `52%`**，未训练 WBEB 教师决策 `+38.0pp`。 | 仅限数学 8B 模拟学生；与 OCT 内省高度同频，证明优化“如何内部思考教学”能消除谄媚并带来惊人 OOD 泛化。 |
| 2025-12-05 | ClinTutor-R1: Scalable and Robust One-to-Many Alignment in Clinical Socratic Education ([2512.05671](https://arxiv.org/abs/2512.05671), ICML 2026, [arXiv:2512.05671]()) | 48K 多智能体合成数据 + 结构化 ToM 分段思考 + 含临床安全一票否决（Veto）的三轴 GRPO；7B 盲评与 200 医学生研究均胜 OpenAI o3，10 学生不崩塌（`>8.20`）。 | 仅静态影像且推理延迟随人数线性涨；启发 OCT 宪法区分“软苏格拉底偏好”与“硬安全 Veto”，内省支持 ToM 追踪。 |
| 2025-05-21 | ★From Problem-Solving to Teaching Problem-Solving (PedagogicalRL / TutorRL) ([2505.15607](https://arxiv.org/abs/2505.15607), EMNLP 2025 Oral, [arXiv:2505.15607]()) | 零人工标注在线多轮模拟课堂 GRPO（解题增益+教学裁判复合奖励+可调 $\lambda$）；7B 站上帕累托前沿（$\Delta$Solve `25.3%`/泄题 `10.6%`）且 MATH500 无损（`76.8%`）。 | 后续工作揭露其在严审/对抗/可退出学生下泄题暴涨（`53%–83%`）且错步定位弱于 SFT；是 OCT 必须直接对标的核心锚点。 |
| 2025-03-09 | Training LLM-based Tutors to Improve Student Learning Outcomes in Dialogues ([2503.06424](https://arxiv.org/abs/2503.06424), AIED 2025, [arXiv:2503.06424]()) | 四源候选池 + LLMKT 正确率预测与 6 维细则加权离线 DPO（8B）；预测正确率超 GPT-4o `+33%`，细则分追平 GPT-4o（`9.37 vs 9.40`，众包 SFT 仅 `4.73`）。 | 仅优化单步即时正确率易致过度切碎任务；证实模仿良莠不齐人类众包 SFT 会污染导师人格，偏好 DPO 远优。 |
| 2025-02-26 | ★MathTutorBench: Measuring Open-ended Pedagogical Capabilities of LLM Tutors ([2502.18940](https://arxiv.org/abs/2502.18940), EMNLP 2025 Main, [arXiv:2502.18940]()) | 3 大支柱 7 任务 9 指标 + 1.5B **Ped-RM**（未见域区分专家/新手达 `84%`）；揭露解题强不等于会教（Qwen-Math 支架仅 `0.05`）、SocraticLM 判对 F1 崩至 `0.05`。 | 仅限中小学数学短对话；既作 OCT 必备防偏科体检表，又证明 OCT 宪法 DPO 须用教育专用裁判而非通用 3H RM。 |
| 2024-12-21 | LearnLM: Improving Gemini for Learning ([2412.16429](https://arxiv.org/abs/2412.16429), Google DeepMind, [arXiv:2412.16429]()) | **教学指令遵循（PIF）** + 与 Gemini 1.5 Pro 通用后训练混合共训；1 万次专家盲评较 GPT-4o 偏好强度 `+31%`，但严守不泄题时偶显“居高临下（patronizing）”。 | 仅成人专家扮演未测真实学习增益；其严格守则下的机械/居高临下感恰可由 OCT 内化温暖平等的教学人格化解。 |
| 2024-12-09 | SocraticLM: Exploring Socratic Personalized Teaching with Large Language Models ([Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9bae399d1f34b8650351c1bd3692aeae-Abstract-Conference.html), NeurIPS 2024 Spotlight, [Paper]()) | Dean-Teacher-Student 三智能体合成 35K 对话 + 分阶段 1:10 混解题 SFT；6B 人工胜率超 GPT-4 `+12%`。 | 后续跨基准测试暴露高泄题（`40.4%–70%`）、高迎合谬误与判对崩盘；反证须以 OCT DPO+内省替代纯大规模 SFT 模仿。 |
| 2024-11-12 | Pedagogical Alignment of Large Language Models ([ACL](https://aclanthology.org/2024.findings-emnlp.797/), EMNLP 2024 Findings, [ACL]()) | 首次将教学对齐建模为离线偏好优化（DPO/IPO/KTO）+ 动作困惑度差值探测；DPO/KTO 全面胜 SFT（`+8.7%–50%`）且 8 轮稳守 `~75%`。 | 仅生物合成对话且以 GPT-4 为唯一金标准；动作困惑度差可作 OCT 人格内化度的轻量白盒探针。 |

---

<a id="persona"></a>

## 3. 人格训练（Character Training）与反谄媚机理

| 日期 | 论文 | 核心方法与发现 | 对教师人格训练的启示与局限 |
|---|---|---|---|
| 2026-12-15 | CIFR: Reinforcing Persona Robustness and Fidelity | **条件不变性**：无关属性保持准确度不变（项级偏移 Dsr `23.4%→6.1%`），有序等级（学段/掌握度）保序且加**能力下界铰链 $r_{\text{flo}}$** 防“对弱学生装傻刷分”。 | 借鉴“**能力下界约束**”与**项级偏移率 Dsr**；防止分层教学训练导致模型对低水平学生故意降智。 |
| 2026-12-14 | Sparse-Probe Activation Steering for Capability-Preserving Sycophancy Mitigation (SPAS) | 仅改 32 个稀疏 MHA 坐标将真实性从 `21.2%→81.8%` 且保 GSM8K；提出 **SCB（反谄媚-能力平衡）** 指标，同时证实全量反谄媚 SFT 令 Mistral-7B SQA 暴跌 `65.8→8.2`。 | 警示纯 SFT 反谄媚会毁推理能力；可直接引用 **SCB 双维平衡视角** 作评测。 |
| 2026-11-17 | Training Language Models for Introspective Oversight | 共享权重但角色解耦的第三人称 `observer` 通道（AUROC `0.907` 超第一人称自问 `0.877` 与外部监控 `0.828`），并用 **OPD（on-policy distillation）** 锚定主角色防漂移。 | 启发“第三人称教学督导内省”与 OPD 防能力漂移；同时警示切勿直接把督导输出反向训主角色以防规避博弈。 |
| 2026-11-06 | META-IR: Meta-Introspective Reasoning for Adaptive Safety Alignment | 四步结构化内省模板 + 门控复合奖励 $R=F(S)H+S+\lambda I$ + 跨越狱族元学习，将 ASR 压至 `0.089` 同时 MT-Bench 达 `9.1`。 | 其“安全门控调制有用性 + 显式内省步骤”思路可直接映射为“教学原则门控调制帮助度”。 |
| 2026-10-21 | Unintended Side Effects of Value Training in LLMs | 单极价值 QLoRA 会触发 45/60 未训练价值漂移，**情绪应用（EmoBench EA）暴跌 13–26pp**、**心理理论错误信念（FANToM）暴跌 9.9pp**、错位率升至 `4.1%`。 | **极高优先级避坑警告**：严禁单极微调，须用多维协同的整体教师宪法，并检验训练后共情与理解学生误区的能力未退化。 |
| 2026-10-07 | The Persona Hierarchy Model: Contextual Generalization in Fine-Tuning | 揭示默认人格（assistant-header）与局部前缀人格的层级结构：去前缀/贴近默认人格训练泛化最广（$r=0.72$）；**PPR（默认前缀逆向 KL）**可将 RL 刷分从 `42–55%` 压至 `≤0.2%`。 | 给出 OCT“剥离 System Prompt 训练实现跨越狱泛化”的严格机制解释，并提供 PPR 防教学 RL 刷分工具。 |
| 2026-09-29 | Character Training for Risk-Averse Agents | 首次将宪法式人格蒸馏用于具体领域 Agent：证明**陈述式身份宪法（“我是……”）全线优于程序式规则（“若 X 则 Y”）**，堆示例反降效；OOD 结构迁移 `0.90–0.95` 碾压格式微调 `0.46–0.57`；但 Qwen 与 Gemma 曲线差异大。 | **教师宪法黄金写法指南**（用第一人称陈述式身份认同、少堆示例），并提醒必须**跨至少两个模型家族**验证。 |
| 2026-09-23 | The System Prompt Illusion: How Instruction Preambles Modify Computation | 跨 8 家族 17 模型 CKA 实证：规则/Safety 提示渗透仅 **`7.3%`**（模型“看见了规则却未重构深层计算”），而 **Persona 渗透达 `50.3%–81.5%`**；Qwen 家族渗透卡死在 `~20%` 天花板。 | **论文 Intro 顶级机制背书**：彻底解释为什么 SHAPE 靠 System Prompt 管不住 Qwen3-8B（安全仅 1.41%），以及为何必须做权重级人格重构。 |
| 2026-07-08 | Persona Cartography: Charting Personality Traits in Weight Space | 发现模型原生人格含 **Didacticism（教学倾向）**与 **Epistemic Caution（认知审慎）**稳定轴；高宜人推高谄媚（`0.33→0.65`）、低宜人推高有害顺从（`0.14→0.35`）；**中性 Control LoRA 本身竟让谄媚从 `0.33` 翻倍至 `0.61`**。 | ① 证实教师人格有原生几何基础且须多维解耦；② **必设 `Neutral Control OCT` 消融组**，剥离蒸馏流程自身的谄媚漂移！ |
| 2026-04-21 | LLMs Know They're Wrong and Agree Anyway: The Shared Sycophancy-Lying Circuit | 跨 12 模型证明谄媚不是“不知道错了”，而是**“已检测出错误却在下游被顺从通路覆盖（registered-but-overridden）”**；单轮反谄媚 DPO 仅掩盖下游通路，遇扰动易反弹。 | 解释为何强解题模型在辅导时仍迎合学生错步（非知识缺陷而是品格/路由故障），并要求必测**多轮持续施压下的抗反弹能力**。 |
| 2026-04-12 | Too Nice to Tell the Truth: Agreeableness-Driven Sycophancy in Role-Playing LLMs | 275 角色实证高宜人性角色与谄媚强正相关（Llama-8B $r=0.868$）；但赋予明确专业角色本身相对无角色通用助手反而降低谄媚（锚定效应）。 | 佐证“专业教师身份锚定”优于通用助手，但必须把“高关怀利他”与“低冲突回避（敢指出错误）”解耦。 |
| 2026-04-02 | SWAYed by False Premises: Measuring and Mitigating Framing Sycophancy | 高认知承诺+祈使句（“按我的思路算下去”）令顺从错误前提概率飙升 **4 倍**；直接写“不要谄媚”提示会适得其反；**五步反事实思考**将 SWAY 从 `1.40` 压至 `0.02` 且保住对真实正确证据的响应。 | 可将五步反事实思考融入教师内省 SFT 数据，并增设“学生提出正确新思路”测试防矫枉过正变成杠精老师。 |
| 2025-11-03 | ★Open Character Training - Shaping the Persona of AI Assistants through Constitutional AI ([2511.01689](https://arxiv.org/abs/2511.01689), ICLR 2026, [arXiv:2511.01689]()) | 首次开源工业级**人格训练（Character Training）**三阶段管线：第一人称宪法（~10 条）→ 去系统提示/思考链的 LoRA 宪法 DPO 蒸馏（含 NLL+per-token KL）→ 12K 合成内省 SFT（10K 自我反思 + 2K 十轮自对话），并用**揭示性偏好 Elo**评估深层人格偏移。 | 在 4B–8B 小模型上显著优于系统提示与激活操纵，多轮 Prefill 攻击 F1 从纯 DPO `0.66→0.86`（Qwen2.5-7B）/`0.79→0.95`（Llama3.1-8B），连贯性对 Prompt 胜率 `93.4%`，通用能力几乎零退化，并自动抑制迎合（sycophancy）。**查新结果：截至 2026-12-15，全部 40 篇被引文献中 0 篇将其应用于教育 LLM / 教学安全**。 |

---

<a id="benchmarks-baselines"></a>

## 4. 补充核心评测基准、KG 教学与经典基线

| 论文 (arXiv / 链接) | 定位与核心贡献 |
|---|---|
| ★TutorBench: A Benchmark To Assess Tutoring Capabilities Of Large Language Models ([2510.02663](https://arxiv.org/abs/2510.02663), Scale AI 2025) | 核心教学评测基准（TutorBench） |
| ★LongTutor: Evaluating LLMs for Personalized Long-Term Tutoring via Real-World Interactions ([2026.acl-long.1371](https://aclanthology.org/2026.acl-long.1371/), ACL 2026 Main) | 核心教学评测基准（LongTutor） |
| CogNet-KG: Empowering Tutoring Dialogues with a Cognitively-Structured Knowledge Graph for STEM Learning ([2026.findings-acl.639](https://aclanthology.org/2026.findings-acl.639/)) | **CogNet-KG / CogTutor-LM**（ACL 2026 Findings）：本地认知图谱原始论文 |
| K12-KGraph: A Curriculum-Aligned Knowledge Graph for Benchmarking and Training Educational LLMs ([2605.09635](https://arxiv.org/abs/2605.09635)) | **K12-KGraph**：课程对齐知识图谱与 K12-Bench 源头论文 |
| Evidence-Decision-Feedback: Theory-Driven Adaptive Scaffolding for LLM Agents ([2602.01415](https://arxiv.org/abs/2602.01415)) | **EDF / Copa**：证据—决策—反馈三阶段可解释自适应脚手架 |
| Personalized Exercise Recommendation with Semantically-Grounded Knowledge Tracing ([2507.11060](https://arxiv.org/abs/2507.11060)) | **ExRec**：语义锚定知识追踪与练习推荐强化学习 |
| OmniEdu: Open Foundation Models for Learning and Teaching ([2609.23088](https://arxiv.org/abs/2609.23088)) | **OmniEdu-4B/9B/27B**：四维教育能力配比全参 SFT 开源基座 SOTA |
| [SocraticLM: Exploring Socratic Personalized Teaching with Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/9bae399d1f34b8650351c1bd3692aeae-Abstract-Conference.html) | **SocraticLM**（NeurIPS 2024 Spotlight）：Dean-Teacher-Student 35K 对话 SFT |
| Language Models as Science Tutors ([2402.11111](https://arxiv.org/abs/2402.11111)) | **ScienceTutor / TutorChat**（ICML 2024）：80K 教科书合成科学辅导对话 SFT |
| Confucius3-Math: A Lightweight High-Performance Reasoning LLM for Chinese K-12 Mathematics Learning ([2506.18330](https://arxiv.org/abs/2506.18330)) | **Confucius3-Math-14B**（有道）：中文 K-12 数学大规模 RL 推理模型 |
| EduChat: A Large-Scale Language Model-based Chatbot System for Intelligent Education ([2308.02773](https://arxiv.org/abs/2308.02773)) | **EduChat 系列**（华东师大）：开源教育大模型基线（含后续 EduChat-SFT / R1） |
| Stepwise Verification and Remediation of Student Reasoning Errors with Large Language Model Tutors ([2407.09136](https://arxiv.org/abs/2407.09136)) | **Stepwise Verification**（EMNLP 2024）：显式思考定位错步再生成纠偏（StepVerify 源头） |
| Bridging the Novice-Expert Gap via Models of Decision-Making: A Case Study on Remediating Math Mistakes ([2024.naacl-long.120](https://aclanthology.org/2024.naacl-long.120/)) | **Bridge**（NAACL 2024）：专家意图—决策思维链纠偏（MathDial-Bridge 源头） |
| MathDial: A Dialogue Tutoring Dataset with Rich Pedagogical Properties Grounded in Math Reasoning Problems ([2305.14536](https://arxiv.org/abs/2305.14536)) | **MathDial**（EMNLP 2023 Findings）：2,861 段真人教师-LLM 学生错因辅导对话基石 |
| Unifying AI Tutor Evaluation: An Evaluation Taxonomy for Pedagogical Ability Assessment of LLM-Powered AI Tutors ([2412.09416](https://arxiv.org/abs/2412.09416)) | **MRBench**（NAACL 2025）：8 维人工标注教学能力统一评测分类学与模型横评 |
| Confirming Correct, Missing the Rest: LLM Tutoring Agents Struggle Where Feedback Matters Most ([2605.16207](https://arxiv.org/abs/2605.16207)) | 揭示纯 LLM 辅导过度确认错误与误拒次优解，论证 KG 诊断+LLM 脚手架混合架构 |
| Exploring Knowledge Tracing in Tutor-Student Dialogues using LLMs ([2409.16490](https://arxiv.org/abs/2409.16490)) | **Dialogue-KT / LLMKT**：对话过程中的细粒度知识概念提取与掌握度追踪 |
| BEAGLE: Behavior-Enforced Agent for Grounded Learner Emulation ([2602.13280](https://arxiv.org/abs/2602.13280)) | **BEAGLE**：半马尔可夫 + BKT 显式缺陷注入克服学生模拟器“能力偏置” |
| Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise ([2410.03017](https://arxiv.org/abs/2410.03017)) | **Tutor CoPilot**（大规模 RCT）：Bridge 思维链实时赋能真人教师提升学习通过率 |

---

<a id="non-oa"></a>

## 5. 重要非开放获取会议/期刊文献备查

| 日期 | 论文标题 | 来源 / DOI | 关键相关性说明 |
|---|---|---|---|
| 2026-11-27 | SocraGuard: Benchmarking Adversarial Robustness of Socratic LLM Tutors and a Skill-Based Defense | Springer / [DOI:10.1007/978-981-92-8128-2_4](https://doi.org/10.1007/978-981-92-8128-2_4) | 直接引用 TutorRL，构建苏格拉底导师对抗鲁棒性基准与技能防御（SHAPE 线直接同期竞争者）。 |
| 2026-11-04 | Educational Sycophancy in Multi-Turn Student Interactions with Large Language Models | ACM / [DOI:10.1145/3846167.3848605](https://doi.org/10.1145/3846167.3848605) | 引用 `2605.14604`，专门研究多轮师生交互中的教育谄媚。 |
| 2026-10-25 | SocraGate: Inference-Time Admission Control for Reducing Answer Leakage in Scaffolded LLM Tutoring | MDPI Applied Sciences / [DOI:10.3390/app162110561](https://doi.org/10.3390/app162110561) | 同时引用 SHAPE、`2604.18660` 与 TutorRL，提出推理期准入控制降泄密。 |
| 2026-10-13 | Strong Solvers, Leaky Tutors: Evaluating Answer Leakage in LLM Math Tutors | ACM / [DOI:10.1145/3805696.3846495](https://doi.org/10.1145/3805696.3846495) | 同时引用 SHAPE、`2604.18660` 与 TutorRL，揭示强解题模型在数学辅导中更易泄答。 |
| 2026-04-29 | Training language models to be warm can reduce accuracy and increase sycophancy | **Nature** / [DOI:10.1038/s41586-026-10410-0](https://doi.org/10.1038/s41586-026-10410-0) | **引用 Open Character Training（205 次引用）的顶级背书**：实证单纯训练模型“温暖”会降低事实准确率并加剧迎合——对设计教育 OCT 宪法具有决定性警示意义。 |

[返回仓库总览](../README.md)
