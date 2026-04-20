---
session_id: "20260419"
topic: "EEG-AutoPrep: A Multi-Agent LLM Framework for Automated EEG Preprocessing Pipeline Design via Conditional CASH Optimization"
date: "2026-04-19"
step: 7
gaps_identified: 3
priority_weights: "severity=0.40, novelty=0.30, feasibility=0.30"
---

# Gap Analysis / 研究缺口分析

> **Topic / 研究主題**: EEG-AutoPrep — Multi-agent LLM framework for automated EEG preprocessing pipeline design via conditional CASH optimization.
> **Papers analyzed / 分析論文數**: 66 (from SOTA review; 29 full-text + 37 abstract-only)
> **Gaps identified / 已識別缺口**: 3
> **Date / 日期**: 2026-04-19

## Executive Summary / 總覽摘要

The 66-paper synthesis reveals a field that has matured independently along three tracks — expert EEG preprocessing (Theme 1), classical AutoML / CASH (Theme 4), and LLM-agent reasoning plus agentic AutoML (Themes 5–6) — without any convergence over the EEG preprocessing design problem itself. Coverage is strong within each track: canonical pipelines (PREP, HAPPE, FASTER, ADJUST, ASR, SOUND) are well-documented and widely deployed; CASH has an authoritative modern treatment (BischlEtAl2023) and a mature reference implementation (Auto-Sklearn 2.0, FeurerEtAl2020); LLM-agent primitives (CoT, ReAct, Reflexion, Self-Refine, AutoGen) are now standard components, and generic agentic AutoML systems have crystallised around MLE-bench-style benchmarks. What is missing is the bridge. Three structural blind spots recur across every theme read-through: no agentic framework targets EEG preprocessing as its design problem; no CASH formulation addresses the deeply conditional, order-dependent search space that EEG preprocessing demands; and no shared benchmark evaluates preprocessing choices by their effect on deep-learning BCI decoders — the very yardstick by which EEG-AutoPrep would be judged.

本次 66 篇論文綜述顯示一個在三條獨立軌道上成熟的領域——專家 EEG 前處理（主題 1）、古典 AutoML / CASH（主題 4）、以及 LLM 代理推理與 agentic AutoML（主題 5–6）——但在 EEG 前處理設計問題本身尚未匯流。各軌道內覆蓋良好：標準流程（PREP、HAPPE、FASTER、ADJUST、ASR、SOUND）文獻完整且廣泛部署；CASH 有權威的現代整理（BischlEtAl2023）與成熟參考實作（Auto-Sklearn 2.0）；LLM 代理基元（CoT、ReAct、Reflexion、Self-Refine、AutoGen）已是標準組件，通用 agentic AutoML 系統也已收斂至 MLE-bench 類型的評估。欠缺的正是橋樑。三個結構性盲點在每個主題的閱讀中反覆浮現：（1）尚無 agentic 框架以 EEG 前處理為設計目標；（2）尚無 CASH 形式化處理 EEG 所需的深層條件式、順序相依搜尋空間；（3）尚無共享基準以下游 BCI 解碼器為標尺評估前處理選擇——而後者正是 EEG-AutoPrep 應被衡量的基準。

These three gaps are not speculative — each is visible in multiple papers that independently stop short of the same frontier, and each maps directly onto one of the three structural tensions the Step 6 synthesis identified as motivating EEG-AutoPrep's design. They are presented below in priority order for Checkpoint 3 (戰場選擇 / battlefield selection).

此三缺口並非推測——每個都在多篇論文中見到，論文彼此獨立卻同樣止步於相同邊界，且三者各自對應 Step 6 綜述所辨識出之三個結構性張力。以下依優先順序呈現，供 Checkpoint 3（戰場選擇）裁定。

---

## GAP_001: No LLM-Agent Framework Targets EEG Preprocessing Pipeline Design / 尚無 LLM 代理框架針對 EEG 前處理流程設計

**Type / 類型:** Integration (primary) + Methodological (secondary) / 整合缺口（主）+ 方法學缺口（次）
**Priority Rank / 優先排名:** #1

### Description / 描述

Despite the explosive 2023–2026 growth of agentic AutoML systems that design entire ML pipelines through iterative LLM-driven code generation (SELA, AIDE, MLZero, KompeteAI, AutoML-Agent, ArchPilot, DS-Agent), every published system in this collection targets tabular, vision, or Kaggle-style benchmarks. No agentic framework has been instantiated with EEG preprocessing as its design problem, with a Data Inspection agent that reads montage / reference / artifact profile, a Pipeline Architect agent that proposes the stage graph and hyperparameter bindings, and a Reflective Critique agent grounded in downstream BCI decoder accuracy. This is simultaneously an integration gap (three mature fields have not been combined) and a methodological gap (EEG preprocessing still relies on fixed expert pipelines rather than search-based design).

