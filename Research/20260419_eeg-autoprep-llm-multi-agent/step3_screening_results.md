---
session_id: "20260419"
topic: "EEG-AutoPrep: A Multi-Agent LLM Framework for Automated EEG Preprocessing Pipeline Design via Conditional CASH Optimization"
date: "2026-04-19"
step: 3
threshold: 3.5
weights: "relevance=0.50, quality=0.30, recency_impact=0.20"
---

# Screening Results / 篩選結果

> **Topic / 研究主題**: EEG-AutoPrep: A Multi-Agent LLM Framework for Automated EEG Preprocessing Pipeline Design via Conditional CASH Optimization
> **Papers screened / 篩選論文數**: 93
> **Date / 篩選日期**: 2026-04-19
> **Threshold / 門檻**: composite >= 3.50 (borderline 3.00–3.49)

## Screening Criteria / 篩選標準

### Inclusion / 納入條件
- Addresses EEG preprocessing pipeline automation or its components (artifact removal, filter/ICA/reference/epoch selection) / 處理 EEG 前處理流程自動化或其組成元件
- Concerns multi-agent / reflection / self-refine LLM mechanisms applicable to pipeline design / 涉及可應用於流程設計的多代理、反思、自我修正 LLM 機制
- Covers classical AutoML / CASH / HPO formulations that the conditional-CASH framing builds on / 涵蓋條件式 CASH 所奠基的古典 AutoML、CASH、HPO
- Provides BCI-decoding benchmarks or deep-learning decoders used for downstream evaluation / 提供下游評估所需的 BCI 解碼基準或深度學習解碼器
- Agentic AutoML / ML-engineering frameworks in adjacent domains (tabular, vision, biomedical) whose architectures are transferable / 相鄰領域的 agentic AutoML 框架（表格、視覺、生醫），其架構可遷移至 EEG-AutoPrep

### Exclusion / 排除條件
- Only tangentially touches EEG, LLM agents, or AutoML without methodological transfer value / 與 EEG、LLM agent、AutoML 僅表面相關，缺乏方法遷移價值
- Abstract-only promotional or opinion pieces without evaluation / 僅為摘要式宣傳或無實證評估的意見文章
- Narrow hardware- or application-only work outside the preprocessing/decoding pipeline / 僅為硬體或應用層面、與前處理/解碼流程無交集的論文

## Summary / 摘要

| Category / 分類 | Count / 數量 | Percentage / 百分比 |
|-----------------|-------------|-------------------|
| **Included / 納入** | **66** | **71%** |
| Borderline / 邊緣 | 26 | 28% |
| Excluded / 排除 | 1 | 1% |

Tier 1 (>=4.5): 29 · Tier 2 (4.0–4.4): 21 · Tier 3 (3.5–3.9): 16

## Tier 1: Core Papers / 核心論文 (Composite ≥ 4.5)

Direct hits on the PICO — expert preprocessing baselines, peer multi-agent AutoML frameworks, and foundational LLM-agent mechanisms.
直接命中 PICO 的論文——專家前處理基線、同儕多代理 AutoML 框架、以及 LLM 代理機制基礎。

