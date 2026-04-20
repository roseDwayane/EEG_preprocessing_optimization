---
citation_key: "PupEtAl2024"
title: "The more, the better? Evaluating the role of EEG preprocessing for deep learning applications"
authors: "Federico Del Pup; Andrea Zanola; Louis Fabrice Tshimanga; Alessandra Bertoldo; Manfredo Atzori"
year: 2024
doi: ""
arxiv_id: "2411.18392"
journal: "arXiv (eess.SP)"
source: "arXiv (2411.18392) [PDF via user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 4.7
cluster: "eeg_preprocessing_expert"
pdf_file: "full_pdf/Pup2024.pdf"
---

# The more, the better? Evaluating the role of EEG preprocessing for deep learning applications

**Authors**: Federico Del Pup, Andrea Zanola, Louis Fabrice Tshimanga, Alessandra Bertoldo, Manfredo Atzori
**Year**: 2024
**Journal/Venue**: arXiv (eess.SP)
**arXiv**: [2411.18392](https://arxiv.org/abs/2411.18392)

> **Screening**: Tier 1 · composite 4.7 · cluster `eeg_preprocessing_expert` · Preprocessing for DL EEG — directly targets the paper's gap.

---

## Full Text (extracted from PDF)

IEEE TRANSACTIONS AND JOURNALS TEMPLATE
                                                          1

                                           The more, the better? Evaluating the role of EEG
                                            preprocessing for deep learning applications.
                                           Federico Del Pup∗ , Andrea Zanola∗ , Louis Fabrice Tshimanga, Alessandra Bertoldo and Manfredo Atzori

                                               Abstract— The last decade has witnessed a notable                                            I. I NTRODUCTION
                                           surge in deep learning applications for the analysis of

arXiv:2411.18392v1 [eess.SP] 27 Nov 2024
                                           electroencephalography (EEG) data, thanks to its demon-
                                           strated superiority over conventional statistical techniques.
                                           However, even deep learning models can underperform if
                                                                                                                      E     LECTROENCEPHALOGRAPHY (EEG) is a non-
                                                                                                                            invasive functional imaging technique widely used to ex-
                                                                                                                      amine neural activity. It is effectively employed in a multitude
                                           trained with bad processed data. While preprocessing is
                                           essential to the analysis of EEG data, there is a need of                  of domains, including Brain-Computer Interfaces (BCI) [1],
                                           research examining its precise impact on model perfor-                     Emotion Recognition [2], Sleep Staging [3], and the study
                                           mance. This causes uncertainty about whether and to what                   of various diseases such as epilepsy [4], Parkinson’s [5], and
                                           extent EEG data should be preprocessed in a deep learn-                    Alzheimer’s [6].
                                           ing scenario. This study aims at investigating the role of
                                           EEG preprocessing in deep learning applications, drafting
                                                                                                                         Due to their acquisition modality, EEG records have a low
                                           guidelines for future research. It evaluates the impact of                 signal-to-noise ratio caused by a combination of biological and
                                           different levels of preprocessing, from raw and minimally                  non-biological artifacts (e.g., blinking, subject movement, line
                                           filtered data to complex pipelines with automated artifact                 noise, bad electrode placement) that can degrade the quality of
                                           removal algorithms. Six classification tasks (eye blinking,                the signal itself. Furthermore, neural activity is characterised
                                           motor imagery, Parkinson’s and Alzheimer’s disease, sleep
                                           deprivation, and first episode psychosis) and four different
                                                                                                                      by highly nonlinear patterns. Conventional statistical tech-
                                           architectures commonly used in the EEG domain were                         niques and even classical machine learning approaches may
                                           considered for the evaluation. The analysis of 4800 differ-                be insufficient for capturing and modeling such complexity.
                                           ent trainings revealed statistical differences between the                    To enhance the analysis of EEG data, Deep Learning (DL)
                                           preprocessing pipelines at the intra-task level, for each of               has emerged as a new powerful resource in the domain [7]. As
                                           the investigated models, and at the inter-task level, for the
                                           largest one. Raw data generally leads to underperforming                   a subset of machine learning, deep learning focuses on train-
                                           models, always ranking last in averaged score. In addi-                    ing artificial neural networks, biologically inspired systems
                                           tion, models seem to benefit more from minimal pipelines                   composed of multiple interconnected layers that perform both
                                           without artifact handling methods, suggesting that EEG                     linear and nonlinear operations on the input data, typically a
                                           artifacts may contribute to the performance of deep neural                 portion of a multichannel EEG recording.
                                           networks.
                                                                                                                         Such models have proven capable of discovering complex
                                             Index Terms— EEG, Preprocessing, Deep Learning, Mo-                      relationships by learning representations of data with multiple
                                           tor Imagery, Disease Classification                                        levels of abstraction [8]. However, the increased learning
                                              This work was supported in part by the European Union’s Horizon         capability is achieved at the cost of a higher computation and
                                           Europe research and innovation programme under Grant agreement             number of parameters to optimize. As a result, the demand for
                                           no 101137074 - HEREDITARY, in part by the STARS@UNIPD fund-                larger EEG repositories has increased significantly, leading to
                                           ing program of the University of Padova, Italy, through the project:
                                           MEDMAX. (Federico Del Pup and Andrea Zanola are co-first authors.)         the release of numerous open-source datasets [9]. If, on the
                                           (Corresponding author: Federico Del Pup)                                   one hand, the growing number of repositories has facilitated
                                              Federico Del Pup is with the Department of Information Engineering,     the investigation of EEG-DL strategies, on the other hand, the
                                           University of Padova, Padova, 35131 Italy. He is also with the Depart-
                                           ment of Neuroscience, University of Padova, Padova, 35121 Italy and        time required to inspect and preprocess such data has increased
                                           with the Padova Neuroscience Center, University of Padova, Padova,         remarkably.
                                           35129, Italy (e-mail: federico.delpup@phd.unipd.it).                          EEG data preprocessing is a complex and time-consuming
                                              Andrea Zanola and Louis Fabrice Tshimanga are with the Padova
                                           Neuroscience Center, University of Padova, Padova, 35129 Italy, and        phase comprising several steps. Some of them, such as in-
                                           also with the Department of Neuroscience, University of Padova,            dependent component rejection, bad channels or segments
                                           Padova, 35121, Italy (e-mail: andrea.zanola@phd.unipd.it; louisfab-        removal, still require expert supervision to be optimally
                                           rice.tshimanga@unipd.it).
                                              Alessandra Bertoldo is with the Department of Information Engineer-     performed. Consequently, fully manual or semi-automated
                                           ing, University of Padova, Padova, 35131 Italy, and also with the Padova   pipelines are unsuitable when dealing with large repositories
                                           Neuroscience Center, University of Padova, Padova, 35129 Italy (e-mail:    with thousands of subjects. Automatic pipelines, on the other
                                           alessandra.bertoldo@unipd.it).
                                              Manfredo Atzori is with the Department of Neuroscience, University      hand, represent the optimal compromise between computa-
                                           of Padova, Padova, 35121, Italy. He is also with the Padova Neuro-         tional requirements and quality of the results. For example,
                                           science Center, University of Padova, Padova, 35129 Italy and with the     software libraries such as HAPPE [10] and Automagic [11]
                                           Information Systems Institute, University of Applied Sciences Western
                                           Switzerland (HES-SO Valais), Sierre, 3960 Switzerland (e-mail: man-        can preprocess an entire dataset with a rich and customizable
                                           fredo.atzori@unipd.it).                                                    pipeline. Others, like BIDSAlign [12], further expand the pre-

---


## 2                                                                                          IEEE TRANSACTIONS AND JOURNALS TEMPLATE


processing functionalities and allow to harmonise and combine                                 II. M ETHODS
multiple repositories, facilitating the investigation of novel DL       This section details the methodological design of the pre-
strategies such as self-supervised learning [13].                    sented analysis. It follows the checklist provided by Roy
   EEG data preprocessing is extremely important and, if             et al. [14], which covers all the information necessary to
not done correctly, can lead to a significant drop in model          ensure results’ reproducibility, namely: dataset selection, data
performance, as thoroughly described in section III. However,        preprocessing, models architecture, data partitioning, training
despite the large body of work published in the last decade,         hyperparameters, performance evaluation, and statistical anal-
there is still no real consensus on the extent to which EEG          ysis.
data should be preprocessed for DL applications. According
to Roy et al. [14], who reviewed 154 works that applied              A. Dataset Selection
DL to EEG, only a small percentage of researchers (23%)
                                                                        The inclusion criteria used for the dataset selection are:
preprocessed all the records with an extensive pipeline that
                                                                        • open access: all dataset must be publicly available at their
included artifact handling, while the majority opted for a
minimal preprocessing (47%). Furthermore, a small but still               respective OpenNeuro’s [20] webpage.
                                                                        • raw data: data should be raw, in order to allow applying
relevant percentage (15%) fed raw data directly into the model,
sometimes achieving similar or even better results compared               progressively more preprocessing steps.
                                                                        • number of channels: the minimum was set to 19 chan-
to a preprocessing scenario [15], [16]. Such numbers reflect
the general idea that features could potentially be learned even          nels plus A1-A2 for contralateral referencing, follow-
with raw or minimally preprocessed data, reducing the need                ing American Clinical Neurophysiology Society (ACNS)
for domain-specific processing.                                           guidelines [21].
   The use of minimally preprocessed data can be justified if        Additionally, the datasets were selected in order to represent
one assumes that noise and artifacts defined in one scenario         several EEG tasks:
could become important features in another one, leading to im-          • ‘Eye’: physiological classification of eyes open and eyes

provements in model accuracy, as stated in the recent analysis            closed recordings.
of Cui et al. on model interpretability [17]. In contrast, studies      • ‘MMI’: motor movement imagery, a widely studied BCI

like [18] found that a substantial preprocessing was required to          application [22].
prepare data for their specific task, leaving open the question         • ‘Parkinson’, ‘FEP’, ‘Alzheimer’: two and three classes

of whether and to what extent EEG data preprocessing is                   pathology classification focused on relevant medical
necessary. The first attempt to give a formal answer to this              use-cases, i.e. Parkinson’s, First Episode Psychosis and
question was that of Kingphai et al. [19], who investigated the           Alzheimer’s diseases.
effect of EEG preprocessing for the assessment of cognitive             • ‘Sleep’: normal sleep vs sleep deprivation recognition.

workload via DL approaches. They found an improvement in             The list of datasets and tasks used is summarised in Table II.
model’s performance as richer pipelines were applied to raw          The next paragraphs are dedicated to a brief description of the
data. However, it should be noted that their analysis focused        datasets used.
on a single specific task and cannot be used as a general rule          1) Eye - ds004148: This dataset named “A test-retest resting
for other applications.                                              and cognitive state EEG dataset” [23], contains resting (eyes
   Therefore, a more comprehensive investigation of the impact       closed, eyes open) and cognitive state (subtraction, music,
of preprocessing on DL applications to EEG data could be             memory) recordings for 60 young healthy subjects (age 20.0±
of great interest to the research community seeking to fully         1.9 years). All the subjects have only one session (duration
exploit the capabilities of DL models in this domain.                300.0 ± 0.0 seconds) in which all the tasks are performed.
   Contributions: This work aims at thoroughly investigating         This dataset is used to perform the ‘Eye’ task, thus only two
