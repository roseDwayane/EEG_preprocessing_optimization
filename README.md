# EEG-AutoPrep

**A Multi-Agent LLM Framework for Automated EEG Preprocessing Pipeline Design via Conditional CASH Optimization**

透過條件式 CASH 最佳化之多代理 LLM 自動化 EEG 前處理流程設計框架

---

## Overview / 專案概覽

EEG-AutoPrep reframes EEG preprocessing pipeline design as a **Conditional CASH** (Combined Algorithm Selection and Hyperparameter) optimization problem and tackles it with a three-agent LLM system:

1. **Data Inspection Agent** — reads montage, reference, and artifact profile from the raw recording.
2. **Pipeline Architect Agent** — proposes the preprocessing stage graph and hyperparameter bindings.
3. **Reflective Critique Agent** — grounds proposals in downstream BCI decoder accuracy and iterates.

本專案將 EEG 前處理流程設計重新形式化為**條件式 CASH（演算法選擇與超參數聯合最佳化）** 問題，並以三代理 LLM 系統處理：資料檢視代理、流程架構代理、反思批判代理。評估指標錨定於下游 BCI 解碼準確率，而非單看訊號「乾淨度」。

**Status / 目前進度:** Research phase (literature review, SOTA synthesis, gap analysis). Implementation not yet started.

**研究階段：** 文獻回顧、SOTA 綜述、缺口分析已完成；實作尚未開始。

---

## Research Motivation / 研究動機

The 66-paper review uncovered three disconnected fields and three structural blind spots:

| Field / 領域 | Maturity / 成熟度 | Gap / 缺口 |
|---|---|---|
| Expert EEG pipelines (PREP, HAPPE, FASTER, ADJUST, ASR, SOUND) | High — but hyperparameters are human-picked | No search-based design |
| Classical AutoML / CASH (Auto-Sklearn 2.0) | High — but flat search space | Cannot handle EEG's conditional, order-dependent pipeline |
| LLM-agent AutoML (SELA, AIDE, MLZero, AutoML-Agent) | High — but target tabular / Kaggle tasks | No system targets EEG preprocessing |

綜述 66 篇文獻發現：三個已成熟領域（專家 EEG 流程、古典 CASH、LLM 代理 AutoML）皆未在「EEG 前處理流程自動化設計」問題上匯流——這正是 EEG-AutoPrep 所瞄準的空缺。

See [`Research/20260419_eeg-autoprep-llm-multi-agent/step7_gap_analysis.md`](Research/20260419_eeg-autoprep-llm-multi-agent/step7_gap_analysis.md) for the three prioritized gaps.

---

## PICO Framework / PICO 框架

| | English | 繁體中文 |
|---|---|---|
| **P** | EEG datasets for BCI decoding (MI, P300, SSVEP, ERP, emotion); heterogeneous subjects / sessions / hardware | BCI 解碼任務的 EEG 資料（MI、P300、SSVEP、ERP、情緒辨識） |
| **I** | Multi-agent LLM framework formulated as Conditional CASH | 多代理 LLM 框架，以條件式 CASH 形式化 |
| **C** | Fixed expert pipelines (PREP, HAPPE, Autoreject); classical AutoML (Auto-sklearn, TPOT); single-agent LLM coders; random / grid search | 固定專家流程、古典 AutoML、單代理 LLM、隨機/網格搜尋 |
| **O** | Decoding accuracy / kappa, SNR, artifact removal quality, search efficiency, cross-subject generalization, reproducibility | 解碼準確率、SNR、偽影品質、搜尋效率、跨受試者泛化、可重現性 |

---

## Repository Layout / 目錄結構

```
EEG_preprocessing_optimization/
├── README.md
├── .gitignore
└── Research/
    └── 20260419_eeg-autoprep-llm-multi-agent/
        ├── step0_session_config.json        # PICO + search-query config
        ├── step1_search_queries.md          # 5 strategic queries
        ├── step2_raw_papers.json            # harvested candidates
        ├── step2_search_summary.md
        ├── step3_screening_results.md       # inclusion / exclusion log
        ├── step3_shortlist.json             # 66 shortlisted papers
        ├── step4_citation_keys.md           # citation-key lookup table
        ├── step4_references.bib             # BibTeX
        ├── step4_references_apa.md          # APA 7 bibliography
        ├── step5_full_text/                 # 67 per-paper notes (Markdown)
        ├── step6_knowledge_graph.canvas     # Obsidian Canvas map
        ├── step6_sota_review.md             # thematic SOTA synthesis (6 themes)
        ├── step7_gap_analysis.md            # 3 prioritized research gaps
        └── full_pdf/                        # 29 Tier-1 PDFs
```

The `Research/` folder is produced by the **Research Agent pipeline** (a bilingual 9-step academic literature-review skill); Steps 0–7 have been executed. Steps 8–9 (hypothesis generation + LaTeX write-up) are pending.

`Research/` 目錄由 **Research Agent pipeline**（9 步驟雙語文獻回顧流程）產生，目前已完成 Step 0–7；Step 8（假設生成）與 Step 9（LaTeX 撰寫）尚未執行。

---

## Key Artifacts / 核心產出

| File | What it gives you |
|---|---|
| [`step6_sota_review.md`](Research/20260419_eeg-autoprep-llm-multi-agent/step6_sota_review.md) | 6-theme synthesis across 66 papers — entry point for understanding the field |
| [`step7_gap_analysis.md`](Research/20260419_eeg-autoprep-llm-multi-agent/step7_gap_analysis.md) | 3 prioritized gaps (severity × novelty × feasibility) |
| [`step6_knowledge_graph.canvas`](Research/20260419_eeg-autoprep-llm-multi-agent/step6_knowledge_graph.canvas) | Visual map of papers, themes, and connections (open in Obsidian) |
| [`step4_references.bib`](Research/20260419_eeg-autoprep-llm-multi-agent/step4_references.bib) | BibTeX for downstream LaTeX drafting |

---

## Roadmap / 後續規劃

- [ ] **Step 8** — Hypothesis generation with IN / OUT scope boundaries.
- [ ] **Step 9** — Draft the LaTeX introduction and related-work section.
- [ ] **Implementation Phase** — Build the three-agent system; define the conditional CASH search space; wire evaluation to BCI decoders (EEGNet / ATCNet / Transformer) on BCI Competition IV, PhysioNet MI, Lee2019.
- [ ] **Benchmarking** — Compare against PREP, HAPPE, Autoreject, Auto-Sklearn, and single-agent LLM baselines on decoding accuracy, search efficiency, and cross-subject generalization.

---

## Reproducing the Research Pipeline / 重現研究流程

The literature-review artifacts were produced via the Claude Code [`research`](https://docs.anthropic.com/claude/docs) meta-skill. Each step is independently re-runnable:

```
/research-init        → step0
/research-search      → step1–step2
/research-screen      → step3
/research-export      → step4
/research-fulltext    → step5
/research-sota        → step6
/research-gaps        → step7
/research-hypothesis  → step8 (pending)
/research-write       → step9 (pending)
```

---

## License / 授權

TBD — research artifacts are drawn from published sources and cited in [`step4_references_apa.md`](Research/20260419_eeg-autoprep-llm-multi-agent/step4_references_apa.md). Original synthesis and code (once added) will be released under an open-source license.

---

*Last updated: 2026-04-19*
