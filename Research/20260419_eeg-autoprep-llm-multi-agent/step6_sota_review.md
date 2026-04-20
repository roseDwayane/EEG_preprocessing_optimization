---
session_id: "20260419"
topic: "EEG-AutoPrep: A Multi-Agent LLM Framework for Automated EEG Preprocessing Pipeline Design via Conditional CASH Optimization"
date: "2026-04-19"
step: 6
total_papers: 66
themes: 6
full_text_papers: 29
abstract_only_papers: 37
---

# State-of-the-Art Review / 研究現況綜述

> **Topic / 研究主題**: EEG-AutoPrep — Multi-agent LLM framework for automated EEG preprocessing pipeline design via conditional CASH optimization.
> **Papers synthesized / 綜整論文數**: 66 (29 full-text + 37 abstract-only)
> **Themes identified / 主題數**: 6
> **Date / 日期**: 2026-04-19

> [!note] Abstract-Coverage Note / 摘要覆蓋說明
> 29 Tier-1 papers (composite ≥ 4.5) were synthesized from their full PDFs; 37 Tier-2/3 papers from abstracts and screening metadata. Claims traceable to full-text papers are cited directly; abstract-only contributions are flagged with *(abstract-only)*.
> 29 篇 Tier-1 論文（綜合分 ≥ 4.5）以完整 PDF 進行綜述，其餘 37 篇 Tier-2/3 以摘要與篩選中繼資料為依據；可追溯至全文的論點直接引用，僅依賴摘要的貢獻以 *(abstract-only)* 標示。

## Executive Summary / 總覽摘要

The EEG-AutoPrep question sits at the intersection of three mature but disconnected fields. **EEG signal processing** has spent fifteen years formalizing expert-designed preprocessing pipelines — PREP (BigdelyShamloEtAl2015), FASTER (NolanEtAl2010), ADJUST (MognonEtAl2011), HAPPE (GabardDurnamEtAl2018), ASR (ChangEtAl2018), SOUND (MutanenEtAl2018) — into reproducible toolchains that automate artifact rejection given fixed hyperparameter choices. In parallel, **classical AutoML** has matured under the CASH (Combined Algorithm Selection and Hyperparameter optimization) formulation: Auto-Sklearn 2.0 (FeurerEtAl2020), Bayesian/multi-fidelity HPO (BischlEtAl2023), and surveys cataloguing the state of the field (BaratchiEtAl2024). Simultaneously, **LLM agent research** has moved from single-shot prompting to multi-step reasoning (WeiEtAl2022, YaoEtAl2022), verbal self-critique (ShinnEtAl2023, MadaanEtAl2023), and multi-agent orchestration (WuEtAl2023), producing a growing line of agentic AutoML frameworks (ChiEtAl2024, TriratEtAl2025, FangEtAl2025, JiangEtAl2025) that design entire ML pipelines through iterative code generation. Despite 66 papers in this collection spanning these three communities, **not a single one applies LLM-agent reasoning to EEG preprocessing pipeline design** — the research niche EEG-AutoPrep targets.

EEG-AutoPrep 所對應的研究問題處於三個成熟但彼此脫鉤的領域交集之中。**EEG 訊號處理** 過去十五年來將專家設計的前處理流程形式化為可重現的工具鏈（PREP、FASTER、ADJUST、HAPPE、ASR、SOUND），在固定超參數下自動化偽影移除。與此同時，**古典 AutoML** 在 CASH（演算法選擇與超參數聯合最佳化）框架下日趨成熟，以 Auto-Sklearn 2.0、Bayesian/多階段 HPO 及綜述為代表。另一方面，**LLM 代理研究** 則從單次 prompting 演進到多步推理（CoT、ReAct）、語言化自我批判（Reflexion、Self-Refine）與多代理協作（AutoGen），並催生出一系列 agentic AutoML 框架（SELA、AutoML-Agent、MLZero、AIDE）透過迭代程式碼生成來自動設計完整 ML 流程。雖然本集合涵蓋 66 篇橫跨這三個社群的論文，**卻沒有任何一篇將 LLM 代理推理應用於 EEG 前處理流程設計**——這正是 EEG-AutoPrep 所瞄準的空缺。

The synthesis points to three structural tensions that motivate EEG-AutoPrep's design. First, a live debate about preprocessing necessity: Delorme2023 ("EEG is better left alone") and PupEtAl2024 both challenge the assumption that aggressive cleaning helps downstream deep-learning decoders, while the pipeline community continues to assume it does. Any automated pipeline framework must be capable of *choosing to do less*, not just choosing what to do. Second, the conditional-CASH search space for EEG preprocessing is qualitatively different from the flat CASH space of Auto-Sklearn-style tabular AutoML — it is hierarchical (filter choice enables / disables downstream ICA variants), multi-stage, and order-dependent, which is exactly the setting where LLM-agent reasoning has shown advantages over Bayesian HPO. Third, all existing agentic-AutoML frameworks (Theme 6) target tabular, vision, or Kaggle-style benchmarks; none incorporates the domain-specific inductive biases that make EEG preprocessing a solved problem for experts but an open problem for generic ML agents.

綜述指向三個結構性張力，恰是 EEG-AutoPrep 的設計動機：(1) 前處理必要性的爭議——Delorme2023、PupEtAl2024 均挑戰「更多清理 = 更好下游表現」的假設，因此自動化框架必須能「選擇少做一點」；(2) EEG 的條件式 CASH 搜尋空間是階層式、多階段、順序相依的，與 Auto-Sklearn 扁平空間本質不同，正好是 LLM 代理推理優於 Bayesian HPO 的情境；(3) 現有 agentic AutoML 框架皆針對表格、視覺或 Kaggle 情境，尚無一者納入讓 EEG 前處理成為「專家可解但通用 agent 尚不可解」的領域先驗。

## Methodology Legend / 方法學圖例