the role of EEG preprocessing in DL applications, consid-            recordings have been considered.
ering six classification tasks (eye blinking, motor imagery,            2) MMI - ds004362: This dataset named “EEG Motor Move-
Parkinson’s and Alzheimer’s disease, sleep deprivation, and          ment/Imagery Dataset” (EEGMMI) [24], contains recordings
first episode psychosis) and four DL architectures often used        for rest and both imagery and physical movements for 109
in the EEG domain. First, it investigates the role of raw            adult healthy subjects (age 39 ± 11 years). All subjects have
data and whether they can be effectively given to DL models          one session (duration 114.5 ± 22.0 seconds) with 14 tasks:
without losing predictive power. Then, it compares pipelines         two are rest (eyes open/closed), and the other twelve are three
with different levels of complexity, from a minimal filtering to     repetitions of four tasks.
richer pipelines with established artifact handling automated           • Task 1: open and close left or right fist;
algorithms. Finally, it can also be useful to researchers who           • Task 2: imagine opening and closing left or right fist;
want to understand the role of EEG preprocessing on specific            • Task 3: open and close both fists or feet;
research areas.                                                         • Task 4: imagine opening and closing both fists or feet;
   Paper structure: The outline of this paper is as follows.         This dataset is used to perform the ‘MMI’ task, thus only Task
Section II describes in detail the experimental setting. Section     2 is considered. Subjects with ID 88, 92 and 100, have been
III presents the results, which are discussed in section IV.         removed from the analysis since they have a different sampling
Finally, a conclusion is drawn in section V.                         rate and inconsistent trial length with respect to the others, as
                                                                     done in other works [25], [26].

---

DEL PUP et al.: THE MORE, THE BETTER? EVALUATING THE ROLE OF EEG PREPROCESSING FOR DEEP LEARNING APPLICATIONS.                         3

   3) Parkinson’s - ds002778: This dataset named “UC San                                      TABLE I
Diego Resting State EEG Data from Patients with Parkinson’s              P REPROCESSING PIPELINES CONSIDERED IN THIS WORK .
Disease” [27], contains rest eyes open EEG recordings (dura-
                                                                             preprocessing step         Raw     Filt   ICA   ICA+ASR
tion 195.7±18.8 seconds) from 12 Parkinson’s patients and 16
age matched healthy controls (respectively 63.3 ± 8.2 years,            non-EEG channels removal         ✓      ✓      ✓       ✓
63.5 ± 9.7 years.) Healthy subjects have only one session,
                                                                          time segments removal                        ✓       ✓
instead Parkinson’s patients have two sessions: one named
‘ses-off’ containing recordings where patients discontinued                  baseline removal                   ✓      ✓       ✓
medication use at least 12 hours before the session; one                        resampling               ✓      ✓      ✓       ✓
named ‘ses-on’, where patients are under medication. This                         filtering                     ✓      ✓       ✓
dataset is used to perform the ‘control’ vs ‘parkinson-off’ task      independent component analysis                   ✓       ✓
(named ‘Parkinson’), thus only ‘ses-off’ was considered for
                                                                       automatic component rejection                   ✓       ✓
the Parkinson’s patients.
   4) Parkinson’s - ds003490: This dataset, named “EEG: 3-                 bad-channel removal                                 ✓
Stim Auditory Oddball and Rest in Parkinson’s” [28], contains       bad-time windows correction (ASR)                          ✓
rest eyes open/closed and auditory oddball EEG recordings                  spherical interpolation                             ✓
(duration 595.9 ± 74.0 seconds) from 25 Parkinson’s patients
                                                                                re-reference                    ✓      ✓       ✓
and 25 age matched healthy controls (respectively 69.7 ± 8.7
years, 69.3 ± 9.6 years). Healthy subjects have only one                    template alignment           ✓      ✓      ✓       ✓
session, while Parkinson’s patients have two sessions: one
in which patients discontinued medication use at least 15
hours before the session and the other where patients are          used by both the medical [10], [11] and the deep learning
under medication. This dataset is used to perform the ‘control’    community [14]. The preprocessing steps are selected both
vs ‘parkinson-off’ task (named ‘Parkinson’), thus only one         on the basis of the different levels of complexity/computation
session was considered for the Parkinson’s patients, together      required, and on the impact on data. Preprocessing was done
with data from dataset ds002778.                                   with BIDSAlign1 [12], a MATLAB® -based library developed
   5) Alzheimer’s - ds004504: This dataset named “A dataset        on top of EEGLAB [31], one of the most used frameworks
of EEG recordings from: Alzheimer’s disease, Frontotemporal        for EEG preprocessing. The four pipelines, ‘Raw’, ‘Filt’,
dementia and Healthy subjects” [24], contains EEG resting          ‘ICA’ and ‘ICA+ASR’, and their preprocessing steps, are
state eyes closed recordings (duration 802.2 ± 140.3 seconds)      summarized in Table I, while the preprocessing steps and
from 36 Alzheimer’s patients, 23 subjects with diagnosed           parameters are described below.
frontotemporal dementia and 29 age matched healthy con-               • non-EEG channels removal: all non-EEG data such as
trols (respectively 66.4 ± 7.9 years, 63.7 ± 8.2 years and              electrocardiogram (ECG) or electrooculogram (EOG) in-
67.9 ± 5.4 years). This dataset is used to perform the ‘con-            cluded as extra channels are removed at the beginning.
trol’ vs ‘alzheimer’ vs ‘frontotemporal dementia’ task (named         • time segments removal: the first and last 8 seconds are re-
‘Alzheimer’).                                                           moved. This avoids potential initial and final divergences
   6) Sleep - ds004902: This dataset named “A Resting-state             in the recording due to technical issues like switching
EEG Dataset for Sleep Deprivation” [29], contains EEG rest-             on-off the EEG amplifier.
ing state eyes open recordings from 71 adult healthy subjects         • baseline removal: DC-component is removed by subtract-
(age 20.0 ± 1.4 years). All the subjects have two sessions              ing the channel-wise mean from each data point.
(duration 295.5 ± 26.7 seconds), one for sleep deprivation and        • resampling: the resampling frequency was set to 250Hz.
the other for normal sleep state. Only some subjects have eyes        • filtering: EEG records were filtered with a pass-band
closed recording. For this reason, only eyes open records are           Hamming windowed sinc FIR filter between 1Hz and
used. This dataset is used to perform the ‘normal’ vs ‘sleep            45Hz. This avoids the use of a notch filter for line artifacts
deprived’ task (named ‘Sleep’).                                         and allows for the removal of low frequency artifacts.
   7) FEP - ds003947: This dataset named “EEG: First                  • independent component analysis: using the ‘runica’ al-
Episode Psychosis vs. Control Resting Task 2” [30], contains            gorithm [32], with no limit to the number of components
EEG resting state eyes open recordings (duration 310.8 ± 14.4           that can be found.
seconds) from 31 first episode schizophrenia (FESz) subjects          • automatic component rejection: independent components
and 30 age matched healthy controls (respectively 23.4 ± 4.7            were rejected automatically using IClabel [33], with
years, 24.2 ± 5.1 years). This dataset is used to perform the           thresholds for the brain class set between 0 and 0.1, while
‘control’ vs ‘first episode psychosis’ task (named ‘FEP’).              for the other six artifacts it was set between 0.9 to 1. This
                                                                        is a good trade-off between discarding lot of components,
                                                                        and keeping what could really be brain signal.
B. Data Preprocessing
                                                                      • bad-channel removal: flat or extremely noisy channels
  All the recordings selected from the datasets presented in            are removed with the EEGLAB’s ‘clean rawdata’ plugin,
subsection II-A have been preprocessed with four pipelines
composed by the most common EEG-preprocessing steps                  1 https://github.com/MedMaxLab/BIDSAlign

---


## 4                                                                                            IEEE TRANSACTIONS AND JOURNALS TEMPLATE


      using default parameters.                                       All models are composed of a series of layers, including
    • bad-time windows removal: this step was performed with          among the others convolutions with horizontal or vertical
      Artefact Subspace Reconstruction (ASR) algorithm [34],          kernels that compute operations respectively on the temporal
      using default parameters; bad-time windows are corrected        (EEG samples) and on the spatial (EEG channels) dimen-
      and not removed.                                                sion. Furthermore, FBCNet incorporates a filter bank layer,
   • spherical interpolation: previously automated removed            a concept proven successful in the BCI domain. This layer is
      channels are interpolated with the spherical method [35].       particularly suitable for this study, as certain artifact handling
   • re-reference: records are re-referenced to the common            steps, such as the IC rejection, significantly influence the
      average.                                                        signal’s power spectral density within specific frequency bands
   • template alignment: to the International Federation of           (e.g., delta band [0.1-4] Hz, lower-gamma band [30-45] Hz).
      Clinical Neurophysiology (IFCN) 10-10 standard con-             Additional information and a full description of each model
      taining 61 channel. This step allows the alignment of EEG       can be found in the relative papers.
      recording acquired with different electrodes and channel           2) Data Partition: EEGs are known to be characterized by
      systems to the same expected input of a DL architec-            a high inter-subject variability [45]. The training could end
      ture. Consequently, it makes possible the merging of the        up producing a model whose embeddings are dominated by
      ds002778 and ds003490 datasets for the Parkinson’s task.        subject-specific characteristics that could lead to misleading
   For dataset ds004362 (EEGMMI - motor imagery task),                results: extremely good on subjects already seen but rather