儘管 2023–2026 agentic AutoML 系統爆炸性成長，透過 LLM 迭代式程式碼生成設計整條 ML 流程（SELA、AIDE、MLZero、KompeteAI、AutoML-Agent、ArchPilot、DS-Agent），本集合中**每一個已發表系統皆以表格、視覺或 Kaggle 類型基準為目標**。**尚無任何 agentic 框架以 EEG 前處理為設計問題實例化**——缺乏能讀取蒙太奇／參考電極／偽影特徵的「資料檢視代理」、提出階段圖與超參數綁定的「流程架構師代理」、以及以下游 BCI 解碼器準確率為錨點的「反思批判代理」。這同時是**整合缺口**（三個成熟領域尚未匯流）與**方法學缺口**（EEG 前處理仍仰賴固定專家流程，而非以搜尋為本的設計）。

### Supporting Evidence / 支持證據

- **ChiEtAl2024 (SELA)**: Multi-agent tree-search over ML pipelines, evaluated exclusively on MLE-bench (Kaggle competitions) and the authors' own tabular benchmark — neither includes EEG preprocessing as a task.

  SELA 以多代理樹狀搜尋設計 ML 流程，僅在 MLE-bench（Kaggle 競賽）與作者自建表格式基準評估，不含 EEG 前處理。

- **JiangEtAl2025 (AIDE)**: Single-agent iterative code-writing achieves a ~16% medal rate on MLE-bench, but the task distribution is Kaggle; the paper's "preprocessing" vocabulary refers to tabular feature engineering, not signal-processing pipelines.

  AIDE 以單代理迭代式撰碼在 MLE-bench 取得約 16% 獎牌率，但任務分布為 Kaggle，其「前處理」指表格特徵工程，非訊號處理流程。

- **FangEtAl2025 (MLZero)**: Multimodal ML (tabular, vision, text) end-to-end agent — no time-series / EEG signal branch.

  MLZero 為多模態（表格、視覺、文字）端到端代理，無時序／EEG 訊號分支。

- **TriratEtAl2025 (AutoML-Agent)**: Planner-coder-reviewer agents for generic AutoML, evaluated on MLAgentBench and Kaggle — does not consume a conditional preprocessing search space.

  AutoML-Agent 為通用 AutoML 的規劃-編程-審查代理，以 MLAgentBench 與 Kaggle 評估，未處理條件式前處理搜尋空間。

- **KulibabaEtAl2025 (KompeteAI)**, **YuanEtAl2025 (ArchPilot)**, **GuoEtAl2024 (DS-Agent)**, **YouEtAl2025 (DatawiseAgent)**: All identify as agentic AutoML / data-science agents, all evaluated on Kaggle-style or notebook-centric tasks; none mentions EEG, BCI, physiological signals, or artifact removal.

  以上系統皆自我定位為 agentic AutoML／資料科學代理，評估任務皆屬 Kaggle 類或筆記本中心，皆未提及 EEG、BCI、生理訊號或偽影移除。

- **JiEtAl2025 (AutoIAD, industrial anomaly detection)** and **MartinekEtAl2026 (Agentomics, bioinformatics)**: These domain-specialised agentic systems explicitly demonstrate that tuning an agent to a specific domain beats the generic MLE-bench-style framework on that domain — establishing the template EEG-AutoPrep would follow, and confirming the absence of an EEG equivalent.

  AutoIAD（工業異常偵測）與 Agentomics（生物資訊）為領域特化 agentic 系統，明確證明針對特定領域調校的代理勝過通用 MLE-bench 類框架——建立 EEG-AutoPrep 可遵循之模板，同時證實 EEG 對應系統之缺席。

- **ChanEtAl2024 (MLE-bench)** and **HuangEtAl2023 (MLAgentBench)**: The two dominant evaluation harnesses for agentic AutoML. Neither contains an EEG preprocessing task; their task distributions therefore cannot detect or reward domain-specific reasoning about filter cutoffs, ICA component classification, or artifact subspace reconstruction.

  MLE-bench 與 MLAgentBench 為 agentic AutoML 兩大評估套件，皆不含 EEG 前處理任務；其任務分布因而無法偵測或獎勵對濾波切割頻率、ICA 成分分類、偽影子空間重建等領域特定推理。

- **BigdelyShamloEtAl2015 (PREP)**, **GabardDurnamEtAl2018 (HAPPE)**, **NolanEtAl2010 (FASTER)**, **MognonEtAl2011 (ADJUST)**, **ChangEtAl2018 (ASR)**, **MutanenEtAl2018 (SOUND)**: All six canonical pipelines are expert-designed with fixed defaults; none document a search / optimisation procedure for the method × hyperparameter combination. Their "automation" is conditional on a human having chosen the right hyperparameters in advance.

  PREP、HAPPE、FASTER、ADJUST、ASR、SOUND 六大標準流程皆由專家設計並採固定預設值；皆未記載對「方法×超參數」組合的搜尋／最佳化程序。其「自動化」取決於人類事先選對超參數。

### Counter-Evidence / 反面證據