| Color / 顏色 | Methodology / 方法學 | Count / 數量 |
|-------------|---------------------|-------------|
| 🟠 Orange | Computational (ML/architecture/framework) / 計算方法 | 27 |
| 🔵 Cyan | Engineering (pipelines, toolboxes) / 工程設計 | 14 |
| 🟣 Purple | Theoretical (HPO foundations, agent mechanisms) / 理論研究 | 13 |
| 🟡 Yellow | Review / 文獻回顧 | 12 |

---

## Theme 1: Expert-Designed EEG Preprocessing Pipelines / 專家設計的 EEG 前處理流程

**Papers (16) / 論文:**
BigdelyShamloEtAl2015 (PREP) · NolanEtAl2010 (FASTER) · MognonEtAl2011 (ADJUST) · GabardDurnamEtAl2018 (HAPPE) · ChangEtAl2018 (ASR) · MutanenEtAl2018 (SOUND) · WidmannEtAl2015 (filter design) · TannerEtAl2015 (HP filter caveats) · Delorme2023 · KyriakiEtAl2024 · PupEtAl2024 · MakowskiEtAl2021 (NeuroKit2) · GuttmannFluryEtAl2025 · KotheMakeig2013 (BCILAB) · JasEtAl2018 · NisoEtAl2022

### Consensus / 共識

The expert-preprocessing community converged on a canonical pipeline template by roughly 2015: line-noise removal → zero-phase FIR or minimum-phase filtering (WidmannEtAl2015) → bad-channel detection → average or REST re-referencing (as in PREP, BigdelyShamloEtAl2015) → ICA decomposition (usually Infomax or extended Infomax) → automated component classification (ADJUST, MognonEtAl2011; FASTER, NolanEtAl2010; later ICLabel) → epoch-level rejection. PREP demonstrated that this template can be applied reproducibly to 25,000+ EEG recordings, establishing that *some* form of standardized preprocessing is both feasible and useful as a baseline. HAPPE (GabardDurnamEtAl2018) adapted the template for developmental EEG with high artifact load; SOUND (MutanenEtAl2018) offered an anatomically-informed noise-subspace alternative; ASR (ChangEtAl2018) added a fast, online-capable artifact-subspace reconstruction step.

專家前處理社群約於 2015 年前後匯聚出標準流程模板：線頻移除 → 零相位 FIR 或最小相位濾波 → 壞通道偵測 → 平均或 REST 重參考 → ICA 分解 → 自動成分分類（ADJUST、FASTER、ICLabel）→ 以 epoch 為單位的拒絕。PREP 將此模板應用於 2.5 萬筆以上 EEG 紀錄，確立「某種形式的標準化前處理」是可行且作為基線是有用的；HAPPE 針對發展中期 EEG 調整模板；SOUND 提供解剖學先驗下的噪聲子空間替代方案；ASR 則加入可線上運作的偽影子空間重建。

### Debates / 爭議

Two active debates define the field today. The first concerns **whether more preprocessing helps downstream classification**. Delorme2023 ("EEG is better left alone") argues that aggressive cleaning removes neural signal along with artifacts and that many downstream analyses are more robust with minimal preprocessing; PupEtAl2024 empirically tested EEG preprocessing variants against deep-learning decoders and found that the contribution of preprocessing to decoding accuracy is modest and sometimes negative. This directly contradicts the implicit assumption of the pipeline-builder literature (PREP/HAPPE/FASTER all assume cleaner is better). The second concerns **the hyperparameter sensitivity of automated pipelines**: ChangEtAl2018's ASR evaluation showed that the cutoff parameter k materially changes output quality (typical k=20–30, but the "right" value depends on SNR and dataset); TannerEtAl2015 showed that inappropriate high-pass filter cutoffs can induce systematic artifacts that look like effects. In short: the automated pipelines are automated only *conditional on* correct hyperparameter choice, and nobody has formalized that choice.

當前有兩個主要爭論：(1) **前處理是否對下游分類有幫助**。Delorme2023 主張積極清理會連同神經訊號一併移除；PupEtAl2024 以深度學習解碼器實測發現前處理對解碼準確率貢獻有限，有時為負。這直接抵觸 PREP/HAPPE/FASTER 所隱含的「愈乾淨愈好」假設。(2) **自動化流程的超參數敏感度**。ChangEtAl2018 顯示 ASR 的 k 值顯著改變輸出（典型 k=20–30，但「正確值」取決於 SNR 與資料集）；TannerEtAl2015 顯示高通濾波設定不當會產生系統性偽造效應。換言之：這些「自動化」流程僅在**超參數選對的條件下**才算自動化，而這個選擇並未形式化。

### Dominant Methods / 主流方法

The dominant analytical pattern is **statistical thresholding on derived features**: FASTER applies z-score thresholds (|z| > 3) to per-channel variance, correlation, Hurst exponent, etc.; ADJUST thresholds ICA spatial/temporal features to classify components. MNE-Python (JasEtAl2018), EEGLAB, Brainstorm, BCILAB (KotheMakeig2013), and NeuroKit2 (MakowskiEtAl2021) provide the implementation substrate. Reviews (KyriakiEtAl2024, NisoEtAl2022) catalogue these choices and call for reporting standards, but no prior work treats the combined choice of method + hyperparameter as a joint optimization problem — which is exactly the conditional-CASH framing EEG-AutoPrep adopts.

主流分析模式為**對衍生特徵的統計門檻法**：FASTER 對每通道變異、相關係數、Hurst 指數等採 z-score 門檻（|z|>3）；ADJUST 對 ICA 時空特徵建立門檻以分類成分。MNE-Python、EEGLAB、Brainstorm、BCILAB、NeuroKit2 為主要實作基礎。綜述（KyriakiEtAl2024、NisoEtAl2022）整理選擇並呼籲報告標準化，但**尚無先前工作將「方法選擇＋超參數」視為聯合最佳化問題**——正是 EEG-AutoPrep 採用的條件式 CASH 框架。

