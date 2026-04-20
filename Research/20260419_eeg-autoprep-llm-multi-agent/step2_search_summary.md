---
session_id: "20260419"
topic: "EEG-AutoPrep: A Multi-Agent LLM Framework for Automated EEG Preprocessing Pipeline Design via Conditional CASH Optimization"
date: "2026-04-19"
step: 2
---

# Search Summary / 搜尋摘要

> **Topic / 研究主題**: EEG-AutoPrep — A Multi-Agent LLM Framework for Automated EEG Preprocessing Pipeline Design via Conditional CASH Optimization
> **Sources / 資料來源**: Semantic Scholar, OpenAlex, arXiv (PubMed skipped — topic is primarily CS/ML-engineering)
> **Date / 搜尋日期**: 2026-04-19

## Results / 搜尋結果

| Query | Strategy / 策略 | Raw | Unique / 唯一 |
|-------|------|-----|--------|
| Q1 | Core terms + Population / 核心詞 × BCI | 34 | 6 |
| Q2 | Synonyms (AutoML/CASH) / AutoML、CASH 同義詞 | 47 | 19 |
| Q3 | Mechanism: multi-agent LLM reasoning / 多代理 LLM 推理機制 | 28 | 13 |
| Q4 | Methodology: BCI deep-learning benchmarks / BCI 深度學習基準 | 58 | 26 |
| Q5 | Cross-disciplinary: agentic AutoML / 跨領域 agentic AutoML | 43 | 21 |
| Snowball | Top-cited references / 高引用文獻延伸 | — | 8 |
| **Total / 總計** | | **210** | **93** (after dedup / 去重後) |

**Sources breakdown / 來源分布:** arXiv 54 · OpenAlex 29 · Semantic Scholar 10
**DOI coverage / DOI 覆蓋率:** 37/93 (40%) — acceptable given the arXiv-heavy mix in LLM-agent / EEG-DL literature
**Source overlap rate / 來源重疊率:** ~8% (low — each source surfaced largely complementary results, which is expected for a cross-disciplinary topic spanning EEG signal processing + LLM agents + AutoML)

## Hub Papers / 核心文獻

Papers most cited by others within this collection (in_degree ≥ 3). These are the backbone references for the manuscript's Related-Work sections.

1. **"ReAct: Synergizing Reasoning and Acting in Language Models"** (Yao et al., 2022) — in_degree 27, cited ~7,022 externally — foundational LLM-agent reasoning-acting loop / LLM 代理推理-行動迴圈奠基作
2. **"Auto-Sklearn 2.0: Hands-free AutoML via Meta-Learning"** (Feurer et al., 2022) — in_degree 26 — CASH baseline benchmark / 古典 CASH 主要對照基準
3. **"FASTER: Fully Automated Statistical Thresholding for EEG Artifact Rejection"** (Nolan et al., 2010) — in_degree 24, cited ~1,022 — early fully-automated EEG artifact pipeline / 早期全自動 EEG 偽影剔除流程
4. **"ADJUST: Automatic EEG Artifact Detector via Spatial+Temporal Features"** (Mognon et al., 2011) — in_degree 23, cited ~1,246 — canonical ICA component classifier / 經典 ICA 成分分類器
5. **"Reflexion: Language Agents with Verbal Reinforcement Learning"** (Shinn et al., 2023) — in_degree 20, cited ~259 — verbal self-critique mechanism / 語言化自我批判機制
6. **"AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation"** (Wu et al., 2023) — in_degree 20 — multi-agent orchestration framework / 多代理協作框架
7. **"Self-Refine: Iterative Refinement with Self-Feedback"** (Madaan et al., 2023) — in_degree 20 — iterative self-correction paradigm / 迭代自我修正範式
8. **"The PREP pipeline: standardized preprocessing for large-scale EEG analysis"** (Bigdely-Shamlo et al., 2015) — in_degree 19, cited ~1,366 — gold-standard expert pipeline / 黃金標準的專家前處理流程
9. **"MLAgentBench: Evaluating Language Agents on ML Experimentation"** (Huang et al., 2024) — in_degree 16 — agentic-AutoML evaluation harness / agentic AutoML 評測套件
10. **"Evaluation of Artifact Subspace Reconstruction (ASR) for Automatic EEG Artifact Removal"** (Chang et al., 2020) — in_degree 15, cited ~339 — ASR parameter-sensitivity reference / ASR 參數敏感度參考

## Citation Clusters / 引用聚類