| ID | Title | Authors | Year | Rel | Qual | Rec | **Composite** | Rationale |
|----|-------|---------|------|-----|------|-----|---------------|-----------|
| paper_046 | The PREP pipeline: standardized preprocessing for large-scale EEG analysis | Bigdely-Shamlo et al. | 2015 | 5 | 5 | 5 | **5.00** | PREP pipeline — gold-standard expert pipeline (the Comparison in PICO). |
| paper_047 | ADJUST: An Automatic EEG Artifact Detector based on the joint use of spatial and | Mognon et al. | 2011 | 5 | 5 | 5 | **5.00** | ADJUST — canonical ICA classifier; core comparison. |
| paper_049 | FASTER: Fully Automated Statistical Thresholding for EEG Artifact Rejection | Nolan et al. | 2010 | 5 | 5 | 5 | **5.00** | FASTER — seminal fully-automated EEG artifact pipeline. |
| paper_050 | Digital Filter Design for Electrophysiological Data – a Practical Approach | Widmann et al. | 2015 | 5 | 5 | 5 | **5.00** | Widmann digital filter design — foundational methodology. |
| paper_051 | The Harvard Automated Processing Pipeline for Electroencephalography (HAPPE): St | Gabard-Durnam et al. | 2018 | 5 | 5 | 5 | **5.00** | HAPPE pipeline — canonical automated pipeline, direct comparison. |
| paper_053 | Evaluation of Artifact Subspace Reconstruction for Automatic EEG Artifact Remova | Chang et al. | 2018 | 5 | 5 | 5 | **5.00** | ASR evaluation — parameter-sensitivity reference for the HPO axis. |
| paper_054 | How Inappropriate High-Pass Filters Can Produce Artifactual Effects and Incorrec | Tanner et al. | 2015 | 5 | 5 | 5 | **5.00** | Tanner high-pass filter artifacts — canonical filter-selection caveat. |
| paper_064 | ReAct: Synergizing Reasoning and Acting in Language Models | Yao et al. | 2022 | 5 | 5 | 5 | **5.00** | ReAct — reasoning+acting, the #1 hub paper in the collection. |
| paper_070 | Reflexion: Language Agents with Verbal Reinforcement Learning | Shinn et al. | 2023 | 5 | 5 | 5 | **5.00** | Reflexion — verbal self-critique, directly inspires the Reflective Critique agent. |
| paper_072 | AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation | Wu et al. | 2023 | 5 | 5 | 5 | **5.00** | AutoGen — multi-agent orchestration, directly relevant to the framework. |
| paper_082 | SELA: Tree-Search Enhanced LLM Agents for Automated Machine Learning | Chi et al. | 2024 | 5 | 5 | 5 | **5.00** | SELA — tree-search LLM for AutoML, closest peer framework. |
| paper_083 | AutoML-Agent: A Multi-Agent LLM Framework for Full-Pipeline AutoML | Trirat et al. | 2025 | 5 | 5 | 5 | **5.00** | AutoML-Agent — multi-agent LLM full-pipeline AutoML, direct peer. |
| paper_084 | MLZero: A Multi-Agent System for End-to-end Machine Learning Automation | Fang et al. | 2025 | 5 | 5 | 5 | **5.00** | MLZero — multi-agent end-to-end ML automation, direct peer. |
| paper_085 | KompeteAI: Accelerated Autonomous Multi-Agent System for End-to-End Pipeline Gen | Kulibaba et al. | 2025 | 5 | 5 | 5 | **5.00** | KompeteAI — multi-agent pipeline generator, direct peer. |
| paper_088 | MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering | Chan et al. | 2024 | 5 | 5 | 5 | **5.00** | MLE-bench — ML engineering benchmark; evaluation target. |
| paper_089 | AIDE: AI-Driven Exploration in the Space of Code | Jiang et al. | 2025 | 5 | 5 | 5 | **5.00** | AIDE — AI-driven exploration of code space, direct peer. |
| paper_090 | MLAgentBench: Evaluating Language Agents on Machine Learning Experimentation | Huang et al. | 2023 | 5 | 5 | 5 | **5.00** | MLAgentBench — evaluation benchmark for ML-agent frameworks. |
| paper_004 | Auto-Sklearn 2.0: Hands-free AutoML via Meta-Learning | Feurer et al. | 2020 | 5 | 5 | 4 | **4.80** | Auto-sklearn 2.0 — canonical CASH baseline; hub in collection (in_degree 26). |
| paper_073 | Self-Refine: Iterative Refinement with Self-Feedback | Madaan et al. | 2023 | 5 | 5 | 4 | **4.80** | Self-Refine — iterative self-refinement, directly inspires Critique loop. |
| paper_012 | ART: Artifact Removal Transformer for Reconstructing Noise-Free Multichannel EEG | Chuang et al. | 2024 | 5 | 4 | 5 | **4.70** | ART (Artifact Removal Transformer) — SOTA DL artifact removal, directly on the intervention axis. |
| paper_055 | EEG is better left alone | Delorme et al. | 2023 | 5 | 4 | 5 | **4.70** | ‘EEG is better left alone’ — directly debates preprocessing necessity. |
| paper_060 | A Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessmen | Kyriaki et al. | 2024 | 5 | 4 | 5 | **4.70** | EEG preprocessing methods survey (cognitive load) — recent comprehensive survey. |
| paper_061 | The more, the better? Evaluating the role of EEG preprocessing for deep learning | Pup et al. | 2024 | 5 | 4 | 5 | **4.70** | Preprocessing for DL EEG — directly targets the paper's gap. |
| paper_077 | DS-Agent: Automated Data Science by Empowering LLMs with Case-Based Reasoning | Guo et al. | 2024 | 5 | 4 | 5 | **4.70** | DS-Agent — case-based reasoning LLM for data science, a direct peer. |
| paper_081 | Large Language Models Synergize with Automated Machine Learning | Xu et al. | 2024 | 5 | 4 | 5 | **4.70** | LLM + AutoML synergy — direct conceptual match to EEG-AutoPrep. |
| paper_092 | ArchPilot: A Proxy-Guided Multi-Agent Approach for Machine Learning Engineering | Yuan et al. | 2025 | 5 | 4 | 5 | **4.70** | ArchPilot — proxy-guided multi-agent ML-engineering, direct peer. |
| paper_019 | EEG Conformer: Convolutional Transformer for EEG Decoding and Visualization | Song et al. | 2022 | 4 | 5 | 5 | **4.50** | EEG Conformer — widely cited downstream BCI decoder; defines evaluation target. |
| paper_056 | Automatic and robust noise suppression in EEG and MEG: The SOUND algorithm | Mutanen et al. | 2018 | 5 | 4 | 4 | **4.50** | SOUND algorithm — another canonical automated method. |
| paper_063 | Chain of Thought Prompting Elicits Reasoning in Large Language Models | Wei et al. | 2022 | 4 | 5 | 5 | **4.50** | Chain-of-Thought — foundational LLM reasoning mechanism. |