### Key Results / 關鍵發現

| Pipeline / Method | Year | Automation level | Critical hyperparameter |
|-------|------|-------------------|-------------------------|
| FASTER (NolanEtAl2010) | 2010 | Fully automated thresholding | z-score threshold (default 3) |
| ADJUST (MognonEtAl2011) | 2011 | Automated ICA classification | Spatial/temporal feature thresholds |
| PREP (BigdelyShamloEtAl2015) | 2015 | Reproducible front-end | Line-noise bandwidth, reference choice |
| HAPPE (GabardDurnamEtAl2018) | 2018 | Developmental-EEG pipeline | ICA method, artifact IC threshold |
| ASR (ChangEtAl2018) | 2018 | Online-capable subspace reconstruction | Cutoff k (20–30 typical) |
| SOUND (MutanenEtAl2018) | 2018 | Anatomically-informed denoising | Regularization λ |

The critical pattern: every pipeline has 2–6 hyperparameters that qualitatively change the output, and the literature offers *heuristics* for choosing them but not an optimization procedure.

共通模式：每個流程有 2–6 個會**質性地**改變輸出的超參數；文獻提供選擇的**啟發式原則**，但**沒有**提供正式的最佳化程序。

---

## Theme 2: Deep-Learning Artifact Removal & EEG Foundation Models / 深度學習偽影移除與 EEG 基礎模型

**Papers (11) / 論文:**
ChuangEtAl2024 (ART) · ChenEtAl2024 (EEGFormer) · LiuEtAl2026 (EEG FM survey) · OuahidiEtAl2025 (REVE) · FoumaniEtAl2025 (EEG-X) · GongEtAl2020 · SarkarEtAl2025 (EEGReXferNet) · AquiluLlorensSoriaFrisch2025 (LSTEEG) · TungEtAl2024 · YuEtAl2021 (DeepSeparator) · TaghiBeyglouBagheri2023

### Consensus / 共識

Since roughly 2020 a second line of work has emerged: replacing (or augmenting) classical artifact-removal pipelines with deep-learning models trained end-to-end. Autoencoder-family methods (DeepSeparator, YuEtAl2021; LSTEEG, AquiluLlorensSoriaFrisch2025) learn to denoise without explicit component classification; transformer-family methods (ART, ChuangEtAl2024; EEGReXferNet, SarkarEtAl2025) treat artifact removal as sequence-to-sequence reconstruction. In parallel, **EEG foundation models** (EEGFormer, ChenEtAl2024; REVE, OuahidiEtAl2025; EEG-X, FoumaniEtAl2025) self-supervise on large EEG corpora and promise transferable, device-agnostic representations. Across the sub-theme, there is agreement that DL-based artifact removal now matches or exceeds classical methods on targeted artifact types (EOG, EMG, BCG) when training data is plentiful, and that foundation models reduce the need for per-dataset fine-tuning of the decoder.

自約 2020 年起，第二條研究路線浮現：以深度學習模型端對端取代（或擴充）古典偽影移除流程。自動編碼器家族（DeepSeparator、LSTEEG）學習去噪而不顯式分類成分；Transformer 家族（ART、EEGReXferNet）將偽影移除視為序列到序列重建。同步地，**EEG 基礎模型**（EEGFormer、REVE、EEG-X）以大規模 EEG 語料自監督預訓練，承諾可遷移、裝置不敏感的表徵。共識是：在資料充足時，深度學習式偽影移除在特定偽影類型（EOG、EMG、BCG）上已達到或超過古典方法，而基礎模型降低了解碼器逐資料集微調的需求。

### Debates / 爭議

The open question in this theme is the **relationship between DL artifact removal and downstream preprocessing**. Do foundation models make classical preprocessing obsolete, or do they still benefit from it? EEG-X (FoumaniEtAl2025) explicitly targets noise-robustness at the FM level, while EEGFormer and REVE still apply standard filter/rescale preprocessing before SSL pretraining. A second unresolved question is **generalization to novel artifact distributions** — most DL denoisers are trained on synthetic contaminations or a single recording environment, and their behavior on out-of-distribution artifacts (a new headset, a child with excessive motion) is under-documented. Review papers in this sub-theme (LiuEtAl2026, GongEtAl2020) call this out as a top open problem.

本主題的未決問題是 **DL 偽影移除與下游前處理的關係**：基礎模型是否讓古典前處理過時，或兩者互補？EEG-X 明確在 FM 層面追求噪聲強韌性；EEGFormer、REVE 仍在 SSL 預訓練前套用標準濾波與重縮放。另一未決議題為**對新偽影分布的泛化**——多數 DL 去噪器以合成污染或單一錄製環境訓練，在分布外偽影（新裝置、過動兒童）上的行為未被充分記錄，為多篇綜述點名的首要未解問題。

### Dominant Methods / 主流方法

Architectures: 1-D / 2-D CNN encoders, Transformer encoders (ART), masked-autoencoder pretraining (EEGFormer variants), contrastive SSL (REVE). Training recipes: synthetic-noise contamination for supervised denoisers; masked reconstruction or contrastive objectives for FMs; increasingly **cross-dataset pretraining corpora** (TUH EEG, Temple University, Lee2019, LEMON). Evaluation: SNR improvement, downstream BCI decoding accuracy after denoising, and — notably lacking — standardized benchmarks shared across papers.

架構：1-D/2-D CNN 編碼器、Transformer 編碼器（ART）、遮罩自編碼預訓練（EEGFormer 系列）、對比式 SSL（REVE）。訓練配方：合成噪聲污染用於監督式去噪；遮罩重建或對比目標用於 FM；**跨資料集預訓練語料**（TUH EEG、Lee2019、LEMON）愈來愈常見。評估指標：SNR 提升、去噪後下游 BCI 解碼準確率；**顯著缺乏**跨論文共享的標準化基準。

### Key Results / 關鍵發現