whose records have a sampling rate of 160 Hz, resampling to           poor on unseen ones (see subsection A.3 of the supplementary
250Hz was not performed to avoid upsampling. In addition,             material). However, most of the real-world applications expect
a dedicated trial extraction step was done in place of time           models to be used on new subjects, which is why recent
segment removal to preserve as many trials as possible.               works stressed the importance of inter-subject evaluations,
   To conclude, BIDSAlign preprocessed data went through              such as the Leave-N-Subject-Out (LNSO) or the Leave-One-
two additional preparatory steps for the deep learning part.          Subject-Out (LOSO) in the limit case of N=1 [46]. The LNSO
First, EEG records were further downsampled to 125 Hz to              is a cross validation procedure where folds are created by
reduce the sample size and improve computational resources.           partitioning the dataset at the subject level, i.e., by assigning all
Second, each EEG record was normalized by applying the                the subject’s samples to the same set (training or validation).
z-score operator along the EEG channel dimension, i.e., by            This procedure provides a subject-independent estimate of the
transforming each channels’ signal so to get µ=0 and σ=1.             performance for new subjects and better reflects real-world
Data normalization have proven to be beneficial for EEG-DL            applications.
applications [36].                                                       Further extending the LNSO strategy in a training-
                                                                      validation-test scenario, better suited for DL applications,
C. Implementation Details                                             this work proposed a Nested Leave-N-Subject-Out (N-LNSO)
                                                                      cross validation, which is schematized in Figure 1. In short,
   The remaining steps of the experiment were implemented
                                                                      the N-LNSO can be considered as a combination of two nested
inside a Python environment. In particular, models were
                                                                      LNSO. The first LNSO determines a set of outer folds, used
trained using SelfEEG2 [37], a comprehensive library for
                                                                      to assign the subjects to use as test set; then, the remaining
EEG-DL applications built on top of Pytorch [38]; statistical
                                                                      subjects are partitioned multiple times into training and vali-
analysis relied on the Scipy framework [39], and figures
                                                                      dation sets based on the second LNSO, which determines the
were generated with Seaborn [40] coupled with statannota-
                                                                      number of inner folds. A model is trained for each of the inner
tions [41]. Experiments were conducted on two NVIDIA Tesla
                                                                      folds and its performance is evaluated on the test set of the
V100 GPU devices to allow multiple models to be trained in
                                                                      corresponding outer fold. The procedure is repeated for each
parallel, speeding up the entire process. The maximum GPU
                                                                      outer fold, resulting in a total of Nouter × Ninner training. By
memory allocation was 6.18 GB. Additional implementation
                                                                      doing so, each subject is guaranteed to participate at least once
choices not reported in the following subparagraphs can be
                                                                      in every split set (training, validation, and test).
found in subsection I-A of the supplementary materials.
                                                                         It is important to stress that, while a classical nested k-fold
   1) EEG Architectures: Different models are expected to give
                                                                      is used to nest the hyperparameters optimization procedure
different results. While this aspect is desired in other works
                                                                      under the model selection procedure, the goal of the N-
that aim to compare novel strategies against baseline methods,
                                                                      LNSO is to better estimate the model performance distribution
here it can be considered as an external factor that could affect
                                                                      against unseen subjects and to provide an unbiased measure
the results of the statistical analysis. For this reason, this work
                                                                      of centrality (with the test set of unseen subjects) for the
utilizes four of the most frequently used architectures , namely:
                                                                      following statistical analysis [47].
EEGNet [42], ShallowConvNet [43], DeepConvNet [43], and
                                                                         For this work, the number of outer folds is Nouter = 10
FBCNet [44].
                                                                      and inner folds is Ninner = 5. Considering also the number
   Models have been chosen considering several factors,
                                                                      of preprocessing pipelines Npipeline = 4, models Nmodel = 4
such as their overall usage among the research community
                                                                      and tasks Ntask = 6, the total number of training was:
and their computational requirements (e.g., number of lay-
ers/parameters, total training time, GPU memory allocation).           Npipeline × Nmodel × Ntask × Nouter × Ninner = 4800 (1)

## 2 https://github.com/MedMaxLab/selfEEG                            Splits were stratified in order to preserve class ratios.


---

DEL PUP et al.: THE MORE, THE BETTER? EVALUATING THE ROLE OF EEG PREPROCESSING FOR DEEP LEARNING APPLICATIONS.                                                                      5

                                    S1   S2      S3        S4         S5                 S6                        5.0·10−4 , 2.5·10−4 , 1.0·10−5 , 7.5·10−5 , 5.0·10−5 , 2.5·10−5 ,
                                                                                                                   1.0·10−6 . The list of used learning rate is reported in Table III.

                                                                           Inner Folds
                                                                                                                      4) Performance Evaluation: The performance of each model
                                                                                                                   was evaluated using the balanced accuracy, which is preferred

              Outer Folds
                                                                                                                   over the unbalanced one in biomedical applications as it takes
                                    S1   S2      S3        S4         S5                 S6                        into account differences in class ratio. By definition, balanced
                                                                                                                   accuracy is the macro average of recall scores per class, so

                                                                                                         Metrics
                                                                                                                   for a multi-class classification problem, with C classes:
                                                                                                                                                         C

## 1 X      TPi

                                                                                                                                AccuracyBalanced =                                (2)
                                                                                                                                                     C i=1 TPi + FNi
                                    S1   S2      S3        S4         S5                 S6

                                                                                                                   where TPi and FNi stands respectively for the true positive
                                                                                                                   and the false negative for class i.
                                                                                                                      Other metrics, such as the weighted versions of recall,
                                                                                                                   precision, and F1 score, were evaluated as well. The statistical
                                                                                                                   analysis against such metrics is reported in subsection I-B of
  windows                   4 [s]
                                                Test            Train + Val                Train      Validation
                                                                                                                   the supplementary materials.
                                               subject           subject                  subject      subject
                                              outer fold        outer fold               inner fold   inner fold
                                                                                                                   D. Statistical Analysis
Fig. 1.     Schematization of the Nested Leave-N-Subject-Out Cross
Validation. Each outer fold is used to determine the subjects to use as
                                                                                                                      The main objective of this work is to evaluate if different
test set. Then, the remaining subjects are partitioned multiple times in                                           amounts of preprocessing to the data can lead to different
training and validation sets based on the decided number of inner folds.                                           results in terms of metric under evaluation, in this case, the
A model is trained for each of the inner folds and its performance is
evaluated on the test set of the corresponding outer fold. The procedure
                                                                                                                   balanced accuracy.
is repeated for each outer fold, resulting in a total of Nouter × Ninner                                              The procedure of splitting the dataset into three partitions
training, leaving to an unbiased estimate of the centrality measure                                                (train, validation and test) and applying the Nested Leave-N-
used for the statistical analysis. All subject’s time windows, of length

## 4 seconds, are consequently put together in one of the three split sets.

                                                                                                                   Subject-Out strategy described in subsubsection II-C.2, gives
                                                                                                                   as result an ensemble of trained models. Consequently, for
                                                                                                                   each of the six tasks there are 200 trained models, with their
   Once assigned to a specific set, EEG records were divided in                                                    respective evaluation, divided in groups of 50 (a single N-
windows of 4 seconds without overlap (4.1 seconds for MMI                                                          LNSO) for each of the four pipelines under investigation.
to preserve the original length). The final portion of the record-                                                    Considering one task (intra-task level), the distributions of
ing was discarded if not long enough to generate an additional                                                     the results for the four pipelines are compared pairwise with
sample. Consequently, considering that the resampling and                                                          a Wilcoxon’s signed rank test [49]. Since classification results
template alignment steps were included in each preprocessing                                                       of the same data, preprocessed with different pipelines are
pipeline, the input dimension was 61x500 (61x512 for the                                                           dependent, the Wilcoxon’s test is preferred over the Mann-
motor imagery). Additional information for each dataset (task)                                                     Whiteny U test [50]. The p-values are corrected for multiple
and its total number of samples are reported in Table II.                                                          comparison using the Holm’s [51] procedure within the same
   3) Training Hyperparameters: The whole experiment was
                                                                                                                   task, and visualized together with the box-plots in Figure 2
conducted using a custom seed (83136297) to improve the                                                            (Panels A-D I).
                                                                                                                      Median balanced accuracy is used as measure of centrality
reproducibility of the results. Each model was initialized using
                                                                                                                   for the distribution of the 50 models’ performances; it is
Pytorch’s default settings, which are specific for each type
                                                                                                                   preferable over the sample mean, when distributions are not
of layer. Model architecture was the same as proposed by
                                                                                                                   normal or skewed. The Friedmann’s non-parametric test [52]
original authors except for the max norm constraints, which
                                                                                                                   is used to evaluate the differences on the medians between the
were not used in this work. Models were trained using Adam
                                                                                                                   four pipelines; in particular, it ranks the preprocessing pipeline
optimizer (β1 = 0.9, β2 = 0.999, no weight decay) [48], batch
                                                                                                                   for each dataset separately, the best performing pipeline getting
size of 64, cross entropy as loss function, and an exponential
                                                                                                                   rank 1, the second best rank 2, and so on. This statistical test is
learning rate scheduler (γ = 0.995). The maximum number
                                                                                                                   well suited for such an analysis as described in [53] and [54]
of epochs was set to 100, coupled with an early stopping
                                                                                                                   and it was previously applied for analogous purposes in [55].
with patience of 25 epochs (monitoring on the validation loss).
                                                                                                                   The core idea is to use different tasks, associated to one or
Since different models are characterized by different learning
                                                                                                                   more datasets, as evidence to demonstrate that pipelines have
curves, which can also vary depending on the investigated
                                                                                                                   an impact in the classification result (inter-task level).
task, a custom learning rate was chosen for each possible
                                                                                                                      Let rij be the rank of the j-th of k pipelines on the i-th of
couple (task, model), keeping it equal among all the pipelines.
                                                                                                                   N task; the Friedman’s test compares the average ranks of the
Learning rates were selected by evaluating the performance of
                                                                                                                   k pipelines.
a subset of models on the validation set in terms of consistency                                                                                        N
(median and overall rank of different metrics), searching on                                                                                         1 X j
                                                                                                                                            Rj =            r                     (3)