## Tier 2: Strong Supporting / 強支持論文 (Composite 4.0–4.4)

Closely related with strong methods — DL preprocessing, key decoders, adjacent multi-agent frameworks, CASH surveys.
密切相關且方法強健——深度學習前處理、關鍵解碼器、相鄰多代理框架、CASH 綜述。

| ID | Title | Authors | Year | Rel | Qual | Rec | **Composite** | Rationale |
|----|-------|---------|------|-----|------|-----|---------------|-----------|
| paper_021 | TSception: Capturing Temporal Dynamics and Spatial Asymmetry From EEG for Emotio | Ding et al. | 2022 | 4 | 5 | 4 | **4.30** | TSception — established emotion-recognition decoder. |
| paper_040 | EEGFormer: Towards Transferable and Interpretable Large-Scale EEG Foundation Mod | Chen et al. | 2024 | 4 | 5 | 4 | **4.30** | EEGFormer — hub foundation model; used as downstream feature extractor. |
| paper_001 | Hyperparameter optimization: Foundations, algorithms, best practices, and open c | Bischl et al. | 2023 | 4 | 4 | 5 | **4.20** | Canonical HPO survey — defines CASH/Bayesian/evolutionary foundations used as baseline. |
| paper_027 | MIRepNet: A Pipeline and Foundation Model for EEG-Based Motor Imagery Classifica | Liu et al. | 2025 | 4 | 4 | 5 | **4.20** | MIRepNet pipeline + foundation model — pipeline + MI decoder, directly aligned. |
| paper_036 | EEG Foundation Models: Progresses, Benchmarking, and Open Problems | Liu et al. | 2026 | 4 | 4 | 5 | **4.20** | EEG Foundation Models survey (2026) — newest landscape view. |
| paper_037 | REVE: A Foundation Model for EEG -- Adapting to Any Setup with Large-Scale Pretr | Ouahidi et al. | 2025 | 4 | 4 | 5 | **4.20** | REVE foundation model — adaptable to any setup; relevant for pipeline generalization. |
| paper_045 | EEG-X: Device-Agnostic and Noise-Robust Foundation Model for EEG | Foumani et al. | 2025 | 4 | 4 | 5 | **4.20** | EEG-X device-agnostic noise-robust FM — preprocessing-adjacent robustness. |
| paper_048 | NeuroKit2: A Python toolbox for neurophysiological signal processing | Makowski et al. | 2021 | 4 | 4 | 5 | **4.20** | NeuroKit2 toolbox — implementation reference. |
| paper_062 | Does Re-referencing Matter? Large Laplacian Filter Optimizes Single-Trial P300 B | Guttmann-Flury et al. | 2025 | 4 | 4 | 5 | **4.20** | Re-referencing / Laplacian filter evaluation — parameter-optimization study. |
| paper_068 | A survey on large language model based autonomous agents | Wang et al. | 2024 | 4 | 4 | 5 | **4.20** | LLM-based autonomous agents survey — directly frames the multi-agent aspect. |
| paper_069 | Tree of Thoughts: Deliberate Problem Solving with Large Language Models | Yao et al. | 2023 | 4 | 4 | 5 | **4.20** | Tree-of-Thoughts — deliberate problem solving, relevant to pipeline search. |
| paper_074 | CYCLE: Learning to Self-Refine the Code Generation | Ding et al. | 2024 | 4 | 4 | 5 | **4.20** | CYCLE — self-refinement of code generation (pipeline synthesis analog). |
| paper_086 | AutoIAD: Manager-Driven Multi-Agent Collaboration for Automated Industrial Anoma | Ji et al. | 2025 | 4 | 4 | 5 | **4.20** | AutoIAD — manager-driven multi-agent industrial anomaly detection, transferable. |
| paper_087 | Agentomics: Agentic System for Biomedical ML Tasks | Martinek et al. | 2026 | 4 | 4 | 5 | **4.20** | Agentomics — biomedical ML agents, closest cross-domain analog. |
| paper_091 | AI Research Agents for Machine Learning: Search, Exploration, and Generalization | Toledo et al. | 2025 | 4 | 4 | 5 | **4.20** | AI research agents for ML — strategy paper; mechanism context. |
| paper_013 | Deep Learning in EEG: Advance of the Last Ten-Year Critical Period | Gong et al. | 2020 | 4 | 4 | 4 | **4.00** | Hub survey of EEG deep learning — covers artifact handling and decoding breadth. |
| paper_023 | Toward reliable signals decoding for electroencephalogram: A benchmark study to  | Chen et al. | 2023 | 4 | 4 | 4 | **4.00** | EEG benchmark study — methodologically on-point for decoder reliability. |
| paper_024 | EEG-Inception: An Accurate and Robust End-to-End Neural Network for EEG-based Mo | Zhang et al. | 2021 | 4 | 4 | 4 | **4.00** | EEG-Inception end-to-end BCI — hub decoder used for downstream eval. |
| paper_026 | EEG-ITNet: An Explainable Inception Temporal Convolutional Network for Motor Ima | Salami et al. | 2022 | 4 | 4 | 4 | **4.00** | EEG-ITNet explainable ITCN — decoder with interpretability, useful baseline. |
| paper_052 | BCILAB: A Platform for Brain-Computer Interface Development | Kothe et al. | 2013 | 4 | 4 | 4 | **4.00** | BCILAB platform — pipeline-construction platform reference. |
| paper_057 | A Reproducible MEG/EEG Group Study With the MNE Software: Recommendations, Quali | Jas et al. | 2018 | 4 | 4 | 4 | **4.00** | MNE group study reproducibility recs — reproducibility framing. |