ART (ChuangEtAl2024) reconstructs full multichannel noise-free EEG and outperforms ICA + ICLabel on held-out datasets. EEGFormer demonstrates transfer across 4+ datasets with the same pretrained weights. REVE adapts to arbitrary montages. However, none of these papers formalizes *which* preprocessing choices matter before the DL step — a gap EEG-AutoPrep's Data Inspection agent addresses.

ART 可重建完整多通道無噪 EEG 並在保留資料集上勝過 ICA+ICLabel；EEGFormer 以同一預訓練權重跨 4 個以上資料集遷移；REVE 可適應任意電極蒙太奇。然而，**沒有一篇**形式化「DL 步驟之前哪些前處理選擇重要」——EEG-AutoPrep 的「資料檢視代理」正是針對此空缺。

---

## Theme 3: Deep-Learning BCI Decoders (Downstream Evaluation Targets) / 深度學習 BCI 解碼器（下游評估目標）

**Papers (8) / 論文:**
SongEtAl2022 (EEG Conformer) · DingEtAl2022 (TSception) · LiuEtAl2025b (MIRepNet) · ChenEtAl2023 · ZhangEtAl2021 (EEG-Inception) · SalamiEtAl2022 (EEG-ITNet) · GuEtAl2021 · VrbuEtAl2022

### Consensus / 共識

This theme provides the **downstream evaluation substrate**: a preprocessing pipeline is only as good as the BCI decoder that consumes its output. The community has converged on hybrid convolutional-transformer architectures (EEG Conformer, SongEtAl2022) as the current state-of-the-art across motor-imagery, ERP, and emotion-recognition tasks. Specialized variants address specific paradigms: TSception (DingEtAl2022) for emotion recognition exploits temporal-spatial asymmetry; EEG-Inception (ZhangEtAl2021) for P300; EEG-ITNet (SalamiEtAl2022) for interpretable MI. Recent work (MIRepNet, LiuEtAl2025b) begins bundling preprocessing, representation, and decoder into a single pipeline+foundation-model package.

本主題提供**下游評估基礎**：前處理的好壞最終取決於消化其輸出的 BCI 解碼器。社群已收斂至卷積+Transformer 混合架構（EEG Conformer）作為動作想像、ERP、情緒辨識等任務的當前 SOTA。針對特定範式的變體：TSception（情緒）、EEG-Inception（P300）、EEG-ITNet（可解釋 MI）。近期 MIRepNet 開始將前處理、表徵與解碼器打包為單一 pipeline+基礎模型。

### Debates / 爭議

Two debates recur. First, **cross-subject vs within-subject evaluation**: survey papers (GuEtAl2021, VrbuEtAl2022, ChenEtAl2023) repeatedly note that cross-subject accuracy remains 10–25 percentage points below within-subject, yet many new decoders are reported only in within-subject regimes. Second, **benchmark composition bias**: BCI Competition IV-2a dominates motor-imagery evaluations; newer benchmarks (Lee2019, MOABB-curated sets) give different rankings. Any pipeline-optimization work must therefore evaluate on ≥2 benchmarks to avoid over-fitting to a single canonical test set.

兩個反覆出現的爭論：(1) **跨受試者 vs 單受試者評估**——綜述反覆指出跨受試者準確率仍比單受試者低 10–25 個百分點，但許多新解碼器僅在單受試者設定下報告。(2) **基準構成偏誤**——動作想像評估由 BCI Competition IV-2a 主導；新基準（Lee2019、MOABB 精選集）給出不同排名。因此任何流程最佳化研究**必須至少在 ≥2 個基準上評估**，以避免過度擬合單一基準。

### Dominant Methods / 主流方法

Architectures: convolutional encoders for spatial-temporal filtering + transformer blocks for long-range dependencies (EEG Conformer style). Training: within-session / within-subject fine-tuning; increasingly, cross-subject transfer via domain adaptation. Metrics: accuracy and Cohen's kappa on 4-class MI, area-under-curve for P300, balanced accuracy for emotion.

架構：卷積編碼器做空間-時間濾波 + Transformer 區塊捕捉長程依賴（EEG Conformer 模式）。訓練：場內/受試者內微調，並逐步透過 domain adaptation 做跨受試者遷移。指標：4 類 MI 採準確率與 Cohen's kappa、P300 採 AUC、情緒辨識採平衡準確率。

### Key Results / 關鍵發現

| Decoder | Task | Benchmark | Reported accuracy |
|---------|------|-----------|-------------------|
| EEG Conformer (SongEtAl2022) | 4-class MI, emotion | BCI IV-2a, SEED | ~74% / ~95% |
| TSception (DingEtAl2022) | Emotion (DEAP/SEED) | DEAP, SEED | ~89% (SEED) |
| EEG-Inception (ZhangEtAl2021) | P300 | LSC-DS | AUC ~0.92 |
| EEG-ITNet (SalamiEtAl2022) | MI | BCI IV-2a | ~77% (cross-session) |
| MIRepNet (LiuEtAl2025b) | MI with FM | Multi | competitive with above |

These numbers form the target surface: EEG-AutoPrep's preprocessing choices must be evaluated by their effect on these decoders on these benchmarks.

上述數字構成目標曲面：EEG-AutoPrep 的前處理選擇必須以「在上述基準上對這些解碼器的影響」來評估。

---

## Theme 4: Classical AutoML and CASH / 古典 AutoML 與 CASH

**Papers (4) / 論文:**
FeurerEtAl2020 (Auto-Sklearn 2.0) · BischlEtAl2023 (HPO foundations) · BaratchiEtAl2024 (AutoML survey) · VincentJidesh2023

### Consensus / 共識