a discrete grid of 13 possible values: 1.0 · 10−3 , 7.5 · 10−4 ,                                                                                    N i=1 i

---


## 6                                                                                                                                      IEEE TRANSACTIONS AND JOURNALS TEMPLATE


                                                                                    TABLE II
                                                                  DATASET A ND TASKS S ELECTED F OR T HIS W ORK .

                                          original           original                                 number
                        original                                            number of                                                            task                       task
    dataset ID                            number            sampling                               of windows
                       reference                                             subjects                                                         description                 acronym
                                        of channels         rate [Hz]                         raw/filt (ica/ica+asr)∗

     ds004148            FCZ                  64               500               60                 9000 (8520)                       Eyes Open vs Eyes closed              Eye
     ds004362           A1-A2                 64               160             109∗∗                4748 (4748)                   Imagine open/close left vs right fist     MMI
     ds002778        CMS-DRL                  41               512               31
                                                                                                    8932 (8608)                  Control vs Parkinson’s off-medication    Parkinson
     ds003490            CPZ                  64               500               50
     ds004504           A1-A2                 19               500               88               17604 (17252)                  Control vs Alzheimer vs FT-dementia      Alzheimer
     ds004902            FCZ                  61               500               71                 10482 (9914)                       Normal vs Sleep deprived             Sleep
     ds003947             TP9                 61              1000               61                 4718 (4474)               Control vs First Episode Psychosis (FEP)      FEP
    *ICA and ICA+ASR pipelines have fewer samples due to the segment removal step, **three subjects were excluded from the analysis

                                        TABLE III                                                       deep neural networks architectures, as described in subsub-
                                  L EARNING RATE GRID.                                                  section II-C.1.
      Task            EEGNet           ShallowNet          DeepConvNet             FBCNet                                        III. R ESULTS
       Eye          5.0 · 10−4          1.0 · 10−3           7.5 · 10−4          7.5 · 10−4                Differences were found between the investigated pipelines,
                                                                                                        both at the intra-task and the inter-task level. The balanced
      MMI           1.0 · 10−3          7.5 · 10−4           7.5 · 10−4          1.0 · 10−3
                                                                                                        accuracies of the all 4800 trained models, are reported in
    Parkinson       1.0 · 10−4          2.5 · 10−4           2.5 · 10−4          2.5 · 10−4             Figure 2. Results are reported in four panels, one for each deep
    Alzheimer       7.5 · 10−4          5.0 · 10−5           7.5 · 10−4          7.5 · 10−5             learning architecture, respectively: A-EEGNet, B-ShallowNet,
      Sleep         1.0 · 10−3          5.0 · 10−5           2.5 · 10−4          1.0 · 10−4             C-DeepConvNet and in D-FBCNet. Considering the intra-task
                                                                                                        level of analysis, only strong significant results (p < 0.001)
      FEP           1.0 · 10−4          7.5 · 10−5           1.0 · 10−3          1.0 · 10−5
                                                                                                        from the Wilcoxon tests are reported and discussed in the next
                                                                                                        paragraphs.

  Under the null-hypothesis H0 , which states that all the                                              A. EEGNet
pipelines are equivalent, so their ranks Rj should be equal;                                               Figure 2, Panels A I-II, shows the results for EEGNet.
thus the Friedman statistic                                                                             Wilcoxon tests shows that Raw is significantly worse than the
                                12N X 2
                                        k                                                               other three pipelines in the Eye, Parkinson and Alzheimer task;
                    χ2F =                 R − 3N (k + 1)                                      (4)       Raw and Filt are better than the other two in the MMI task;
                              k(k + 1) j=1 j
                                                                                                        for the Sleep and FEP tasks there are no significant differences
                                                                                                        between pipelines. The Friedman’ statistic χ2F = 1.8 gives not
is distributed according to a χ2 distribution, with k −1 degrees                                        statistically significant results (p = 0.61, under χ2 assump-
of freedom, when N and k are big enough. For k = 4                                                      tion). The average ranks for the four pipelines are: RRaw =
(pipelines) and N = 6 (tasks), the Friedman’s statistic at                                              2.83, RFilt = 2, RICA = 2.33 and RICA+ASR = 2.83, where Filt
critical value α = 0.05 is χ2approx = 7.815 within the χ2                                               turns out to be the best performing pipeline. The maximal dif-
approximation, while the tabulated value is χ2tabular = 7.6.                                            ference between average ranks is RFilt-Raw = RFilt - ICA+ASR =
   If H0 is rejected, a post-hoc test is needed to understand                                           0.83, between Filt and the Raw and ICA+ASR pipelines.
which pipelines are significantly different. The Nemenyi’s
test [56] is used when all pipelines are compared to each                                               B. ShallowNet
other [53]. The performances of two pipelines, i and j, are
                                                                                                           Figure 2, Panels B I-II, shows the results for ShallowNet.
significantly different if the corresponding average ranks Ri
                                                                                                        Wilcoxon tests shows that Raw is significantly worse than
and Rj differ by at least the critical difference (CD):
                                                                                                        the other three pipelines in the Eye, Parkinson and Alzheimer
                                       r                                                                task; Raw and Filt are better than the other two in the MMI
                                          k(k + 1)
               |Ri − Rj | ≥ CD = qα                          (5)                                        and in the FEP task; ICA is better than the other three
                                            6N
                                                                                                        pipelines for the Sleep task. The Friedman’ statistic χ2F = 4.2
where critical values√qα are based on the Studentized range                                             gives not statistically significant results (p = 0.24, under χ2
statistic divided by 2. A table with critical values can be                                             assumption). The average ranks for the four pipelines are:
found in [53]; for k = 4 (pipelines) and N = 6 (tasks), the                                             RRaw = 3.33, RFilt = 1.83, RICA = 2.33 and RICA+ASR = 2.5,
critical distance is CD = 1.915. Results are visualized using                                           where Filt turns out to be the best performing pipeline. The
the critical difference diagram, in Figure 2 (Panels A-D II).                                           maximal difference between average ranks is RFilt-Raw = 1.5,
   The described procedure is repeated using four different                                             between the Filt and the Raw pipelines.

---

DEL PUP et al.: THE MORE, THE BETTER? EVALUATING THE ROLE OF EEG PREPROCESSING FOR DEEP LEARNING APPLICATIONS.                                                                                                                          7

                                                                Model: EEGNet                                                                                                   Model: ShallowNet
                                  ****                                                                       (A-I)                                  ****                                                                        (B-I)
                                ****                                                                                                              ****
                                   ****                                                                                                               ****
                                                ****                                                                                                              ****             ****
                                  ****                                                                                                              ****                                                                      ***
                                               ****              ****                                                                                            ****            ****
                               **** **                                                                                                           ****                                                                          ****
                                                  ****         ****                                                                                                 ****           ****                  ****
                         100                                                  ****                                                         100                                                                             ****
                                                ****          ****                                                                                                              ****            ****         ****
                          95                                                                                                                95                    ****                                                     ** ****
                                                                            ****

   Balanced Accuracy %                                                                                               Balanced Accuracy %
                          90                        ***                                                                                     90                                                ****        ****               ****
                          85                                               ****                                                             85                                               ****
                          80
                                                                                  **                                                        80
                          75                                                                                                                75
                          70                                                                                                                70
                          65                                                                                                                65
                          60                                                                                                                60
                          55                                                                                                                55
                          50                                                                                                                50
                          45                                                                                                                45
                          40                                                                                                                40

## 35               Raw                                                                                              35               Raw


## 30               Filt                                                                                             30               Filt


## 25               ICA                                                                                              25               ICA


## 20               ICA+ASR                                                                                          20               ICA+ASR


## 15      Eye           MMI           Parkinson    Alzheimer   Sleep                FEP                             15      Eye           MMI           Parkinson    Alzheimer   Sleep                 FEP

                                                                        Task                                                                                                              Task
                                                CD | Model: EEGNet                                 (A-II)                                                        CD | Model: ShallowNet                               (B-II)
                                       1                  2                    3               4                                                         1                  2                    3                4

                                Filt                                                                 ICA+ASR                                      Filt                                                                  Raw
                               ICA                                                                   Raw                                         ICA                                                                    ICA+ASR

                                                          Model: DeepConvNet                                                                                                      Model: FBCNet
                                  ****                                                                       (C-I)                                  ****                                                                        (D-I)
                                ****                                                                                                               **
                                                                                                                                                                                   ****
                                    ****                                                                                                              ****
                                                ****                                                                                                                             ****
                                  ****                                                                                                              ****                                                  ****
                                                                 ****                                                                                             ****             ****
                               ****            ****                                                                                              ****                                                        **
                                                               ****                                                                                              ****                 ****
                                                  ****                                                                                                                                                   ****
                         100                                  ****            ****                                                         100                                  ****                                          ***
                                                ****                                                         ****                                                   ****                                   ***
                          95                                                ****                                                            95
                                                                                                                                                                                                                           ****

   Balanced Accuracy %                                                                                               Balanced Accuracy %
                          90                        **                                                 ***                                  90                    ****
                                                                           ****                                                                                                                                            **
                          85                                                                             ****                               85
                          80                                                                                                                80
                          75                                                                                                                75
                          70                                                                                                                70
                          65                                                                                                                65
                          60                                                                                                                60
                          55                                                                                                                55
                          50                                                                                                                50
                          45                                                                                                                45
                          40                                                                                                                40

## 35               Raw                                                                                              35               Raw


## 30               Filt                                                                                             30               Filt


## 25               ICA                                                                                              25               ICA


## 20               ICA+ASR                                                                                          20               ICA+ASR


## 15      Eye           MMI           Parkinson    Alzheimer   Sleep                FEP                             15      Eye           MMI           Parkinson    Alzheimer   Sleep                 FEP

                                                                        Task                                                                                                              Task
                                              CD | Model: DeepConvNet                              (C-II)                                                         CD | Model: FBCNet                                  (D-II)
                                       1                  2                    3               4
                                                                                                                                                         1                  2                    3                4

                          Filt                                                                       Raw                                    Filt                                                                        Raw
                     ICA+ASR                                                                         ICA                               ICA+ASR                                                                          ICA