- **XuEtAl2024 ("LLMs synergize with AutoML")**: Argues LLMs can act as hyperparameter-search priors over classical CASH on generic ML tasks → addresses the conceptual bridge between LLM reasoning and AutoML, but does not instantiate this on EEG, does not design preprocessing pipelines, and warns that the LLM contribution may be reducible to a better search prior rather than genuine multi-step reasoning. The gap for an EEG-specific agentic preprocessing framework therefore remains open.

  XuEtAl2024 主張 LLM 可作為古典 CASH 的超參數搜尋先驗，為 LLM 推理與 AutoML 間的概念橋樑；但未在 EEG 上實例化、未設計前處理流程，且警示 LLM 貢獻可能僅為「更佳搜尋先驗」而非真正多步推理。EEG 特化之 agentic 前處理框架缺口因此仍開放。

- **LiuEtAl2025b (MIRepNet)**: Bundles preprocessing + representation + decoder into a single MI-focused foundation-model package → adjacent in spirit (end-to-end EEG pipeline) but is an architecturally fixed model, not an LLM-driven search agent over preprocessing choices; the human still picked the preprocessing.

  MIRepNet 將前處理、表徵、解碼器打包為聚焦動作想像的基礎模型——精神相近（端到端 EEG 流程），但為結構固定的模型，非以 LLM 對前處理選擇進行搜尋之代理；前處理仍由人類選定。

- **MakowskiEtAl2021 (NeuroKit2)**, **JasEtAl2018 (MNE-Python / Autoreject)**: Provide programmable interfaces over preprocessing choices, making search-based design mechanically possible → but themselves offer only heuristic defaults and per-parameter recommendations, not an automated search agent.

  NeuroKit2 與 MNE-Python／Autoreject 提供前處理選擇的可程式化介面，使以搜尋為本的設計在機械層面可行；但其本身僅提供啟發式預設與逐參數建議，而非自動搜尋代理。

### Why It Matters / 重要性

The absence of an LLM-agent framework for EEG preprocessing creates three downstream consequences for the PICO outcomes of interest. First, reproducibility: the current reliance on fixed-default pipelines means that two labs following the "same" protocol can get meaningfully different results depending on which heuristic values they used for filter cutoffs, ICA rejection thresholds, and re-referencing choice — an automated search with logged rationales would eliminate this divergence. Second, data-specific adaptation: heterogeneous recording conditions (the PICO population) expose the limits of one-size-fits-all defaults, which an inspection-driven agent can address. Third, falsifiability of the "more preprocessing helps" premise: Delorme2023 and PupEtAl2024 challenge this assumption, but no current framework can empirically test it per-dataset — an agentic framework with a no-op preprocessing option would turn this debate into a measurable experimental question. Closing this gap is the direct premise of EEG-AutoPrep; not closing it means EEG preprocessing remains in the 2015 state-of-the-art indefinitely.

LLM 代理框架之缺席對 PICO 關注的下游結果造成三重影響。第一，**可重現性**：目前仰賴固定預設流程意味著兩個實驗室執行「同一」協議時，因對濾波切割、ICA 拒絕門檻與重參考的啟發式選擇差異，常得到有意義不同的結果；自動化搜尋並記錄理由可消除此分歧。第二，**資料特化適應**：異質錄製條件（PICO 母體）暴露「一體適用」預設之極限，檢視驅動之代理可因應。第三，**「前處理愈多愈好」假設之可否證性**：Delorme2023 與 PupEtAl2024 挑戰此假設，但目前沒有框架能逐資料集實證檢驗——具「空操作前處理」選項的 agentic 框架可將此爭論轉為可量測的實驗問題。關閉此缺口正是 EEG-AutoPrep 的直接前提；不關閉則 EEG 前處理將無限期停留於 2015 年的水準。

### Priority Score / 優先分數

| Axis / 評估軸 | Score / 分數 | Rationale / 理由 |
|--------------|-------------|-----------------|
| Severity / 嚴重性 | 5 | Fundamental blocker: the integration of LLM-agent reasoning with EEG preprocessing is the central premise of EEG-AutoPrep; multiple papers identify the field-level need. / 根本性阻礙：LLM 代理與 EEG 前處理之整合是 EEG-AutoPrep 中心前提，多篇論文皆指向此領域級需求。 |
| Novelty / 新穎性 | 5 | Completely uncharted: no paper in the 66-paper collection instantiates an agentic framework on EEG preprocessing design. / 完全未被涉足：66 篇集合中無論文在 EEG 前處理設計上實例化 agentic 框架。 |
| Feasibility / 可行性 | 4 | Feasible with effort: all required primitives (CoT/ReAct/Reflexion/Self-Refine/AutoGen) are standard, EEG toolkits (MNE/NeuroKit2) expose programmable APIs, public BCI benchmarks are available — but wiring them together requires a well-equipped lab and LLM API budget. / 具工作量但可行：推理基元皆標準化、EEG 工具包皆可程式化、公開 BCI 基準可得——但整合需有經驗實驗室與 LLM API 預算。 |

**Composite / 綜合分:** 5 × 0.40 + 5 × 0.30 + 4 × 0.30 = 2.00 + 1.50 + 1.20 = **4.70**

---

## GAP_002: Conditional / Hierarchical CASH for EEG Preprocessing Is Empirically Unexplored / EEG 前處理之條件式／階層式 CASH 尚未實證

**Type / 類型:** Methodological (primary) + Measurement (secondary) / 方法學缺口（主）+ 衡量缺口（次）
**Priority Rank / 優先排名:** #2