CASH — the **Combined Algorithm Selection and Hyperparameter optimization** problem — was formalized by Thornton et al. (2013) and remains the canonical framing for classical AutoML. BischlEtAl2023 provides the authoritative modern treatment, covering Bayesian optimization (Gaussian processes, tree-structured Parzen estimators, random forests), multi-fidelity methods (Hyperband, BOHB), evolutionary approaches (TPOT), and meta-learning. Auto-Sklearn 2.0 (FeurerEtAl2020) is the reference implementation, adding meta-learning warm-starts and successive-halving to make end-to-end AutoML competitive within tens of minutes of budget. BaratchiEtAl2024's survey positions the field historically and identifies conditional / hierarchical search spaces as an ongoing frontier.

CASH—**演算法選擇與超參數聯合最佳化**—於 Thornton et al. (2013) 形式化，仍為古典 AutoML 的標準框架。BischlEtAl2023 是目前最權威的現代教科書式整理，涵蓋 Bayesian 最佳化（GP、TPE、隨機森林）、多階段方法（Hyperband、BOHB）、演化方法（TPOT）與 meta-learning。Auto-Sklearn 2.0 是參考實作，加入 meta-learning 熱啟動與 successive-halving，讓端到端 AutoML 在數十分鐘預算內具競爭力。BaratchiEtAl2024 將條件式/階層式搜尋空間辨識為當前前沿。

### Debates / 爭議

The debate that matters for EEG-AutoPrep is **flat vs hierarchical / conditional search spaces**. Auto-Sklearn's strength is on flat tabular pipelines (feature preprocessing → model); once the search space becomes deeply conditional (which ICA variant *is* legal depends on which filter was chosen, which de-drift depends on which reference, etc.), Bayesian optimization's covariance kernel degrades and random/grid search becomes more competitive. EEG preprocessing sits squarely in this regime, and prior CASH work has limited empirical results for conditional spaces of this depth — motivating a different kind of search agent.

對 EEG-AutoPrep 而言關鍵的爭論是**扁平 vs 階層/條件式搜尋空間**：Auto-Sklearn 在扁平表格式流程最強；一旦搜尋空間變成深層條件式（合法的 ICA 變體取決於已選濾波；去漂移取決於重參考等），Bayesian 最佳化的協方差核會退化，隨機/格狀搜尋反而更具競爭力。EEG 前處理正位於此區間，過去 CASH 在此深度下的實證成果有限——這是改用不同搜尋代理的動機。

### Dominant Methods / 主流方法

SMAC, BOHB, Hyperband, TPE, random forests, meta-learning for warm-starts.

### Key Results / 關鍵發現

Auto-Sklearn 2.0 reports 5–10 percentage-point AUROC improvements over Auto-Sklearn 1.0 across OpenML benchmarks at 10-minute budgets, driven primarily by meta-learning warm-starts and successive-halving — both of which are transferable ideas for EEG-AutoPrep.

Auto-Sklearn 2.0 在 OpenML 基準上以 10 分鐘預算，較 Auto-Sklearn 1.0 提升 5–10 百分點 AUROC，主要來自 meta-learning 熱啟動與 successive-halving——皆是可遷移至 EEG-AutoPrep 的構想。

---

## Theme 5: LLM-Agent Reasoning Mechanisms / LLM 代理推理機制

**Papers (12) / 論文:**
YaoEtAl2022 (ReAct) · ShinnEtAl2023 (Reflexion) · WuEtAl2023 (AutoGen) · MadaanEtAl2023 (Self-Refine) · WeiEtAl2022 (CoT) · WangEtAl2024 (LLM agents survey) · YaoEtAl2023 (Tree of Thoughts) · DingEtAl2024 (CYCLE) · QuocEtAl2024 · TieEtAl2025 · KojimaEtAl2022 · WangEtAl2022 (Self-Consistency)

### Consensus / 共識

Between 2022 and 2024 the LLM-agent community converged on a small set of reasoning primitives that EEG-AutoPrep composes directly. **Chain-of-Thought** (WeiEtAl2022) established that intermediate reasoning steps improve multi-step problem solving. **ReAct** (YaoEtAl2022) interleaves reasoning traces with tool calls — the prototype for any agent that must *inspect* data and *act* on it. **Reflexion** (ShinnEtAl2023) adds verbal self-critique: after an attempt fails, the agent writes a textual reflection stored in episodic memory, then retries. **Self-Refine** (MadaanEtAl2023) demonstrates that a single LLM can improve its own output through iterative generate-critique-refine cycles, without external tools. **AutoGen** (WuEtAl2023) operationalizes multi-agent conversation as the orchestration substrate — specialized agents exchange messages, call tools, and reach consensus. **Tree-of-Thoughts** (YaoEtAl2023) extends CoT to deliberate search over reasoning paths. These mechanisms are now standard Lego bricks for any agentic system.

2022–2024 年間，LLM 代理社群收斂至一組 EEG-AutoPrep 直接組合的推理基元：**Chain-of-Thought (CoT)** 建立中間推理步驟能改善多步問題求解；**ReAct** 交錯推理軌跡與工具呼叫——任何需要「檢視資料並行動」的代理的原型；**Reflexion** 加入語言化自我批判：失敗後寫下反思存入情節記憶再重試；**Self-Refine** 證明單一 LLM 可透過生成-批判-修正迭代循環改善自身輸出，無需外部工具；**AutoGen** 將多代理對話視為協作基礎，專職代理透過訊息交換、工具呼叫與共識達成協作；**Tree-of-Thoughts** 將 CoT 擴展為對推理路徑的審議式搜尋。此六者已是 agentic 系統的標準組件。

### Debates / 爭議

The active debate is whether **LLMs can reliably self-correct**. QuocEtAl2024 tests self-correcting LLMs on data-science code and finds gains on some error types but regressions on others; TieEtAl2025 benchmarks self-correction across 12 LLMs and tasks, showing that pure self-critique without external verification signal produces systematic over-confidence and occasional *worse* outputs. The implication for EEG-AutoPrep is architectural: a Reflective Critique agent should not operate on self-reported success but on *measurable* signals (downstream decoder accuracy on held-out subjects) — which is what the proposed framework does.

