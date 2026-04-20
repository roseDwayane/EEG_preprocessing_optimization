---
session_id: "20260419"
topic: "EEG-AutoPrep: A Multi-Agent LLM Framework for Automated EEG Preprocessing Pipeline Design via Conditional CASH Optimization"
date: "2026-04-19"
---

# Search Queries / 搜尋策略

> **Topic / 研究主題**: EEG-AutoPrep — A Multi-Agent LLM Framework for Automated EEG Preprocessing Pipeline Design via Conditional CASH Optimization — Integrating Data Inspection, Pipeline Architecting, and Reflective Critique for BCI Decoding
> **Generated / 產生日期**: 2026-04-19

## PICO Framework

| Component | English | 繁體中文 |
|-----------|---------|---------|
| **P** Population | EEG datasets for BCI decoding tasks (motor imagery, P300, SSVEP, ERP, emotion recognition); heterogeneous recording conditions across subjects, sessions, and hardware | 用於 BCI（腦機介面）解碼任務的 EEG 資料集（動作想像、P300、SSVEP、ERP、情緒辨識），涵蓋不同受試者、場次、硬體的異質錄製條件 |
| **I** Intervention | Multi-agent LLM framework (EEG-AutoPrep) — (1) Data Inspection agent, (2) Pipeline Architect agent, (3) Reflective Critique agent — formulated as a Conditional CASH (Combined Algorithm Selection and Hyperparameter optimization) problem | 多代理 LLM 框架 EEG-AutoPrep — 由 (1) 資料檢視代理、(2) 流程架構代理、(3) 反思批判代理組成，並以條件式 CASH（演算法選擇與超參數聯合最佳化）問題形式建構 |
| **C** Comparison | Fixed/expert-designed preprocessing pipelines (PREP, HAPPE, Autoreject); classical AutoML systems (Auto-sklearn, TPOT, Hyperopt) without LLM reasoning; single-agent LLM code generators; random/grid search | 固定或專家設計的前處理流程（PREP、HAPPE、Autoreject）；未導入 LLM 推理的古典 AutoML 系統（Auto-sklearn、TPOT、Hyperopt）；單代理 LLM 程式生成器；隨機/網格搜尋 |
| **O** Outcome | BCI decoding accuracy/kappa, SNR, artifact removal quality, pipeline search efficiency (wall-clock, API calls), cross-dataset/subject generalization, reproducibility and interpretability | BCI 解碼準確率/kappa、訊噪比、偽影移除品質、流程搜尋效率（時耗與 API 呼叫數）、跨資料集/受試者泛化能力、可重現性與可解釋性 |
| Setting | Offline BCI benchmarks and public EEG corpora (BCI Competition IV, PhysioNet, TUH EEG, Lee2019); LLM-driven AutoML research context | 離線 BCI 基準與公開 EEG 語料（BCI Competition IV、PhysioNet、TUH EEG、Lee2019），以及 LLM 驅動的 AutoML 研究脈絡 |
| Timeframe | 2020–2026 (emphasis on 2023–2026 for LLM-agent literature) | 2020–2026（LLM 代理文獻著重 2023–2026） |

## Queries

### Q1: Core Terms + Population
**Query:**
```
(EEG OR electroencephalography) AND ("automated preprocessing" OR "automatic pipeline" OR "pipeline optimization") AND (BCI OR "brain-computer interface" OR "brain computer interface")
```
**Rationale / 策略說明:** Direct hit on the primary topic — finds work on automated EEG preprocessing pipelines specifically in BCI settings. / 直接命中核心主題，鎖定 BCI 脈絡下的自動化 EEG 前處理流程研究。

---

### Q2: Synonyms + Alternative Terminology (AutoML / CASH)
**Query:**
```
("AutoML" OR "automated machine learning" OR "CASH" OR "combined algorithm selection and hyperparameter") AND (EEG OR "biomedical signal" OR "time-series") AND (preprocessing OR "artifact removal" OR "artifact rejection" OR ICA)
```
**Rationale / 策略說明:** Catches papers using AutoML / CASH terminology — many authors frame EEG preprocessing as a hyperparameter-optimization problem without using the exact phrase "preprocessing pipeline". / 擷取使用 AutoML、CASH 等替代術語的文獻；許多作者將 EEG 前處理視為超參數最佳化問題，不一定使用「前處理流程」這個詞。

---