Fig. 2. Panels A to D (I) shows the balanced accuracies for the 6 tasks and for the 4 pipelines investigated. Results are marginalized by deep
learning models which are: in Panel A EEGNet, in Panel B ShallowNet, in Panel C DeepConvNet and in Panel D FBCnet. Asterisks indicate
significant results from Wilcoxon’s signed rank tests, performed within the same task: (∗∗∗∗) p < 0.0001; (∗∗∗) p < 0.001; (∗∗) p < 0.01 and
(∗) p < 0.05. Results are Holm corrected, for multiple comparison within the same task. Panels A to D (II) shows the critical distance (CD) diagram
for the 4 pipelines marginalized by four models. All classifiers are compared against each other with the Nemenyi’s test. Groups of pipelines that
are not significantly different (p < 0.05) are connected.

---


## 8                                                                                                  IEEE TRANSACTIONS AND JOURNALS TEMPLATE


                            Best Performing Pipeline
                                                                                                    IV. D ISCUSSION
               Model: EEGNet                       Model: ShallowNet
                                                                                 Researchers must deal with many degrees of freedom when
                                                   52.3%
                                                                             working with EEG data, and preprocessing is undoubtedly a
                            21.0%
            45.3%                                                    12.3%   key one. If in the medical field the motto “the more, the better”
                                                                             is usually followed, with a large research community devoted
                            15.3%                                    16.3%   to constantly improving the efficacy of automatic pipelines,
                    18.3%                                  19.0%             when it comes to deep learning, things are not so clear-cut.
                                       Raw                                   Thus, the goal of this work was to shed light on the topic and
                                       Filt                                  investigate whether preprocessing changes the performance of
                                       ICA
                                       ICA+ASR                               deep learning models in a relevant way.
                                                                                 While previous research work has demonstrated that DL
                                                                   28.7%     can work with raw data for certain applications, the presented
            55.0%           15.0%
                                                 39.7%                       analysis shows how better results can be achieved if data are
                                                                     11.3%   at least filtered. The same applies for a more intense pre-
                            16.0%
                                                                             processing. While the investigation of specific diseases (e.g.,
                    14.0%                                    20.3%
                                                                             Parkinson’s, Alzheimer’s) can benefit from the addition of
            Model: DeepConvNet                       Model: FBCNet
                                                                             automatic artifact handling techniques, the results indicate that
                                                                             a minimal filtering represents the optimal trade-off between
Fig. 3. Best performing pipeline; results are marginalized by model. The     computational requirements and achieved accuracy (see also
pie-charts report the number of times (in %) a pipeline is better than the   Figure 1 of the supplementary material).
others, over 300 results (6 tasks × 50 folds).
                                                                                 Concerning the interpretation of the results presented in III,
                                                                             it is important to further clarify the relevance of data splitting.
                                                                             As this work aims to find the effects of data preprocessing
C. DeepConvNet
                                                                             on DL performance, extra care is needed when measuring
   Figure 2, Panels C I-II, shows the results for DeepConvNet.               and comparing the performance of deep neural networks. A
Wilcoxon tests shows that Raw is significantly worse than the                properly designed DL application requires separate training,
other three pipelines in the Eye, Parkinson and Alzheimer task;              validation, and independent test sets. Improper data splitting
Raw and Filt are better than the other two in the MMI and in                 can lead to overly optimistic results. For instance, splitting at
the FEP task; Filt is better than the other three pipelines for the          the window level allows EEG windows from the same subject
FEP task; for the Sleep task there are no significant differences            to appear in both training and test sets, introducing bias. Future
between pipelines. The Friedman’ statistic χ2F = 9.0 gives                   windows may end up in the train set, leading to scenarios
statistically significant results at α = 0.05 (p = 0.029, under              where future data predict past events. Additionally, consecutive
χ2 assumption). The average ranks for the four pipelines are:                windows, even if separated in time, can remain highly cor-
RRaw = 3.17, RFilt = 1.17, RICA = 3.0 and RICA+ASR = 2.67,                   related, further skewing results. Subject-specific information
where Filt turns out to be the best performing pipeline. The                 could be present throughout the recording, making windows
maximal difference between average ranks is RFilt-Raw = 2,                   easily predictable and overestimating test metrics (see section
between the Filt and the Raw pipelines.                                      A.3 of the supplementary material). To address this, splitting
                                                                             the data by subject helps to achieve a more unbiased estimate
                                                                             of performance, although the way in which subjects are
D. FBCNet                                                                    allocated in the different sets still affects the performance
   Figure 2, Panels D I-II, shows the results for FBCNet.                    of the model. N-LNSO allows for repeated measures of test
Wilcoxon tests shows that Raw is significantly worse than the                accuracy across different sets, thereby increasing reliability.
other three pipelines in the Eye and Parkinson task; Raw and                     When repeated measures are available, t-tests are often used
Filt are better than the other two in the MMI task; ICA is better            to assess differences between groups. However, Dietterich’s
than the other three pipelines for the Parkinson task; ICA is                work [57] shows that t-tests on k-results from k-fold cross-
better than Raw and Filt for the Sleep task; Raw is better                   validation yield inflated p-values due to underestimated vari-
than ICA and ICA+ASR for the FEP task; for the Alzheimer                     ance. Nadeau and Bengio, 2005 [58] introduced a correction
task there are no significant differences between pipelines. The             factor based on the ratio of samples between training and
Friedman’ statistic χ2F = 3.8 gives not statistically significant            test sets, but their method assumes a constant ratio and
results (p = 0.28, under χ2 assumption). The average ranks for               ignores the validation set, which is not applicable in many DL
the four pipelines are: RRaw = 3, RFilt = 1.67, RICA = 2.83                  applications. In contrast, the Friedman test evaluates relative
and RICA+ASR = 2.5, where Filt turns out to be the best                      ranks of classifier performances rather than numerical differ-
performing pipeline. The maximal difference between average                  ences. Subject splitting combined with N-LNSO provides an
ranks is RFilt-Raw = 1.33, between the Filt and the Raw                      unbiased estimate of median test accuracy, and the Friedman
pipelines.                                                                   test offers realistic p-values for performance differences.
                                                                                 Concerning the results obtained, it is clear that the EEG
                                                                             preprocessing significantly impacts model performance, and

---

DEL PUP et al.: THE MORE, THE BETTER? EVALUATING THE ROLE OF EEG PREPROCESSING FOR DEEP LEARNING APPLICATIONS.                                   9

this degree of freedom must be considered by DL researchers.         level independently from the model considered; inter-task
   For example, when performing the Parkinson’s task with            differences were also found on the largest investigated model,
EEGNet (Figure 2 Panel A-I, task Parkinson), the median              DeepConvNet.
value using raw data is near 50%, while using the ICA pipeline          Furthermore, the analysis highlighted an overall trend char-
the value is around 67%. Again, when performing the Eye task         acterized by raw data generally bringing to underperforming
with EEGNet (Figure 2 Panel A-I, task Eye), the median value         models (always getting last in terms of average ranking)
using raw data is near 80%, while using the Filt pipeline it         and a minimal preprocessing without artifact handling being
reaches almost 100%. Looking at the Wilcoxon signed rank             superior, always ranking first on average. Models do not
test, significant results are found independently from the model     always benefit from richer pipelines, suggesting a potential
considered, confirming what was said. However, the goal of           discriminatory power of EEG artifacts and leaving the ques-
this paper is to go beyond pair-wise comparisons. Considering        tion of which properties the DL-architecture is learning still
an architecture-specific point of view, Friedman’s test does not     unsolved.
always give significant results. Figure 3 clearly demonstrates
that the Filt pipeline gives the best results in more than half of                         VI. ACKNOWLEDGMENT
the splits over the six tasks. The Critical Difference diagrams
in Figure 2 Panels A-D (II), further confirm this, where                Contributions: FDP - Conceptualization, Data Preprocessing
Filt is always ranked first, above the other three pipelines.        (ds004362), Model Training, Writing - Original Draft. AZ
At the same time, Friedman’s test gives significant result           - Conceptualization, Data Preprocessing, Statistical Analysis,
only for DeepConvNet. Consequently, while Filt significantly         Writing - Original Draft. MA - Project Administration, Super-
outperforms the Raw pipeline, it remains unclear whether this        vision. All authors reviewed and edited previous versions of
improvement is due to the inherent superiority of the pipeline,      the manuscript.
the sensitivity of the architecture to EEG preprocessing, or            Code and data availability: code used to produce
other reasons.                                                       both results and figures is available at https://github.com/
   This question can be further investigated in future works         MedMaxLab/eegprepro. All data that support the findings of
with some insights from this paper. First, based on the perfor-      this study are openly available within the OpenNeuro platform.
mances of the Filt pipeline, it is plausible that increasing the        The authors have no competing interests to declare that are
number of tasks, and thus diminishing the critical difference        relevant to the content of this article.
(CD), other architectures will show significance on Friedman’s
test. Consequently, it would confirm the hypothesis that the                                         R EFERENCES
pipeline is better, independently from the task. This would           [1] R. Abiri, S. Borhani, E. W. Sellers, Y. Jiang, and X. Zhao, “A com-
put the problem back to the low-power of Friedman’s test.                 prehensive review of EEG-based brain-computer interface paradigms,”
   At the same time, it would be interesting to understand                Journal of neural engineering, vol. 16, no. 1, p. 011001, 2019.
                                                                      [2] X. Li et al., “EEG based emotion recognition: A tutorial and review,”
the spectral properties of DL-architectures. This could be                ACM Computing Surveys, vol. 55, no. 4, pp. 1–57, 2022.
done by convolving specific input signals with the trained            [3] K. A. I. Aboalayon, M. Faezipour, W. S. Almuhammadi, and S. Mosleh-
kernels. While this is true in general, it is especially useful           pour, “Sleep stage classification using EEG signal analysis: a compre-
                                                                          hensive survey and new investigation,” Entropy, vol. 18, no. 9, p. 272,
for pathology classification tasks, such as Alzheimer’s and               2016.
Parkinson’s, where from a medical point of view, lot of               [4] K. Rasheed et al., “Machine learning for predicting epileptic seizures
attention is put to the Power Spectral Density (PSD) and the              using EEG signals: A review,” IEEE reviews in biomedical engineering,
                                                                          vol. 14, pp. 139–155, 2020.
ratio between power bands. For instance, Alzheimer’s disease          [5] A. M. Maitin, J. P. Romero Muñoz, and Á. J. Garcı́a-Tejedor, “Survey
is associated with increased power in the theta band following            of machine learning techniques in the analysis of EEG signals for
alpha rhythm desynchronization. This analysis could explain               Parkinson’s disease: A systematic review,” Applied Sciences, vol. 12,
                                                                          no. 14, p. 6967, 2022.