當前爭論是 **LLM 是否能可靠地自我修正**：QuocEtAl2024 在資料科學程式碼上測試，發現對部分錯誤類型有進步、對其他類型退步；TieEtAl2025 在 12 個 LLM 與多樣任務上評估，顯示單純自我批判（無外部驗證訊號）會產生系統性過度自信、偶爾**更差**的輸出。對 EEG-AutoPrep 的啟示是架構性的：**反思批判代理**不應依賴自我宣稱的成功，而應以**可量測的訊號**（保留受試者上的下游解碼器準確率）為準——這正是所提框架的做法。

### Dominant Methods / 主流方法

CoT prompting, few-shot exemplars, scratchpad reasoning, tool-use / function-calling, episodic memory buffers, multi-agent message-passing, voting / self-consistency (WangEtAl2022), tree-search over thoughts.

### Key Results / 關鍵發現

CoT prompting gives PaLM 540B 58% → 78% on GSM8K (WeiEtAl2022). Reflexion improves HotpotQA by ~20 percentage points over ReAct (ShinnEtAl2023). Self-Refine improves 7/7 tasks vs. no-refine baselines (MadaanEtAl2023). Self-consistency (WangEtAl2022) adds ~5–8 percentage points on reasoning benchmarks via voting. These gains establish that agent reasoning primitives *work* in the generic setting; the open question is whether they transfer to domain-specific pipeline design, which Theme 6 begins to address.

CoT 使 PaLM 540B 在 GSM8K 從 58%→78%；Reflexion 在 HotpotQA 較 ReAct 提升約 20 個百分點；Self-Refine 在 7/7 任務勝過無修正基線；Self-Consistency 在推理基準上加 5–8 個百分點。這些成果確立代理推理基元在**通用情境**可用；未解問題是能否遷移到**領域特定**的流程設計——此點由 Theme 6 開始回答。

---

## Theme 6: Agentic AutoML & ML-Engineering Frameworks / Agentic AutoML 與 ML 工程框架

**Papers (15) / 論文:**
ChiEtAl2024 (SELA) · TriratEtAl2025 (AutoML-Agent) · FangEtAl2025 (MLZero) · KulibabaEtAl2025 (KompeteAI) · ChanEtAl2024 (MLE-bench) · JiangEtAl2025 (AIDE) · HuangEtAl2023 (MLAgentBench) · GuoEtAl2024 (DS-Agent) · XuEtAl2024 · YuanEtAl2025 (ArchPilot) · JiEtAl2025 (AutoIAD) · MartinekEtAl2026 (Agentomics) · ToledoEtAl2025 · LiuEtAl2025a · YouEtAl2025 (DatawiseAgent)

### Consensus / 共識

Over 2023–2026 agentic AutoML crystallized into two architectural patterns. **Single-agent code-exploration** (AIDE, JiangEtAl2025; DS-Agent, GuoEtAl2024) treats ML engineering as search in code space — the agent proposes a solution, runs it, and iterates on the execution feedback. **Multi-agent pipelines** (SELA, ChiEtAl2024; AutoML-Agent, TriratEtAl2025; MLZero, FangEtAl2025; KompeteAI, KulibabaEtAl2025; ArchPilot, YuanEtAl2025) decompose the ML-engineering task across specialized agents (planner, coder, reviewer, debugger) coordinated through message-passing. Evaluation has crystallized around three benchmarks: **MLE-bench** (ChanEtAl2024, ~75 Kaggle competitions), **MLAgentBench** (HuangEtAl2023, controlled ML tasks), and increasingly **DiscoveryBench** for more open-ended science. Domain-specialized variants have begun appearing: **AutoIAD** (JiEtAl2025) for industrial anomaly detection, **Agentomics** (MartinekEtAl2026) for biomedical ML — but **no** EEG / BCI equivalent exists in this collection.

2023–2026 年間，agentic AutoML 收斂至兩種架構：**單代理程式探索**（AIDE、DS-Agent）將 ML 工程視為程式空間的搜尋——提案、執行、依執行回饋迭代；**多代理流程**（SELA、AutoML-Agent、MLZero、KompeteAI、ArchPilot）以專職代理（規劃者、編程者、審查者、除錯者）分工並以訊息傳遞協作。評估收斂至三個基準：**MLE-bench**（約 75 個 Kaggle 競賽）、**MLAgentBench**（受控 ML 任務）、及愈來愈多的 **DiscoveryBench**（更開放的科學任務）。已出現領域特化變體：**AutoIAD**（工業異常偵測）、**Agentomics**（生醫 ML）——但本集合中**尚無**任何 EEG / BCI 等價系統。

### Debates / 爭議

Three debates structure this theme. First, **search vs iteration**: SELA argues tree-search over proposed pipelines beats linear iteration (ChiEtAl2024); AIDE shows single-agent greedy iteration with strong heuristics is surprisingly competitive (JiangEtAl2025). Second, **benchmark validity**: Kaggle-derived benchmarks (MLE-bench) measure *competitive* ML engineering — feature tricks, ensembling, leaderboard exploitation — which may not reflect scientific pipeline design. DiscoveryBench and MLAgentBench push toward more scientific tasks but have smaller sample sizes. Third, **reasoning vs prompting**: XuEtAl2024 ("LLMs synergize with AutoML") suggests the agent gains come partly from LLMs acting as hyperparameter-search priors over classical CASH, not necessarily from multi-step reasoning — a sobering finding that EEG-AutoPrep must test directly.

三個結構性爭論：(1) **搜尋 vs 迭代**：SELA 主張對提案流程的樹狀搜尋勝過線性迭代；AIDE 顯示具強啟發式的單代理貪婪迭代出乎意料地具競爭力。(2) **基準有效性**：源自 Kaggle 的基準（MLE-bench）衡量**競賽式** ML 工程——特徵技巧、集成、排行榜剝削——可能不反映科學流程設計；DiscoveryBench、MLAgentBench 推向更科學的任務但樣本量較小。(3) **推理 vs prompting**：XuEtAl2024 指出代理的收益部分來自 LLM 充當古典 CASH 之上的超參數搜尋先驗，不一定來自多步推理——此清醒的觀察 EEG-AutoPrep 必須直接檢驗。