### Description / 描述

The CASH (Combined Algorithm Selection and Hyperparameter optimisation) formulation that underlies classical AutoML is well-validated for flat tabular pipelines where feature preprocessing choices are largely independent of model choices. EEG preprocessing is qualitatively different: it is a deeply conditional, multi-stage, order-dependent search space — which ICA variant is legal depends on which reference was chosen; which artifact-subspace cutoff is appropriate depends on which high-pass cutoff preceded it; whether ASR helps at all depends on the signal-to-noise ratio after line-noise removal. No paper in the 66-paper collection has empirically characterised this conditional search space, benchmarked classical CASH methods (SMAC, BOHB, TPE, random search) on it, or demonstrated where LLM-agent reasoning provides advantages over Bayesian HPO in this regime. The Step 6 synthesis explicitly named this as the second of three structural tensions motivating EEG-AutoPrep; it is also flagged by BaratchiEtAl2024 as an open AutoML frontier, but left unaddressed for EEG in particular.

古典 AutoML 所依據的 CASH（演算法選擇與超參數聯合最佳化）框架，在扁平表格式流程（特徵前處理選擇與模型選擇大致獨立）已獲驗證。EEG 前處理本質不同：它是**深層條件式、多階段、順序相依之搜尋空間**——合法的 ICA 變體取決於所選參考電極；合適的偽影子空間切割取決於先前所施高通切割；ASR 是否有幫助取決於線頻移除後的 SNR。**本集合中無任何論文實證描述此條件式搜尋空間**、在其上對古典 CASH 方法（SMAC、BOHB、TPE、隨機搜尋）進行基準測試、或展示 LLM 代理推理在此區間相對 Bayesian HPO 的優勢。Step 6 綜述明確將此列為推動 EEG-AutoPrep 設計的第二個結構性張力；BaratchiEtAl2024 亦標示為 AutoML 開放前沿，但未針對 EEG 處理。

### Supporting Evidence / 支持證據

- **BischlEtAl2023 (HPO foundations)**: The authoritative modern treatment of Bayesian optimisation, multi-fidelity methods, and meta-learning — explicitly notes that covariance-kernel performance degrades on deeply conditional spaces, and that random search becomes competitive when conditionality is severe. Provides theory but does not benchmark on EEG preprocessing.

  BischlEtAl2023 為 Bayesian 最佳化、多階段方法與 meta-learning 的權威現代整理，明確指出在深層條件式空間中協方差核表現退化，條件性嚴重時隨機搜尋反而具競爭力。提供理論但未在 EEG 前處理上做基準測試。

- **FeurerEtAl2020 (Auto-Sklearn 2.0)**: Demonstrates 5–10 pp AUROC improvements on OpenML benchmarks via meta-learning warm-starts and successive-halving — but the benchmarks are flat tabular pipelines, and the paper does not extend to multi-stage signal-processing pipelines of the EEG kind.

  Auto-Sklearn 2.0 在 OpenML 上以 meta-learning 熱啟動與 successive-halving 取得 5–10 百分點 AUROC 提升——但基準皆為扁平表格式流程，論文未延伸至 EEG 類多階段訊號處理流程。

- **BaratchiEtAl2024 (AutoML survey)**: Positions conditional / hierarchical search spaces as an open frontier in AutoML broadly, but does not instantiate this frontier on any domain-specific pipeline and certainly not on EEG preprocessing.

  BaratchiEtAl2024 將條件式／階層式搜尋空間定位為 AutoML 廣義之開放前沿，但未在任何領域特定流程上實例化，更未觸及 EEG 前處理。

- **ChangEtAl2018 (ASR)**: Documents that the cutoff k parameter materially changes output quality (k=20–30 typical, "right" value dataset-dependent) → evidence that preprocessing hyperparameters have strong conditional dependency on upstream choices and data characteristics, yet no optimisation procedure is proposed.

  ChangEtAl2018 記錄 ASR 切割 k 參數顯著改變輸出品質（典型 k=20–30，「正確」值依資料集而定）——顯示前處理超參數對上游選擇與資料特性有強條件依賴，卻未提出最佳化程序。

- **TannerEtAl2015 (HP filter caveats)**: Demonstrates that high-pass filter cutoffs interact non-trivially with downstream ERP analysis — an explicit instance of upstream choice changing the downstream feasible set.

  TannerEtAl2015 顯示高通濾波切割與下游 ERP 分析存在非平凡互動——上游選擇改變下游可行集合的明確實例。

- **WidmannEtAl2015 (filter design)**: Filter type and phase choice induce different artifact signatures at the boundary — again documenting conditionality but no joint optimisation.

  WidmannEtAl2015 顯示濾波型別與相位選擇在邊界誘發不同偽影——再次記錄條件性但無聯合最佳化。

- **KyriakiEtAl2024, NisoEtAl2022 (pipeline reviews)**: Catalogue the combinatorial space of EEG preprocessing choices and call for reporting standards — implicit acknowledgement that the space is large, conditional, and presently managed by convention rather than search.

  KyriakiEtAl2024、NisoEtAl2022 整理 EEG 前處理選擇的組合空間並呼籲報告標準化——隱含承認空間龐大、條件相關、且目前以慣例而非搜尋管理。