Seven tightly-connected citation communities were identified by internal-citation analysis. Each cluster represents a research camp the manuscript must engage with.

- **`eeg_preprocessing_expert`** (17 papers) — Expert-designed EEG preprocessing pipelines (PREP, HAPPE, Autoreject, ASR, SOUND) and ICA/filter methodology. / 專家設計的 EEG 前處理流程與 ICA/濾波方法學。**Represents the comparison baseline** / 為本研究的主要對照基線。
- **`eeg_artifact_dl`** (8 papers) — Deep-learning artifact removal: autoencoders, transformers, GANs for EOG/EMG/BCG suppression. / 深度學習式偽影移除：自動編碼器、transformer、GAN 去除眼動/肌電/心衝。
- **`eeg_dl_decoding`** (17 papers) — Deep-learning BCI decoders: EEGNet, EEG Conformer, TSception, Mamba, transformers for motor imagery/emotion/P300/SSVEP. / 深度學習 BCI 解碼器。**Provides downstream evaluation targets** / 提供下游評估目標。
- **`eeg_foundation_model`** (10 papers) — Self-supervised large-scale EEG foundation models: EEGFormer, REVE, BrainOmni, LEAF, EEG-X, CBraMod. / 自監督大型 EEG 基礎模型。
- **`llm_agent_mechanism`** (14 papers) — Foundational LLM-agent mechanisms: CoT, ReAct, Reflexion, Self-Refine, Tree-of-Thoughts, AutoGen. / LLM 代理的基礎機制。**Anchors the method's theoretical foundation** / 錨定本方法的理論基礎。
- **`llm_agentic_automl`** (17 papers) — Agentic AutoML / ML-engineering frameworks: SELA, AutoML-Agent, MLZero, AIDE, MLE-bench, MLAgentBench. / agentic AutoML 與 ML 工程代理框架。**Closest adjacent field — positioning imperative** / 最近的相鄰領域，須明確定位。
- **`automl_cash`** (10 papers) — Classical AutoML and CASH/HPO: Auto-sklearn 2.0, Bayesian optimization, multi-fidelity, evolutionary HPO. / 古典 AutoML 與 CASH/HPO。**Formalizes the optimization framing** / 形式化最佳化框架。

## Yield Assessment / 產量評估

**English.** The collection is well-sized (93 unique papers) and strategically distributed across the seven communities the manuscript must cover: the BCI/EEG side (expert pipelines, DL decoders, DL artifact removal, foundation models — 52 papers) and the LLM/AutoML side (agent mechanisms, agentic AutoML, classical CASH — 41 papers). Source overlap is low (~8%), which confirms that a multi-source + snowball strategy was necessary — any single database would have missed about a third of the corpus. The DOI coverage of 40% is lower than typical clinical searches but expected here because the LLM-agent and agentic-AutoML literatures are dominated by arXiv preprints (54 of 93 papers came from arXiv). Hub-paper analysis yielded a clean picture: ReAct / PREP / Auto-sklearn 2.0 / FASTER / ADJUST / AutoGen / Reflexion are the must-cite anchors, and all seven clusters have at least one high-in-degree hub, meaning the Related-Work section has natural structural skeletons. No coverage gaps warrant re-running search — proceeding directly to Step 3 (screening) is appropriate.

**中文。** 本次搜尋獲得 93 篇去重後文獻，規模適中，且策略性涵蓋本論文必須對話的七個研究社群：BCI/EEG 側（專家流程、深度學習解碼器、深度學習偽影移除、基礎模型，共 52 篇）與 LLM/AutoML 側（agent 機制、agentic AutoML、古典 CASH，共 41 篇）。來源重疊率僅約 8%，驗證了多來源＋snowball 策略的必要——單一資料庫將漏掉約三分之一的語料。DOI 覆蓋率 40% 較臨床主題偏低，但符合預期：LLM agent 與 agentic AutoML 文獻以 arXiv 預印本為主（54/93 來自 arXiv）。核心文獻分析結果清晰：ReAct / PREP / Auto-sklearn 2.0 / FASTER / ADJUST / AutoGen / Reflexion 是必引錨點，且七個聚類每個至少都有一篇高 in-degree 樞紐論文，Related-Work 章節的結構骨架自然成形。無需重跑搜尋，可直接進入 Step 3（篩選）。

---

**Files / 檔案**: `step2_raw_papers.json`, `step2_search_summary.md`
**Next step / 下一步**: `/research-screen` — apply PICO-based inclusion/exclusion criteria to build the final shortlist.