## Tier 3: Contextual / 脈絡性論文 (Composite 3.5–3.9)

Broader context — supporting decoders, reproducibility framing, adjacent EEG FMs, secondary mechanisms.
較廣脈絡——支持性解碼器、可重現性框架、相鄰 EEG 基礎模型、次要機制。

| ID | Title | Authors | Year | Rel | Qual | Rec | **Composite** | Rationale |
|----|-------|---------|------|-----|------|-----|---------------|-----------|
| paper_003 | Automated machine learning: past, present and future | Baratchi et al. | 2024 | 4 | 3 | 5 | **3.90** | Recent AutoML survey — positions agentic approach against classical AutoML. |
| paper_014 | EEGReXferNet: A Lightweight Gen-AI Framework for EEG Subspace Reconstruction via | Sarkar et al. | 2025 | 4 | 3 | 5 | **3.90** | EEGReXferNet Gen-AI subspace reconstruction — very recent DL preprocessing method. |
| paper_015 | EEG Artifact Detection and Correction with Deep Autoencoders (LSTEEG) | Aquilué-Llorens et al. | 2025 | 4 | 3 | 5 | **3.90** | LSTEEG autoencoder artifact correction — recent benchmark-reported DL method. |
| paper_016 | A Hybrid Artificial Intelligence System for Automated EEG Background Analysis | Tung et al. | 2024 | 4 | 3 | 5 | **3.90** | Hybrid AI EEG background analysis — automation-relevant. |
| paper_058 | Good scientific practice in EEG and MEG research: Progress and perspectives | Niso et al. | 2022 | 4 | 3 | 5 | **3.90** | Good scientific practice in EEG/MEG — reproducibility framing. |
| paper_075 | An Empirical Study on Self-correcting Large Language Models for Data Science Cod | Quoc et al. | 2024 | 4 | 3 | 5 | **3.90** | Self-correcting LLMs for data-science code — directly comparable. |
| paper_076 | Can LLMs Correct Themselves? A Benchmark of Self-Correction in LLMs | Tie et al. | 2025 | 4 | 3 | 5 | **3.90** | Benchmark of LLM self-correction — evaluation context. |
| paper_078 | Automating Data-Driven Modeling and Analysis for Engineering Applications using  | Liu et al. | 2025 | 4 | 3 | 5 | **3.90** | LLM agent for engineering modelling — transferable framework. |
| paper_079 | DatawiseAgent: Notebook-Centric LLM Agent Framework | You et al. | 2025 | 4 | 3 | 5 | **3.90** | DatawiseAgent notebook-centric LLM agent — directly related. |
| paper_002 | An improved hyperparameter optimization framework for AutoML systems using evolu | Vincent et al. | 2023 | 4 | 3 | 4 | **3.70** | AutoML HPO framework with rigorous evaluation; supports the CASH formalization. |
| paper_011 | Embedding Decomposition for Artifacts Removal in EEG Signals (DeepSeparator) | Yu et al. | 2021 | 4 | 3 | 4 | **3.70** | DeepSeparator — DL-based EEG artifact removal; compares to classical methods. |
| paper_017 | EOG Artifact Removal from Single and Multi-channel EEG Recordings through LSTM a | TaghiBeyglou et al. | 2023 | 4 | 3 | 4 | **3.70** | EOG artifact removal via DL — narrow artifact focus, solid evaluation. |
| paper_065 | Large Language Models are Zero-Shot Reasoners | Kojima et al. | 2022 | 3 | 4 | 5 | **3.70** | Zero-Shot CoT — secondary mechanism reference. |
| paper_066 | Self-Consistency Improves Chain of Thought Reasoning in Language Models | Wang et al. | 2022 | 3 | 4 | 5 | **3.70** | Self-Consistency — reasoning robustness; mechanism background. |
| paper_020 | EEG-based Brain-Computer Interfaces (BCIs): A Survey of Recent Studies on Signal | Gu et al. | 2021 | 3 | 4 | 4 | **3.50** | Recent BCI decoding survey — scoping reference for downstream tasks. |
| paper_022 | Past, Present, and Future of EEG-Based BCI Applications | Värbu et al. | 2022 | 3 | 4 | 4 | **3.50** | BCI past/present/future review — context for downstream applications. |