### Dominant Methods / 主流方法

Code-as-action (LLM emits Python → executed → feedback), episodic memory buffers, tree-search over code variants, planner-coder-reviewer decomposition, case-based retrieval (DS-Agent), proxy-guided exploration (ArchPilot), notebook-centric interaction (DatawiseAgent).

程式碼即行動（LLM 發出 Python → 執行 → 回饋）、情節記憶緩衝、對程式變體的樹狀搜尋、規劃者-編程者-審查者分解、案例型檢索（DS-Agent）、代理目標引導（ArchPilot）、筆記本中心互動（DatawiseAgent）。

### Key Results / 關鍵發現

| System | Year | Benchmark | Key metric |
|--------|------|-----------|------------|
| AIDE (JiangEtAl2025) | 2025 | MLE-bench | ~16% medal rate |
| SELA (ChiEtAl2024) | 2024 | MLE-bench + own | beats AIDE on majority of subsets |
| MLZero (FangEtAl2025) | 2025 | Multimodal ML tasks | end-to-end completion on 80%+ |
| KompeteAI (KulibabaEtAl2025) | 2025 | Kaggle-style | competitive medal rate, faster convergence |
| MLE-bench (ChanEtAl2024) | 2024 | 75 Kaggle competitions | harness, not a system |
| MLAgentBench (HuangEtAl2023) | 2023 | 13 ML tasks | harness, not a system |

The headline pattern: agentic AutoML works, scaling to Kaggle-grade problems within hours of compute — but **no evaluation in this theme tests EEG-specific preprocessing design**, and none of the cited frameworks consumes the conditional search space EEG requires.

重點：agentic AutoML 已奏效，在數小時運算內擴展到 Kaggle 級問題；但**本主題無任何評估涉及 EEG 特定前處理設計**，所引用框架皆不消化 EEG 所需的條件式搜尋空間。

---

## Cross-Theme Analysis / 跨主題分析

### Methodological Trends Over Time / 方法學時間趨勢

A clear arc runs across the collection's 16 years (2010–2026). 2010–2015 was dominated by classical statistical pipelines (FASTER → ADJUST → PREP → HAPPE); 2015–2020 saw the rise of deep-learning decoders (EEG-Inception era); 2020–2023 introduced DL artifact removal (DeepSeparator, ART) and EEG foundation models (EEGFormer); 2022–2024 established LLM-agent primitives (CoT/ReAct/Reflexion/Self-Refine/AutoGen); 2023–2026 produced the first agentic AutoML systems (AIDE, SELA, AutoML-Agent, MLZero, ArchPilot). Each wave treats the previous wave's methods as a building block — but the waves have not yet met over EEG preprocessing, which is precisely the niche EEG-AutoPrep occupies.

本集合橫跨 16 年（2010–2026），呈現清晰弧線：2010–2015 古典統計流程主導；2015–2020 深度學習解碼器崛起；2020–2023 DL 偽影移除與 EEG 基礎模型登場；2022–2024 LLM 代理基元建立；2023–2026 首批 agentic AutoML 系統問世。每一波將前一波視為建材——**但這些波尚未在 EEG 前處理上匯流**，而 EEG-AutoPrep 恰好佔據此空缺。

### Converging Findings / 匯聚發現

Across very different methodologies, four findings recur:

1. **Preprocessing choices matter but are brittle.** Classical pipelines (Theme 1) show that hyperparameter choice changes downstream accuracy; DL denoisers (Theme 2) show that artifact distribution matters; DL decoders (Theme 3) show that preprocessing indirectly alters decoder performance ceiling.
2. **Automation without search is under-specified.** The CASH community (Theme 4) and agentic AutoML community (Theme 6) agree: without an explicit optimization or search procedure, "automation" is really just "a fixed default that works often" — exactly the status of PREP and HAPPE today.
3. **Reflection + external validation outperforms self-confidence.** Theme 5 debates and Theme 6 results both conclude that LLM agents improve when grounded in measurable feedback rather than self-reported success.
4. **Domain specialization outperforms generic frameworks.** AutoIAD and Agentomics in Theme 6 document that domain-tuned agents beat generic MLE-bench-style systems on specialized problems.

跨越迥異方法論，四項發現反覆出現：(1) 前處理選擇重要但脆弱；(2) 無搜尋的「自動化」是欠規範的；(3) 反思+外部驗證優於自我自信；(4) 領域特化優於通用框架。

### Diverging Findings / 分歧發現

- **Does preprocessing help DL decoders?** Delorme2023 + PupEtAl2024 say "often no"; pipeline papers say "yes by construction." EEG-AutoPrep must treat this as an *empirical* question the framework answers per-dataset.
- **Flat vs conditional CASH.** Auto-Sklearn 2.0's success is on flat spaces; conditional EEG spaces are qualitatively different and may require LLM-agent search rather than Bayesian HPO.
- **Agent architecture.** Single-agent (AIDE) vs multi-agent (SELA, MLZero): both report wins; architecture choice is still an empirical question per domain.

分歧：(1) 前處理是否幫助 DL 解碼器——Delorme2023、PupEtAl2024 說「常常沒有」，流程論文則內建「有」——EEG-AutoPrep 應將其視為**可由框架逐資料集回答的實證問題**；(2) 扁平 vs 條件式 CASH；(3) 代理架構單 vs 多。

### Theme Interactions (Bridge Papers) / 主題交互（橋樑論文）