why DeepConvNet, is sensitive to preprocessing, which is              [6] Y. Zhao and L. He, “Deep learning in the EEG diagnosis of Alzheimer’s
known to enhance the PSD of the EEG recording by increasing               disease,” in Computer Vision-ACCV 2014 Workshops: Singapore, Singa-
its signal-to-noise ratio.                                                pore, November 1-2, 2014, Revised Selected Papers, Part I 12. Springer,
                                                                          2015, pp. 340–353.
                                                                      [7] A. Craik, Y. He, and J. L. Contreras-Vidal, “Deep learning for electroen-
                       V. C ONCLUSION                                     cephalogram (EEG) classification tasks: a review,” Journal of neural
   In this work, the role of preprocessing in EEG-DL appli-               engineering, vol. 16, no. 3, p. 031001, 2019.
                                                                      [8] Y. LeCun, Y. Bengio, and G. Hinton, “Deep learning,” nature, vol. 521,
cations was investigated. Four preprocessing pipelines with               no. 7553, pp. 436–444, 2015.
different levels of complexity were considered, ranging from          [9] C. P. Da Silva, S. Tedesco, and B. O’Flynn, “EEG datasets for health-
raw data to a richer preprocessing with established artifact              care: a scoping review,” IEEE Access, 2024.
                                                                     [10] L. J. Gabard-Durnam, A. S. Mendez Leal, C. L. Wilkinson, and
handling automated algorithms (e.g., ICLabel, ASR). The                   A. R. Levin, “The harvard automated processing pipeline for electroen-
analysis was performed on six representative tasks that cover             cephalography (HAPPE): standardized processing software for devel-
a wide range of possible clinical and non-clinical use cases,             opmental and high-artifact data,” Frontiers in neuroscience, vol. 12, p.
                                                                          316496, 2018.
using four architectures among the most often used in EEG.           [11] A. Pedroni, A. Bahreini, and N. Langer, “Automagic: Standardized
Performance metrics from 4800 trainings were gathered with                preprocessing of big EEG data,” NeuroImage, vol. 200, pp. 460–473,
an unbiased cross validation strategy and used to look for                2019.
                                                                     [12] (accepted), A. Zanola, F. Del Pup, C. Porcaro, and M. Atzori, “BID-
statistical differences both at the intra-task and the inter-             SAlign: a library for automatic merging and preprocessing of multiple
task level. Significant results were found at the intra-task              EEG repositories,” Journal of Neural Engineering, 2024.

---


## 10                                                                                                        IEEE TRANSACTIONS AND JOURNALS TEMPLATE


[13] M. H. Rafiei, L. V. Gauthier, H. Adeli, and D. Takabi, “Self-supervised    [35] S. S. Kang, T. J. Lano, and S. R. Sponheim, “Distortions in EEG
     learning for electroencephalography,” IEEE Transactions on Neural               interregional phase synchrony by spherical spline interpolation: causes
     Networks and Learning Systems, 2022.                                            and remedies,” Neuropsychiatric Electrophysiology, vol. 1, pp. 1–17,
[14] Y. Roy, H. Banville, I. Albuquerque, A. Gramfort, T. H. Falk, and               2015.
     J. Faubert, “Deep learning-based electroencephalography analysis: a        [36] A. Apicella, F. Isgrò, A. Pollastro, and R. Prevete, “On the effects of
     systematic review,” Journal of Neural Engineering, vol. 16, no. 5,              data normalization for domain adaptation on EEG data,” Engineering
     p. 051001, aug 2019. [Online]. Available: https://doi.org/10.1088/              Applications of Artificial Intelligence, vol. 123, p. 106205, 2023.
     1741-2552/ab260c                                                           [37] F. Del Pup, A. Zanola, L. F. Tshimanga, P. E. Mazzon, and M. Atzori,
[15] N. K. N. Aznan, S. Bonner, J. Connolly, N. Al Moubayed, and                     “SelfEEG: A Python library for self-supervised learning in electroen-
     T. Breckon, “On the classification of SSVEP-based dry-EEG signals via           cephalography,” Journal of Open Source Software, vol. 9, no. 95, p.
     convolutional neural networks,” in 2018 IEEE international conference           6224, Mar. 2024.
     on systems, man, and cybernetics (SMC). IEEE, 2018, pp. 3726–3731.         [38] A. Paszke et al., “Pytorch: An imperative style, high-performance deep
[16] M. A. Almogbel, A. H. Dang, and W. Kameyama, “Eeg-signals based                 learning library,” Advances in neural information processing systems,
     cognitive workload detection of vehicle driver using deep learning,”            vol. 32, 2019.
     in 2018 20th International Conference on Advanced Communication            [39] P. Virtanen et al., “SciPy 1.0: fundamental algorithms for scientific
     Technology (ICACT). IEEE, 2018, pp. 256–259.                                    computing in python,” Nature methods, vol. 17, no. 3, pp. 261–272,
[17] J. Cui, L. Yuan, Z. Wang, R. Li, and T. Jiang, “Towards best practice           2020.
     of interpreting deep learning models for EEG-based brain computer          [40] M. L. Waskom, “Seaborn: statistical data visualization,” Journal of Open
     interfaces,” Frontiers in Computational Neuroscience, vol. 17, 2023.            Source Software, vol. 6, no. 60, p. 3021, 2021.
[18] R. Hefron, B. Borghetti, C. Schubert Kabban, J. Christensen, and           [41] F. Charlier et al., “Statannotations,” Oct. 2022. [Online]. Available:
     J. Estepp, “Cross-participant EEG-based assessment of cognitive work-           https://doi.org/10.5281/zenodo.7213391
     load using multi-path convolutional recurrent neural networks,” Sensors,   [42] V. J. Lawhern, A. J. Solon, N. R. Waytowich, S. M. Gordon, C. P. Hung,
     vol. 18, no. 5, p. 1339, 2018.                                                  and B. J. Lance, “EEGNet: a compact convolutional neural network for
[19] K. Kingphai and Y. Moshfeghi, “On EEG preprocessing role in deep                EEG-based brain–computer interfaces,” Journal of neural engineering,
     learning effectiveness for mental workload classification,” in Human            vol. 15, no. 5, p. 056013, 2018.
     Mental Workload: Models and Applications: 5th International Sym-           [43] R. T. Schirrmeister et al., “Deep learning with convolutional neural
     posium, H-WORKLOAD 2021, Virtual Event, November 24–26, 2021,                   networks for EEG decoding and visualization,” Human brain mapping,
     Proceedings 5. Springer, 2021, pp. 81–98.                                       vol. 38, no. 11, pp. 5391–5420, 2017.
[20] C. J. Markiewicz et al., “The OpenNeuro resource for sharing of            [44] R. Mane, N. Robinson, A. P. Vinod, S.-W. Lee, and C. Guan, “A multi-
     neuroscience data,” eLife, vol. 10, p. e71774, oct 2021.                        view CNN with novel variance layer for motor imagery brain computer
[21] S. R. Sinha et al., “American clinical neurophysiology society                  interface,” in 2020 42nd Annual International Conference of the IEEE
     guideline 1: minimum technical requirements for performing clinical             Engineering in Medicine & Biology Society (EMBC), 2020, pp. 2950–
     electroencephalography,” Journal of Clinical Neurophysiology, vol. 33,          2953.
     no. 4, pp. 303–307, 2016. [Online]. Available: https://doi.org/10.1097/    [45] J. Y. Cheng, H. Goh, K. Dogrusoz, O. Tuzel, and E. Azemi,
     WNP.0000000000000308                                                            “Subject-aware contrastive learning for biosignals,” arXiv preprint
[22] H. Altaheri et al., “Deep learning techniques for classification of             arXiv:2007.04871, 2020.
     electroencephalogram (EEG) motor imagery (MI) signals: A review,”          [46] S. Kunjan et al., “The necessity of leave one subject out (LOSO)
     Neural Computing and Applications, vol. 35, no. 20, pp. 14 681–14 722,          cross validation for EEG disease diagnosis,” in Brain Informatics: 14th

## 2023.                                                                           International Conference, BI 2021, Virtual Event, September 17–19,

[23] Y. Wang, W. Duan, D. Dong, L. Ding, and X. Lei, “A test-retest                  2021, Proceedings 14. Springer, 2021, pp. 558–567.
     resting and cognitive state EEG dataset,” 2022. [Online]. Available:       [47] G. C. Cawley and N. L. Talbot, “On over-fitting in model selection and
     https://doi.org/10.18112/openneuro.ds004148.v1.0.1                              subsequent selection bias in performance evaluation,” The Journal of
[24] A. Miltiadous et al., “A dataset of EEG recordings from: Alzheimer’s            Machine Learning Research, vol. 11, pp. 2079–2107, 2010.
     disease, frontotemporal dementia and healthy subjects,” 2023. [Online].    [48] D. Kingma and J. Ba, “Adam: A method for stochastic optimization,”
     Available: https://doi.org/10.18112/openneuro.ds004504.v1.0.6                   in International Conference on Learning Representations (ICLR), San
                                                                                     Diega, CA, USA, 2015.
[25] C. M. Köllőd, A. Adolf, K. Iván, G. Márton, and I. Ulbert, “Deep
                                                                                [49] F. Wilcoxon, “Individual comparisons by ranking methods,” Biometrics
     comparisons of neural networks from the EEGNet family,” Electronics,
                                                                                     Bulletin, vol. 1, no. 6, pp. 80–83, 1945. [Online]. Available:
     vol. 12, no. 12, 2023.
                                                                                     http://www.jstor.org/stable/3001968
[26] G. Zoumpourlis and I. Patras, “Motor imagery decoding using ensemble
                                                                                [50] H. B. Mann and D. R. Whitney, “On a Test of Whether one of Two
     curriculum learning and collaborative training,” 2024.
                                                                                     Random Variables is Stochastically Larger than the Other,” The Annals