---

## Borderline Papers / 邊緣論文 (Composite 3.00–3.49)

> **⛳ Checkpoint 2: 邊緣打撈**
> Review the papers below. These scored close to the threshold and may contain relevant work that the scoring missed — especially cross-disciplinary papers using non-standard terminology.
> 請審核以下邊緣論文。這些論文分數接近門檻，可能包含評分遺漏的相關研究——特別是使用非標準術語的跨領域論文。
>
> Mark any paper you want to include with `include` (by ID or title) and I'll add it to the shortlist.
> 若希望納入某篇，請以 ID 或標題回覆 `include`，我會加入 shortlist。

| ID | Title | Authors | Year | Rel | Qual | Rec | **Composite** | Rationale | Hub? |
|----|-------|---------|------|-----|------|-----|---------------|-----------|------|
| paper_028 | DBConformer: Dual-Branch Convolutional Transformer for EEG Decoding | Wang et al. | 2025 | 3 | 3 | 5 | **3.40** | DBConformer dual-branch transformer — very recent decoder. | — |
| paper_029 | MVCNet: Multi-View Contrastive Network for Motor Imagery Classification | Wang et al. | 2025 | 3 | 3 | 5 | **3.40** | MVCNet multi-view contrastive MI — recent MI decoder. | — |
| paper_030 | Cortical-SSM: A Deep State Space Model for EEG and ECoG Motor Imagery Decoding | Suzuki et al. | 2025 | 3 | 3 | 5 | **3.40** | Cortical-SSM state-space MI/ECoG decoder — recent architecture. | — |
| paper_033 | EEG-MFTNet: An Enhanced EEGNet Architecture with Multi-Scale Temporal Convolutio | Andrikopoulos et al. | 2026 | 3 | 3 | 5 | **3.40** | EEG-MFTNet multi-scale EEGNet variant — recent MI decoder. | — |
| paper_035 | Toward Adaptive BCIs: Enhancing Decoding Stability via User State-Aware EEG Filt | Choi et al. | 2025 | 3 | 3 | 5 | **3.40** | Adaptive BCI via user-state-aware EEG — recent adaptation work. | — |
| paper_038 | Large Cognition Model: Towards Pretrained EEG Foundation Model | Chen et al. | 2025 | 3 | 3 | 5 | **3.40** | Large Cognition Model — EEG pretrained FM; tangential. | — |
| paper_039 | BrainOmni: A Brain Foundation Model for Unified EEG and MEG Signals | Xiao et al. | 2025 | 3 | 3 | 5 | **3.40** | BrainOmni unified EEG/MEG FM — cross-modal, tangential. | — |
| paper_041 | A Simple Review of EEG Foundation Models: Datasets, Advancements and Future Pers | Lai et al. | 2025 | 3 | 3 | 5 | **3.40** | Simple review of EEG FMs — context. | — |
| paper_042 | CBraMod-alternative: Leveraging Generic Time Series Foundation Models for EEG Cl | Gnassounou et al. | 2025 | 3 | 3 | 5 | **3.40** | Generic TS FMs for EEG — alternative baseline. | — |
| paper_043 | NeuroTTT: Bridging Pretraining-Downstream Task Misalignment in EEG Foundation Mo | Wang et al. | 2025 | 3 | 3 | 5 | **3.40** | NeuroTTT pretraining-downstream alignment — mild relevance. | — |
| paper_044 | LEAF: Language-EEG Aligned Foundation Model for Brain-Computer Interfaces | Jiang et al. | 2025 | 3 | 3 | 5 | **3.40** | LEAF Language-EEG FM — multimodal; tangential to preprocessing. | — |
| paper_067 | A Survey of Large Language Models | Zhao et al. | 2023 | 3 | 3 | 5 | **3.40** | LLM survey — broad context. | — |
| paper_071 | The Rise and Potential of Large Language Model Based Agents: A Survey | Xi et al. | 2023 | 3 | 3 | 5 | **3.40** | LLM-agent survey — broad context. | — |
| paper_080 | DiscoveryBench: Towards Data-Driven Discovery with Large Language Models | Majumder et al. | 2024 | 3 | 3 | 5 | **3.40** | DiscoveryBench — evaluation benchmark, broader than ML engineering. | — |
| paper_093 | Empowering Time Series Forecasting with LLM-Agents | Yeh et al. | 2025 | 3 | 3 | 5 | **3.40** | LLM-agents for time-series forecasting — adjacent domain. | — |
| paper_010 | Clairvoyance: A Pipeline Toolkit for Medical Time Series | Jarrett et al. | 2021 | 3 | 4 | 3 | **3.30** | Clairvoyance medical time-series pipeline toolkit — pipeline-construction reference. | Yes |
| paper_005 | Efficient Automated Deep Learning for Time Series Forecasting | Deng et al. | 2022 | 3 | 3 | 4 | **3.20** | Time-series AutoML — methodologically transferable, not EEG-specific. | — |
| paper_006 | Review of Automated Time Series Forecasting Pipelines | Meisenbacher et al. | 2022 | 3 | 3 | 4 | **3.20** | Survey of AutoML time-series pipelines — broader methodological context. | — |
| paper_008 | AutoGluon-TimeSeries: AutoML for Probabilistic Time Series Forecasting | Shchur et al. | 2023 | 3 | 3 | 4 | **3.20** | AutoGluon-TimeSeries — concrete AutoML baseline for time-series. | — |
| paper_009 | auto-sktime: Automated Time Series Forecasting | Zöller et al. | 2023 | 3 | 3 | 4 | **3.20** | auto-sktime — time-series AutoML; tangential but useful context. | — |
| paper_031 | Mirror contrastive loss based sliding window transformer for subject-independent | Luo et al. | 2024 | 3 | 3 | 4 | **3.20** | Mirror-contrastive sliding-window transformer — supporting decoder. | — |
| paper_032 | Spatial-Temporal Mamba Network for EEG-based Motor Imagery Classification | Yang et al. | 2024 | 3 | 3 | 4 | **3.20** | Spatial-Temporal Mamba MI — Mamba-family decoder. | — |
| paper_059 | Open science in psychophysiology: An overview of challenges and emerging solutio | Garrett-Ruffin et al. | 2021 | 3 | 3 | 4 | **3.20** | Open science in psychophysiology — weaker relevance. | — |
| paper_007 | AutoML Meets Time Series Regression: Design and Analysis of the AutoSeries Chall | Xu et al. | 2021 | 3 | 3 | 3 | **3.00** | AutoSeries competition — illustrative, not central. | — |
| paper_018 | A novel convolutional neural network model to remove muscle artifacts from EEG | Zhang et al. | 2020 | 3 | 3 | 3 | **3.00** | CNN muscle-artifact removal — narrow but supporting. | — |
| paper_025 | Transformer-based Spatial-Temporal Feature Learning for EEG Decoding | Song et al. | 2021 | 3 | 3 | 3 | **3.00** | Transformer ST feature learning — illustrative of DL decoders. | — |