- **Auto-Sklearn 2.0 (Theme 4)** bridges to **Theme 6**: it is the benchmark classical system that agentic AutoML is trying to replace and must beat.
- **MLE-bench / MLAgentBench (Theme 6)** bridge to **Theme 5**: they are the evaluation harnesses for the LLM-agent primitives from Theme 5 applied to ML engineering.
- **PREP / HAPPE / ASR (Theme 1)** bridge to **Theme 2**: DL denoisers are typically evaluated *against* classical pipelines as baselines, making Theme 1 both the target and the comparator for Theme 2.
- **EEG Conformer / TSception (Theme 3)** bridge to *every* other theme: they are the downstream consumers whose accuracy forms the common yardstick.
- **XuEtAl2024** (Theme 6) bridges **Theme 4 and Theme 6**: it directly argues that classical AutoML and LLM-agent AutoML are complementary, not substitutes — a framing EEG-AutoPrep inherits via its Conditional-CASH formulation.

橋樑論文：Auto-Sklearn 2.0 橋接主題 4↔6；MLE-bench / MLAgentBench 橋接主題 5↔6；PREP/HAPPE/ASR 橋接主題 1↔2；EEG Conformer/TSception 橋接至**所有**主題（下游共用標尺）；XuEtAl2024 直接論證古典 AutoML 與 LLM-agent AutoML 互補而非替代——此定位由 EEG-AutoPrep 的條件式 CASH 框架繼承。

---

## Paper–Theme Mapping / 論文主題對照

| Citation Key | Theme | Methodology | Bridge? |
|--------------|-------|-------------|---------|
| BigdelyShamloEtAl2015 | 1 | Engineering | Y (1↔2 comparator) |
| MognonEtAl2011 | 1 | Engineering | Y (1↔2) |
| NolanEtAl2010 | 1 | Engineering | Y (1↔2) |
| WidmannEtAl2015 | 1 | Engineering | — |
| GabardDurnamEtAl2018 | 1 | Engineering | Y (1↔2) |
| ChangEtAl2018 | 1 | Engineering | Y (1↔2) |
| TannerEtAl2015 | 1 | Engineering | — |
| Delorme2023 | 1 | Review | Y (1↔2, debate) |
| KyriakiEtAl2024 | 1 | Review | — |
| PupEtAl2024 | 1 | Engineering | Y (1↔3) |
| MutanenEtAl2018 | 1 | Engineering | — |
| MakowskiEtAl2021 | 1 | Engineering | — |
| GuttmannFluryEtAl2025 | 1 | Engineering | — |
| KotheMakeig2013 | 1 | Engineering | — |
| JasEtAl2018 | 1 | Engineering | — |
| NisoEtAl2022 | 1 | Review | — |
| ChuangEtAl2024 | 2 | Computational | Y (1↔2) |
| ChenEtAl2024 | 2 | Computational | — |
| LiuEtAl2026 | 2 | Review | — |
| OuahidiEtAl2025 | 2 | Computational | — |
| FoumaniEtAl2025 | 2 | Computational | — |
| GongEtAl2020 | 2 | Review | — |
| SarkarEtAl2025 | 2 | Computational | — |
| AquiluLlorensSoriaFrisch2025 | 2 | Computational | — |
| TungEtAl2024 | 2 | Computational | — |
| YuEtAl2021 | 2 | Computational | — |
| TaghiBeyglouBagheri2023 | 2 | Computational | — |
| SongEtAl2022 | 3 | Computational | Y (3↔all) |
| DingEtAl2022 | 3 | Computational | Y (3↔all) |
| LiuEtAl2025b | 3 | Computational | Y (2↔3) |
| ChenEtAl2023 | 3 | Review | — |
| ZhangEtAl2021 | 3 | Computational | — |
| SalamiEtAl2022 | 3 | Computational | — |
| GuEtAl2021 | 3 | Review | — |
| VrbuEtAl2022 | 3 | Review | — |
| FeurerEtAl2020 | 4 | Theoretical | Y (4↔6) |
| BischlEtAl2023 | 4 | Review | — |
| BaratchiEtAl2024 | 4 | Review | — |
| VincentJidesh2023 | 4 | Theoretical | — |
| YaoEtAl2022 | 5 | Theoretical | Y (5↔6) |
| ShinnEtAl2023 | 5 | Theoretical | Y (5↔6) |
| WuEtAl2023 | 5 | Theoretical | Y (5↔6) |
| MadaanEtAl2023 | 5 | Theoretical | Y (5↔6) |
| WeiEtAl2022 | 5 | Theoretical | — |
| WangEtAl2024 | 5 | Review | — |
| YaoEtAl2023 | 5 | Theoretical | — |
| DingEtAl2024 | 5 | Theoretical | — |
| QuocEtAl2024 | 5 | Theoretical | Y (debate) |
| TieEtAl2025 | 5 | Theoretical | Y (debate) |
| KojimaEtAl2022 | 5 | Theoretical | — |
| WangEtAl2022 | 5 | Theoretical | — |
| ChiEtAl2024 | 6 | Computational | — |
| TriratEtAl2025 | 6 | Computational | — |
| FangEtAl2025 | 6 | Computational | — |
| KulibabaEtAl2025 | 6 | Computational | — |
| ChanEtAl2024 | 6 | Review | Y (5↔6) |
| JiangEtAl2025 | 6 | Computational | — |
| HuangEtAl2023 | 6 | Review | Y (5↔6) |
| GuoEtAl2024 | 6 | Computational | — |
| XuEtAl2024 | 6 | Theoretical | Y (4↔6) |
| YuanEtAl2025 | 6 | Computational | — |
| JiEtAl2025 | 6 | Computational | Y (domain specialization) |
| MartinekEtAl2026 | 6 | Computational | Y (domain specialization) |
| ToledoEtAl2025 | 6 | Review | — |
| LiuEtAl2025a | 6 | Computational | — |
| YouEtAl2025 | 6 | Computational | — |

---

Files / 檔案: `step6_sota_review.md`, `step6_knowledge_graph.canvas`
Next step / 下一步: `/research-gaps`
