---
citation_key: "KulibabaEtAl2025"
title: "KompeteAI: Accelerated Autonomous Multi-Agent System for End-to-End Pipeline Generation for Machine Learning Problems"
authors: "Stepan Kulibaba; Artem Dzhalilov; Roman Pakhomov; Oleg Svidchenko; Alexander Gasnikov; Aleksei Shpilman"
year: 2025
doi: ""
arxiv_id: "2508.10177"
journal: "arXiv (cs.AI)"
source: "arXiv (2508.10177) [PDF via user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 5.0
cluster: "llm_agentic_automl"
pdf_file: "full_pdf/Kulibaba2025.pdf"
---

# KompeteAI: Accelerated Autonomous Multi-Agent System for End-to-End Pipeline Generation for Machine Learning Problems

**Authors**: Stepan Kulibaba, Artem Dzhalilov, Roman Pakhomov, Oleg Svidchenko, Alexander Gasnikov, Aleksei Shpilman
**Year**: 2025
**Journal/Venue**: arXiv (cs.AI)
**arXiv**: [2508.10177](https://arxiv.org/abs/2508.10177)

> **Screening**: Tier 1 · composite 5.0 · cluster `llm_agentic_automl` · KompeteAI — multi-agent pipeline generator, direct peer.

---

## Full Text (extracted from PDF)

KOMPETE AI: ACCELERATED AUTONOMOUS M ULTI -
                                         AGENT S YSTEM FOR E ND - TO -E ND P IPELINE G ENER -
                                         ATION FOR M ACHINE L EARNING P ROBLEMS

                                          Stepan Kulibaba∗                                         Artem Dzhalilov∗
                                          Research Center of the Artificial Intelligence           Research Center of the Artificial Intelligence
                                          Institute, Innopolis University, Innopolis, Russia       Institute, Innopolis University, Innopolis, Russia
                                          kulibabast@gmail.com                                     artem.dzhalilov@gmail.com,

                                          Roman Pakhomov                                               Oleg Svidchenko

arXiv:2508.10177v2 [cs.AI] 29 Sep 2025
                                          Research Center of the Artificial Intelligence               Sberbank of Russia, AI4S Center, Russia
                                          Institute, Innopolis University, Innopolis, Russia           asvidchenko@sbebrank.ru
                                          r2087007@gmail.com

                                          Alexander Gasnikov                                              Aleksei Shpilman
                                          Innopolis University, MIPT & Steklov Institute, Russia          Sberbank of Russia, AI4S Center, Russia
                                          gasnikov@yandex.ru                                              eanamuravleva@sbebrank.ru

                                                                                        A BSTRACT

                                                      Recent Large Language Model (LLM)-based AutoML systems demonstrate im-
                                                      pressive capabilities but face significant limitations such as constrained explo-
                                                      ration strategies and a severe execution bottleneck. Exploration is hindered by
                                                      one-shot methods lacking diversity and Monte Carlo Tree Search (MCTS) ap-
                                                      proaches that fail to recombine strong partial solutions. The execution bottle-
                                                      neck arises from lengthy code validation cycles that stifle iterative refinement. To
                                                      overcome these challenges, we introduce KompeteAI, a novel AutoML frame-
                                                      work with dynamic solution space exploration. Unlike previous MCTS methods
                                                      that treat ideas in isolation, KompeteAI introduces a merging stage that composes
                                                      top candidates. We further expand the hypothesis space by integrating Retrieval-
                                                      Augmented Generation (RAG), sourcing ideas from Kaggle notebooks and arXiv
                                                      papers to incorporate real-world strategies. KompeteAI also addresses the exe-
                                                      cution bottleneck via a predictive scoring model and an accelerated debugging
                                                      method, assessing solution potential using early-stage metrics to avoid costly full-
                                                      code execution. This approach accelerates pipeline evaluation 6.9 times. Kom-
                                                      peteAI outperforms leading methods (e.g., RD-agent, AIDE, and ML-Master) by
                                                      an average of 3% on the primary AutoML benchmark, MLE-Bench. Additionally,
                                                      we propose Kompete-bench to address limitations in MLE-Bench, where Kom-
                                                      peteAI also achieves state-of-the-art results.


## 1       I NTRODUCTION


                                         Recent research has shifted towards the use of Large Language Models (LLM) as the core reasoning
                                         engine for AutoML frameworks, enabling the autonomous generation and testing of end-to-end
                                         pipelines that adapt to specific tasks (Li et al. (2024); Jiang et al. (2025); Chi et al. (2024); Liu et al.
                                         (2025); Trirat et al. (2024); Grosnit et al. (2024); Yang et al. (2025); Nam et al. (2025)). However,
                                         these approaches have critical limitations. Initial ”one-shot” generation can yield diverse ideas but
                                         lacks iterative refinement, so a single flawed component - like suboptimal feature engineering —
                                         can undermine the entire pipeline without a way to correct it.

                                             ∗
                                                 These authors contributed equally.

                                                                                               1

---

More adaptive frameworks based on Monte Carlo Tree Search (MCTS) address this by exploring a
tree of potential solutions but often use constrained exploration and struggle to recombine promising
ideas from different branches. Even recent frameworks that combine exploratory search with LLM-
based reasoning Liu et al. (2025), despite achieving state-of-the-art results on MLE-Bench Chan
et al. (2024), are limited by architectural constraints. They may not systematically preserve or
merge valuable insights from distant high-performing branches during the exploration process. As
a result, valuable solution components can be prematurely discarded.
Even perfect internal recombination only reshuffles known ideas. Retrieval-Augmented Generation
(RAG) overcomes this by injecting external, domain-specific knowledge, enabling exploration be-
yond the pretrained hypothesis space. Yet current systems rarely exploit this potential: most apply
RAG only in the early stages Trirat et al. (2024); Yang et al. (2025), causing retrieval to fail at
providing fresh knowledge and leading to knowledge decay across the pipeline.
All frameworks also face a severe execution bottleneck. Validating a single solution requires full
code execution, often taking hours. Debugging worsens this: late errors force complete retraining,
slowing feedback and discouraging major changes. This creates a serious scalability challenge.
In this work, we introduce KompeteAI, an autonomous multi-agent framework for structured, mul-
tistage pipeline generation. The key innovations compared to prior approaches are presented in
Table 1. To efficiently explore and exploit the search space, we employ two core operators. Adding,
which dynamically generates novel stage-specific ideas by querying external knowledge sources
via an adaptive RAG module, and merging, which intelligently combines the most successful so-
lutions. We address execution bottlenecks through a predictive scoring model that prunes weak
solutions early, alongside an accelerated debugging paradigm using simplified code and smaller
data samples, dramatically shortening the feedback loop. These innovations accelerate the average
test-time performance by a factor of 6.9.
Our experiments show that KompeteAI sets the new state-of-the-art on MLE-Bench, outperforming
prior methods by an average of 3%.
Finally, the only publicly available competitive benchmark MLE-Bench suffers from two key limi-
tations. It is excessively large, constructs its test sets by partitioning the original training data, and
then compares the resulting scores to the private leaderboard positions that cause evaluation bias. To
address these issues, we introduce a new benchmark — Kompete-bench.
Our primary contributions:

       • Stage-Decomposed Multi-Agent Architecture: A state-of-the-art framework that parti-
         tions the ML workflow into discrete stages, enabling agents to specialize in focused tasks,
         dynamically integrate external knowledge sources to enhance exploration diversity, and
         systematically recombine optimal partial solutions through novel adding and merging op-
         erators.
       • An Accelerated Evaluation and Debugging Paradigm: A two-part solution to the exe-
         cution bottleneck, combining a predictive scoring model and a rapid debugging framework
         to drastically reduce validation time.
       • A New Benchmark: Kompete-bench — A curated benchmark of recent real-world prob-
         lems designed to more rigorously evaluate a model’s genuine problem-solving ability, min-
         imizing the influence of memorization or prior exposure.


## 2    R ELATED W ORK


Classic AutoML. Classic AutoML frameworks - TPOT, AutoGluon, AutoKeras, LightAutoML, and
others Olson & Moore (2016); Erickson et al. (2020); Jin et al. (2019); Vakhrushev et al. (2021);
Feurer et al. (2022); LeDell & Poirier (2020); Thornton et al. (2013) — automate data preprocess-
ing, model selection, and hyperparameter tuning via heuristic search, ensembling, and Bayesian
optimization. Despite their effectiveness, these systems operate within static search spaces, require
manual data preparation and adaptation for each new task, and lack the dynamic coordination and
continual learning capabilities inherent to multi-agent AutoML architectures.

                                                    2

---

LLM-based AutoML. LLM-based AutoML systems have progressed rapidly, offering increasingly
autonomous capabilities through dynamic coordination and iterative planning (AutoKaggle Li et al.
(2024), SELA Chi et al. (2024), AIDE Jiang et al. (2025), AutoML-Agent Trirat et al. (2024), RD-
agentYang et al. (2025), ML-Master Liu et al. (2025), MLE-STAR Nam et al. (2025)). To analyze
and compare these systems meaningfully, we focus on four key aspects. The results are presented
in Table 1. Notably, RD-Agent’s merging relies on uncontrolled LLM-driven recombination, often
producing incoherent or suboptimal integrations, while MLE-STAR’s single, terminal merging step
simply consolidates ideas without meaningfully improving solution exploration.

                    Exploration                      RAG            Debuging       Merging
 SELA               MCTS (UCT) w/o context           ✗              ✗              ✗
 AIDE               MCTS (UCT) w/o context           ✗              Incremental    ✗
 AutoML-Agent       Retrieval-augmented planning     R&D-phase      Incremental    ✗
 R&D-Agent          Multi-trace exploration          R&D-phase      Incremental    Recombination
 ML-Master          MCTS (UCT) with context          ✗              Incremental    ✗
 MLE-STAR           Incremental exploration          ✗              Single-stage   Final model ensembling
 KompeteAI          Multi-stage expansion            Dynamic        Multistage     Controlled merger

                        Table 1: Comparison of LLM-based AutoML systems.

Scoring Model. Our approach of performance scoring is inspired by similar performance prediction
methods developed in Neural Architecture Search Elsken et al. (2019). In NAS, a common approach
is to use weight-sharing supernets, where multiple architectures are jointly trained by sharing pa-
rameters with a large model, and performance is estimated by evaluating sampled architectures on
a validation set Jawahar et al. (2023a). This method, however, faces challenges such as weight co-
adaptation Bender et al. (2018), capacity bottlenecks Jawahar et al. (2023b), and gradient conflicts
Gong & Wang (2022). More recently Jawahar et al. (2023a), demonstrated that LLMs can serve as
effective performance predictors in NAS tasks, providing a promising alternative to traditional meth-
ods. In contrast to NAS, the AutoML setting typically involves a much broader and less constrained
search space, which motivates the exploration of LLM-based performance prediction beyond neural
architectures.
Benchmarks. Using Kaggle competitions to evaluate autonomous ML systems has become a mod-
ern approach in a number of recent benchmarks due to clear metrics, variety of tasks, and the ability
to compare with human solutions. One of the first benchmarks for systematically evaluating au-
tonomous ML agents in Kaggle competitions was MLAgentBench Huang et al. (2023), which fo-
cused on a small set of tasks with simple baselines, measuring agents’ ability to improve on them.
Later, DSBench Jing et al. (2024), expanded the scope but often relied on automated filtering, which
excluded many complex or non-standard competitions. The most recent effort, MLE-Bench Chan
et al. (2024) stands out for its scale and diversity, presenting a more challenging and realistic testbed
for multi-agent AutoML systems. However, MLE-Bench also faces notable limitations, including
its large size (3.3 TB) and the fact that it constructs its test sets by partitioning the original training
data and then compares the resulting scores to the private leaderboard positions that cause evaluation
bias.


## 3    KOMPETE AI


The pipeline of KompeteAI is demonstrated in Figure 1. It is designed to ensure robust, leak-free
data handling, efficient exploration of modeling ideas, and rapid iteration, all while maintaining high
code quality and logical consistency. This section outlines the key components and mechanisms that
underpin the operation of our system. It consists of three main stages: (3.1) Pipeline Setup, which
prepares the core components; (3.2) Tree Initialization, which generates an initial set of candidate
pipelines; and (3.3) Tree-Guided Exploration, the main stage involving tree operations such as node
adding and merging, supported by a Scoring Model to speed up pipeline evaluation.

                                                    3

---

                                  Pipeline setup                                                     Tree-Guided Exploration
                                                                           fail                      Adding                                        Merging
                overview.txt                                  train test

                                                                                                                          Back-propagation                       Back-propagation
                                                                                              Current State Analysis                               Memory

                train.csv         Reader       Metric agent   Validator           Baseliner                    PCA                           1 + 2→7

                                                                                                                                             3 + 2→8
                                                                                                               XGB

                test.csv
          ...
                                                                                                                                             4 + 5→9
 Data                                      0.58+0.86 =
                                               2       0.72            0.86
                                                      FE              MT                      Retrieval
                                                                                                                                              FE
                                                                                                                                                            FE
 Retrieval                         EDA
                                                                                     0.58
                                                                                    New
                                                                                                                                              FE

                                                                                                 FE            FE
                                                                                                                                              MT
                                                       0.69            0.69                                                                             MT
                                                      FE              MT                      MT MT            MT                             MT

            Brief
          summary                                                                                                      Passage number: N                N+1
                                      Tree initialization

## Conclusions

                                                Backpropagation     Generating-ideas
                                    Score
Exploration knowledge
                                                                                              Adding-ideas                                   Merging-ideas

                                  Figure 1: The KompeteAI AutoML pipeline.


## 3.1     P IPELINE S ETUP


This phase sets up the core components required for the next stages. The dataset is ingested by The
Reader Agent, which analyzes its structure, produces a detailed task specification, and initializes
the data for the RAG based on this description. The Metric Agent constructs unit tests to support
submission validation and defines the evaluation metric function. The Validator Agent partitions the
data according to the task specification and applies appropriate pre-processing methods to ensure a
valid and reliable evaluation protocol. The Baseliner Agent generates an initial solution, establishing
a lower-bound reference for expected performance. Based on the baseline score, it also assesses the
quality of the data split and, if necessary, can trigger The Validator Agent to re-partition the data
using an alternative strategy.


## 3.2     T REE I NITIALIZATION


The primary objective of the tree initialization stage is to generate an initial set of candidate
pipelines, providing a diverse foundation from which further exploration can proceed. This stage
seeds the search space with promising ideas and establishes the initial structure for subsequent opti-
mization.


## 3.2.1    N ODE R EPRESENTATION


In our framework, each node encodes a code segment, and each tree level maps to a pipeline compo-
nent: Exploratory Data Analysis (EDA), Feature Engineering (FE), or Model Training (MT). Con-
nections between nodes define candidate pipelines. The root EDA node aggregates insights from
data exploration — visualizations, distributions, and summary statistics — and can be dynamically
enriched as the search progresses. In contrast, FE and MT nodes represent concrete instantiations of
their phases, with edges marking their inclusion in the same solution. Each node may have multiple
children but only one parent.


## 3.2.2    T HE I DEATION P ROCESS


This section focuses on the generation process for a single node within the pipeline, emphasizing lo-
calized decision-making rather than full-path construction. The procedure is structured as a modular
interaction among four specialized agents. The Insighter Agent initiates the process by proposing
candidate ideas. These are then evaluated by the Checker Agent for consistency and compatibility
with the solution context. Once validated, the Coder Agent translates the idea into executable code.
The output is again verified by the Checker Agent, this time to ensure implementation correctness.
Finally, the Debugger Agent addresses potential runtime errors and integration issues, completing
the node’s initialization cycle.

                                                                           4

---

The Insighter Agent generates ideas for downstream components, guided by factors such as EDA
results and the current solution stage. To overcome LLM limitations in diversity and quality, it uses
two key mechanisms.

        • Tree Memory: The agent employs a memory module over the entire ideation tree, ana-
          lyzing previously generated nodes using diversity-driven strategies based on embedding
          cosine similarity — such as selecting nodes closest or farthest from the parent, or sam-
          pling randomly. A top-n subset is selected for inclusion in the context, and the memory is
          continuously updated as new nodes are added, enabling dynamic promotion of diversity.
        • Retrieval-Augmented Generation: The RAG mechanism retrieves strong ideas from Kag-
          gle (top-n similar tasks and winning solutions) and arXiv (top-m papers via task-specific
          queries), forming a candidate pool. It then normalizes texts, extracts key ideas, and selects
          k for context. The retrieval approach is adaptive, based on function calling that is triggered
          only when external knowledge is expected to contribute meaningfully, thereby minimizing
          computational overhead.

The Checker Agent is designed to validate the logical consistency of outputs produced by other
agents. It uses unit tests, including schema validation and script execution, to assess correctness.
The Coder Agent implements the input idea based on several parameters, including a description
of the input data, available computational resources, and the idea itself. It selects optimal hyperpa-
rameters and designs the architecture to ensure the code executes within the given time constraints
while remaining as efficient as possible.
The Debugger agent efficiently resolves issues with dependency installation, code generation, and
submission formatting using a nested loop that iteratively debugs code within a set limit. To re-
duce runtime overhead common in existing systems, it accelerates debugging by minimizing time-
sensitive parameters like training iterations, enabling fast error detection without full execution.
Once debugging succeeds, the original configuration is restored. The agent also logs detailed met-
rics — such as error types, retries, and outcomes — and skips debugging steps for recurring errors,
opting instead for direct code regeneration.


## 3.3     T REE -G UIDED E XPLORATION


Tree-Guided Exploration has three components: Adding, Merging, and Scoring Model. The Tree
Initialization stage builds the primary structure. Within the time budget, the system alternates be-
tween Adding — injecting new ideas into promising branches — and Merging, which combines
two strong ideas into a single solution. The scoring model works alongside these phases to acceler-
ate pipeline evaluation. After each Adding–Merging cycle, we backpropagate performance signals
from MT nodes (where evaluation scores are available) upward, updating each node’s average score
to improve their representativeness in the search tree. The average score of each node is calculated
as the mean of the scores of its children.


## 3.3.1    A DDING

The adding stage governs the structured expansion of the ideation tree Tt = (Vt , Et ) by proposing
new nodes at the Feature Engineering and Model Training levels. Before expansion, the agent ex-
amines the current tree state and may selectively trigger additional exploratory analysis via function
calling, choosing specific data inspections that are most informative for subsequent node generation.
The process is conditioned on a global context vector ct , representing the current pipeline state and
external knowledge in structured form.
We define ct = ϕEDA (Tt ) + ϕreader (Tt ) + ϕext (QueryExternal()), where each mapping
ϕ : X → C converts noisy inputs into structured semantics in the shared context space C. Here,
ϕEDA encodes statistical/structural signals from exploratory analysis, ϕreader extracts insights from
metadata and past solutions, and ϕext adds knowledge from external sources such as arXiv or Kag-
gle.
Based on the aggregated context ct , the agent performs a structured expansion of the ideation tree
in three successive steps. First, it samples a set of candidate FE nodes according to the context ct ,

                                                   5

---

where VFE denotes the space of available FE transformations. Then, for each sampled FE node
v FE , the agent generates a corresponding set of MT nodes within the MT configuration space VMT .
Finally, a subset of FE nodes from the current tree (including both existing and newly added ones)
is selected based on their scores, and for each selected node additional MT nodes are appended as
children.
The full procedure is detailed in Appendix 1.


## 3.3.2     M ERGING


The merging stage enables the agent to consolidate multiple promising solutions at the Feature
Engineering and Model Training levels, yielding stronger and more generalizable configurations.
The merging process unfolds as follows.


## 1. A set of FE node pairs (viFE , vjFE ) is sampled, excluding those present in the long-

                                                                                              FE
           term memory buffer Mlong . Each valid pair is merged into a new node vij              =
                      FE FE
           MergeFE(vi , vj ) which recombines structural and statistical traits of its parents.
                                     FE

## 2. For each merged node vij     , a set of child MT nodes is generated from a conditional dis-

           tribution. Then, for each parent FE node viFE and vjFE , the agent selects additional MT
           nodes from their respective subtrees. These are sampled stochastically with probabilities
                                           (i)
           proportional to their scores: uk ∼ SampleTop(viFE ) The final child set of vij
                                                                                        FE
                                                                                            combines
           the freshly generated MT nodes and the resampled top performers from its parents.
                                   merge

## 3. Additionally, a subset VFE    ⊆ VtFE is selected, and within each selected FE node, MT

                                         MT
           child pairs are merged using uij = MergeMT(ui , uj ) to form stronger model configura-
           tions.
           To avoid redundant or destructive merges, the agent employs dual memory buffers. The
           short-term memory Mshort temporarily stores failed merge attempts, while the long-term
           memory Mlong permanently excludes repeatedly failing node pairs. Specifically, a pair that
           fails to produce a beneficial merge θfail times is promoted from Mshort to Mlong , ensuring
           efficient resource allocation and adaptive learning.

Merging procedure detailed in Appendix 2.


## 3.3.3     S CORING M ODEL


The scoring model is a crucial component applied at the model training nodes of our pipeline gen-
eration tree. Its primary purpose is to accelerate the overall pipeline evaluation process, thereby
enabling the exploration of a greater number and diversity of ideas within the solution space. By pro-
viding rapid performance estimates for candidate models, the scoring model allows us to prioritize
the most promising approaches without the need for full-scale training, which can be prohibitively
time-consuming for complex models.
The core principle behind the scoring model is to predict the final performance of a candidate model
based on how similar models have performed on the same dataset. To achieve this, we generate
detailed descriptions for several anchor ideas as well as for the candidate idea to be scored. This
step is essential, as even minor code differences — such as the number of training epochs — can lead
to significant variations in model performance. These descriptions are then inserted into a prompt to
LLM with the dataset description and current model training specification.
To construct effective anchor ideas for the scoring model, we first train several model architectures
on a single feature engineering idea to observe how different architectures behave on the dataset.
Subsequently, we select one model architecture and train it across all feature engineering nodes,
allowing us to assess the impact of each feature engineering strategy on the final model score. This
systematic approach to few-shot example selection ensures that the scoring model receives diverse
and informative context, further enhancing its predictive accuracy.

                                                   6

---


## 4     KOMPETE - BENCH


## 4.1   M OTIVATION


Despite growing interest in multi-agent AutoML, empirical evaluation remains limited by the lack
of accessible and reliable benchmarks. Currently, the only public option is MLE-Bench — a collec-
tion of 75 Kaggle competitions that offer a rich mix of real-world ML challenges, clear evaluation
metrics, and a competitive setup that closely mirrors practical deployments.
While MLE-Bench is a significant step forward, it has two key limitations that hinder its practi-
cal utility and reproducibility. First, it is prohibitively large: even the ”Lite” version with just 22
competitions takes up 158 GB and requires substantial compute to process. Second, MLE-Bench
constructs test sets by partitioning the original training data and compares results to private leader-
board positions. As shown in table 3, this introduces significant evaluation bias, as it does not reflect
actual test set performance. We show that scores on MLE-Bench’s constructed test sets can diverge
significantly from real leaderboard rankings, leading to misleading conclusions and undermining its
reliability as a proxy for real-world outcomes.


## 4.2   M ETHODOLOGY


We propose a concise two-part benchmark for evaluating multi-agent AutoML systems, balanc-
ing historical, contemporary, and future-oriented challenges under standardized computational con-
straints.

       • Selection of Established Competitions. We curate 15 competitions from the ’lite’ MLE-
         Bench collection that still accept late submissions on Kaggle and whose individual dataset
         sizes do not exceed 1 GB. The aggregate volume of this subset is 5.3 GB, providing a stable
         foundation for baseline comparisons.
       • Incorporation of New Competitions. To better reflect the evolving landscape of Au-
         toML tasks, we include 11 additional competitions from the years 2024 and 2025. These
         datasets, totaling 4.9 GB, were selected primarily to ensure fair comparison with human
         performance. This is because, given the recency of these competitions, both human partic-
         ipants and current models have access to almost the same tools and libraries, minimizing
         discrepancies due to technological advancements.


## 5     E XPERIMENT


## 5.1   E XPERIMENT S ETUP


Baselines. To provide a comprehensive evaluation on MLE-Bench, we compared our system with
the top open-source methods on the leaderboard: AIDE, RD-agent, ML-Master, and MLE-STAR.
Due to the high cost of rerunning all baselines, we report their leaderboard metrics as provided by
MLE-Bench. For Kompete-Bench, all methods were tested with the same LLM backend — gemini-
2.5-flash Comanici et al. (2025), which also powers our system, except ML-Master, which was
run on deepseek-r1 Guo et al. (2025) due to architectural constraints. To ensure a fair comparison
between MLE-Bench and Kompete-Bench and eliminate potential bias from using different LLM
backends, we further evaluated AIDE and RD-Agent with o1-preview Jaech et al. (2024) — the
model on which most MLE-Bench submissions achieved their highest scores.
Environment. To evaluate our system on MLE-Bench, we set a 6-hour runtime limit using 12
vCPUs, 64 GB of RAM, and a single NVIDIA A100 GPU (40 GB). The same hardware setup
was used for all systems on Kompete-bench, where we applied a stricter 6-hour time limit. Each
configuration was executed three times, and results were averaged to reduce variance. To ensure
fairness and prevent systems from exploiting test-time information, we restrict RAG components in
each run from accessing any information about the competition solutions, including those released
after its completion.
Benchmarks. We evaluate KompeteAI on the Lite subset of MLE-Bench, a computationally fea-
sible proxy for the full benchmark. Although not identical, MLE-Bench reports high alignment in

                                                   7

---

system rankings between the Lite and full versions, making Lite a practical basis for comparison.
For medal-based evaluation against real Kaggle leaderboards, we include only Lite competitions
that still accept submissions. Additionally, we assess performance on our custom benchmark —
Kompete-bench, structured following the same principles described in our methodology section,
by separating the data into two categories: MLE-subset Lite and recent and a collection of newly
curated competitions.
Evaluation Metrics. On MLE-Bench, we adopt the official leaderboard metric — the percentage
of submissions that receive a medal — which aligns with standard Kaggle competition criteria. For
Kompete-bench, we additionally report the percent humans beaten metric, which measures the per-
centage of human participants outperformed by the agent on the corresponding Kaggle leaderboard.
This metric offers a more fine-grained and interpretable evaluation signal compared to medal thresh-
olds, allowing us to distinguish between systems that may not earn medals but differ meaningfully
in their relative competitiveness against human participants. To assess pipeline efficiency, we report
the number of complete pipeline passes, where a single pass corresponds to one adding and one
merging iteration performed by the AutoML system.


## 5.2    R ESULTS


Evaluation on MLE-Bench. We begin by evaluating our system on the widely adopted MLE-
Bench benchmark (Lite subset). As presented in Table 2, KompeteAI attains the highest overall
performance, outperforming existing state-of-the-art systems by an average margin of 3 percentage
points.

                         Name                           MLE-Bench medals %
                         AIDE (o1-preview)                    34.3 ± 2.4
                         RD-agent (o1-preview)               48.18 ± 2.49
                         ML-Master (deepseek-r1)              48.5 ± 1.5
                         MLE-STAR (gemini-2.5-flash)          43.9 ± 6.2
                         KompeteAI (gemini-2.5-flash)         51.5 ± 1.5

Table 2: Comparison of agents on MLE-Bench ’Lite’ subset. For AIDE, RD-agent, MLE-STAR
and ML-Master, we use results reported by MLE-Bench. KompeteAI was run 3 times with different
seeds; results are reported as mean ± SEM. Each run was given 6 hours.

Kaggle-Based Validation of Robustness. To validate robustness beyond proxy benchmarks, we
tested all agents on the Lite subset using official Kaggle submissions (Table 3). The analysis reveals
a substantial gap between MLE-Bench evaluations and actual leaderboard outcomes. In particular,
all comparable systems exhibit inflated medal rates on MLE-Bench compared to their real Kag-
gle performance. This discrepancy highlights the limitations of relying solely on MLE-Bench for
comparison, especially in competitive human-level settings.

      Name                          MLE-Bench LB, %     Real LB, %     LBs medal intersection, %
      AIDE (o1-preview)                    20                7                     0
      RD-agent (o1-preview)                27                13                    7
      AIDE (gemini-2.5-flash)              13                7                     0
      RD-agent (gemini-2.5-flash)          13                 7                    0
      ML-Master (deepseek-r1)              27                13                    7
      MLE-Star (gemini-2.5-flash)          20                13                    7

Table 3: Medal rate gap between the MLE-Bench leaderboard and the leaderboard of a real Kaggle
competition. The ”LBs medal intersection” column indicates the percentage of competitions where
a medal was won on both the real LB and the MLE-Bench LB. For this experiment we ran each
system once and used the rules from Kaggle to determine the medal.

Evaluation on Kompete-Bench. To address these limitations, Kompete-Bench evaluates perfor-
mance using real Kaggle leaderboards, covering recent competitions with high prize pools and

                                                  8

---

                                47.6

  Percent humans beaten
                                       45.1

                                                     41.6 41.2

                                              38.5
                                                                 37.3
                                                                        35.0
                                                                               32.5

                                                                                              14.0
                                                                                                     11.6
                                                                                                                        10.7
                                                                                                            9.5
                                                                                                                  7.4          7.6
                                                                                                                                     6.9

                                                                                                                                           3.1

                                    MLE-bench (Lite) part                                             Contemporary part
 KompeteAI                       W\o RAG             ML-Master          W\o merging       W\o scoring m.          RD-agent

Figure 2: Comparison of our pipeline with AIDE, RD-agent and ML-Master on Contemporary and
MLE-Bench parts of Kompete-bench. All systems use gemini-2.5-flash as the underlying LLM,
except for ML-Master, which uses deepseek-r1. Each was run 3 times with different seeds, results
are averaged, and each run was limited to 6 hours.

strong engagement. On this Contemporary subset, traditional medal-based evaluation fails, as all
agents achieve zero medal rates. We therefore propose a finer-grained metric: percent humans
beaten. As shown in Figure 2, KompeteAI demonstrates state-of-the-art results, surpassing human
performance in 14% of cases — significantly ahead of all comparable systems. Nevertheless, the
agent remains far behind top leaderboard teams, reflecting how contemporary competitions demand
capabilities beyond local modeling — including large-scale feature engineering, synthetic data gen-
eration, and use of external datasets. Human participants leverage broader tools and resources,
underscoring the competitiveness of these challenges and the remaining headroom for automated
agents.
Impact of the Acceleration Methods. Finally, we assess the contribution of our acceleration frame-
work. Table 4 reports the number of iterations within a fixed budget. By integrating predictive
scoring and an accelerated debugging loop, our pipeline executes over 6.9× more iterations than a
baseline without accelerations, enabling stronger submissions under identical constraints. Moreover,
as shown in Figure 2, KompeteAI without accelerations exhibits a marked performance drop, under-
scoring its ability to refine solutions during test-time optimization. While we restrict acceleration
measurements to KompeteAI due to tight pipeline integration, the proposed paradigms are general
and may be adapted to other architectures with minimal conceptual changes.

                                                        System Configuration              Number of Iterations
                                                        w\o all accelerations                     1.8 ± 0.3
                                                        w\o scoring model                         4.1 ± 0.4
                                                        with all accelerations                   12.5 ± 4.1

Table 4: Impact of acceleration techniques on the number of completed iterations within a fixed time
budget. Mean ± 95% CI estimated via Student’s t-distribution.


## 5.3                       A BLATION S TUDY


As shown in Figure 2, all major components of KompeteAI are crucial, with their impact particularly
pronounced on the Contemporary subset.

                          • W\o RAG The removal of RAG causes a sharper relative decline on Contemporary tasks:
                            performance drops from 14% to 11.6%, compared to a more moderate reduction from
                            47.6% to 45.1% on MLE-Bench Lite. This indicates that in recent competitions, producing
                            strong solutions in isolation is far harder, and the ability to incorporate external ideas and
                            tools becomes disproportionately important.

                                                                                      9

---

      • W\o Merging The merging mechanism yields one of the largest absolute improvements.
        Without it, performance falls to 9.5% on Contemporary and 38.5% on MLE-Bench Lite.
        While the agent can still generate diverse ideas, strong final submissions typically emerge
        only when partial yet promising solutions are consolidated.
      • W\o Scoring model Removal of the scoring model lowers results to 7.4% on Contempo-
        rary and 41.6% on MLE-Bench Lite. By prioritizing high-potential candidates, the scoring
        model enables broader exploration, allowing the agent to test significantly more hypotheses
        under limited compute.


## 6   C ONCLUSIONS

We introduced KompeteAI, a new multi-agent AutoML framework, and demonstrated its strong per-
formance on diverse and challenging tasks. Our contributions include a state-of-the-art architecture
with dynamic integration of external knowledge sources and novel tree-based operators for adding
and merging, combining LLM decision-making with algorithmic methods. We further propose an
Accelerated Evaluation and Debugging Paradigm to address execution bottlenecks, applicable to
general LLM-based AutoML architectures. Finally, we show that the current benchmark suffers
from significant bias and introduce Kompete-Bench to overcome this limitation.

ACKNOWLEDGMENTS .

The research has been supported by the Ministry of Economic Development of the Russian Federa-
tion (agreement No. 139-10-2025-034 dd. 19.06.2025, IGK 000000C313925P4D0002).

R EFERENCES
Gabriel Bender, Pieter-Jan Kindermans, Barret Zoph, Vijay Vasudevan, and Quoc Le. Understand-
  ing and simplifying one-shot architecture search. In International conference on machine learn-
  ing, pp. 550–559. PMLR, 2018.
Jun Shern Chan, Neil Chowdhury, Oliver Jaffe, James Aung, Dane Sherburn, Evan Mays, Giulio
  Starace, Kevin Liu, Leon Maksin, Tejal Patwardhan, et al. Mle-bench: Evaluating machine learn-
  ing agents on machine learning engineering. arXiv preprint arXiv:2410.07095, 2024.
Yizhou Chi, Yizhang Lin, Sirui Hong, Duyi Pan, Yaying Fei, Guanghao Mei, Bangbang Liu, Tianqi
  Pang, Jacky Kwok, Ceyao Zhang, et al. Sela: Tree-search enhanced llm agents for automated
  machine learning. arXiv preprint arXiv:2410.17238, 2024.
Gheorghe Comanici, Eric Bieber, Mike Schaekermann, Ice Pasupat, Noveen Sachdeva, Inderjit
  Dhillon, Marcel Blistein, Ori Ram, Dan Zhang, Evan Rosen, et al. Gemini 2.5: Pushing the
  frontier with advanced reasoning, multimodality, long context, and next generation agentic capa-
  bilities. arXiv preprint arXiv:2507.06261, 2025.
Thomas Elsken, Jan Hendrik Metzen, and Frank Hutter. Neural architecture search: A survey.
  Journal of Machine Learning Research, 20(55):1–21, 2019.
Nick Erickson, Jonas Mueller, Alexander Shirkov, Hang Zhang, Pedro Larroy, Mu Li, and Alexan-
  der Smola. Autogluon-tabular: Robust and accurate automl for structured data. arXiv preprint
  arXiv:2003.06505, 2020.
Matthias Feurer, Katharina Eggensperger, Stefan Falkner, Marius Lindauer, and Frank Hutter. Auto-
 sklearn 2.0: Hands-free automl via meta-learning. Journal of Machine Learning Research, 23
 (261):1–61, 2022.
Chengyue Gong and Dilin Wang. Nasvit: Neural architecture search for efficient vision transformers
  with gradient conflict-aware supernet training. ICLR Proceedings 2022, 2022.
Antoine Grosnit, Alexandre Maraval, James Doran, Giuseppe Paolo, Albert Thomas, Refinath
  Shahul Hameed Nabeezath Beevi, Jonas Gonzalez, Khyati Khandelwal, Ignacio Iacobacci, Ab-
  delhakim Benechehab, et al. Large language models orchestrating structured reasoning achieve
  kaggle grandmaster level. arXiv preprint arXiv:2411.03562, 2024.

                                                10

---

Daya Guo, Dejian Yang, Haowei Zhang, Junxiao Song, Ruoyu Zhang, Runxin Xu, Qihao Zhu,
  Shirong Ma, Peiyi Wang, Xiao Bi, et al. Deepseek-r1: Incentivizing reasoning capability in llms
  via reinforcement learning. arXiv preprint arXiv:2501.12948, 2025.
Qian Huang, Jian Vora, Percy Liang, and Jure Leskovec. Mlagentbench: Evaluating language agents
  on machine learning experimentation. arXiv preprint arXiv:2310.03302, 2023.
Aaron Jaech, Adam Kalai, Adam Lerer, Adam Richardson, Ahmed El-Kishky, Aiden Low, Alec
  Helyar, Aleksander Madry, Alex Beutel, Alex Carney, et al. Openai o1 system card. arXiv
  preprint arXiv:2412.16720, 2024.
Ganesh Jawahar, Muhammad Abdul-Mageed, Laks VS Lakshmanan, and Dujian Ding. Llm perfor-
  mance predictors are good initializers for architecture search. arXiv preprint arXiv:2310.16712,
  2023a.
Ganesh Jawahar, Haichuan Yang, Yunyang Xiong, Zechun Liu, Dilin Wang, Fei Sun, Meng Li,
  Aasish Pappu, Barlas Oguz, Muhammad Abdul-Mageed, et al. Mixture-of-supernets: Improv-
  ing weight-sharing supernet training with architecture-routed mixture-of-experts. arXiv preprint
  arXiv:2306.04845, 2023b.
Zhengyao Jiang, Dominik Schmidt, Dhruv Srikanth, Dixing Xu, Ian Kaplan, Deniss Jacenko, and
  Yuxiang Wu. Aide: Ai-driven exploration in the space of code. arXiv preprint arXiv:2502.13138,
  2025.
Haifeng Jin, Qingquan Song, and Xia Hu. Auto-keras: An efficient neural architecture search sys-
  tem. In Proceedings of the 25th ACM SIGKDD international conference on knowledge discovery
  & data mining, pp. 1946–1956, 2019.
Liqiang Jing, Zhehui Huang, Xiaoyang Wang, Wenlin Yao, Wenhao Yu, Kaixin Ma, Hongming
  Zhang, Xinya Du, and Dong Yu. Dsbench: How far are data science agents from becoming data
  science experts? arXiv preprint arXiv:2409.07703, 2024.
Eric LeDell and Sean Poirier. H2o automl: Scalable automatic machine learning. In Proceed-
  ings of the 7th ICML Workshop on Automated Machine Learning, 2020. URL https://www.
  automl.org/wp-content/uploads/2020/07/AutoML_2020_paper_61.pdf.
Ziming Li, Qianbo Zang, David Ma, Jiawei Guo, Tuney Zheng, Minghao Liu, Xinyao Niu, Yue
  Wang, Jian Yang, Jiaheng Liu, et al. Autokaggle: A multi-agent framework for autonomous data
  science competitions. arXiv preprint arXiv:2410.20424, 2024.
Zexi Liu, Yuzhu Cai, Xinyu Zhu, Yujie Zheng, Runkun Chen, Ying Wen, Yanfeng Wang, Siheng
  Chen, et al. Ml-master: Towards ai-for-ai via integration of exploration and reasoning. arXiv
  preprint arXiv:2506.16499, 2025.
Jaehyun Nam, Jinsung Yoon, Jiefeng Chen, Jinwoo Shin, Sercan Ö Arık, and Tomas Pfister. Mle-
  star: Machine learning engineering agent via search and targeted refinement. arXiv preprint
  arXiv:2506.15692, 2025.
Randal S Olson and Jason H Moore. Tpot: A tree-based pipeline optimization tool for automating
  machine learning. In Workshop on automatic machine learning, pp. 66–74. PMLR, 2016.
Chris Thornton, Frank Hutter, Holger H Hoos, and Kevin Leyton-Brown. Auto-weka: Combined
  selection and hyperparameter optimization of classification algorithms. In Proceedings of the 19th
  ACM SIGKDD international conference on Knowledge discovery and data mining, pp. 847–855,
  2013.
Patara Trirat, Wonyong Jeong, and Sung Ju Hwang. Automl-agent: A multi-agent llm framework
  for full-pipeline automl. arXiv preprint arXiv:2410.02958, 2024.
Anton Vakhrushev, Alexander Ryzhkov, Maxim Savchenko, Dmitry Simakov, Rinchin Damdinov,
  and Alexander Tuzhilin. Lightautoml: Automl solution for a large financial services ecosystem.
  arXiv preprint arXiv:2109.01528, 2021.

                                                11

---

Xu Yang, Xiao Yang, Shikai Fang, Bowen Xian, Yuante Li, Jian Wang, Minrui Xu, Haoran Pan, Xin-
  peng Hong, Weiqing Liu, et al. R&d-agent: Automating data-driven ai solution building through
  llm-powered automated research, development, and evolution. arXiv preprint arXiv:2505.14738,
  2025.

A     F UTURE WORK
Our work opens several promising directions for future research.
First, while our acceleration paradigm significantly reduces computation time, it relies on a scor-
ing model whose accuracy may degrade over longer runs, potentially leading to cumulative errors.
Improving this component — e.g., through adaptive retraining or uncertainty-aware corrections —
could enhance long-term robustness.
Second, we see strong potential in deepening the integration of LLM-based reasoning with algo-
rithmic search. By embedding structured computation within a language-guided planning process,
agents can explore solution spaces more effectively. Extending this to coordinated multi-agent fine-
tuning — with shared representations and task-aware interaction — could further strengthen system-
level coherence and adaptability.
Finally, systems like KompeteAI may prove valuable beyond competitive AutoML settings. While
platforms like Kaggle offer practical, open-ended challenges, they only partially reflect the demands
of real-world scientific discovery. As autonomous agents begin contributing to hypothesis genera-
tion, experimental design, and even paper drafting, refining these tools for real research workflows
becomes an exciting and urgent frontier.

B     A LGORITHMS
B.1   A DDING

This subsection formalizes the adding stage, as defined in Algorithm 1. We define the ideation tree
at iteration t as Tt = (Vt , Et ), and the global context vector as ct ∈ C, where C denotes the space of
structured semantic representations.
The agent samples new Feature Engineering (FE) and Model Training (MT) nodes from conditional
distributions:
                            qFE : C → P(VFE ), qMT : VFE → P(VMT )
where VFE and VMT are the respective candidate spaces for FE and MT nodes, and P(·) denotes the
space of probability distributions over a discrete set.
We also define a scoring function a : VMT → R, and a softmax-based selection mechanism used to
stochastically expand the MT subtrees. The resulting tree Tt+1 is obtained by applying the additions
and structural updates defined by the algorithm.

B.2   M ERGING

This subsection defines the merging stage and its associated memory mechanism. Let
                                     Mshort , Mlong ⊆ P(VtFE )
denote short- and long-term memory buffers tracking merge success.

C     KOMPETE - BENCH
Full descriptions of the competitions in Kompete-bench, including the name, number of partici-
pants, metrics, and medal thresholds, are listed in Table 5. The benchmark comprises 26 Kaggle
competitions, totaling 10.2 GB in size, and is divided into two distinct parts. The first part includes
competitions from MLE-Bench that remain open for submissions on Kaggle and are each under
1 GB. These span from 2014 to 2017 and primarily feature straightforward tasks, where strong

                                                  12

---

Algorithm 1 Adding Stage at Iteration t
Input: Ideation tree Tt = (Vt , Et ); context vector ct
Parameters: N (number of FE nodes), M (number of MT nodes per parent)
Output: Updated tree Tt+1
 1: ct ← ct + ϕEDA (QueryEDA(Tt ))
 2: ct ← ct + ϕext (QueryExternal())
 3: {vjFE }N
           j=1 ∼ qFE (· | ct )
 4: for each vjFE do
 5:     {uMT   M               FE
          j,i }i=1 ∼ qMT (· | vj )
 6:   Assign scores {aj,i }M
                           i=1
 7: end for
 8: Tt ← Backpropagation(Tt )
 9: Transform scores:                         
                                                  aj,i ,     if higher is better
                                     sj,i =
                                                  −aj,i ,    otherwise
10: Compute probabilities:
                                              pj,i = Sof tmax(sj,i )
11:   Sample subset: S ∼ Sample({uMT
                                  j,i }, {pj,i })
12: for each u ∈ S do
13:   {wkMT }Mk=1 ∼ qMT (· | u)
14: end for
15: Tt+1 ← Backpropagation(Tt )
16: return Tt+1

                     0-99 Teams       100-249 Teams            250-999 Teams       1000+ Teams
           Bronze    Top 40%          Top 40%                  Top 100             Top 10%
           Silver    Top 20%          Top 20%                  Top 50              Top 5%
           Gold      Top 10%          Top 10                   Top 10 + 0.2%*      Top 10 + 0.2%*

Table 5: Thresholds for winning a medal in Kaggle competitions vary depending on the number of
teams participating in each competition. We implement the same thresholds as in MLE-bench. *the
threshold increases by 1 for every 500 additional teams. Source: Kaggle (2024).

leaderboard positions can be achieved without complex modeling or novel ideas — sometimes even
leveraging tools and libraries unavailable at the time of the original competition.
The second part consists of more recent competitions from 2024–2025, some of which are still ongo-
ing. Achieving a medal in these requires creative approaches or training a large number of models,
reflecting the increased difficulty and evolving standards of modern machine learning challenges.
The distribution of competition end dates is illustrated in Figure A3, clearly showing the temporal
separation between the two parts of the benchmark.
For all competitions, we report the percentage of participants outperformed (“percent users beaten”)
as the primary metric. This choice is motivated by the observation that current AutoML systems
are unable to achieve medal positions in the latest competitions, yet tracking progress on these
challenging tasks remains crucial. The ”percent users beaten” metric is computed using the actual
private Kaggle leaderboard, averaged over three independent runs. If a system fails to generate a
valid submission, a score of 0% is assigned for that run. For ongoing competitions, evaluation is
performed simultaneously on the public leaderboard.

                                                        13

---

Algorithm 2 Merging Stage at Iteration t
Input: Ideation tree Tt = (Vt , Et ); memories Mshort , Mlong
Parameters: N (number of FE merge candidates), M (MT children per merged FE), θfail (failure
threshold)
Output: Updated tree Tt+1 , updated memories
 1: {(viFE , vjFE )}N
                    i=1 ∼ qpair (· | Tt , Mlong )

 2: for each (viFE , vjFE ) do
        FE
 3:    vij ← MergeFE(viFE , vjFE )
 4:    {uMT    M               FE
         ij,k }k=1 ∼ qMT (· | vij )
 5:    Si , Sj ∼ SampleTop(viFE , vjFE )
 6:    Attach {uMT                   FE
                ij,k } ∪ Si ∪ Sj to vij
                       FE
 7:    ∆ij ← Evaluate(vij )
         PR                (r) 
 8:    if r=1 I IsFailure(∆ij ) ⩾ θfail then
 9:      (viFE , vjFE ) ∈ Mlong
10:   else
11:      if IsFailure(∆ij ) then
12:         (viFE , vjFE ) ∈ Mshort
13:      else
14:         (viFE , vjFE ) ∈ Mlong
15:      end if
16:   end if
17: end for
      merge
18: VFE       ∼ qFE (· | Tt )
                         merge
19: for each v FE ∈ VFE          do
               MT                         FE
20:    (uMT
         p , uq ) ∼ qpair (· | Children(v    ))
        MT                 MT    MT
21:    upq ← MergeMT(up , uq )
                       FE
22:    Attach uMT
               pq to v
23: end for

24: Tt+1 ← Backpropagation(Tt )
25: return Tt+1 , Mshort , Mlong

D     S ETUP DETAILS

We used the hyperparameter settings summarized in Table 8. For AIDE and the RD-agent, we
retained their default configurations as specified in the original implementations except for the time
limit. For KompeteAI, we empirically selected a set of hyperparameters that strike a balance between
the quality of component exploration and the computational time allocated to each. This tuning was
guided by the need to ensure efficient coverage of critical components while maintaining tractable
execution time. Below are the hyperparameters and their descriptions for each system.
KompeteAI. The list of hyperparameters used when running KompeteAI on benchmarks is given
in Table 6.The time run minutes parameter sets the maximum runtime for the entire multi-agent
system in minutes, after which the process will terminate. The runtime error time defines the time
limit (in minutes) after which a generated code will be stopped. The subset size in percent speci-
fies the percentage of the dataset to be used for quick validation. The validator size threshold sets
a threshold for the dataset size; if the data exceeds this value, a subset is used for training and
validation. The number of ideas eda determines how many exploratory data analysis (EDA) ideas

                                                    14

---

                        Figure A3: End dates for competitions presented in Kompete-Bench

Name                                            Number of participants   Metric                          Bronze     Silver     Gold       Part
aerial-cactus-identification                    1221                     ROC-AUC ↑                       1          1          1          MLE-bench (Lite)
denoising-dirty-documents                       162                      RMSE ↓                          0.04517    0.02609    0.01794    MLE-bench (Lite)
dog-breed-identification                        1281                     log loss ↓                      0.04598    0.00539    0.0005     MLE-bench (Lite)
dogs-vs-cats-redux-kernels-edition              1315                     log loss ↓                      0.06127    0.05038    0.03882    MLE-bench (Lite)
jigsaw-toxic-comment-classification-challenge   4539                     mean col-wise ROC AUC ↑         0.98639    0.98668    0.98740    MLE-bench (Lite)
leaf-classification                             1596                     log loss ↓                      0.01526    0.00791    0.00000    MLE-bench (Lite)
mlsp-2013-birds                                 81                       ROC-AUC ↑                       0.87372    0.90038    0.93527    MLE-bench (Lite)
nomad2018-predict-transparent-conductors        879                      RMSLE ↓                         0.06582    0.06229    0.05589    MLE-bench (Lite)
plant-pathology-2020-fgvc7                      1318                     ROC-AUC ↑                       0.97361    0.97465    0.97836    MLE-bench (Lite)
random-acts-of-pizza                            462                      ROC-AUC ↑                       0.6921     0.76482    0.97908    MLE-bench (Lite)
spooky-author-identification                    1242                     log loss ↓                      0.29381    0.26996    0.16506    MLE-bench (Lite)
tabular-playground-series-dec-2021              1189                     ROC-AUC ↑                       0.95658    0.95658    0.9566     MLE-bench (Lite)
tabular-playground-series-may-2022              1152                     ROC-AUC ↑                       0.99818    0.99822    0.99823    MLE-bench (Lite)
text-normalization-challenge-english-language   261                      accuracy ↑                      0.99038    0.99135    0.99724    MLE-bench (Lite)
text-normalization-challenge-russian-language   163                      accuracy ↑                      0.97592    0.98232    0.99012    MLE-bench (Lite)

eedi-mining-misconceptions-in-mathematics       1449                     MAP@25 ↑                        0.46090    0.49136    0.56429    Contemporary
learning-agency-lab-automated-essay-scoring-2   2708                     quadratic weighted kappa ↑      0.83471    0.83518    0.83583    Contemporary
lmsys-chatbot-arena                             1688                     log loss ↓                      1.00472    0.99410    0.98392    Contemporary
pii-detection-removal-from-educational-data     2049                     efficiency score ↑              0.95714    0.95883    0.96615    Contemporary
um-game-playing-strength-of-mcts-variants       1610                     RMSE ↓                          0.43050    0.42973    0.42591    Contemporary
llm-prompt-recovery                             2176                     Sharpened Cosine Similarity ↑   0.6375     0.6513     0.6848     Contemporary
equity-post-HCT-survival-predictions            3327                     C-index ↑                       0.69288    0.69320    0.69500    Contemporary
cmi-detect-behavior-with-sensor-data            2156                     F1 ↑                            0.84       0.84       0.86       Contemporary
make-data-count-finding-data-references         833                      F1 ↑                            0.548      0.564      0.620      Contemporary
neurips-open-polymer-prediction-2025            1539                     wMAE ↓                          0.057      0.041      0.032      Contemporary
wsdm-cup-multilingual-chatbot-arena             890                      categorization accuracy ↑       0.696381   0.702772   0.711412   Contemporary

Table 6: Summary of tasks and metrics included in Kompete-bench: the table lists competition
names, number of participants, evaluation metrics, threshold values for medals and the part of the
benchmark to which this competition belongs

are generated per iteration. Similarly, number of ideas data and number of ideas modelling control
the number of ideas related to feature engineering and model training. The max add idea parameter
limits how many new ideas can be added to the idea pool in a single adding iteration. The num-
ber of selected node specifies how many nodes are selected for adding expansion at each step. The
number of iterations parents sets how many iterations parent nodes participate in generating new
ideas, while number of selected node merging determines how many nodes are chosen for merging
at each iteration. The number of ideas min and number of ideas max define the minimum and max-
imum number of ideas, which are used as anchor ideas for the scoring model. The retrieve n papers
and retrieve n competitions parameters control how many papers are retrieved from arXiv papers
and Kaggle solutions. The number rag ideas sets how many ideas are generated using RAG. The
memory size parameter determines how many recent ideas, solutions, or states each agent remem-
bers for learning and decision-making. Alternatively, if memory size is set to nearest nodes, the
agent’s memory consists of the most similar nodes or ideas, rather than a fixed number, allowing for
more contextually relevant recall.

                                                                           15

---

                           Hyperparam name                        Value
                           time run minutes                       360
                           runtime error time                     30
                           subset size in percent                 10
                           validator size threshold               104
                           number of ideas eda                    5
                           number of ideas data                   2
                           number of ideas modelling              2
                           max add idea                           2
                           number of selected node                2
                           number of iterations parents           2
                           number of selected node merging        2
                           number of iterations children          3
                           number of ideas min                    2
                           number of ideas max                    5
                           retrieve n papers                      3
                           retrieve n competitions                3
                           number rag ideas                       5

                     Table 7: Hyperparameters used for running KompeteAI

RD-Agent. The list of hyperparameters used when running RD-agent on benchmarks is given in
Table 7. The debug timeout parameter sets the maximum time, in seconds, that is allowed to debug
one generated code. The full timeout parameter defines the overall time limit for the system. The
if action choosing based on UCB flag determines whether the agents select their actions using the
Upper Confidence Bound (UCB) strategy. The enable knowledge base flag indicates whether a
shared knowledge base is enabled for the agents. The loop n parameter specifies the number of
main iterations the system will execute, set to 2000 to avoid early stopping not by the time limit.
Finally, the max trace num parameter limits the number of traces that can be created during system
execution.

                           Hyperparam name                        Value
                           debug timeout                          3600
                           full timeout                           21600
                           if action choosing based on UCB        False
                           enable knowledge base                  False
                           loop n                                 2000
                           max trace num                          3

                      Table 8: Hyperparameters used for running RD-agent

AIDE.
The list of hyperparameters used when running RD-agent on benchmarks is given in Table 8. The
steps parameter defines the maximum number of steps the entire system can perform during a run.
The max debug depth specifies the maximum depth for recursive code debugging. The debug prob
parameter suggests that debugging is enabled for every generated code, meaning that all relevant
information will be recorded without any sampling. Finally, the time limit parameter represents the
maximum allowed wall-clock time (in seconds) for the experiment.

                                  Hyperparam name         Value
                                  steps                   2000
                                  max debug depth         20
                                  debug prob              1
                                  time limit              21600

                        Table 9: Hyperparameters used for running AIDE

                                                16

---

E     M ETRICS

 Competition                                      RD-agent   AIDE     ML-Master   MLE-STAR   KompeteAI
 aerial-cactus-identification                     58         5        58          88         79
 denoising-dirty-documents                        3          None     15          0          12
 dog-breed-identification                         37         62       54          44         58
 dogs-vs-cats-redux-kernels-edition               86         6        47          84         91
 jigsaw-toxic-comment-classification-challenge    40         26       47          30         88
 leaf-classification                              33         24       35          54         46
 mlsp-2013-birds                                  None       0        9           0          None
 nomad2018-predict-transparent-conductors         78         33       76          30         22
 plant-pathology-2020-fgvc7                       12         62       45          38         68
 random-acts-of-pizza                             58         47       56          58         70
 spooky-author-identification                     67         47       60          58         63
 tabular-playground-series-dec-2021               17         22       26          13         29
 tabular-playground-series-may-2022               16         32       29          23         43
 text-normalization-challenge-english-language    3          9        25          7          27
 text-normalization-challenge-russian-language    17         14       36          33         18

Table 10: Full table by ”percent humans beaten” for AutoML systems given in the article at each
competition in MLE-Bench part of Kompete-bench

 Competition                                      RD-agent   AIDE     ML-Master   MLE-STAR   KompeteAI
 cmi-detect-behavior-with-sensor-data             None       None     None        None       None
 eedi-mining-misconceptions-in-mathematics        19         None     18          9          30
 equity-post-HCT-survival-predictions             None       None     None        None       None
 learning-agency-lab-automated-essay-scoring-2    9          23       15          17         13
 llm-prompt-recovery                              11         11       17          None       None
 lmsys-chatbot-arena                              None       None     14          17         15
 make-data-count-finding-data-references          13         None     17          21         18
 neurips-open-polymer-prediction-2025             9          None     10          11         21
 pii-detection-removal-from-educational-data      None       None     19          13         38
 um-game-playing-strength-of-mcts-variants        None       None     None        None       None
 wsdm-cup-multilingual-chatbot-arena              14         None     8           10         19

Table 11: Full table by ”percent humans beaten” for AutoML systems given in the article at each
competition in Contemporary part of Kompete-bench.

Results of the AutoML system on Kompete-bench are presented in Table 9 and Table 10. We report
results using the ”percent humans beaten” metric, which reflects the percentage of Kaggle leader-
board participants outperformed by each system. For every competition, each system was evaluated
over three independent runs; the final score is the arithmetic mean of these runs, rounded to the
nearest integer. If a system failed to generate any valid solution across all three attempts, its score is
reported as None (equivalent to 0 when averaging across competitions). For individual runs where
no valid submission was produced, a score of 0 was assigned. Notably, the primary factor influencing
overall performance was the proportion of valid submissions: systems that consistently generated
correct code achieved substantially higher scores.

F     A NALYSIS

F.1   P ERFORMANCE A SSESSMENT OF THE S CORING M ODEL

To evaluate the proposed scoring model, we conducted experiments across multiple benchmark com-
petitions. Figure A4 compares predicted performance estimates with actual scaled scores obtained
from validation splits of the data, covering tasks from image recognition to NLP and structured data.
To account for the fact that competitions differ substantially in their metric ranges, we normalize
scores within each competition using min–max scaling:

                                                     sval       val
                                                      i − minj sj
                                      sscaled
                                       i      =                         ,
                                                  maxj sval       val
                                                        j − minj sj

                                                       17

---

Figure A4: Comparison between predicted scores and actual validation scores after min–max nor-
malization within each competition. Each point corresponds to a solution from a distinct compe-
tition. The solid black diagonal represents the ideal case where predicted and actual scores are
perfectly aligned.

where sval
         i denotes the validation score of solution i within a competition. This adjustment ensures
that relative differences are preserved while eliminating distortions caused by heterogeneous metric
ranges, which would otherwise make cross-task comparisons less interpretable.
The results show a clear positive correlation between predicted and real scores. The model not only
distinguishes strong solutions from weaker ones but also preserves relative ordering across a wide
range of performance levels, which is critical for ranking-based exploration. At the same time, devi-
ations from the diagonal indicate systematic tendencies: predictions for top-performing submissions
are slightly conservative, while weaker candidates are occasionally overestimated. This asymmetry
suggests that the model captures the general performance landscape but remains imperfect in cali-
brating extreme cases. Importantly, such biases are less problematic for the intended use case, where
relative ranking — rather than precise absolute accuracy — guides the search process.
Two caveats remain: prediction errors may accumulate during long-running searches, and the eval-
uation is restricted to Kaggle-style benchmarks. Extending validation to real scientific discovery
tasks represents an important future direction.

F.2   I MPACT OF C OMPETITION AND L ITERATURE R ETRIEVAL IN RAG

                     Configuration Variant            Relative Performance (%)
                     Without competition knowledge              86.7
                     Without arXiv knowledge                    92.2
                     Without any RAG input                      83.4

Table 12: Ablation of retrieval-augmented knowledge sources on a subset of benchmark compe-
titions. Reported values indicate the relative performance by competition metric of each ablated
configuration compared to the complete RAG-enabled system (treated as the 100% reference point).

                                                 18

---

The ablation analysis in Table 12 shows how different retrieval sources contribute to overall system
performance. Removing competition data reduces relative accuracy to 86.7%, suggesting that com-
petition write-ups often contain concrete heuristics and task-specific tricks that transfer effectively
to our benchmark problems.
Excluding arXiv papers has a milder effect (92.2%). This is consistent with the idea that publica-
tions tend to capture broader methodological advances. While such knowledge is not always directly
applicable to competition-style tasks, it still provides useful algorithmic patterns that enhance per-
formance.
The largest drop is observed when retrieval augmentation is disabled entirely (83.4%). This indicates
that external knowledge, regardless of source, is a key component of the approach. Together, com-
petition reports and academic papers complement each other: the former supply practical, domain-
oriented techniques, while the latter contribute generalizable methods and perspectives.

F.3   D ISTRIBUTION OF S UCCESSFULLY I NTEGRATED R ESEARCH I DEAS

                                   Average Debugging Outcomes

                                                                  MT Stage

                                                          51.3%

                          Failed      19.6%

                                                29.1%

                                          FE Stage

Figure A5: Average outcomes of the debugging process. The chart illustrates the proportion of
successfully integrated ideas, categorized by their target AutoML stage — Model Training (MT)
or Feature Engineering (FE) — versus the proportion of ideas that were ultimately discarded as
”Failed”.

Figure A5 summarizes the outcomes of the debugging and integration pipeline. Overall, 80.4% of
proposed ideas were successfully incorporated into the research tree, confirming the reliability of
debugging mechanisms. Only 19.6% of ideas failed to pass validation, that there are significantly
fewer ideas that our system successfully debug.

                                                     19

---