---

## Excluded Papers / 排除論文 (Composite < 3.00)

| ID | Title | Year | Rel | Qual | Rec | **Composite** | Exclusion Reason / 排除原因 |
|----|-------|------|-----|------|-----|---------------|---------------------------|
| paper_034 | Investigating the Impact of Rational Dilated Wavelet Transform on Motor Imagery EEG D | 2025 | 2 | 3 | 4 | **2.70** | Wavelet preprocessing study — narrow, methodology-bound. |

---

## Hub Paper Summary / 核心引用論文摘要

| ID | Title | In-Degree | Cluster | Status | Note |
|----|-------|-----------|---------|--------|------|
| paper_046 | The PREP pipeline: standardized preprocessing for large-scale EEG anal | 19 | eeg_preprocessing_expert | Included |  |
| paper_047 | ADJUST: An Automatic EEG Artifact Detector based on the joint use of s | 23 | eeg_preprocessing_expert | Included |  |
| paper_049 | FASTER: Fully Automated Statistical Thresholding for EEG Artifact Reje | 24 | eeg_preprocessing_expert | Included |  |
| paper_050 | Digital Filter Design for Electrophysiological Data – a Practical Appr | 8 | eeg_preprocessing_expert | Included |  |
| paper_051 | The Harvard Automated Processing Pipeline for Electroencephalography ( | 7 | eeg_preprocessing_expert | Included |  |
| paper_053 | Evaluation of Artifact Subspace Reconstruction for Automatic EEG Artif | 15 | eeg_preprocessing_expert | Included |  |
| paper_064 | ReAct: Synergizing Reasoning and Acting in Language Models | 27 | llm_agent_mechanism | Included |  |
| paper_070 | Reflexion: Language Agents with Verbal Reinforcement Learning | 20 | llm_agent_mechanism | Included |  |
| paper_072 | AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversati | 20 | llm_agent_mechanism | Included |  |
| paper_088 | MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engi | 11 | llm_agentic_automl | Included |  |
| paper_090 | MLAgentBench: Evaluating Language Agents on Machine Learning Experimen | 16 | llm_agentic_automl | Included |  |
| paper_004 | Auto-Sklearn 2.0: Hands-free AutoML via Meta-Learning | 26 | automl_cash | Included |  |
| paper_073 | Self-Refine: Iterative Refinement with Self-Feedback | 20 | llm_agent_mechanism | Included |  |
| paper_019 | EEG Conformer: Convolutional Transformer for EEG Decoding and Visualiz | 10 | eeg_dl_decoding | Included |  |
| paper_063 | Chain of Thought Prompting Elicits Reasoning in Large Language Models | 10 | llm_agent_mechanism | Included |  |
| paper_021 | TSception: Capturing Temporal Dynamics and Spatial Asymmetry From EEG  | 10 | eeg_dl_decoding | Included |  |
| paper_040 | EEGFormer: Towards Transferable and Interpretable Large-Scale EEG Foun | 9 | eeg_foundation_model | Included |  |
| paper_048 | NeuroKit2: A Python toolbox for neurophysiological signal processing | 5 | eeg_preprocessing_expert | Included |  |
| paper_069 | Tree of Thoughts: Deliberate Problem Solving with Large Language Model | 4 | llm_agent_mechanism | Included |  |
| paper_074 | CYCLE: Learning to Self-Refine the Code Generation | 12 | llm_agent_mechanism | Included |  |
| paper_013 | Deep Learning in EEG: Advance of the Last Ten-Year Critical Period | 6 | eeg_artifact_dl | Included |  |
| paper_024 | EEG-Inception: An Accurate and Robust End-to-End Neural Network for EE | 5 | eeg_dl_decoding | Included |  |
| paper_026 | EEG-ITNet: An Explainable Inception Temporal Convolutional Network for | 5 | eeg_dl_decoding | Included |  |
| paper_017 | EOG Artifact Removal from Single and Multi-channel EEG Recordings thro | 4 | eeg_artifact_dl | Included |  |
| paper_066 | Self-Consistency Improves Chain of Thought Reasoning in Language Model | 10 | llm_agent_mechanism | Included |  |
| paper_022 | Past, Present, and Future of EEG-Based BCI Applications | 5 | eeg_dl_decoding | Included |  |
| paper_010 | Clairvoyance: A Pipeline Toolkit for Medical Time Series | 5 | automl_cash | Borderline | Hub paper in borderline range — recommend human review. |

---

Files / 檔案: `step3_screening_results.md`, `step3_shortlist.json`
Next step / 下一步: `/research-export` (after Checkpoint 2 is resolved)