[27] A. P. Rockhill, N. Jackson, J. George, A. Aron, and N. C. Swann,
                                                                                     of Mathematical Statistics, vol. 18, no. 1, pp. 50 – 60, 1947.
     “UC San Diego resting state EEG data from patients with Parkinson’s
                                                                                [51] S. Holm, “A simple sequentially rejective multiple test procedure,”
     disease,” 2021. [Online]. Available: https://doi.org/10.18112/openneuro.
                                                                                     Scandinavian Journal of Statistics, vol. 6, no. 2, pp. 65–70, 1979.
     ds002778.v1.0.5
                                                                                [52] M. Friedman, “The use of ranks to avoid the assumption of normality
[28] J. F. Cavanagh, “EEG: 3-stim auditory oddball and rest in Parkinson’s,”         implicit in the analysis of variance,” Journal of the American Statistical
     2021. [Online]. Available: https://doi.org/10.18112/openneuro.ds003490.         Association, vol. 32, no. 200, pp. 675–701, 1937. [Online]. Available:
     v1.1.0                                                                          https://doi.org/10.1080/01621459.1937.10503522
[29] C. Xiang, X. Fan, D. Bai, K. Lv, and X. Lei, “A resting-                   [53] J. Demšar, “Statistical comparisons of classifiers over multiple data
     state EEG dataset for sleep deprivation,” 2024. [Online]. Available:            sets,” Journal of Machine Learning Research, vol. 7, no. 1, pp. 1–30,
     https://doi.org/10.18112/openneuro.ds004902.v1.0.5                              2006. [Online]. Available: http://jmlr.org/papers/v7/demsar06a.html
[30] D. Salisbury, D. Seebold, and B. Coffman, “EEG: First episode              [54] S. Raschka, “Model evaluation, model selection, and algorithm selection
     psychosis vs. control resting task 2,” 2022. [Online]. Available:               in machine learning,” 2020.
     https://doi.org/10.18112/openneuro.ds003947.v1.0.1                         [55] E. Alshdaifat, D. Alshdaifat, A. Alsarhan, F. Hussein, and S. M. F. S.
[31] A. Delorme and S. Makeig, “EEGLAB: an open source toolbox for                   El-Salhi, “The effect of preprocessing techniques, applied to numeric
     analysis of single-trial EEG dynamics including independent component           features, on classification algorithms’ performance,” Data, vol. 6, no. 2,
     analysis,” Journal of Neuroscience Methods, vol. 134, no. 1, pp. 9–21,          2021. [Online]. Available: https://doi.org/10.3390/data6020011
     2004.                                                                      [56] P. B. Nemenyi, Distribution-free multiple comparisons.          Princeton
[32] A. J. Bell and T. J. Sejnowski, “An information-maximization approach           University, 1963.
     to blind separation and blind deconvolution,” Neural Computation,          [57] T. G. Dietterich, “Approximate statistical tests for comparing
     vol. 7, no. 6, pp. 1129–1159, 11 1995.                                          supervised classification learning algorithms,” Neural Computation,
[33] L. Pion-Tonachini, K. Kreutz-Delgado, and S. Makeig, “ICLabel: An               vol. 10, no. 7, pp. 1895–1923, 10 1998. [Online]. Available:
     automated electroencephalographic independent component classifier,             https://doi.org/10.1162/089976698300017197
     dataset, and website,” NeuroImage, vol. 198, pp. 181–197, 2019.            [58] C. Nadeau and Y. Bengio, “Inference for the generalization error,”
[34] T. R. Mullen et al., “Real-time neuroimaging and cognitive monitoring           Machine learning, vol. 52, no. 3, pp. 239–281, 2003.
     using wearable dry EEG,” IEEE Transactions on Biomedical Engineer-
     ing, vol. 62, no. 11, pp. 2553–2567, 2015.

---

DEL PUP et al.: THE MORE, THE BETTER? EVALUATING THE ROLE OF EEG PREPROCESSING FOR DEEP LEARNING APPLICATIONS.                                         11

             VII. S UPPLEMENTARY M ATERIAL                                                         TABLE IV
                                                                           T RAINING TIME WITH DIFFERENT DATA LOADING STRATEGIES
A. Additional implementation choices
                                                                                                                epoch   training     relative epoch
   This section extends the list of implementation choices. It                     Dataloader
                                                                       #                                         time     time      time gain from
                                                                                      type
covers aspects that are interesting from an engineering point                                                     [s]      [s]     previous pipeline
of view, and expands on others already covered in the main                     basic dataloader
body.                                                                  1         no preload                 5391.89     538499∗        slowest
   1) Reducing the training time: Code optimization plays an                      .mat files
important role in the presented analysis. Considering the large                basic dataloader
number of trainings - nearly 8000, including those performed           2          no preload                1463.94     146584∗        -72.8%
to assess the learning rate - saving even a single second                        .pickle files
for each training easily adds up to hours in total. Since no                 SelfEEG dataloader
new models were implemented for this work, two key factors             3         no preload                     30.47    3083          -97.9%
can influence the time per epoch, and consequently the total                      .mat files
one: 1) how fast data are loaded; 2) how fast mini-batches                   SelfEEG dataloader
are generated. Concerning the first point, BIDSAlign, as a             4          no preload                    11.57    1171          -62.0%
MATLAB® library, stores the preprocessed files in a .mat                         .pickle files
format, which is slower to load compared to other format                     SelfEEG dataloader
commonly used in a Python environment. A simple conversion             5      preload on CPU                    4.58      484          -60.4%
of preprocessed EEG records in .pickle format can lead to a                      .pickle files
huge time gain even if dataloaders do not operate lazily, i.e.,              SelfEEG dataloader
do not preload the entire dataset.                                     6      preload on GPU                    3.58      384          -21.8%
   Concerning the second point, the optimization procedure                       .pickle files
basically summarizes in how a sample is extracted from the             *estimated from a run with less epochs

repository when needed by the dataloader. Three different
scenario may arise. The first consists in the dataloader loading
the entire EEG record each time it needs one of its partitions,      also have different length, one might ask if sample and class
which is obviously inefficient. The second, which is the one         ratios are preserved between the partitions or, formulating
proposed in SelfEEG, is characterized by a good compromise           in another way, if the presented analysis may have been
between computational efficiency and memory allocation. In           influenced by a hypothetical high variability between splits.
short, each time an EEG is loaded, it is kept in memory until           Functions that select which subject to put in a specific set,
a new one is needed. When coupled with the custom sampler            operate under a random seed that can be set a priori. Therefore,
provided by the same library, an optimized procedure can be          results are easily reproducible and can be used to verify the
employed to minimize the number of file loading operations           correct implementation of the N-LNSO strategy and check
while maintaining batch heterogeneity. The third one, also           the variability between splits. Table V summarizes such in-
included in SelfEEG, simply consists in pre-loading the entire       formation. Ratios and percentile ranges refer to pipelines with
dataset as a huge tensor (or a tuple of tensors), making it          the first and last segment removal, i.e., ICA and ICA+ASR.
possible to load each file only once.                                (Pipelines without segment removal, Raw and Filt, gave almost
   The third scenario is certainly the most efficient but requires   identical results, but their summary is not reported here for
a greater amount of RAM memory, even more than the                   simplicity.) As can be seen, variability is limited among all
dataset size if overlapping between windows is applied. If           the 50 partitions per task. The highest difference between the
the preloaded dataset is also entirely moved to the GPU, all         5th and 95th percentile (still acceptable) is achieved by the
the mini-batches device conversions (the classical Pytorch’s         test set class ratios of the Parkinson’s task due to difficulties
“.to(device=‘cuda’)” call) can be skipped.                           in aggregating two datasets with a very different size.
   Overall, it can be concluded that a simple format conversion         3) Why splitting at the subject level is important?: As pre-
and a data preloading procedure (whenever possible) can              sented in the “Data Partition” section of the paper, several
drastically reduce the total run time and allow the execution        practical reasons bring to the choice of an inter-subject evalua-
of a huge number of training in a short amount of time, as           tion, proposed in the form of a variant of the Leave-N-Subject-
required for this experiment. Table IV reports the total and         Out (LNSO). First of all, most of the real-world applications
epoch runtime of six different scenario applied to a 100 epoch       expect models to be used on new subjects rather than on new
training of ShallowNet for the Alzheimer’s classification task,      samples of the same ones. Secondly, it is known that intra-
which is the one with the largest number of samples. It is easy      subject evaluations could end up producing models whose
to see how important this type of optimization steps are.            embeddings are dominated by subject-specific characteristics
   2) Nested Leave-N-Subject-Out split summary: The Nested           that could lead to misleading results: extremely good on
Leave-N-Subject-Out (N-LNSO) cross validation was pro-               subjects already seen but rather poor on unseen ones. However,
posed with the specific purpose of getting an unbiased estimate      one might ask how results can differ between these two
of the centrality measure used for the statistical analysis.         strategies.
However, given that EEG records of different subjects may               To answer this question, an additional set of training with a

---