### Counter-Evidence / 反面證據

- **VincentJidesh2023**: Theoretical work on conditional HPO under the broader CASH umbrella → provides formalism but no EEG instantiation; also not grounded in BCI decoding as downstream metric.

  VincentJidesh2023 為 CASH 傘下條件式 HPO 之理論工作——提供形式化但無 EEG 實例，亦未以 BCI 解碼為下游指標。

- **XuEtAl2024**: Suggests LLM-as-prior could improve search over conditional spaces → conceptually supportive of closing this gap, but empirical case is tabular ML, not EEG preprocessing.

  XuEtAl2024 主張「LLM 作為先驗」可改善條件式空間的搜尋——概念上支持關閉此缺口，但實證案例為表格式 ML，非 EEG 前處理。

### Why It Matters / 重要性

If classical CASH methods transfer cleanly to EEG preprocessing, EEG-AutoPrep's LLM-agent machinery may be unnecessary — Auto-Sklearn 2.0 with a preprocessing plug-in could suffice. If they do not transfer cleanly (as BischlEtAl2023's theory predicts for deeply conditional spaces), then a qualitatively different search agent is warranted, and LLM-agent reasoning with domain priors becomes the defensible choice. Without benchmarking classical CASH on EEG preprocessing, EEG-AutoPrep cannot demonstrate where its agentic design genuinely contributes versus where it merely reimplements what Bayesian HPO already does. This gap is therefore both substantive (the conditional CASH for EEG problem itself) and methodological-for-EEG-AutoPrep (the paper's ablation baseline). Closing it produces a characterisation of the EEG-preprocessing search landscape that any future agentic or non-agentic work will build on.

若古典 CASH 方法能乾淨遷移至 EEG 前處理，則 EEG-AutoPrep 的 LLM 代理機制或許並非必要——Auto-Sklearn 2.0 加上前處理外掛即可勝任。若無法乾淨遷移（如 BischlEtAl2023 理論所預期於深層條件式空間），則需質性不同之搜尋代理，且具領域先驗的 LLM 代理推理成為合理選擇。**若不在 EEG 前處理上對古典 CASH 做基準，EEG-AutoPrep 便無法展示其 agentic 設計真正貢獻之所在**，亦無法與 Bayesian HPO 的重新實作區分。此缺口因此同時具實質性（EEG 條件式 CASH 本身）與方法學性（EEG-AutoPrep 的消融基線）。關閉此缺口將產出 EEG 前處理搜尋景觀的刻畫，任何未來 agentic 或非 agentic 工作皆可據以為基。

### Priority Score / 優先分數

| Axis / 評估軸 | Score / 分數 | Rationale / 理由 |
|--------------|-------------|-----------------|
| Severity / 嚴重性 | 4 | Significant limitation: EEG-AutoPrep's justification for LLM-agent reasoning hinges on this empirical characterisation. / 重大限制：EEG-AutoPrep 對 LLM 代理推理的正當化取決於此實證刻畫。 |
| Novelty / 新穎性 | 4 | Barely explored: BaratchiEtAl2024 flags it as open; no paper benchmarks classical CASH on EEG preprocessing. / 幾乎未被探索：BaratchiEtAl2024 已標示為開放；無論文在 EEG 前處理上基準測試古典 CASH。 |
| Feasibility / 可行性 | 4 | Feasible with effort: SMAC / BOHB / TPE / random search are off-the-shelf; EEG pipelines are scriptable; compute budget required but manageable. / 具工作量但可行：SMAC/BOHB/TPE/隨機搜尋皆現成；EEG 流程可腳本化；運算預算可控。 |

**Composite / 綜合分:** 4 × 0.40 + 4 × 0.30 + 4 × 0.30 = 1.60 + 1.20 + 1.20 = **4.00**

---

## GAP_003: No Shared Benchmark Evaluates Preprocessing Choices via Downstream BCI Decoder Accuracy / 尚無以下游 BCI 解碼器準確率評估前處理選擇之共享基準

**Type / 類型:** Measurement (primary) + Integration (secondary) / 衡量缺口（主）+ 整合缺口（次）
**Priority Rank / 優先排名:** #3

### Description / 描述

Theme 2 (DL artifact removal & EEG foundation models) explicitly identifies "notably lacking — standardized benchmarks shared across papers" as an open problem. Theme 3 (DL BCI decoders) has mature benchmarks — BCI Competition IV-2a, Lee2019, MOABB, SEED, DEAP — but these evaluate decoders on fixed (usually minimal) preprocessing. No shared benchmark currently evaluates the full matrix of *preprocessing choice × decoder × dataset*, which is the only way to empirically answer the Delorme2023 / PupEtAl2024 debate (does preprocessing help DL decoders, and if so, for which artifacts and paradigms?). This is a measurement gap: the right outcome measure exists (downstream decoder accuracy / kappa), the datasets exist, the decoders exist — but no published evaluation harness wires them together for preprocessing comparison at scale.

主題 2（DL 偽影移除與 EEG 基礎模型）明確將「跨論文共享基準之顯著缺乏」列為開放問題。主題 3（DL BCI 解碼器）已有成熟基準——BCI Competition IV-2a、Lee2019、MOABB、SEED、DEAP——但這些評估解碼器時採固定（常為極簡）前處理。**尚無共享基準評估「前處理選擇 × 解碼器 × 資料集」之完整矩陣**，而這正是實證回答 Delorme2023 / PupEtAl2024 爭議（前處理是否幫助 DL 解碼器，且對何種偽影與範式有效）之唯一途徑。此為**衡量缺口**：正確的結果指標存在（下游解碼器準確率／kappa）、資料集存在、解碼器存在——但尚無已發表評估套件在規模上將三者串連以做前處理比較。

### Supporting Evidence / 支持證據

- **Delorme2023 ("EEG is better left alone")**: Argues aggressive preprocessing removes neural signal with artifacts, but the argument is made via curated examples rather than systematic benchmark evaluation — the benchmark to settle this empirically does not exist.

  Delorme2023 主張積極前處理連同神經訊號一併移除，但論證方式為精選案例而非系統性基準評估——能實證定論之基準並不存在。

- **PupEtAl2024**: Empirically tests EEG preprocessing variants against DL decoders and finds modest / occasionally negative contribution — a key early data point, but restricted to a specific paradigm and decoder family; no shared follow-up harness.

  PupEtAl2024 以 DL 解碼器實測 EEG 前處理變體並發現貢獻有限、偶為負面——重要早期資料，但限於特定範式與解碼器族，無共享後續套件。

- **ChuangEtAl2024 (ART)**: Reports outperforming ICA + ICLabel on held-out datasets, but "held-out datasets" are the paper's own — no cross-paper standardised comparison.

  ChuangEtAl2024 回報在保留資料集上勝過 ICA+ICLabel，但「保留資料集」為該論文自訂，無跨論文標準化比較。

- **ChenEtAl2024 (EEGFormer), OuahidiEtAl2025 (REVE), FoumaniEtAl2025 (EEG-X)**: EEG foundation models each report transfer results on different dataset subsets with different preprocessing choices, making cross-FM comparison of preprocessing sensitivity essentially impossible from the published numbers.

  EEGFormer、REVE、EEG-X 各自在不同資料集子集上以不同前處理回報遷移結果，使跨 FM 之前處理敏感度比較從公開數字看幾乎不可能。

- **LiuEtAl2026 (EEG FM survey)** and **GongEtAl2020**: Both reviews explicitly call out the lack of shared benchmarks for evaluating preprocessing / denoising at the DL-decoder level as a top open problem.

  LiuEtAl2026、GongEtAl2020 兩篇綜述皆明確指出「於 DL 解碼器層級評估前處理／去噪之共享基準缺乏」為首要開放問題。

- **GuEtAl2021, VrbuEtAl2022, ChenEtAl2023 (BCI decoding surveys)**: Document cross-subject accuracy gaps of 10–25 percentage points, yet survey only within-subject preprocessing defaults — the downstream effect of preprocessing on cross-subject generalisation is not systematically measured.

  GuEtAl2021、VrbuEtAl2022、ChenEtAl2023 記錄跨受試者準確率落差 10–25 個百分點，但僅調查受試者內之前處理預設——前處理對跨受試者泛化之下游效應未被系統性衡量。

- **ChanEtAl2024 (MLE-bench), HuangEtAl2023 (MLAgentBench)**: Provide the evaluation template (harness + leaderboard) agentic AutoML needs; the analogous harness for EEG preprocessing × decoder has not been built.

  MLE-bench、MLAgentBench 提供 agentic AutoML 所需之評估樣板（套件 + 排行榜）；EEG 前處理 × 解碼器之對應套件尚未建立。

### Counter-Evidence / 反面證據

- **MOABB / Lee2019**: These provide multi-dataset BCI decoder evaluations and are widely adopted → cover the "decoder × dataset" axis cleanly. However, they do not systematically vary preprocessing, which is the missing third axis of the intended evaluation matrix.

  MOABB 與 Lee2019 提供多資料集 BCI 解碼器評估並廣為採用——「解碼器 × 資料集」軸已涵蓋。但未系統性變動前處理，即目標評估矩陣中所缺之第三軸。

- **SongEtAl2022 (EEG Conformer), DingEtAl2022 (TSception), SalamiEtAl2022 (EEG-ITNet), ZhangEtAl2021 (EEG-Inception)**: Provide open-source decoders that can serve as the decoder axis → infrastructure is available, only the preprocessing-comparison harness is missing.

  EEG Conformer、TSception、EEG-ITNet、EEG-Inception 提供開源解碼器，可作為解碼器軸——基礎設施已具備，僅缺前處理比較套件。

- **PupEtAl2024**: As noted above, it is the closest existing work but is a single study rather than a shared benchmark. It proves feasibility rather than closing the gap.

  PupEtAl2024 如前述為最接近的既有工作，但為單一研究而非共享基準，證明可行性而非關閉缺口。

### Why It Matters / 重要性

EEG-AutoPrep's Reflective Critique agent is explicitly designed to use downstream decoder accuracy as its feedback signal (echoing the Theme 5 debate on external-validation vs self-confidence, QuocEtAl2024 / TieEtAl2025). For that signal to be credible and reproducible, the evaluation pipeline that converts a preprocessing choice into a decoder accuracy must be standardised. Without this benchmark, every EEG-AutoPrep result would be locally self-consistent but not externally comparable to future work, and the Delorme2023 / PupEtAl2024 debate would remain anecdotal rather than resolvable. Building a shared benchmark also produces a piece of lasting infrastructure that outlives any single agent framework — a durable contribution whose value compounds across the field.

EEG-AutoPrep 的**反思批判代理**明確設計為以下游解碼器準確率為回饋訊號（呼應主題 5 對「外部驗證 vs 自我自信」之辯，QuocEtAl2024／TieEtAl2025）。為使此訊號可信且可重現，將前處理選擇轉為解碼器準確率之評估流程必須標準化。**沒有此基準，EEG-AutoPrep 的每個結果雖內部自洽卻無法與未來工作外部比較**，且 Delorme2023 / PupEtAl2024 之辯仍停留於軼事而非可解。建立共享基準亦產出超越任何單一代理框架之持久基礎設施——其價值在領域內跨時間複利累積。

### Priority Score / 優先分數

| Axis / 評估軸 | Score / 分數 | Rationale / 理由 |
|--------------|-------------|-----------------|
| Severity / 嚴重性 | 4 | Significant limitation: the preprocessing-vs-decoder debate cannot be resolved without it; multiple surveys flag it as top open problem. / 重大限制：前處理對解碼器之辯論無此則無以定論；多篇綜述列為首要開放問題。 |
| Novelty / 新穎性 | 3 | Partially explored: MOABB / Lee2019 cover part of the matrix; PupEtAl2024 is a single study; the full 3-axis harness does not yet exist. / 部分已探索：MOABB／Lee2019 覆蓋部分矩陣；PupEtAl2024 為單一研究；完整三軸套件尚未存在。 |
| Feasibility / 可行性 | 5 | Highly feasible: all datasets, decoders, and pipeline toolkits are open-source; engineering task at known level of difficulty. / 高度可行：所有資料集、解碼器與流程工具包皆開源，為已知難度之工程任務。 |

**Composite / 綜合分:** 4 × 0.40 + 3 × 0.30 + 5 × 0.30 = 1.60 + 0.90 + 1.50 = **4.00**

---

## Priority Ranking / 優先排名

| Rank / 排名 | Gap ID | Title / 標題 | Type / 類型 | Severity / 嚴重性 | Novelty / 新穎性 | Feasibility / 可行性 | **Composite / 綜合分** |
|------------|--------|-------------|-----------|-----------------|----------------|--------------------|-----------------------|
| 1 | GAP_001 | No LLM-agent framework targets EEG preprocessing pipeline design / 尚無 LLM 代理框架針對 EEG 前處理流程設計 | Integration + Methodological / 整合 + 方法學 | 5 | 5 | 4 | **4.70** |
| 2 | GAP_002 | Conditional / hierarchical CASH for EEG preprocessing is empirically unexplored / EEG 前處理之條件式／階層式 CASH 尚未實證 | Methodological + Measurement / 方法學 + 衡量 | 4 | 4 | 4 | **4.00** |
| 3 | GAP_003 | No shared benchmark evaluates preprocessing via downstream BCI decoder accuracy / 尚無以下游 BCI 解碼器準確率評估前處理之共享基準 | Measurement + Integration / 衡量 + 整合 | 4 | 3 | 5 | **4.00** |

Tie-break note: GAP_002 and GAP_003 both score 4.00; GAP_002 ranks higher because severity (a more impactful research investment) takes precedence per the tie-break rule.

並列說明：GAP_002 與 GAP_003 皆為 4.00；依「嚴重性較高者優先」之並列規則，GAP_002 排名較前。

---

## Gap Landscape Summary / 缺口全景

### Coverage Strength / 覆蓋強項

Within each of the three contributing fields, the collection shows strong coverage. Expert EEG preprocessing has both a canonical pipeline family (PREP, HAPPE, FASTER, ADJUST, ASR, SOUND) and the recent critical reviews (Delorme2023, KyriakiEtAl2024, PupEtAl2024, NisoEtAl2022) that interrogate its assumptions. Classical AutoML has an authoritative modern treatment (BischlEtAl2023), a reference implementation (FeurerEtAl2020), and a field survey (BaratchiEtAl2024). LLM-agent reasoning has mature primitives (CoT, ReAct, Reflexion, Self-Refine, AutoGen) and two critical evaluations of self-correction reliability (QuocEtAl2024, TieEtAl2025). Agentic AutoML has produced multiple competing architectures (SELA, AIDE, AutoML-Agent, MLZero, ArchPilot, KompeteAI, DS-Agent) evaluated on shared benchmarks (MLE-bench, MLAgentBench). The field is ready for the integration the gaps above describe — the component parts are unusually complete.

三個貢獻領域各自的覆蓋度強。專家 EEG 前處理兼有標準流程家族（PREP、HAPPE、FASTER、ADJUST、ASR、SOUND）與近期對其假設的批判性綜述（Delorme2023、KyriakiEtAl2024、PupEtAl2024、NisoEtAl2022）。古典 AutoML 有權威現代整理（BischlEtAl2023）、參考實作（FeurerEtAl2020）、與領域綜述（BaratchiEtAl2024）。LLM 代理推理有成熟基元（CoT、ReAct、Reflexion、Self-Refine、AutoGen）與兩篇關於自我修正可靠性之批判性評估（QuocEtAl2024、TieEtAl2025）。Agentic AutoML 已產出多種競逐架構（SELA、AIDE、AutoML-Agent、MLZero、ArchPilot、KompeteAI、DS-Agent）並在共享基準（MLE-bench、MLAgentBench）上評估。領域已準備好進行上述缺口所描述之整合——零組件異常完整。

### Methodology Distribution / 方法學分布

The knowledge graph colour distribution (Orange = Computational = 27 papers; Cyan = Engineering = 14; Purple = Theoretical = 13; Yellow = Review = 12) shows the collection is dominated by computational ML/architecture papers and is relatively weak on **experimental studies** — there is essentially no "red / experimental" category because no paper in this collection runs a controlled human experiment that varies preprocessing and measures decoder performance end-to-end. This directly supports GAP_003 (the measurement gap): the methodological absence of experimental / empirical preprocessing-sensitivity studies is visible in the colour distribution itself. Engineering and theoretical papers are well-represented but produce frameworks rather than empirical answers to Theme 1's preprocessing debate.

知識圖之顏色分布（橘＝計算＝27 篇、青＝工程＝14 篇、紫＝理論＝13 篇、黃＝綜述＝12 篇）顯示本集合由計算性 ML／架構論文主導，在**實驗性研究**上相對薄弱——本質上無「紅／實驗」類別，因無論文進行端到端變動前處理並量測解碼器表現之受控人體實驗。此直接支持 GAP_003（衡量缺口）：實驗／實證前處理敏感度研究的方法學缺席，在顏色分布本身已可見。工程與理論論文雖多，但產出框架而非主題 1 前處理爭議之實證答案。

### Cross-Gap Patterns / 跨缺口模式

The three gaps share a common underlying pattern: the field has produced **tools** (pipelines, optimisers, agents, decoders) faster than it has produced **comparative evidence** about which tool configurations actually work for which datasets. GAP_001 is "no agentic tool for EEG yet"; GAP_002 is "classical optimiser not tested on the EEG tool-choice space"; GAP_003 is "no shared evaluation for preprocessing tools through the lens of downstream decoder tools." A single coherent research programme — empirical characterisation of the EEG-preprocessing × decoder evaluation surface, followed by an agentic system that navigates it — addresses all three simultaneously. This is precisely the research programme EEG-AutoPrep represents, and it suggests that if the user locks GAP_001 at Checkpoint 3, GAP_002 and GAP_003 become natural sub-contributions of the same work rather than separate projects.

三缺口共享一個底層模式：領域產出**工具**（流程、最佳化器、代理、解碼器）的速度快於產出**比較證據**（哪種工具配置在哪個資料集上真正有效）。GAP_001 為「尚無 EEG 之 agentic 工具」、GAP_002 為「古典最佳化器未在 EEG 工具選擇空間上測試」、GAP_003 為「無共享評估以下游解碼器工具之鏡頭檢視前處理工具」。**單一連貫研究計畫——實證刻畫 EEG 前處理 × 解碼器之評估曲面，並以 agentic 系統在其上導航——可同時處理三者**。此即 EEG-AutoPrep 所代表之研究計畫，且意味若於 Checkpoint 3 鎖定 GAP_001，GAP_002 與 GAP_003 自然成為同一工作的子貢獻，而非另外獨立計畫。

---

> **Checkpoint 3: 戰場選擇與價值裁定**
>
> Review the three gaps above. GAP_001 (LLM-agent for EEG preprocessing) is the most severe and most novel — it is the direct premise of the EEG-AutoPrep paper. GAP_002 (conditional-CASH characterisation) and GAP_003 (decoder-grounded preprocessing benchmark) can be executed as standalone projects or folded in as sub-contributions of GAP_001. Select which gap(s) to pursue based on your lab's capabilities, budget, ethics timeline, and equipment access.
>
> 請審核上述三個缺口。GAP_001（EEG 前處理之 LLM 代理）最嚴重且最新穎，為 EEG-AutoPrep 論文之直接前提；GAP_002（條件式 CASH 刻畫）與 GAP_003（以解碼器為錨的前處理基準）可作為獨立計畫，或作為 GAP_001 之子貢獻整合執行。請依貴實驗室的能力、預算、倫理審查時程與設備存取，選擇要鎖定的缺口。
>
> To proceed, specify: "Lock GAP_{N}, drop GAP_{N}" — then I'll generate a hypothesis from the selected gap.
>
> 請指示：「鎖定 GAP_{N}，放棄 GAP_{N}」——然後我將根據選定缺口生成假說。

---

Files / 檔案: `step7_gap_analysis.md`
Next step / 下一步: `/research-hypothesis`