### Q3: Mechanism + Theoretical Basis (Multi-Agent LLM Reasoning)
**Query:**
```
("large language model" OR LLM OR "LLM agent" OR "multi-agent") AND ("code generation" OR "pipeline synthesis" OR "self-refine" OR "reflection" OR "tool use") AND ("scientific workflow" OR "data science" OR "machine learning pipeline")
```
**Rationale / 策略說明:** Finds the mechanistic basis — multi-agent LLM reasoning, reflection/self-critique, and tool-augmented code generation that the proposed framework builds on. / 找出方法論基礎：多代理 LLM 推理、反思式自我批判、工具增強程式碼生成等 EEG-AutoPrep 賴以建構的核心機制。

---

### Q4: Methodology + Study Design (BCI Decoding Benchmarks)
**Query:**
```
(EEG OR MEG) AND ("deep learning" OR "convolutional neural network" OR "EEGNet" OR "transformer") AND ("motor imagery" OR "P300" OR "SSVEP" OR "emotion recognition") AND (benchmark OR "cross-subject" OR "cross-session" OR generalization)
```
**Rationale / 策略說明:** Targets rigorous BCI decoding benchmarks — essential for evaluating whether automated preprocessing actually improves downstream accuracy under realistic (cross-subject/session) conditions. / 鎖定嚴謹的 BCI 解碼基準研究，用於在真實（跨受試者/場次）條件下驗證自動化前處理是否真能提升下游解碼準確度。

---

### Q5: Cross-Disciplinary + Adjacent Fields (Agentic AutoML beyond EEG)
**Query:**
```
("LLM agent" OR "autonomous agent" OR "agentic AI") AND ("AutoML" OR "data-centric" OR "data cleaning" OR "data preparation") AND ("pipeline" OR "workflow" OR "code") AND (benchmark OR evaluation)
```
**Rationale / 策略說明:** Broadens to adjacent fields — LLM-agent-based AutoML for tabular / vision / generic ML workflows provides transferable agent architectures (planner–critic, ReAct, Reflexion, MLE-bench) that EEG-AutoPrep can borrow from. / 擴展至相鄰領域：表格、視覺與通用 ML 工作流中的 LLM agent AutoML，其 planner–critic、ReAct、Reflexion、MLE-bench 等架構可遷移至 EEG-AutoPrep。

---

## Checkpoint 1 · 初始定向核准

> **Please review the PICO framework and search queries above before we launch the search.**
> **請在啟動搜尋前，檢視上方的 PICO 框架與搜尋策略。**

Questions to consider / 請考慮下列問題：

1. **PICO accuracy / PICO 正確性**
   - Is the Population scoped correctly? Should we include resting-state / clinical EEG (e.g., seizure, sleep) or stay BCI-only?
   - Population 是否合理？是否要納入靜息態 / 臨床 EEG（如癲癇、睡眠）還是只聚焦 BCI？
2. **Missing synonyms / 遺漏的同義詞**
   - Should we add terms like `MOABB`, `Braindecode`, `MNE-Python`, `ASR` (Artifact Subspace Reconstruction), `ICLabel`, `ReAct`, `Reflexion`, `AutoGen`, `MetaGPT`, `AutoSklearn 2.0`?
   - 是否補入 MOABB、Braindecode、MNE-Python、ASR、ICLabel、ReAct、Reflexion、AutoGen、MetaGPT、AutoSklearn 2.0 等關鍵字？
3. **Off-target dimensions / 偏離維度**
   - Is any query pulling in too much clinical noise (e.g., Alzheimer diagnosis)? Should Q4 drop MEG to stay EEG-pure?
   - 是否有查詢會拉入過多臨床雜訊（如阿茲海默症診斷）？Q4 是否要去掉 MEG 以保持純 EEG？
4. **CASH framing / CASH 表述**
   - "Conditional CASH" is central to the title — should we add a dedicated query targeting conditional / hierarchical hyperparameter search spaces (e.g., ConfigSpace, SMAC, BOHB)?
   - 「條件式 CASH」是標題核心——是否要新增一條針對條件式/階層式超參數搜尋空間（ConfigSpace、SMAC、BOHB）的查詢？

When ready, reply with **"approved" / "通過"** (optionally with any edits) and I will proceed to **Step 2: `research-search`**.
準備就緒後請回覆 **「approved」/「通過」**（可附上修改建議），我將進入 **Step 2：`research-search`** 進行多資料庫文獻搜尋。