## 12                                                                                                                                   IEEE TRANSACTIONS AND JOURNALS TEMPLATE


                                                                                     TABLE V
                                      L EAVE N-S UBJECT-O UT SPLITS SUMMARY. M EDIAN VALUES ARE REPORTED WITH THE 5th AND 95th PERCENTILE

                                             Class             Total              Train           Validation          Test                Train          Validation           Test
       Task
                                             Label          Class Ratio           Ratio             Ratio             Ratio            Class Ratio       Class Ratio       Class Ratio

                                                                                                                                           0.500             0.500             0.500
                                       Eyes Closed            0.500
                                                                                   0.717             0.183             0.100          [0.500 - 0.500]   [0.500 - 0.500]   [0.500 - 0.500]
       Eye
                                                                              [0.717 - 0.733]   [0.167 - 0.183]   [0.100 - 0.100]
                                                                                                                                           0.500             0.500             0.500
                                           Eyes Open          0.500
                                                                                                                                      [0.500 - 0.500]   [0.500 - 0.500]   [0.500 - 0.500]
                                                                                                                                           0.504             0.505             0.505
                                           Left Hand          0.505
      Motor                                                                        0.718             0.180             0.103          [0.503 - 0.507]   [0.498 - 0.510]   [0.497 - 0.511]
     Imagery                                                                  [0.716 - 0.727]   [0.178 - 0.188]   [0.094 - 0.104]
                                                                                                                                           0.496             0.495             0.495
                                           Right Hand         0.495
                                                                                                                                      [0.493 - 0.497]   [0.490 - 0.502]   [0.489 - 0.503]
                                                                                                                                           0.507             0.492             0.488
                                            Control           0.505
                                                                                   0.720             0.177             0.099          [0.473 - 0.528]   [0.433 - 0.568]   [0.359 - 0.666]
     Parkinson
                                                                              [0.700 - 0.744]   [0.157 - 0.204]   [0.092 - 0.110]
                                                                                                                                           0.493             0.508             0.512
                                           Parkinson          0.495
                                                                                                                                      [0.472 - 0.527]   [0.432 - 0.567]   [0.334 - 0.641]
                                                                                                                                           0.347            0.342              0.347
                                            Control           0.347
                                                                                                                                      [0.331 - 0.359]   [0.307 - 0.43]    [0.304 - 0.384]
                                      Frontotemporal                               0.717             0.183             0.102               0.237             0.239             0.239
     Alzheimer                                                0.237
                                         Dementia                             [0.699 - 0.745]   [0.158 - 0.196]   [0.078 - 0.117]     [0.224 - 0.246]   [0.195 - 0.266]   [0.162 - 0.324]
                                                                                                                                           0.416             0.427             0.428
                                           Alzheimer          0.417
                                                                                                                                      [0.399 - 0.433]   [0.358 - 0.462]   [0.315 - 0.485]
                                                                                                                                           0.500             0.503             0.500
                                            Control           0.500
   Sleep                                                                           0.717             0.185             0.099          [0.498 - 0.503]   [0.488 - 0.505]   [0.480 - 0.508]
 Deprivation                                                                  [0.707 - 0.731]   [0.170 - 0.185]   [0.090 - 0.114]
                                             Sleep                                                                                         0.500             0.497             0.500
                                                              0.500
                                            Deprived                                                                                  [0.497 - 0.502]   [0.495 - 0.512]   [0.492 - 0.520]
                                                                                                                                           0.492             0.456             0.493
       First                                Control           0.486
                                                                                   0.721             0.179             0.098          [0.469 - 0.499]   [0.442 - 0.551]   [0.425 - 0.508]
      Episode
                                                                              [0.710 - 0.726]   [0.177 - 0.186]   [0.096 - 0.112]
     Psychosis                                                                                                                             0.508             0.554             0.507
                                              FEP             0.514
                                                                                                                                      [0.501 - 0.531]   [0.449 - 0.558]   [0.492 - 0.575]

                                               splitting strategy comparison                              hold out partition strategy at the sample level was performed.
                                                best configuration per task
                                                                                                          In particular, each split was created by firstly selecting a
                                                                                                          random portion of consecutive windows (samples) from each
                               100

## 95                                                                        dataset’s EEG record, which were included in the test set;


## 90                                                                        then, by allocating the remaining samples in the training and


## 85                                                                        validation sets in such a way that no adjacent windows can be

                                80

       Balanced Accuracy (%)
                                                                                                          found between the training and test set. This split was repeated
                                75                                                                        50 times with different seed
                                70

## 65                                                                                                  seedi = ⌊83136297/i⌋

                                60

## 55                                                                        with i ∈ [1, 50] in order to replicate the same number of


## 50                                                                        partitions of the N-LNSO procedure proposed in the paper.

                                45
                                                                                                             Figure 4 shows how different results are when changing
                                40

## 35          subject split                                                 the splitting strategy from a subject to a sample level. Subject


## 30          sample split                                                  split results refer to those achieved with the best configuration

                                25                                                                        (model + pipeline) when using the Nested Leave-N-Subject-
                                     Eye        MMI     Parkinson Alzheimer     Sleep     FEP
                                                               Task                                       Out method, while sample split results refer to those achieved
                                                                                                          with the same best configuration but using the sample-based
Fig. 4. Comparison of results between a subject level splitting strategy
and a sample level one. Subject split results refer to those achieved with
                                                                                                          splitting procedure described above.
the best configuration (model + pipeline) when using the Nested Leave-                                       As can be seen, if the model is allowed to see a portion of
N-Subject-Out method. Sample split results refer to those achieved with                                   EEG from each subject, its prediction are most of the times
the same best configuration but using a splitting procedure at the sample                                 almost perfect when seeing another portion of the same record.
level, i.e., by assigning samples from the same subject to both training,
validation, and test sets.                                                                                This would have created unrealistic results both in terms of
                                                                                                          model capabilities and rank between different preprocessing
                                                                                                          pipelines.

---

DEL PUP et al.: THE MORE, THE BETTER? EVALUATING THE ROLE OF EEG PREPROCESSING FOR DEEP LEARNING APPLICATIONS.   13

B. Do the results change when using another metric?
   This section shows how different evaluation metrics affect
the significance of the Friedman’s test χ2F ; results are just
reported as significant (∗) if the statistic χ2F ≥ 7.6, which
is the tabulated Friedman’ statistic for k = 4, N = 6.
As reported in Table VI, except for precision weighted, the
significance is found only in DeepConvNet for all the other
metrics considered.

                             TABLE VI
      F RIEDMAN ’ S TEST χ2
                          F VALUES FOR DIFFERENT METRICS .

     Metric     EEGNet    ShallowNet   DeepConvNet   FBCNet
   Unbalanced
                  3.0        3.8         11.4 (∗)      4.2
    accuracy
    Balanced
                  1.8        4.2         8.8 (∗)       3.8
    accuracy
    F1-score
                  3.8        4.2         12.2 (∗)      4.2
    weighted
    Precision
                  4.6        4.2           7.4         4.2
    weighted
     Recall
                  3.0        3.8         11.4 (∗)      4.2
    weighted
    Cohen’s
                  3.0        4.2         11.0 (∗)      4.2
     Kappa

C. Task marginalization
   This section provides an alternative visualization of the
results presented in Section III, Figure 2, of the main body.
While the main objective of the article is evaluating the effect
of preprocessing using different pipelines, using the six tasks
as evidence, in Figure 5 results are instead marginalized by
task. This visualization helps those who want to perform one
of the presented tasks with deep learning strategies. If the
preprocessing pipeline is decided a priori, then the reader can
see which architecture gives the best performance. Instead, if
the architecture is decided a priori, then the reader can see
which preprocessing pipeline gives the best performance.

---


## 14                                                                                                                                                                 IEEE TRANSACTIONS AND JOURNALS TEMPLATE


                                                               Task: Eye                                                                                                       Task: MMI
                                                                                                            (A)                                                                                                   (B)

                                       ****             ****                      ****
                                         ****          **                  ****                        ****                                      ****                 ****
                           100              ****                                                                                         100        ****                ****                ****             ****
                                 ***                                                                                                                                                       **                   ****
                                                                                                                                          95 **** **** ****            **

     Balanced Accuracy %                                                                                           Balanced Accuracy %
                            95                                                                                                                                             ****               ****         ****
                            90                                                                                                            90                                                ****             ****
                            85                                                                                                            85                                            **** ****                 ****
                            80                                                                                                            80
                            75                                                                                                            75
                            70                                                                                                            70
                            65                                                                                                            65
                            60                                                                                                            60
                            55                                                                                                            55
                            50                                                                                                            50

## 45           EEGNet                                                                                           45         EEGNet

                            40                                                                                                            40

## 35           ShallowNet                                                                                       35         ShallowNet


## 30           DeepConvNet                                                                                      30         DeepConvNet


## 25           FBCNet                                                                                           25         FBCNet

                            20                                                                                                            20

## 15         Raw             Filt                       ICA           ICA+ASR                                   15     Raw                  Filt                       ICA      ICA+ASR

                                                                   Pipelines                                                                                                    Pipelines
                                                          Task: Parkinson                                                                                                Task: Alzheimer
                                         EEGNet                                                             (C)                                    EEGNet                                                         (D)
                                         ShallowNet                            ****                                                                ShallowNet
                                         DeepConvNet                         ****                 ***                                              DeepConvNet
                                         FBCNet                                ****                 ****                                           FBCNet
                           100                                **           **** ****            **       **
                                                                                                                                         100

     Balanced Accuracy %                                                                                           Balanced Accuracy %
                            95                                                                                                            95     ****
                            90                                                                                                            90       ****                                           **            **
                            85                                                                                                            85          ****                              ****
                            80                                                                                                            80
                            75                                                                                                            75
                            70                                                                                                            70
                            65                                                                                                            65
                            60                                                                                                            60
                            55                                                                                                            55
                            50                                                                                                            50
                            45                                                                                                            45
                            40                                                                                                            40
                            35                                                                                                            35
                            30                                                                                                            30
                            25                                                                                                            25
                            20                                                                                                            20

## 15         Raw             Filt                       ICA           ICA+ASR                                   15     Raw                  Filt                       ICA      ICA+ASR

                                                                   Pipelines                                                                                                    Pipelines
                                                              Task: Sleep                                                                                                      Task: FEP
                                         EEGNet                                                             (E)                                    EEGNet                                                         (F)
                                         ShallowNet                                                                                                ShallowNet
                                         DeepConvNet                                                                                               DeepConvNet
                                         FBCNet                                                                                                    FBCNet
                                                                                  ****
                           100                                                    ****               ****                                100

     Balanced Accuracy %                                                                                           Balanced Accuracy %
                            95                                                           ****         **                                  95                            ***
                            90                                             ****                             ****                          90                   ****                                 ***         **
                            85                                                                  **                                        85                                 ****                ****     **
                            80                                                                                                            80            **
                            75                                                                                                            75                                                **
                            70                                                                                                            70
                            65                                                                                                            65
                            60                                                                                                            60
                            55                                                                                                            55
                            50                                                                                                            50
                            45                                                                                                            45
                            40                                                                                                            40
                            35                                                                                                            35
                            30                                                                                                            30
                            25                                                                                                            25
                            20                                                                                                            20

## 15         Raw             Filt                       ICA           ICA+ASR                                   15     Raw                  Filt                       ICA      ICA+ASR

                                                                   Pipelines                                                                                                    Pipelines

Fig. 5. Panels A to F shows the balanced accuracies for the 4 models and for the 4 pipelines investigated. Results are marginalized by tasks,
which are: in Panel A, Eye, in Panel B MMI, in Panel C Parkinson, in Panel D Alzheimer, in Panel E Sleep and in Panel F FEP. Asterisks indicates
significant results from Wilcoxon’s signed rank tests, performed within the same pipeline: (∗∗∗∗) p < 0.0001; (∗∗∗) p < 0.001; (∗∗) p < 0.01
and (∗) p < 0.05. Results are Holm corrected, for multiple comparison within the same pipeline.

---