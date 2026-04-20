---
citation_key: "KyriakiEtAl2024"
title: "A Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment"
authors: "Konstantina Kyriaki; Dimitrios Koukopoulos; Christos Fidas"
year: 2024
doi: "10.1109/access.2024.3360328"
arxiv_id: ""
journal: "IEEE Access"
source: "publisher PDF [user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 4.7
cluster: "eeg_preprocessing_expert"
pdf_file: "full_pdf/Kyriaki2024.pdf"
---

# A Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

**Authors**: Konstantina Kyriaki, Dimitrios Koukopoulos, Christos Fidas
**Year**: 2024
**Journal/Venue**: IEEE Access
**DOI**: [10.1109/access.2024.3360328](https://doi.org/10.1109/access.2024.3360328)

> **Screening**: Tier 1 · composite 4.7 · cluster `eeg_preprocessing_expert` · EEG preprocessing methods survey (cognitive load) — recent comprehensive survey.

---

## Full Text (extracted from PDF)

Received 1 December 2023, accepted 23 January 2024, date of publication 30 January 2024, date of current version 16 February 2024.
Digital Object Identifier 10.1109/ACCESS.2024.3360328

A Comprehensive Survey of EEG Preprocessing
Methods for Cognitive Load Assessment
KONSTANTINA KYRIAKI                        1 , DIMITRIOS KOUKOPOULOS                               2 , AND CHRISTOS A. FIDAS                1

## 1 Department of Electrical and Computer Engineering, University of Patras, 265 04 Patras, Greece


## 2 Department of History and Archaeology, University of Patras, 265 04 Patras, Greece


Corresponding author: Konstantina Kyriaki (up1070027@upatras.gr)
This work was supported by the Hellenic Foundation for Research and Innovation (HFRI) through the 2nd Call for proposals for H.F.R.I.
Research Projects to Support Faculty Members and Researchers, under the project ‘‘Electroencephalography and Eye Gaze driven
Framework for Intelligent and Real-Time Human Cognitive Modelling (CogniX),’’ under Grant 3849. The publication of the article in open
access mode was financially supported by HEAL-Link Greece.

  ABSTRACT Preprocessing electroencephalographic (EEG) signals during computer-mediated Cognitive
  Load tasks is crucial in Human-Computer Interaction (HCI). This process significantly influences subsequent
  EEG analysis and the efficacy of Artificial Intelligence (AI) models employed in Cognitive Load
  Assessment. Consequently, it stands as an indispensable procedure for developing dependable systems
  capable of adapting to users’ cognitive capacities and constraints. We systematically analyzed fifty-seven
  (57) research papers on computer-mediated Cognitive Load EEG experiments published between 2018 and

## 2023. The preprocessing methods identified were multiple, controversial, and strongly dependent on the

  particularities of each experiment and the derived experimental dataset. Our investigation involved the
  meticulous classification of preprocessing methods based on distinct parameters, namely the degree of user
  intervention, the noise level, and the subject pool size. Particular attention was paid to semi-automated
  denoising technology since conventional methods, advanced approaches, and standardized pipelines
  overwhelm research, but no optimum solution is available yet. This survey is anticipated to provide a valuable
  contribution to the rising demand for an efficient and fully automated preprocessing approach in EEG-based
  computerized Cognitive Load experiments.

  INDEX TERMS Cognitive load, denoising, electroencephalography, preprocessing, real-time human
  cognitive modelling, user studies, working memory.

I. INTRODUCTION                                                                                    distorting the actual signal triggered by neuronal activ-
Preprocessing is a vital step in analyzing EEG signals,                                            ity [1]. Preprocessing is a flexible process combining
enhancing the quality and reliability of the experimental                                          several techniques with advantages and disadvantages. Many
data before further analysis and interpretation. It involves a                                     standardized semi-automated and fully automated pipelines
series of carefully designed procedures to prepare raw data                                        have been suggested in the literature [2], [3], [4], [5], [6],
for further processing and remove noise, artifacts, and other                                      [7], [8], [9], [10]; however, there is no consensus on the
elements that may obscure the underlying neural activity of                                        optimal approach, method, or protocol. In light of the strong
interest. By preparing the signal in this manner, researchers                                      dependency of preprocessing on the nature of the problem and
can improve the accuracy of subsequent feature extraction                                          its variations across different research areas, we undertake a
techniques and the overall performance of the AI models used                                       comprehensive analysis of Cognitive Load assessment within
in Cognitive Load Assessment.                                                                      the HCI field.
   Consequently, preprocessing involves data organization                                             Similarly, the definition of artifacts and noise also depends
and denoising, that is, cleaning data from noise without                                           on the nature of the problem [11]. In general, artifacts are
                                                                                                   non-neuronal factors that degrade the quality of EEG signals,
   The associate editor coordinating the review of this manuscript and                             obscure analysis, and bias interpretations. In particular, they
approving it for publication was Larbi Boubchir             .                                      can eliminate the classification accuracy, distort BCI devices,

## 2024 The Authors. This work is licensed under a Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 License.


## 23466                                                For more information, see https://creativecommons.org/licenses/by-nc-nd/4.0/                         VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

and make the diagnosis of brain disorders difficult [12]. They                   Cognitive Load [33], described in detail the preprocessing
can be classified into internal and external artifacts [13].                     stage [34], [35]. However, to the best of our knowledge,
   Internal artifacts originate from unwanted physiological                      none of the documented works is specified in reviewing
signals. In this study, ocular and myogenic artifacts prevailed.                 the EEG preprocessing approaches in the context of the
Ocular artifacts, such as eye blinks, eye saccades, and                          cognitive effort required by a user to accomplish a specific
eye movements, are captured mostly by frontal electrodes.                        computerized task.
Muscle artifacts originate from any type of body muscle.                            This paper begins by presenting the background theory
Head and body movements such as clenching, chewing,                              concerning EEG signal preprocessing methods. A two-tier
swallowing, talking [12], scratches on the head, sneezes [14],                   categorization of signal preprocessing methods for Cognitive
and cardiac pulse (1,2 Hz) comprise muscle movements.                            Load assessment is adopted, specifically a) semi-automated
Myogenic artifacts contaminate Cognitive Load experiments,                       preprocessing and b) fully-automated preprocessing. Given
and their removal is challenging [15]. Other internal artifacts                  the significance of the semi-automated preprocessing,
include respiration and sweating.                                                we comprehensively examined it across three dimensions:
   External artifacts are triggered by environmental factors.                    a) basic preprocessing methods, b) advanced denoising
They incorporate electromagnetic interference such as line                       methods encompassing the time-frequency domain, spatial
noise 50/60 Hz, radio frequency from nearby devices [12],                        domain, Blind Source Separation algorithms, deep learning
[16], equipment malfunction artifacts such as improper con-                      algorithms, and hybrid denoising techniques, and c) stan-
tact of the EEG leads, positional drift of the leads with time,                  dardized preprocessing approaches. Next, we discuss the
slow drifts at the skin/electrolyte/electrode interface [17],                    motivation for conducting this survey and outline research
impedance variations [18], and high-impedance electrodes                         questions. A thorough analysis of the findings for each
that result in strong fluctuations and bad channels [19].                        research question is then introduced. The paper concludes
   To describe the level of mental effort while process-                         with a comprehensive discussion of the main findings, future
ing information, the terms ‘‘Cognitive Load’’, ‘‘Mental                          directions, and limitations.
Workload’’, and ‘‘Cognitive Workload’’ are often used
interchangeably. They are all interrelated but are placed                        II. THEORETICAL BACKGROUND
in different contexts and stem from different theories.                          A. SEMI-AUTOMATED PREPROCESSING
‘‘Cognitive Load’’ stems from the Cognitive Load Theory                          The semi-automated preprocessing protocol is shaped by
(CLT), a learning theory whose objective is to elucidate                         the researcher’s input. The researcher possesses a significant
how the load of learning tasks can impact students’                              degree of autonomy to visually inspect the recorded EEG
capacity to comprehend new information and effectively                           signals and define the necessary steps and parameters
construct knowledge. When processing new information,                            for their unique preprocessing pipeline. Semi-automated
students handle it differently from information already stored.                  preprocessing extends from a fundamental cleaning and
Intrinsic and extraneous are the two basic types of Cognitive                    organization of raw EEG data to sophisticated denoising
Load. Intrinsic cognitive load is the essential load required                    solutions that operate beyond basic cleaning and remove
for learning and cannot be altered. Conversely, extraneous                       complex patterns. Filtering, segmentation, manual noise
cognitive load is unproductive for learning and can be                           rejection, and averaging are some of the methods employed
modified, for instance,by environmental distractions [20].                       to perform basic preprocessing. More advanced approaches,
   The terms ‘‘Mental workload’’ and ‘‘Cognitive workload’’                      such as Blind Source Separation (BSS), Empirical Mode
are employed by the Multiple Resource Theory (MRT),                              Decomposition (EMD), Deep learning, and hybrid solutions,
which centers around workplace performance and engage-                           have enriched the quiver of denoising options, resulting in
ment in multitasking activities within a working environment.                    a higher signal-to-noise ratio. Yet, standardized solutions
This theory presents a cube model that illustrates the mental                    greatly contribute to the overall semi-automated preprocess-
resources needed, their intersections, and their distribu-                       ing of the EEG signal. In essence, the researcher’s individual
tion across different stages, codes, modalities, and visual                      choices determine the signal quality and affect interpre-
channels [21].                                                                   tations in subsequent analysis. Although semi-automated
   EEG preprocessing approaches have been discussed across                       preprocessing is subjective, time-intensive, and requires
various contexts exploring the functioning of the brain, such                    experience and experimentation, it has played a prominent
as neuroscience and cognitive science [22], [23], [24], [25],                    role in Cognitive Load research. Next, we provide a
[26], [27]. The performance of a range of preprocessing                          concise overview of commonly employed semi-automated
methods has been evaluated in bench-marking studies [10],                        preprocessing techniques.
[28], [29], [30]. Some reviews have been particularly focused
on removing movement [31], muscle [15], or physiological                         1) SEMI-AUTOMATED BASIC PREPROCESSING
(ocular, muscle, cardiac) artifacts [12]. Moreover, noise                        Several conventional methods exist that organize the raw
decontamination research in the Brain-Computer Interface                         EEG data, such as resampling, re-referencing, and seg-
(BCI) domain is broad [32]. Comprehensive reviews on the                         mentation. Researchers use resampling to either increase
entire EEG signal analysis, specifically on the assessment of                    (upsampling) or decrease (downsampling) the number of data
VOLUME 12, 2024                                                                                                                          23467

---

                                                 K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

points in EEG data. This is done to facilitate frequency recon-        frontalis muscles may range from [40-80Hz], [50-60Hz], [30-
struction for further analysis or to reduce computer resource          40Hz] respectively [15] (for a very informative presentation,
demands related to storage and processing speed [36].Re-               see [41]). For noisy epochs, the thresholds are determined
referencing is employed to improve the interpretation of               based on the amplitude, time, or standard deviation from the
recorded EEG signals. After data acquisition, the reference            mean. Other types of thresholds are used to determine bad
site can be altered to give the researcher a different option.         channels or noisy participants’ data.
Any other channel or scheme can be selected for re-reference.             Filtering has been thoroughly examined for denois-
The new reference signal is calculated and subsequently                ing [29]. Using the percentage of significant channels as a
subtracted from each channel [17]. The most popular                    data quality metric, filtering is evaluated as the most impor-
re-referencing approach is the Common Average Reference                tant preprocessing step [10]. This can improve the Signal-to-
(CAR), which is the average of all the channels. According             Noise ratio and facilitate analysis [42]. Filtering is necessary
to an experiment cited by Lahane et al., CAR is the optimal            for Event-Related Potentials (ERPs). Disregarding filtering
reference and achieves a high classification accuracy [1].             may decrease the statistical power [40, Chapter 4]. Various
Moreover, a study assessing functional Brain-Heart Interplay           filtering approaches have been proposed in the literature.
(BHI) compared CAR with mastoid average, Laplacian                     Common approaches, such as the Median filter, Savinsky-
reference, Cz reference, and the Reference Electrode Stan-             Golay Filter, and adaptive filtering, have been frequently
dardization Technique (REST) and concluded that CAR was                applied to smooth noisy EEG signals. A Median Filter is a
more consistent. It is independent of specific scalp regions           non-linear filter that is effective for denoising. It is easy to
and experimental alterations [37]. Furthermore, it is reliable         implement and has low area and power requirements [43].
for identifying artifacts that equally influence all channels,         The Savinsky-Golay Filter uses convolution to smooth the
such as line noise [3]. In addition to its dependence on the           signal by determining the window size and polynomial-order
number and position of the active electrodes, CAR may affect           parameters [44]. Moreover, Wiener filters eliminate the mean
the spectral analysis. Nevertheless, it is proposed as the most        square error between the desired signal and its estimate [22].
appropriate choice among the existing methods [37].Segmen-             It requires calibration, and it is not adequate for online
tation divides the original EEG data into segments. These              applications [22]. Yet, no reference signal is required [24].
segmented portions, referred to as epochs, have different              Contrariwise, adaptive filtering uses a reference signal and
durations and alignments on specific events, depending on              subtracts it from the raw EEG signal. The least mean square
the experimental design. They may overlap and encompass                (LMS) method and recursive least square (RMS) method
events within their time frame, such as stimulus presentations         are popular adaptive filtering algorithms. [24]. However,
or participants’ responses. They can be created by combining           it performs worse than the Wiener filter. In addition, multi-
channels from various brain regions [38]. Segmentation is              step filtering is an interesting approach. It includes nine
commonly used as it makes the signal more amenable to                  band-pass filters followed by spatial filtering. Recently,
analysis.                                                              a motor imagery experiment used a refined two-step filtering
   In addition to organizing EEG data, traditional denoising           method based on gradient-weighted class activation mapping
approaches are employed to clean the EEG data. These                   (Grad-CAM). In the first step, raw EEG data were fed
approaches include manual denoising, filtering, baseline               into a Convolutional Neural Network (CNN). The resulting
correction, detrending, interpolation, regression, and aver-           Grad-CAM data were used to determine filtered frequencies.
aging. Manual denoising is cumbersome and subjective,                  In the second stage, the filtered data were fed into the
and it may lead to the loss of valuable data segments                  CNN. More stable training data were extracted, and the
and reduction of the statistical power of the data [39].               classification performance was high. Moreover, it was proved
However, it contributes significantly to preprocessing [40,            robust among different subjects. This promising denoising
Chapter 7]. Researchers visually examine signal waveforms,             approach was proposed for denoising EEG signals across
spectrograms, and topographic maps to identify artifacts.              contexts because the filtering range is determined by the
Eye blinks and saccades induce large and transient artifacts           performance of the network [45]. In general, filtering strongly
with high amplitude in the signal. EEG activity in the                 impacts the signal and requires further consideration. It may
gamma band (30-100Hz) can cause similar effects, leading to            distort the signal [42] and cause misinterpretations [40].
misinterpretations [19]. Ocular artifacts, such as eye blinks,         EEG data vary across participants [10] and experiments
eye saccades, and eye movements, are primarily captured                requiring different filtering implementations. Filter design
by frontal electrodes. Cardiac activity results in small and           and customization are time-consuming and require expertise.
constant artifacts [33]. Muscle artifacts affect EEG signals           An effective denoising filter requires the specification of
differently depending on the muscle, its contraction level,            various parameters, such as the domain of the filter response,
and the participant’s sex. They exhibit a wide frequency               type of impulse response (FIR/IIR), type of frequency
spectrum [28]. The firing of muscle fibers may induce                  response, transition bandwidth, roll-off, filter order, and
frequencies from 7 to 20Hz [19], striated muscles can                  cut-off frequency [42]. An optimal and automated filtering
extend from 20Hz to 300Hz, and the temporal, masseter, and             procedure across studies remains an ongoing debate [29].


## 23468                                                                                                                              VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

   Baseline correction often focuses on correcting DC offset.                    hard thresholding demonstrated optimal performance [50].
Usually, a time interval, often before stimulus presentation,                    Various decomposition levels, between 1 and 9, have been
is specified as a baseline and used to correct the waveform                      employed [53], [54], [55]. In EEG denoising, the Discrete
upward or downwards [46], [40, Chapter 2.7]. The effective-                      Wavelet Transform (DWT) has been frequently applied [24].
ness of baseline correction in data quality is disputed. It may                  In this method, the signal is decomposed at different levels,
not result in a higher data quality and may be substituted by                    and the mother wavelet function is dilated by powers of
a high-pass filter [10]. Another simple denoising technique                      two [26].
is Detrending, where a smoothing function is fitted and                             Empirical Mode Decomposition (EMD) is a data-driven
subtracted from the signal. By determining the function                          denoising method. It decomposes the signal into intrinsic
parameters, researchers can select the type of trends they                       mode functions (IMFs), applying a sifting process. The
want to reject [17]. The rejection of contaminated data                          extraction of an IMF is an iterative procedure where upper
portions may lead to discontinuities and loss of essential                       and lower envelopes are constructed through interpolation
information [11]. A solution is Interpolation, which recreates                   of minimum and maximum points. The mean of the
a rejected portion of the data from the remaining healthy data                   envelopes is subtracted from the input signal. When the
[40, Chapter 7.5]. A threshold is necessary to differentiate                     minimum and maximum points are equal or differ by one,
the data segments for either rejection or interpolation.                         and the mean of the envelopes at all points is zero, the
The interpolation of channels with a threshold of four                           iteration stops, and an IMF is extracted and subtracted
standard deviations more line noise than the average line                        from the input signal. The algorithm ends when the signal
noise of all channels improved the overall quality of the                        becomes a monotonic function [56]. EMD is flexible and
EEG signal [10]. Another classical denoising technique is                        efficient and performs better than WT. The Cubic Spline
Regression. It involves the calculation of artifact propagation                  Interpolation and the Akima Spline Interpolation have been
coefficients, which are subsequently subtracted from the                         performed highly for eye blink removal. However, EMD is
raw signal to mitigate their impact. Regression algorithms                       not recommended for signals that exhibit abrupt changes
are simple but require one or more reference channels                            or sudden shifts [26]. In addition, it is not recommended
and suffer from bidirectional contamination. One limitation                      for real-time scenarios, especially for large datasets, due to
is that it is effective for denoising the EEG signal only                        the computer demands during interpolating data points and
from ocular artifacts [12], [23], [47]. Averaging is another                     constructing the envelopes [56].
commonly employed denoising technique. It diminishes
random fluctuations caused by noise and enhances the signal-                     b: SPACIAL DOMAIN
to-noise ratio when noise overlaps with the signal of interest.                  Signal Space Projection (SSP) decomposes signal into sepa-
Several studies have integrated it into their preprocessing                      rate spacial components. The amplitude of these components
pipelines, primarily to extract features such as ERPs by                         may change in the time domain, but their spatial characteris-
recording repeated trials of the same task and then averaging                    tics remain constant. The method is based on the hypothesis
the extracted epochs. It does not depend on thresholding like                    that the subspace of the true EEG signal differs from the noisy
signal decomposition methods. However, time misalignment                         subspace. PCA has been widely used to calculate the noisy
and individual differences resulting in different epochs can                     subspace. SSP causes spacial distortions that may obstruct
minimize the accuracy of the averaging method [48], [49].                        further analysis. Source Informed Reconstruction (SIR) has
                                                                                 been effectively used to minimize such distortions [12], [57].
                                                                                    Beamforming is a robust, spatial filtering denoising tech-
2) SEMI-AUTOMATED ADVANCED DENOISING TECHNIQUES                                  nique offered by various EEG analysis software toolboxes.
a: TIME-FREQUENCY DOMAIN                                                         Beamforming algorithms calculate the contribution of a
Wavelet Transform (WT) is an advanced denoising method                           specific location to the space where measurements are done
that decomposes the EEG signal into wavelet coefficients                         by strengthening the signal of this specific location and
in the time-frequency domain by shifting and dilating the                        weakening the signal of the remaining areas. A vector
mother wavelet function. The artifactual signal is rejected                      beamformer calculates output along the three directions,x,
using a threshold, and the clean signal is reconstructed.                        y, and z, whereas a scalar beamformer calculates output
The user must specify the mother wavelet function, the                           only for the orientation identified by the forward field. For
threshold algorithm, and the level of decomposition [26].                        EEG data, the Common Average Reference is recommended.
For a cognitive task, the Discrete Meyer (dmey) function                         The beamforming technique is a data-driven method that
proved its denoising efficiency among forty-six (46) mother                      does not require a priori specification of the location or
wavelet functions [50]. Regarding thresholding, there is no                      configuration of artifacts. It performs highly when artifacts
consensus. Hard thresholding causes discontinuity, while                         have different spatial characteristics from the signal of
soft thresholding suffers from deviation issues. Hence, novel                    interest. In addition, it is efficient in denoising signal
approaches, such as grand-based adaptive algorithms and                          from external artifacts. Yet, beamforming is ineffective
functions related to the decomposition level, have been                          for correlated sources, and choosing the most appropriate
introduced [51], [52]. Particularly for cognitive tasks, Rigsure                 algorithm remains elusive [12], [58], [59].

VOLUME 12, 2024                                                                                                                           23469

---

                                                 K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

c: BLIND SOURCE SEPARATION (BSS)                                       than the Wavelet transform, but it is recommended for
A substantial section in the field of denoising is Blind               datasets with a variety of artifact morphology [12]. ASR
Source Separation (BSS) algorithms. They can denoise                   [65] can be performed offline or online. Initially, clean
signals without prior knowledge of the source and traits               epochs are defined as a reference. Then, it decomposes
of each artifact [60] but require data from many channels.             the signal into PCs according to that reference. It aims
Yet, some single-channel versions, such as single-channel              to minimize transient artifacts with a large amplitude. The
ICA, have been explored [61]. The dominant BSS algo-                   burst cut-off parameter is specified. A small value leads to
rithms are Independent Component Analysis (ICA), Principal             highly aggressive artifact removal, whereas a larger value
Component Analysis (PCA), Canonical Correlation Analysis               results in less aggressive artifact removal [29]. It is powerful,
(CCA), Morphological Component Analysis (MCA) [12],                    with optimal cut-off parameters in the range of [20,30], and
[24], [47], Artifact Subspace Reconstruction (ASR) [11], and           removes more internal artifacts than neuronal activity [66].
Spatio-Spectral Decomposition (SSD). The optimal choice is             Moreover, it requires less computational resources, is faster
defined by the type of captured data [15].                             than ICA, and is preferred for online denoising [11]. Finally,
   ICA decomposes EEG signal into temporally independent               SSD generates components by increasing the power at the
sources (Independent Components - ICs). Noisy ICs are                  frequency of interest and minimizing the power and noise
manually or automatically detected and rejected or corrected.          at the neighboring frequencies. The SSD performs better
ICA performs well, and it has been widely adopted across               than the ICA-driven SOBI algorithm, requiring only a few
contexts. However, it requires a large amount of data and may          milliseconds to run. It is applicable even for 1:10 SNR [67].
result in valuable data loss owing to the removal of whole
artifactual ICs [26]. Moreover, the manual detection and               d: DEEP LEARNING
removal of ICs is time-consuming, subjective, and requires             Finally, the innovative application of deep learning on denois-
expert knowledge [11]. Even when automated algorithms                  ing is promising. Deep Learning, computationally, imitates
are employed for the detection and rejection/correction                the behavior of the brain to learn from a large amount of data.
of ICs, ICA has certain limitations. If there are more                 It has gained a lot of attention in a variety of contexts, such
time-independent sources than the active electrodes, signal            as image and language processing, motor imagery methods,
decomposition into ICs is not applicable [39]. In addition,            EEG reconstruction, and creation [68], automatic detection
they may have under- or over-clean artifacts [62]. Manual              of alcoholism [69], and epileptic seizures [70], because it
detection and rejection or correction of noisy ICs is                  seems to outperform state-of-the-art methods [71]. Recently,
cumbersome. To address this, a range of algorithms have been           it has been effectively employed for denoising [72]. It is less
developed for automatic detection (e.g., Infomax-Runica,               time-consuming and can handle much data [73]. Moreover,
FastICA, SOBI, and AMICA) and rejection or correction                  it is flexible once trained and can cope with non-linear and
of ICs (e.g., ICLabel, Multiple Artifact Rejection Algorithm           non-stationary artifacts [68]. A major limitation is the large
(MARA)) [12]. Runica, namely the automated versions of                 amount of data required for training [28].
Infomax, FastICA, SOBI, AMUSE, and JADE, have similar                     Convolutional Neural Networks (CNNs), a subset of deep
denoising performances for myogenic artifacts [15]. Overall,           learning models, are promising in the field of denois-
AMICA is the most effective compared to Infomax (runica),              ing [74]. A CNN is a feed-forward network. It incorporates
FastICA, and SOBI [10]. MARA is an automated and                       convolutional layers that perform convolutions to identify
efficient classifier that utilizes a binary linear classifier to       patterns, pooling layers for faster parameterization, and
determine whether an IC is an artifact or a neuronal signal,           fully-connected layers with full connections to the previ-
thereby enabling researchers to retain or reject it. MARA              ous layer for high-level reasoning [71]. Given the high
has demonstrated a strong performance online and in various            performance of CNN architectures for image data, using
experimental contexts. It handles effectively different types          images extracted by sequential raw EEG data as an input
of artifacts [63], particularly myogenic artifacts [3].                to a CNN constitutes a trend in EEG preprocessing [34],
   PCA decomposes the EEG signal into uncorrelated com-                [75]. These images are called topo-maps and preserve the
ponents called Principal Components (PCs). A set of PCs                spatial and spectral traits of the signal, namely, the electrode
indicates artifacts, except for the case of similar amplitudes         location and adequate frequency information [76]. A CNN
in the same band between artifacts and signals. PCA is rarely          can effectively learn the most important features from a
used for denoising [23], [39]. CCA calculates the correlation          particular task: it is fast, accurate, and effectively investigates
between the true EEG signal and its time-delayed version.              the spatiotemporal characteristics of the EEG signal [74],
These components are derived from uncorrelated sources.                [77]. However, without a robust and generalized framework
It is less computationally demanding than ICA because it               and appropriate performance metrics, CNN’s performance
uses second-order statistics [64]. In addition, it performs well       depends on parameters defined by the user [77]. Moreover,
for muscle artifacts due to its low auto-correlation charac-           the CNN approach suffers from over-fitting [28].
teristics [61].MCA extracts linearly combined morphological               Different CNN denoising approaches have been evaluated
components with different waveforms into dictionaries and              and compared. A deep one-dimensional residual convolu-
calculates the sparsest component. It may perform better               tional neural network (1D-ResCNN), which has been applied

## 23470                                                                                                                              VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

to raw EEG signals, outperformed ICA, Fast Independent                           to eliminate the dimension problem and assist in further
Component Analysis (FICA), Recursive least squares(RLS)                          denoising using ICA [26]. Finally, ICA mixed with a CNN
filter, Wavelet Transform (WT), and Deep neural network                          or a Support Vector Machine (SVM) is a promising hybrid
(DNN) denoising methods and maintained the non-linear                            denoising technique [11], [24].
attributes of the signal [74]. CNN denoising approaches have
been suggested for the removal of ocular [28], [78] and myo-                     3) STANDARDIZED SEMI-AUTOMATED PREPROCESSING
genic artifacts [72]. MultiResUNet3+, a one-dimensional                          PIPELINES
convolutional neural network (1D-CNN), proved superior to
                                                                                 A plethora of standardized semi-automated preprocessing
other CNN approaches, even for high-noise levels [68].
                                                                                 pipelines are available. EEGLab’s preprocessing chain stands
   Recurrent Neural Networks (RNN) have also been applied
                                                                                 out as a widely recognized solution, exhibiting superior
to denoising. They incorporate layers for pattern recognition.
                                                                                 performance in comparison to Fieldtrip, Brainstorm, MNE,
These layers are recursive, meaning that their output influ-
                                                                                 and Harvard Automated Processing Pipeline for Electroen-
ences their input in the following steps. An efficient type
                                                                                 cephalography (HAPPE) [10].
of recurrent layer is the Long Short-term Memory (LSTM)
                                                                                    Makoto’s preprocessing pipeline [6] is a constantly
layer [79], [80]. RNN performs well for ocular artifacts but
                                                                                 updated approach. It generally suggests the following steps:
not for myogenic artifacts [28].
                                                                                 downsampling, high-pass filtering, rejection of bad channels
                                                                                 and interpolation, rereferencing to the CAR, cleanline
e: HYBRID DENOISING TECHNIQUES
                                                                                 for line noise removal, epoch extraction, epoch rejection,
                                                                                 ICA, and bilateral dipole estimation. Inspired by Makoto’s
Researchers have developed hybrid denoising approaches
                                                                                 preprocessing pipeline, two pipelines are Danielle Gruber’s
that blend two or more individual methods to achieve more
                                                                                 pipeline with ASR and one without ASR [7].
effective denoising outcomes. By doing so, they harness
                                                                                    Fieldtrip [84] recommends the following preprocessing
the strengths of each while mitigating their respective
                                                                                 routine: trial definition, high-pass filter, low-pass filter, notch
limitations [26]. The subsequent text outlines some of the
                                                                                 filter, bad trials, and channel rejection.
most widely adopted hybrid methods.
                                                                                    Another chain, Brainstorm, suggests the following steps:
   WT is often coupled with a BSS technique or vice
                                                                                 manual/ automatic detection/ rejection of bad trials and
versa [26]. Usually, researchers employ the WT as the
                                                                                 channels, definition of events, baseline correction, frequency
preprocessing agent, followed by applying a BSS method
                                                                                 filtering, resampling, averaging, and estimation of noise
for further denoising [26]. For instance, WT has been
                                                                                 statistics [9].
coupled with ICA to remove large movement artifacts [37].
                                                                                    Furthermore, the MNE preprocessing routine includes
In Multiscale Principal Component Analysis (MSPCA),
                                                                                 assessing data quality, identifying problematic channels,
which showed remarkable results in experiments with healthy
                                                                                 applying low- and high-pass filters, extracting data segments
participants [81], [82], [83], the signal was decomposed
                                                                                 (epochs), employing ICA to correct artifacts, utilizing SSP
initially with WT, and the wavelet coefficients were further
                                                                                 for artifact correction, generating artifact-free epochs from
decomposed using PCA. PCs were retained or rejected by
                                                                                 ICA and SSP, and eliminating epochs based on peak-to-peak
applying the Kaiser rule. The Invert Wavelet Transform
                                                                                 (PTP) amplitudes [8].
(IWT) was then employed to reconstruct the clean signal,
                                                                                    Autoreject is another semi-automated solution. It auto-
which was submitted once more to PCA [83]. In other
                                                                                 matically detects noisy segments that the researcher decides
studies, the signal was first decomposed with a BSS method,
                                                                                 to accept or discard. It provides complete transparency in
the resulting components were further decomposed using
                                                                                 the definition of parameters, and it has been suggested for
Wavelet Transform, the noisy components were removed by
                                                                                 heterogeneous EEG setups [64].
thresholding, and the clean signal was reconstructed [12].
   BSS techniques are also mixed with EMD. Specifically,
EMD decomposes the signal into IMFs, while the artifactual                       B. FULLY AUTOMATED PREPROCESSING
components are removed using a BSS algorithm, or vice                            A growing number of standardized, fully automated prepro-
versa [12], [26]. This approach was adopted in a few-channel                     cessing pipelines require zero user interaction. They were
settings with promising results. A Multivariate Empirical                        developed to alleviate the cumbersome task of selecting and
Mode Decomposition (MEMD) was employed to decompose                              combining various denoising methods and specifying their
the signal into multivariate IMFs, which were further                            parameters [64]. The preprocessing algorithms’ type, order,
decomposed with CCA [61].                                                        and parameters are adjusted automatically. The following
   Blending adaptive filtering with BSS, WT, or EMD                              automated preprocessing chains have been reported in the
has also been suggested. In general, the signal is initially                     literature for healthy young adults.
decomposed with WT, BSS, or EMD, and the noisy com-                                 Automatic Artifact removal(AAR) is a fully automated
ponents are further processed and removed using adaptive                         toolbox for artifact removal offered by EEGLab [85].
filtering [12]. Moreover, a two-step BSS for EEG denoising                       The EPOS is a holistic pipeline based on ICLabel.
has been documented. For instance, PCA was initially used                        It is inspired by Delorme and Makeig, but it is fully

VOLUME 12, 2024                                                                                                                               23471

---

                                                 K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

automated with machine-learning artifact detection [86].               filter, visual detection of bad epochs and bad channels,
Another ICLabel-based chain is the Reduction of Electroen-             interpolation of bad channels with 3D splines, and CAR.
cephalographic Artifacts (RELAX). The alpha frequency                  For ERP data captured from healthy and schizophrenia
band oscillations related to working memory have high                  patients, the semi-automated pipeline rejected more trials
performance [62]. The PREP pipeline proposes regression for            (5.16±1.53%) than the APP ( 3.62±2 % ). In addition,
line noise removal and re-reference of the signal to estimate          it interpolated a similar number of channels (1.00±1%) as
the actual average reference, detection, and interpolation             APP (1.05±0.66%). For resting data, the semi-automated
of bad channels [2]. It is based on robust statistics but              pipeline rejected fewer trials (4.99±2.73% ) than APP
leaves contaminated channels that require manual inspection            (8.32±2.24%) and interpolated a similar number of channels
afterward [5]. A novel pipeline based on PREP principles               (1.15±2.51%) as APP (1.2±1.87%). In general, it is claimed
is Automagic [87]. HAPPE is a highly cited solution that               that the two preprocessing solutions perform similarly [5].
can handle short recording lengths and data contaminated
with significant noise. Initially, it offers a semi-automated          III. MOTIVATION AND METHODOLOGY
setting to the user, but the final setting is fully automated.         A. RESEARCH MOTIVATION AND CONTRIBUTION
HAPPE achieves high performance but is not recommended                 Due to the significant advancements and reduced costs of
for ERP preprocessing [3]. Over- or under-rejection of                 EEG devices, there has been widespread interest in monitor-
data [62] and poor performance owing to automatic re-                  ing human cognitive states, particularly the Cognitive Load.
referencing [10] were reported. For ERPs from large                    However, challenges persist in preprocessing EEG signals
datasets, the Automatic preprocessing pipeline (APP) has               from cognitive load experiments, with existing literature
been suggested [5]. Other automated preprocessing chains for           offering diverse suggestions lacking a consensus [65].
healthy adults include Computational Testing for Automated                The widely used customized semi-automated prepro-
Preprocessing (CTAP), Batch Electroencephalography Auto-               cessing protocols are based on experience, can be time-
mated Processing Platform [86], and TAPEEG for the resting             consuming, and reduce statistical power. Recently, there
state [5].                                                             has been a surge in interest in automated protocols [29].
   Fully automated preprocessing protocols appear to outper-           Although they are known for their reliability, they are not
form many semi-automated methods. Specifically, HAPPE                  tailored for Cognitive Load EEG Experiments. Only the
was compared to four semi-automated preprocessing meth-                RELAX method has shown high performance concerning
ods: ICA, manual segment rejection with ICA, ASR with                  Working Memory [62], a broader research area encompassing
ICA, and Semiautomatic Selection of ICA (SASICA). The                  Cognitive Load.
HAPPE rejected 42% of the components and retained 67.8%                   Achieving high accuracy in determining cognitive load
of the data variance after rejection. Moreover, the retained           requires incorporating into the preprocessing protocols the
components’ mean and median artifact probability were                  interaction modalities specific to the experiment medium,

## 0.13 and 0.1, respectively. The ICA rejected far more                  such as Virtual Reality (VR), Extended Reality (XR),

components (86.3%) and retained significantly less data                Augmented Reality (AR), or a standard computer interface.
variance (24.8 %). Regarding data quality, ICA had almost              The different noise artifacts that are generated need to be
double the mean (0.23) and median artifact probability (0.15).         handled accordingly.
Manual Segment Rejection with ICA rejected significantly                  Our objective is to identify relevant preprocessing
more data segments (73.6%) and retained less data variance             attributes and provide recommendations to enable researchers
(35.6%) than HAPPE did. The mean (0.26) and median                     to make more informed decisions when selecting a pre-
artifact probability (0.27) doubled those of the HAPPE. The            processing approach, contributing to the standardization of
ASR with ICA rejected significantly more data segments                 preprocessing methods in the evaluation of Cognitive Load
(76.25%) and retained less data variance (43.9%). The                  in EEG experiments.
mean (0.24) and median artifact probability (0.23) were
once more double compared to HAPPE. On the contrary,
                                                                       B. RESEARCH QUESTIONS
SASICA did not differ significantly from HAPPE regarding
the rejection of data segments(29.5%) and the maintenance              We formulated the following research questions:
of data variance (80.4%). However, Mean (0.33) and median
artifact probability (0.27) were almost triple compared to             1) RESEARCH QUESTION (A)
HAPPE. Overall, ICA, manual segmentation with ICA, and                 Preprocessing varies significantly based on the specific task
ASR with ICA rejected more EEG data and maintained                     and research questions. How can a diverse array of Cognitive
higher artifact levels, resulting in poor performance compared         Load tasks be consolidated to offer valuable and applicable
with HAPPE. HAPPE outperformed SASICA because it                       guidelines to researchers? Moreover, in what context does
retained more EEG data but with higher levels of artifacts [3].        each task category find relevance and usefulness? Does
   The fully-automated APP solution was compared to a                  a universally accepted semi-automated denoising approach
semi-automated preprocessing approach consisting of DC                 exist when classifying tasks of low-noise and high-noise? Is
correction, band-pass filtering [1, 40Hz], a 50 Hz Notch               there a widely agreed-upon automated method for denoising


## 23472                                                                                                                              VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

when tasks are differentiated into low- and high-noise                           duplicates and applying exclusion criteria,43 papers were
categories?                                                                      identified as eligible for inclusion. In this comprehensive
                                                                                 survey, we compiled a total dataset of 57 papers covering
2) RESEARCH QUESTION (B)                                                         January 2018 to November 2023.
How do researchers decide whether a fully automated or
semi-automated preprocessing approach should be utilized?
                                                                                 IV. ANALYSIS OF RESULTS
Which data organization approaches are usually employed
                                                                                 A. RQ (A): CLASSIFICATION OF COGNITIVE LOAD
from resampling, referencing, and segmentation? When
                                                                                 EXPERIMENTS BASED ON THE LEVEL OF NOISE
do researchers prefer basic denoising, combining manual
                                                                                 GENERATED FROM VARIOUS INPUT MODALITIES
detection and rejection of noisy data, filtering, baseline
                                                                                 The Cognitive Load research landscape is filled with a
correction, or averaging? How do they manually detect
                                                                                 plethora of tasks, ranging from single- or dual-standardized
and reject artifactual data? When do they apply filtering,
                                                                                 tasks to workload and learning tasks, games, and presentation
in which range and type of impulse response? When are
                                                                                 tasks. Each task requires a distinct preprocessing approach,
more sophisticated algorithms, such as BSS and Deep
                                                                                 which adds to the workload of researchers. We believe
Learning, employed for preprocessing EEG signals? Do
                                                                                 categorizing those tasks based on the potential level of noise
they exist independently, or are they amalgamated, creating
                                                                                 they introduce is a valuable endeavor.
hybrid approaches? Which BSS algorithm is suggested for
                                                                                    Single tasks, executed on a computer by just pressing
different types of artifacts? What are the types of deep
                                                                                 a mouse, were classified under the low-noise category.
learning that have particular interest? How do researchers
                                                                                 Computerized tasks from cognitive psychology [90], [91],
parameterize deep learning algorithms to achieve the best
                                                                                 [92], [93], such as N-back tasks [94], [95], [96], [97] and
results? Which customized semi-automated preprocessing
                                                                                 Sternberg tasks [76], [98], [99], [100], [101], [102] were
pipeline is documented? Are standardized semi-automated
                                                                                 considered low-noise. Computer games [85], [103], [104]
preprocessing pipelines applied in Cognitive Load EEG
                                                                                 were included in the low-noise category. Data presentation
experiments?
                                                                                 tasks, visual [105], [106], [107], [108] or auditory [109],
                                                                                 [110], [111], and multiple learning tasks [13], [18], [112],
3) RESEARCH QUESTION (C)                                                         [113], including code comprehension tasks [114], [115],
To evaluate the effectiveness of the preprocessing methods,                      [116] and mathematical tasks [117], [118], [119], [120],
researchers tested their approaches on datasets with many                        were categorized as low-noise ones. Additionally, dual tasks
subjects [88]. In the Cognitive Load domain, which are                           with low noise were a Tetris game coupled with an oddball
the semi-automated and automated denoising methods that                          task [121], a Stroop task coupled with an oddball task [122],
have been proven effective in many subjects? Which are the                       a SIMKAP task [123], and a threefold task performed on a
semi-automated and automated denoising methods that have                         computer and a customized AR system [14].
been proven effective in many subjects?                                             On the other hand, tasks that engaged more muscles
                                                                                 than those typically employed to click and move the
C. RESEARCH METHODOLOGY                                                          mouse were classified as high-noise. We further divide this
We conducted a systematic search in the ACM and IEEE                             category into two subcategories: reduced-high-noise and
databases using specific keywords, namely [‘‘EEG’’ and                           elevated-high-noise.
‘‘Cognitive load’’], spanning from January 2018 to November                         Tasks classified as reduced-high-noise require participants

## 2023. We restricted our focus to this six-year window                            to activate multiple muscles beyond those required for simple

to capture the most significant research developments and                        mouse movements and clicking while standing or sitting. For
advancements in EEG signal processing.                                           instance, participants may need to speak, turn their heads,
    In particular, we applied the PRISMA method [89]. Our                        or continuously move their arms while performing such tasks.
search began in the ACM Digital Library, initially yielding                      A learning task that involved creating concept maps and

## 503 records within the specified time frame. We then                             lists was categorized as reduced-high-noise because of the

removed articles based on their title and abstract and                           requirement of writing with a keyboard [124]. Similarly,
screened 140 records. Among these 117 records were deemed                        code writing is considered as a reduced-high-noise task [38].
ineligible for our survey. Ineligible were the studies if they                   A simultaneous Interpretation task from Japanese to English
did not involve EEG experiments if the cognitive load was                        was classified as reduced-high-noise because it required more
measured using alternative techniques (e.g., eye-tracking),                      muscle movements for speaking [125]. Sketching in Auto-
if they explored different cognitive processes (e.g., attention),                CAD using a mouse and keyboard or speech and gestures
if the participants did not fit the category of healthy young                    introduced significant contamination to the EEG signal, and
adults, or if the primary task was not relevant to the field of                  they were considered reduced-high-noise tasks [126]. Driving
Human-Computer Interaction (HCI). This left us with a final                      on a simulator [127], [128], [129], [130], [131], was also
selection of 14 full-length articles. Additionally, we searched                  classified as a reduced-high-noise task. A Robotic-Assisted
IEEE Xplore. This search retrieved 87 papers. After removing                     Surgery (RAS) task likely induced reduced-high noise due

VOLUME 12, 2024                                                                                                                          23473

---

                                                    K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

                     FIGURE 1. Using the PRISMA method, we conducted a systematic literature review that resulted in

## 57 final articles from an original count of 590.


to the robotic console’s manipulations [132]. VR tasks                       Researchers have built their semi-automated pipelines
were also considered reduced-high-noise tasks, given the                  to preprocess signals from reduced-high-noise tasks. After
accompanying head movements [133], [134], [135], [136],                   downsampling, FIR or IIR-Butterworth filters with cut-off
[137].                                                                    frequencies in the range of 0.5-1 Hz and 45-100 Hz were
   Elevated-high-noise tasks were characterized by the par-               documented. Next, ICA was exclusively adopted. Finally,
ticipants being in motion. An oddball task performed while                epoching and manual rejection of noisy epochs, such as large
sitting, standing, or walking on a treadmill was considered               amplitudes, missing signals, and streams with a fixed constant
elevated-high-noise owing to motion. The treadmill and                    value completed the EEG signal preprocessing.
microcontroller likely caused additional noise [138]. Another                Given that only two elevated-high-noise tasks were
task, playing a puzzle while walking, was also included in this           documented, no safe preprocessing suggestions can be made.
category [139].                                                           Yet, it could be stated that Infinite Impulse Response (IIR)
   Apart from three low-noise tasks that were preprocessed                Butterworth band-pass filters, the BSS techniques ICA or
automatically [18], [85], [140], the majority employed                    ASR, epoching, and manual epoch rejection were present in
semi-automated pipelines customized by the researcher.                    both studies.
Particularly, low-noise tasks were preprocessed with simple
denoising methods in the time domain (baseline correction,                B. RQ (B): STATE OF THE ART PREPROCESSING FOR
downsampling, re-referencing of CAR, and averaging),                      COGNITIVE LOAD ASSESSMENT
followed by a band-pass Finite Impulse Response (FIR)                     Studies have overwhelmingly favored using semi-automated
filter between 0.1-1 Hz and 30-45 Hz. Next, among BSS                     protocols despite the remarkable diversity of the available
techniques, methods guided by ICA prevailed, and PCA was                  fully automated preprocessing pipelines. Notably, only two
used to discard ocular artifacts. Afterward, one-second, non-             automated solutions, AAR by EEGLab [85] and BESA soft-
overlapping epochs around the stimulus presentation were                  ware [18], [140], were mentioned. However, it is important
extracted. Epoch rejection with the amplitude range as a                  to highlight that some highly effective and influential fully
threshold was common, compared to rejection of channels                   automated solutions within the research community, such as
and all participants’ data.                                               EPOS, RELAX, HAPPE, and PREP, are notably absent from


## 23474                                                                                                                                 VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

TABLE 1. Semi-automated basic preprocessing of low noise (L), reduced-high noise (R), and elevated-high noise (E) tasks in descending order by the
number of subjects.

VOLUME 12, 2024                                                                                                                                 23475

---

                                                 K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

the literature. Consequently, we delved into the analysis of           [109], [110], [117], [129], yet most studies applied it as a
semi-automated approaches.                                             later step after basic filtering [101], [122], [138] or after
                                                                       filtering and BSS algorithms [93], [94], [95], [96], [99],
                                                                       [100], [106], [112], [121], [125], [126], [127], [135], [139],
1) HOW WAS STANDARD PREPROCESSING EXECUTED IN                          [141]. Overlapping was rare, with an overlapping percentage
SEMI-AUTOMATED APPROACHES BY RESEARCHERS?                              of 80% [38] or 50% [105]. Regarding the epoch duration,
Exclusive standard preprocessing was frequently docu-                  short epochs of 1-second were preferred for rapid changes
mented [13], [85], [90], [95], [98], [108], [109], [113], [118],       in EEG data [96], [105], [112], [121], [122], [124], [138]
[119], [120], [125], [129], [132], [134], [136]. Despite the           with a time interval approximately 200ms before stimulus
advances in denoising techniques, standard methods still have          presentation until 800ms after stimulus presentation [14],
their place in most preprocessing pipelines.                           [96], [109], [121], [122], [138]. Epochs around 2 or 3 seconds
   Specifically, resampling was reported in thirteen studies           were the case in quite a few studies [93], [94], [95], [110],
(Table 1). Downsampling at about 250 Hz has been                       [125], [126], [128], [135], and [139]. Epochs of 5 seconds
frequently documented [99], [100], [113], [128], [135], [139].         duration [38], [106], [119], 9-second epochs [99], [100],
Song et al. downsampled data from 3 channels to 250 Hz and             and 10-second epochs were also reported [97], [117], [120],
data from 28 channels to 40 Hz [109]. Upsampling to 256 Hz             [129].
after a 250 Hz recording sampling frequency was employed                  The specification of a threshold was a trend during
by Vargas et al. [95].                                                 manual epoch rejection. Several researchers have employed
   Re-reference to the average mastoids was not common                 an amplitude threshold [93], [96], [98], [103], [107],
[93], [135] compared to Common Average Reference (CAR)                 [112], [128], [135]. Epochs with amplitudes exceeding
[96], [99], [100], [106], [107], [116], [120], [123], [128],           the range of [−70µV , 70µV ] [98], [−75µV , 75µV ] [96],
[139]. If the contact of a channel becomes poor at any                 or [−100µV , 100µV ] [112] were discarded. Epochs with
single point during recording, the re-reference may generate           amplitudes outside the range [−200µV , 200µV ] in any of
further noise [23]. To deal with this problem, Namakura et al.         the frontal channels Fp1 and Fp2 were rejected due to their
detected and removed bad channels before re-reference to               correlation with heavy eye movement artifacts [93]. Another
CAR [139].                                                             common threshold type was the standard deviation (SD) of
   Averaging event trials [96], [112], [119], [121], [122],            the mean channel value. For a Tetris computer game, if any
[138] or frequency bands [134] were performed to eliminate             channel during an epoch was out of the range of [−4, 4]
noise and obtain grand average ERPs. Havugimana et al.                 SD (standard deviation) from the mean channel value, this
selected a shallow CNN architecture for predicting Cognitive           epoch was discarded [121]. To play Puzzle 2048 on an
Load and denoising. The available data were not sufficient             iPod while walking, Namakura et al. rejected epochs from
enough to train and test the model. Therefore, eigenspace-             the [−5, 5] SD range from the mean channel value [139].
based bootstrap sampling was employed, and ERPs were                   The EEGLab function pop_autorej was applied to eliminate
calculated by averaging a participant’s single-trial EEG               eye blinks by rejecting epochs with amplitudes outside the
signals, resulting in 44000 topo-maps fed into a shallow CNN           range [−500µV , 500µV ] and SD out of the range of [−5, 5]
architecture [76], [102].                                              [128]. Other manual epoch rejections have been reported,
   Regarding baseline correction, a short time interval during         such as short windows with high peaks [134], trials with
fixation [110], the mean amplitude, a short time window                large interruptions such as missing signals, large continuous
before stimulus presentation [112], [121], or after stimulus           spikes, and streams of a fixed constant value [136], eyeblinks
presentation [109] were used as a baseline to remove                   detected using the EyeTribe [13], and occasional noise
the influence of data drifts [107]. Moreover, the average              spikes, namely sudden, short-duration fluctuations in the
amplitude of each channel [99], [100], [141] before stimulus           voltage [132].
presentation [96] has also been suggested. Detrending was                 For the rejection of the entire channel, the threshold was
observed in three studies [93], [104], [117]. A few papers             the correlation of a particular channel with its neighboring
reported interpolation [38], [116], [139]. Symmetrical elec-           channels. Namakura et al. removed whole channels according
trodes within a 5 cm radius were reported as an interpolation          to a correlation threshold of 0.08 between one channel
scheme for channel reconstruction [106].                               and its neighboring channels. Specifically, they rejected
   Segmentation and the manual rejection of epochs,                    channels with less than 0.08 correlation [139]. Corrupted
channels, and whole participant data are summarized in                 EEG recordings [94], bad channels, and flat data [107], [116],
Tables 2 and 3.                                                        [134] were also manually discarded.
   Segmentation was widely used but differed significantly                Rejection of all participant data was documented when
across contexts. Mostly, segments were constructed around              the participant could not cope with the task [98], [106].
the task [93] or the task level [97], [135]. Another segmen-           Specifically, data from one participant with fewer than
tation was based on brain region dissociation, [38] or on              30 trials left per task after denoising with baseline correction,
the peak of eye blinks [128]. Epoching in particular was               band-pass filtering, and ICA were excluded [138]. In a code
documented as an early step in preprocessing [14], [107],              review task, the entire data set from one participant was


## 23476                                                                                                                              VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

TABLE 2. Segmentation and manual denoising of low-noise(L) tasks in descending order by the number of subjects.

VOLUME 12, 2024                                                                                                   23477

---

                                                       K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

TABLE 3. Segmentation and manual denoising of reduced-high noise (R) and elevated-high noise (E) tasks in descending order by the number of subjects.

rejected because it contained many data points with very slow                [98], [99], [100], [101], [106], [110], [112], [115], [119],
or very high response times, which was translated into the                   [120], [121], [122], [125], [129], [130], [136], [137], [138],
absence of code comprehension [115].                                         [139], [141]. High-pass cut-off frequencies were clustered in
   Below, we attempt to clarify the optimal filters and                      the range [0.1,1] Hz [13], [14], [38], [90], [93], [94],
their specifications for Cognitive Load applications (see                    [96], [97], [98], [99], [100], [106], [107], [110], [116],
Tables 4 and 5).                                                             [119], [120], [121], [122], [125], [128], [129], [130],
   The Median Filter was employed once by Gupta et al. in a                  [135], [136], [137], [138], [139]. Low-pass cut-off
VR shape selection task to further denoise the signal after                  frequencies ranged mainly between 30Hz and 50Hz [13],
manual denoising and averaging [134]. In their next study,                   [14], [93], [94], [96], [97], [98], [99], [106], [110], [112],
a Wiener filter was added to the semi-automated pipeline                     [119], [120], [121], [122], [125], [126], [130], [136],
to remove muscle artifacts caused by head turnings during                    [138], [141]. Yet, several studies preferred higher values,
the VR experience [136]. The 3rd order parameter in a                        between 70 Hz and 100 Hz [38], [90], [107], [110], [116],
Savinsky-Golay Filter was characterized as being optimal for                 [129], [137].
denoising [113].                                                                FIR filtering was documented in many experimental
   Low-pass filters [38], [104], [116], [126], [128], [133],                 situations [14], [93], [95], [99], [100], [112], [115], [116],
high-pass filters [13], [38], [104], [112], [116], [123], [126],             [125], [126], [128], [141]. IIR filtering [132], particularly a
[127], [128], [132], [142], and band-pass filters have been                  2nd-6th order Butterworth type, was also cited [38], [97],
constantly used [13], [14], [90], [93], [94], [96], [97],                    [109], [120], [129], [130], [138], [139].


## 23478                                                                                                                                    VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

TABLE 4. Filtering of low-noise (L) tasks in descending order by the number of subjects.

   Power line interference was frequently removed from the                       learning techniques. Discrete Wavelet Transform (DWT) was
signal [123] using Notch filter [126], [133] surrounding the                     employed only by Beiramvand et al. employed a Discrete
frequencies of 50 Hz [38], [90], [95], [115], [116], [117],                      Wavelet Transform (DWT), who defined db4 as the mother
[135] or 60 Hz [129]. The Cleanline procedure at 50 Hz                           wavelet due to its resemblance with blinking [97]. Other
and 100 Hz was reported once [137].                                              advanced algorithms such as EMD, SSP, and Beamforming
                                                                                 that have proved their efficiency were completely absent from
                                                                                 the Cognitive Load domain.
2) HOW WAS THE UTILIZATION OF ADVANCED DENOISING
APPROACHES EXECUTED?
Despite the variety of sophisticated denoising algorithms,                       a: BLIND SOURCE SEPARATION METHODS (BSS)
only a few of those approaches were used in Cogni-                               ICA (see Table 6) was a popular BSS denoising approach.
tive Load Experiments, namely BSS and a few deep                                 Infomax(rubica) [93], [99], [100], [112], [116], [138], [141],

VOLUME 12, 2024                                                                                                                          23479

---

                                                         K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

TABLE 5. Filtering of reduced-high-noise (R) and elevated high-noise (E) tasks in descending order by the number of subjects.

FastICA [38], and AMICA were used to extract ICs. The                          areas. Finally, movement artifacts were related to increased
detection and rejection of noisy ICs has been performed                        power distribution in high-frequency regions [104].
manually [93], [94], [104], [110], [112], [126], [130] based                      Apart from ICA, three more BSS techniques were docu-
on the ICs’ scalp topography [93], [99], [100], [116], [141],                  mented, namely PCA, ASR, and SSD. Specifically, despite
time course [93], [116], spectral properties [93], [99], [100],                that PCA is nowadays rarely used directly in denoising [23],
[116], [122], [138], [141], location of source foci [99],                      some EEG experiments on Cognitive Load reported its use to
[100], [141], dipole estimations [99], [100], [139], [141], and                remove ocular artifacts [96], [106], [121], such as saccades
other statistical criteria such as range, linearity, probability,              and blinks [99], [100], [141]. Ocular artifacts were associated
and kurtosis [122], [138]. In one study, artifact detection                    with the first PC [96]. In two studies, PCA was initially
and rejection/correction were completely automated by                          applied to the continuous signal to correct ocular artifacts,
employing the MARA approach [137]. Noisy ICs were also                         and ICA was then applied to the epoched data for further
rejected automatically [115].ICLabel and a modified version                    denoising [99], [100]. To remove non-stationary or large
of the BLINKER algorithm were employed [128].                                  amplitude noise, ASR was employed [123]. Additionally,
   ICA was selected mostly to identify ocular artifacts                        ASR was applied to the continuous data to eliminate
(eye blinks and eye movements) [14], [93], [94], [103],                        non-stationary and prominent artifacts, while ICA was used
[110], [112], [122], [126], [130], [135], [136], [138], muscle                 in a subsequent preprocessing stage to denoise the epoched
artifacts [93], [94], [107], [107], [110], [116], [116], [126],                data [139]. A notable approach was the SSD algorithm. It was
[128], [128], [138], cardiac artifacts [93], [128], and artifacts              applied in the range of [8Hz, 12Hz] for the extraction of
caused by sweat and movements [138]. Ocular artifacts                          alpha oscillations and in the range of [3Hz, 7Hz] for the
were associated with concentrated signal distribution in                       extraction of theta oscillations. Thus, the noise outside the
the occipital regions. In contrast, muscle movements were                      alpha and theta band powers was decreased, and the SNR was
associated with major signal distribution in specific brain                    optimized [105].


## 23480                                                                                                                                      VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

TABLE 6. Blind Source Separation (BSS) of low-noise (L),reduced-high-noise (R), and elevated-high-noise (E) tasks in descending order by the number of
subjects.

b: DEEP LEARNING                                                                 images were fed to a CNN with the following specifications:
Kuanar et al., after band-passing the signal and removing data                   four convolutional layers with 3 × 3 kernel size and 32 filters,
from three participants, combined a CNN with three different                     a max-pooling layer with 2×2 kernel size, four convolutional
types of RNN to predict Cognitive Load (see Table 7). 2D                         layers with 3 × 3 kernel size and 64 filters, a max-pooling

VOLUME 12, 2024                                                                                                                                 23481

---

                                                          K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

TABLE 7. Deep learning architectures, robust to signal noise and distortion, for Cognitive Load classification. Conv: Convolutional Layer; pool: Pooling
layer; FC: Fully Connected Layer; BiLSTM:Bidirectional.

layer with 2 × 2 kernel size, one convolutional layer with                      combines MSPCA denoising methods along with Empirical
3 × 3 kernel size and 128 filters, a max-pooling layer                          Fourier Decomposition (EFD) and a Feed-Forward Neural
with 2 × 2 kernel size and a fully-connected layer. ReLU                        Network (FFNN) proved its efficiency in four datasets
accompanied all the hidden layers. The output of the CNN                        consisting of 5, 1,1, and 3 subjects [143].
was fed into three different RNN architecture models: LSTM,                        Five low-noise tasks exceeded the threshold of 50 par-
LSTM with 1D convolution, and bidirectional LSTM. Their                         ticipants. Specifically, ICA proved effective in denoising
output was carried into a fully connected layer, and a 4-node                   EEG signal captured during a cognitive assessment task
Softmax layer made the final Cognitive Load prediction. The                     performed by 127 university students [92]. A serious
classification accuracies of the three models were 84.48%,                      computer game played by 82 university students proved that
87.68%, and 92.5%, respectively; however, this is not an                        manual epoch rejection of large artifacts and ICA are efficient
appropriate metric for denoising performance [101].                             denoising techniques [103]. A sonification low-noise task
                                                                                with 75 participants validated resampling to 1000 Hz
3) STANDARDIZED SEMI-AUTOMATED PREPROCESSING                                    [111]. A Sternberg task with 65 participants validated
PIPELINES                                                                       downsampling to 100 Hz, manual rejection of incorrect trials,
EEGLab and Makoto’s preprocessing pipeline was employed                         difficulty managing high cognitive load and amplitudes out
by Lim et al. [142], whose dataset was used by Zhu et al.                       of the range of [−70µV , 70µV ], and band-pass filtering
[123]. The EEGLab preprocessing pipeline was also used in                       with a high-pass cut-off frequency of 0.5Hz and a low-
a Simultaneous Interpretation task [125]. MNE’s autoreject                      pass cut-off frequency of 40 Hz [98]. Another low-noise
package, coupled with a custom preprocessing script, was                        task of 50 participants proved the significance of CAR re-
used by Volmer et al. to remove noisy artifacts and reconstruct                 referencing, high-pass filtering of 1 Hz, line noise removal,
them with interpolation [14].                                                   and ASR algorithm [123].
  Regarding software toolboxes, the EEGLab package was                             A reduced-high-noise task was performed with 78 par-
preferred [90], [93], [99], [100], [104], [107], [108], [112],                  ticipants, proving the efficiency of a band-pass filter with
[114], [115], [117], [121], [122], [123], [125], [126],                         0.5 Hz high-pass frequency and 100 Hz low-pass frequency of
[128], [133], [135], [137], [138]. Additionally,ERPLab [122],                   CleanLine to reduce power line noise of 50 and 100 Hz and
[138],a customized Graphical User Interface (GUI) in                            MARA, an ICA-guided denoising approach [137]. Another
MATLAB [113], MNE [14], [76], [102], BESA soft-                                 reduced-high-noise task on a driving simulator proved the
ware [18], [140], ABM B-Alert Live software [124], and                          effectiveness of IIR band-pass filtering in the range of [0.1-
Fieldtrip were reported [106].                                                  32] Hz, and ICA with the manual rejection of noisy ICs
                                                                                related to eye blinks [130].
                                                                                   Elevated-high-noise tasks were performed with fewer
C. RQ (C): ON THE EFFICACY OF DENOISING
                                                                                than 50 subjects, failing to validate the efficiency of the
APPROACHES BASED ON THE NUMBER OF SUBJECTS
                                                                                preprocessing methods.
It is important to highlight that the efficiency of pre-
processing protocols is closely linked to the number of
subjects participating in the EEG experiment. A novel                            V. MAIN FINDINGS
classification framework that denoised signals using MSPCA                      A notable contribution of this study is the proposal of a
and combined Variational Mode decomposition (VMD) with                          noise-oriented preprocessing approach for cognitive load
Linear Regression (LR) and Cascade feed-forward Neural                          assessment (which is grounded on the artifacts stemming
Network (CFNN) showed the highest classification accuracy                       from the user’s computer-mediated activity), along with a
for five subjects. Its effectiveness was confirmed using a large                comprehensive analysis of existing works that are founded
database of 52 subjects [88]. Another robust framework that                     on this innovative approach. Accordingly, we classified


## 23482                                                                                                                                       VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

tasks into two distinct categories: low-noise and high-noise,                       Specifically, manual interventions and visual inspections
primarily based on the potential for internal artifacts. Low-                    still have value for researchers. Manual detection and
noise tasks encompass activities where users interact with a                     rejection of epochs, channels, or whole participant data
computer and involve relatively simple movements executed                        were apparent in almost every study. Nevertheless, their
by a mouse. Conversely, high-noise tasks entail substantial                      effectiveness is open to question and prone to data loss
muscle engagement, including walking, head movements,                            and expert bias. Regarding the manual rejection of data,
mouse-based drawing, keyboard typing, and speech produc-                         the threshold for epoch rejection was mainly an ampli-
tion. We further subdivided this high-noise category into two                    tude range, a standard deviation from the mean, or a
distinct subcategories: ‘‘reduced-high-noise’’ and ‘‘elevated-                   time threshold. However, diverse threshold values were
high-noise’’.                                                                    employed depending on the task and visually detected noise.
   This classification also considers the potential influ-                       Two tasks with computer puzzle games similarly rejected
ence of external artifacts. Based on the aforementioned                          epochs. Almost equal threshold values for the standard
noise-centered classification approach, we synthesized and                       deviation from the mean were selected. However, the first
categorized tasks according to their likely noise levels.                        was a sitting task, and the second was a walking task.
The research on denoising low-noise tasks has reached a                          In general, specific manual rejection techniques can differ
satisfactory level. Similarly, denoising reduced-high-noise                      considerably, contingent on the characteristics of the task at
tasks with stationary participants, such as VR, AR, and MR                       hand.
tasks, has also seen sufficient progress.                                           Regarding filtering,the Median filter, Savitzsky- Golay
   The first finding is that semi-automated methods remain                       filter, and Wiener filter were employed only once. Although
in the foreground despite time and experience require-                           the Wiener filter is not recommended for motion situations
ments. Simple and advanced preprocessing methods were                            with a large amount of noise, it was selected for a VR task.
sequentially combined and parameterized according to the                         A 50Hz Notch filter was sometimes employed to remove
particularities of each dataset. The prevailing denoising                        line noise. Concerning the design of the filters, FIR was the
approach is filtering, followed by a BSS approach, mostly                        dominant type of impulse response, and band-pass was the
using ICA models. Automated ICA versions are a trend.                            dominant type of frequency response. The most cited high-
Moreover, novel and promising denoising approaches, such                         pass cut-off frequencies were 0.1 Hz, 0.5 Hz, or 1 Hz. The
as deep neural networks and fully automated solutions, have                      low-pass cut-off frequencies varied significantly, yet 30 Hz
not yet been investigated in computerized Cognitive Load                         or 45 Hz were the most popular values. Information regarding
experiments. Their performance and reliability have been                         transition band, roll-off, and filter order was extremely poor.
demonstrated in the literature. We think that it is time to prove                Because researchers are not always aware of the filtering
their power and ease of use.                                                     effects on the signal and choose filter designs that may distort
   With regards to semi-automated preprocessing protocols,                       the signal, more detailed specifications are required.
we note that standard preprocessing mainly included resam-                          The most prevalent advanced denoising option in
pling methods, particularly downsampling to 250Hz for                            semi-automated preprocessing protocols was the BSS
recording frequencies greater than 500 Hz, re-referencing                        algorithms and particularly ICA. To separate the signal into
to CAR, averaging event trials, baseline correction with                         ICs, Infomax and its automated version, Runica, stand out.
a short pre-stimulus portion of the signal (200ms to 1s),                        Many tools have been presented to detect noisy ICs manually.
segmentation, manual detection and correction/rejection of                       Topographic maps, spectral properties, and dipole estimation
artifacts, and filtering. The effects of baseline correction on                  were common. Some general guidelines extracted were that
the signal are open to question. However, several studies                        ocular artifacts were usually concentrated signals in the
have included baseline correction in their semi-automated                        occipital regions, whereas muscle artifacts were concentrated
processes.                                                                       in specific brain areas. Movement artifacts increased in
   The prevailing segmentation was epoching and was                              distribution in high-frequency regions. An ICA-guided
performed mostly after the basic filtering and BSS methods.                      MARA was selected in one study to automatically detect
Non-overlapping epochs related to the events were the norm.                      and remove/correct noisy ICs. PCA was typically used to
The duration varied according to the task. One or two seconds                    remove ocular contamination and may be coupled with ICA
was usually sufficient. Longer tasks or trials resulted in                       to remove the signal from other artifacts further. ASR was
longer epochs. For tasks with a stimulus presentation, the                       used alone or followed by ICA to remove non-stationary and
extracted epochs were extended to approximately 800ms after                      large amplitude artifacts. SSD, an eigenvalue decomposition
the stimulus presentation. Before the stimulus presentation,                     method, was an interesting and reliable approach to denoise
200ms was sufficient to identify the baseline. For any                           signals.
level of noise, performing epoching at a later stage during                         It should be noted that given the trend of using deep learn-
preprocessing is recommended. For the duration of each                           ing to denoise EEG, no such method was employed directly
epoch, it is preferable to use short epochs centered around                      in the works we studied. However, one work combined
the presentation of the stimulus. In addition, it is advisable to                CNN with RNN, particularly with different LSTM models,
consider the rejection of epochs using an amplitude threshold.                   to indirectly address noise issues. Despite the efficacy

VOLUME 12, 2024                                                                                                                            23483

---

                                                 K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

of deep learning on mental workload EEG classification                 VI. CONCLUSION AND FUTURE DIRECTION
tasks [34], no clear assumptions can be safely deduced from            The current study aimed to elucidate the trends in prepro-
the denoising performance of this deep learning approach               cessing EEG data acquired during computerized Cognitive
in our review. Since this deep learning approach gave high             Load experiments. We envisage an optimal fully automated
accuracy in predicting Cognitive Load, it could be inferred            pipeline for all types of computerized Cognitive Load
that noise consisted of no obstacles and was effectively               experiments, severing the ties between the task and the
eliminated during deep learning calculations.                          selected preprocessing methods.
   Regarding the task noise level, the prevailing preprocessing           We gathered studies spanning six years, from 2018 to 2023,
pipeline for low-noise tasks included epoching, manual                 and compiled data on the semi-automated preprocessing
rejection of noisy epochs, a band-pass FIR filter ranging              routines utilized.
from 0.5 Hz to 30 Hz, and ICA. Similarly, for reduced-                    We argue that in the future, well-structured EEG datasets
high-noise tasks and elevated-high-noise tasks, the dominant           such as EEGdenoiseNet [28] are required for evaluating
preprocessing pipeline encompassed epoching, manual rejec-             denoising approaches. Regarding Cognitive Load, there are
tion of epochs, IIR Butterworth filter with a frequency range          publicly available EEG datasets for healthy adults, such as
of 0.5 Hz to 50 Hz, and ICA. These suggestions address the             EEGLearn, where 15 subjects performed a Sternberg task;
lack of recommendations for denoising EEG signal captured              EEGMAT, where 66 subjects performed serial subtractions;
during different intensities of movement [31].                         Hybrid EEG-NIRS, where 26 subjects performed standard-
   Regarding the number of subjects, there is a need to                ized cognitive tasks; and STEW, where 48 subjects performed
conduct Cognitive Load experiments with more subjects.                 the SIMKAP task [33].
Only seven out of 57 experiments were performed with more                 The EEGLearn dataset was used for a Custom Domain
than 50 subjects, which is considered a valid threshold for            Adaptation (CDA) approach for Cognitive Load predic-
proving the efficacy of the preprocessing methods.                     tion [100], parameter-optimized CNN method for Cognitive
   In a global sense, despite the advances in denoising field          Load assessment [76], and center loss function deep-learning
research, researchers of Cognitive Load in the realm of HCI            model for Cognitive Load recognition [99]. Moreover, one
avoid novel techniques. Several experiments were found to              multitasking EEG experiment used the STEW dataset to
exclusively employ standard preprocessing, omitting more               assess the Cognitive Load using graph methods [123].
advanced and efficient techniques such as BSS or WT.                   Another EGG experiment employed Hybrid EEG-NIRS to
Most studies used traditional filtering methods with BSS               assess Cognitive Load through an audified EEG [111]. These
methods followed by segmentation. Modern approaches such               open-source datasets were not designed for studying EEG
as deep learning and semi-automated or fully-automated                 denoising, and only EEGMAT enhanced their credibility by
pipelines remain in research and are rarely applied in real            recording EEG signal from more than 50 subjects. Thus, it is
experiments.                                                           a future challenge to provide the research community with
   Effective EEG denoising for healthy subjects holds                  standardized EEG datasets, particularly for Cognitive Load,
significant implications across multiple research fields.              which has been tested on many participants.
Within the realms of Human-Computer Interaction (HCI)                     Typically, tasks are designed for laboratories and not for
and Cognitive Neuroscience, robust EEG preprocessing                   real-world applications. In our review, an experiment targeted
enhances technologies connected to the brain, enabling the             Cognitive Load prediction during ambulation and different
monitoring of various health and cognitive states, such                postural tasks [138]. Another EEG experiment on gait cycle
as emotions, attention, drowsiness, and workload, both                 variability was also related to activity [139]. Comfortable
offline and in real-time scenarios. Furthermore, in the                and reliable EEG devices [13], [112], [121], [132] and
rapidly expanding domain of Brain-Computer Interface                   prototype caps [95], [111] are gaining ground. In conclusion,
(BCI) research, a cleaner EEG signal is pivotal for the                our recommendation is to design ecologically valid tasks,
development of more autonomous BCI applications and                    test the performance of the preprocessing methods in
devices. These applications span a wide range, including               real-time scenarios, give more emphasis on single-channel
affective computing, artistic applications, gaming BCIs,               approaches, and prefer novel and easy-to-apply EEG devices
industrial robotics, and auxiliary traffic monitoring systems          for conducting experiments.
designed to assist drivers and pilots [15], [32]. Regarding               This study proposes a denoising framework tailored to the
passive BCI, a cleaner EEG signal can facilitate the online            EEG data and user interaction context, classifying tasks into
estimation of an operator’s workload and enhance higher                three noise levels. Our analysis yields valuable observations
working performance and human safety [144]. Moreover,                  and recommendations, particularly relevant for diverse digital
in the dynamically developing scientific field of Biomedical           interactions such as VR, AR, mixed reality (MR), and
Engineering, a more effective denoising approach can lead              Metaverse.
to better monitoring and analysis of biomedical data [25].                Many denoising techniques achieve remarkable accuracy;
Finally, an optimal EEG preprocessing approach can enhance             however, none of them completely solves the denoising
interdisciplinary collaboration in the understanding of brain          problems for diverse experiments. Approaches with robust
activity.                                                              results in other fields and classification problems may be


## 23484                                                                                                                              VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

appropriate for denoising EEG signals. One solution is to                        [34], Scopus [22], PubMed [34], and Google Scholar [22],
focus on geometrical features, as was done in research                           [24]. Our research was conducted in two libraries, IEEE
on the diagnosis of depression [145]. Specifically, the                          Xplore and ACM Digital Library, addressing more computer
second-order differential plot (SODP) was employed to                            scientists and electrical engineers. Thus, neuroscientists and
extract 26 geometrical features, such as standard descriptors,                   clinicians might be skeptical about adopting suggested tech-
angles between consecutive vectors, and distances to coor-                       niques. An additional search in other digital databases would
dinate. After feature selection, classification was performed                    enrich our study with impactful preprocessing techniques
using the K-Nearest Neighbors (KNN) and Support Vector                           from other disciplines, such as biomedical engineering.
Machine (SVM) algorithms. A remarkable classification                               Another limitation is that we focused on gathering prepro-
accuracy of 98.79% was cited, significantly higher than the                      cessing strategies from the last six years to encompass the
classification based on features from the time, frequency,                       recent developments. Thus, there may be older noteworthy
or time-frequency domains. Furthermore, in a study to                            approaches in the field of HCI that might have been
identify epileptic seizures, four geometrical features were                      overlooked. Numerous novel EEG preprocessing method-
extracted from the Poincaré plot of DWT coefficients [146].                      ologies have originated as variations or amalgamations
Binary particle swarm optimization was employed to select                        of pre-existing approaches. Therefore, a comprehensive
features, and KNN and SVM were used to classify subjects                         understanding of the current landscape could elicit promising
as seizure or seizure-free to achieve an accuracy of 99.3                        future solutions. So we conclude that in future a wider time
%. Moreover, geometrical features have been used to                              window could prove beneficial.
detect alcoholism. After applying the phase space dynamic
technique, 34 geometrical features were extracted. After                         REFERENCES
selecting the most significant of these, 11 common classifiers,                    [1] P. Lahane, J. Jagtap, A. Inamdar, N. Karne, and R. Dev, ‘‘A review of
such as neural network, multilayer neural network, recurrent                           recent trends in EEG based brain-computer interface,’’ in Proc. Int. Conf.
                                                                                       Comput. Intell. Data Sci. (ICCIDS), Feb. 2019, pp. 1–6.
neural network, generalized regression neural network, and                         [2] N. Bigdely-Shamlo, T. Mullen, C. Kothe, K.-M. Su, and K. A. Robbins,
feedforward neural network were evaluated, resulting in a                              ‘‘The PREP pipeline: Standardized preprocessing for large-scale EEG
99.16% accuracy [69].                                                                  analysis,’’ Frontiers Neuroinform., vol. 9, p. 16, Jun. 2015.
                                                                                   [3] L. J. Gabard-Durnam, A. S. Mendez Leal, C. L. Wilkinson, and
   Conclusively, given the increased interest in HCI for                               A. R. Levin, ‘‘The Harvard automated processing pipeline for elec-
monitoring Cognitive Load with EEG across diverse com-                                 troencephalography (HAPPE): Standardized processing software for
puter interaction domains, the preprocessing of EEG data is                            developmental and high-artifact data,’’ Frontiers Neurosci., vol. 12, p. 97,
                                                                                       Feb. 2018.
rather challenging. Conventional approaches have probably                          [4] A. R. Levin, A. S. Méndez Leal, L. J. Gabard-Durnam, and
reached their performance limits, and novel approaches are                             H. M. O’Leary, ‘‘BEAPP: The batch electroencephalography automated
taking center stage. However, there is no consensus on a                               processing platform,’’ Frontiers Neurosci., vol. 12, p. 513, Aug. 2018.
                                                                                   [5] J. R. da Cruz, V. Chicherov, M. H. Herzog, and P. Figueiredo, ‘‘An
standardized solution. Within this perspective, the suggested                          automatic pre-processing pipeline for EEG analysis (APP) based on
three-tier noise-oriented preprocessing approach offers a                              robust statistics,’’ Clin. Neurophysiol., vol. 129, no. 7, pp. 1427–1437,
structured alternative, providing information for developing                           2018.
                                                                                   [6] M. Miyakoshi, Makoto’s Preprocessing Pipeline.
an optimized protocol for computerized Cognitive Load EEG
                                                                                   [7] D. Gruber, Streamline Your EEGLAB Experience.
experiments.                                                                       [8] A. Gramfort, M. Luessi, E. Larson, D. A. Engemann, D. Strohmeier,
   Limitations: Previous reviews on EEG classification                                 C. Brodbeck, L. Parkkonen, and M. S. Hämäläinen, ‘‘MNE software
included denoising but focused on ‘‘Cognitive Workload’’,                              for processing MEG and EEG data,’’ NeuroImage, vol. 86, pp. 446–460,
                                                                                       Feb. 2014.
extracting works more related to the workplace [33],                               [9] F. Tadel, S. Baillet, J. C. Mosher, D. Pantazis, and R. M. Leahy,
[34]. This study is a portion of bigger research regarding                             ‘‘Brainstorm: A user-friendly application for MEG/EEG analysis,’’
working memory; therefore, the keywords for extracting                                 Comput. Intell. Neurosci., vol. 2011, pp. 1–13, Jan. 2011.
                                                                                  [10] A. Delorme, ‘‘EEG is better left alone,’’ Sci. Rep., vol. 13, p. 2372,
papers targeted the broad concept of Working Memory                                    Feb. 2023.
EEG experiments. Hereby, the portion related to one basic                         [11] S. Sadiya, T. Alhanai, and M. M. Ghassemi, ‘‘Artifact detection and
concept of Working Memory, Cognitive Load, was used.                                   correction in EEG data: A review,’’ in Proc. 10th Int. IEEE/EMBS Conf.
                                                                                       Neural Eng. (NER), May 2021, pp. 495–498.
Since the term ‘‘Cognitive Load’’ stems from a learning                           [12] M. M. N. Mannan, M. A. Kamran, and M. Y. Jeong, ‘‘Identification and
theory [20], the keywords ‘‘EEG’’ AND ‘‘Cognitive load’’                               removal of physiological artifacts from electroencephalogram signals: A
adopted by our study may elicit works more related to                                  review,’’ IEEE Access, vol. 6, pp. 30630–30652, 2018.
                                                                                  [13] A. Sinha, D. Roy, R. Chaki, B. K. De, and S. K. Saha, ‘‘Readability
learning. In the future, to overcome this issue, more precise                          analysis based on cognitive assessment using physiological sensing,’’
keywords would enrich our study. Specifically, the terms                               IEEE Sensors J., vol. 19, no. 18, pp. 8127–8135, Sep. 2019.
‘‘Mental Workload’’ and ‘‘Cognitive Workload’’ that stem                          [14] B. Volmer, J. Baumeister, S. Von Itzstein, M. Schlesewsky,
                                                                                       I. Bornkessel-Schlesewsky, and B. H. Thomas, ‘‘Event related brain
from a workplace theory [21] could extract more prepro-
                                                                                       responses reveal the impact of spatial augmented reality predictive cues
cessing approaches targeting the working environment and                               on mental effort,’’ IEEE Trans. Vis. Comput. Graphics, vol. 29, no. 12,
performance.                                                                           pp. 4990–5007, Dec. 2023.
   EEG preprocessing and Cognitive Load are multidis-                             [15] X. Chen, X. Xu, A. Liu, S. Lee, X. Chen, X. Zhang, M. J. McKeown,
                                                                                       and Z. J. Wang, ‘‘Removal of muscle artifacts from the EEG: A review
ciplinary topics. Related reviews extracted articles from                              and recommendations,’’ IEEE Sensors J., vol. 19, no. 14, pp. 5353–5368,
multidisciplinary databases, such as Web of Science [15],                              Jul. 2019.

VOLUME 12, 2024                                                                                                                                             23485

---

                                                              K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

[16] J. Mateo, E. Sánchez-Morla, and J. Santos, ‘‘A new method for removal           [39] A. Borowicz, ‘‘Using a multichannel Wiener filter to remove eye-blink
     of powerline interference in ECG and EEG recordings,’’ Comput. Elect.                artifacts from EEG data,’’ Biomed. Signal Process. Control, vol. 45,
     Eng., vol. 45, pp. 235–248, Jul. 2015.                                               pp. 246–255, Aug. 2018.
[17] A. de Cheveigné and D. Arzounian, ‘‘Robust detrending, rereferencing,           [40] S. J. Luck, Applied Event-Related Potential Data Analysis. LibreTexts,
     outlier detection, and inpainting for multichannel data,’’ NeuroImage,               2022.
     vol. 172, pp. 903–912, May 2018.                                                [41] ERP Boot Camp, Example of Scrolling Through a Continuous Dataset to
[18] A. Qayyum, M. K. A. A. Khan, M. Mazher, and M. Suresh, ‘‘Classifi-                   Assess Bad Channels and Artifacts, Ch. 7.
     cation of EEG learning and resting states using 1D-convolutional neural              For this Youtube video no publisher name and location are provided. The
     network for cognitive load assesment,’’ in Proc. IEEE Student Conf. Res.             channel name is ERP Boot Camp.
     Develop. (SCOReD), Nov. 2018, pp. 1–5.                                          [42] A. Widmann, E. Schröger, and B. Maess, ‘‘Digital filter design for
[19] R. Abreu, A. Leal, and P. Figueiredo, ‘‘EEG-informed fMRI: A review                  electrophysiological data—A practical approach,’’ J. Neurosci. Methods,
     of data analysis methods,’’ Frontiers Hum. Neurosci., vol. 12, p. 29,                vol. 250, pp. 34–46, Jul. 2015.
     Feb. 2018.                                                                      [43] K. Sundaram, ‘‘FPGA based filters for EEG pre-processing,’’ in Proc.
[20] J. Sweller, J. J. G. van Merriënboer, and F. Paas, ‘‘Cognitive architecture          2nd Int. Conf. Sci. Technol. Eng. Manage. (ICONSTEM), Mar. 2016,
     and instructional design: 20 years later,’’ Educ. Psychol. Rev., vol. 31,            pp. 572–576.
     no. 2, pp. 261–292, Jun. 2019.                                                  [44] U. Shukla, G. J. Saxena, M. Kumar, A. S. Bafila, A. Pundir, and S. Singh,
[21] C. D. Wickens, ‘‘Multiple resources and mental workload,’’ Hum.                      ‘‘An improved decision support system for identification of abnormal
     Factors, vol. 50, no. 3, pp. 449–455, Jun. 2008.                                     EEG signals using a 1D convolutional neural network and Savitzky-Golay
[22] J. A. Urigüen and B. Garcia-Zapirain, ‘‘EEG artifact removal—                        filtering,’’ IEEE Access, vol. 9, pp. 163492–163503, 2021.
     State-of-the-art and guidelines,’’ J. Neural Eng., vol. 12, Apr. 2015,          [45] Y. Yan, H. Zhou, L. Huang, X. Cheng, and S. Kuang, ‘‘A novel two-stage
     Art. no. 031001.                                                                     refine filtering method for EEG-based motor imagery classification,’’
[23] S.-P. Kim, Preprocessing of EEG. Singapore: Springer, 2018, pp. 15–33.               Frontiers Neurosci., vol. 15, Sep. 2021, Art. no. 657540.
[24] X. Jiang, G.-B. Bian, and Z. Tian, ‘‘Removal of artifacts from EEG              [46] M. Z. I. Ahmed, N. Sinha, E. Ghaderpour, S. Phadikar, and R. Ghosh,
     signals: A review,’’ Sensors, vol. 19, no. 5, p. 987, Feb. 2019.                     ‘‘A novel baseline removal paradigm for subject-independent features in
[25] R. Martinek, M. Ladrova, M. Sidikova, R. Jaros, K. Behbehani,                        emotion classification using EEG,’’ Bioengineering, vol. 10, no. 1, p. 54,
     R. Kahankova, and A. Kawala-Sterniuk, ‘‘Advanced bioelectrical signal                2023.
     processing methods: Past, present and future approach—Part II: Brain            [47] A. Chaddad, Y. Wu, R. Kateb, and A. Bouridane, ‘‘Electroencephalogra-
     signals,’’ Sensors, vol. 21, no. 19, p. 6343, 2021.                                  phy signal processing: A comprehensive review and analysis of methods
[26] M. Sheoran, S. Kumar, and S. Chawla, ‘‘Methods of denoising of                       and techniques,’’ Sensors, vol. 23, no. 14, p. 6434, Jul. 2023.
     electroencephalogram signal: A review,’’ Int. J. Biomed. Eng. Technol.,         [48] R. Martinez Orellana, B. Erem, and D. H. Brooks, ‘‘Time invariant multi
     vol. 18, p. 385, Jan. 2015.                                                          electrode averaging for biomedical signals,’’ in Proc. IEEE Int. Conf.
[27] M. K. Islam, A. Rastegarnia, and Z. Yang, ‘‘Methods for artifact detection           Acoust., Speech Signal Process., May 2013, pp. 1242–1246.
     and removal from scalp EEG: A review,’’ Clin. Neurophysiol., vol. 46,           [49] H. Mir, I. Prasad, K. Yu, N. Thakor, and H. Al-Nashash, ‘‘ERP signal
     nos. 4–5, pp. 287–305, Nov. 2016.                                                    estimation from single trial EEG,’’ in Proc. 36th Annu. Int. Conf. IEEE
[28] H. Zhang, M. Zhao, C. Wei, D. Mantini, Z. Li, and Q. Liu, ‘‘EEG-                     Eng. Med. Biol. Soc., Aug. 2014, pp. 2989–2992.
     denoiseNet: A benchmark dataset for deep learning solutions of EEG              [50] T. A. Suhail, K. P. Indiradevi, E. M. Suhara, S. A. Poovathinal, and
     denoising,’’ J. Neural Eng., vol. 18, no. 5, Oct. 2021, Art. no. 056057.             A. Anitha, ‘‘Performance analysis of mother wavelet functions and
[29] K. A. Robbins, J. Touryan, T. Mullen, C. Kothe, and N. Bigdely-                      thresholding methods for denoising EEG signals during cognitive tasks,’’
     Shamlo, ‘‘How sensitive are EEG results to preprocessing methods: A                  in Proc. Int. Conf. Power, Instrum., Control Comput. (PICC), Dec. 2020,
     benchmarking study,’’ IEEE Trans. Neural Syst. Rehabil. Eng., vol. 28,               pp. 1–6.
     no. 5, pp. 1081–1090, May 2020.                                                 [51] P. Divya and B. A. Devi, ‘‘Epileptic EEG signal denoising enhancement
[30] M. Grobbelaar, S. Phadikar, E. Ghaderpour, A. F. Struck, N. Sinha,                   using improved threshold based wavelet method,’’ in Proc. Int. Conf.
     R. Ghosh, and M. Z. I. Ahmed, ‘‘A survey on denoising techniques of                  Syst., Comput., Autom. Netw. (ICSCAN), Jul. 2021, pp. 1–4.
     electroencephalogram signals using wavelet transform,’’ Signals, vol. 3,        [52] M. N. Tibdewal, M. Mahadevappa, A. K. Ray, M. Malokar, and H. R. Dey,
     no. 3, pp. 577–586, Aug. 2022.                                                       ‘‘Power line and ocular artifact denoising from EEG using notch filter and
[31] D. Gorjan, K. Gramann, K. De Pauw, and U. Marusic, ‘‘Removal of                      wavelet transform,’’ in Proc. 3rd Int. Conf. Comput. for Sustain. Global
     movement-induced EEG artifacts: Current state of the art and guidelines,’’           Develop. (INDIACom), Mar. 2016, pp. 1654–1659.
     J. Neural Eng., vol. 19, no. 1, Feb. 2022, Art. no. 011004.                     [53] S. N. S. S. Daud, R. Sudirman, N. H. Mahmood, and C. Omar, ‘‘Denoising
[32] M. F. Mridha, S. C. Das, M. M. Kabir, A. A. Lima, M. R. Islam, and                   semi-simulated EEG signal contaminated ocular noise using various
     Y. Watanobe, ‘‘Brain-computer interface: Advancement and challenges,’’               wavelet filters,’’ in Proc. 13th Int. Conf. Inf. Commun. Syst. (ICICS),
     Sensors, vol. 21, no. 17, p. 5746, Aug. 2021.                                        Jun. 2022, pp. 452–457.
[33] Y. Zhou, S. Huang, Z. Xu, P. Wang, X. Wu, and D. Zhang, ‘‘Cognitive             [54] C. I. Salis, A. E. Malissovas, P. A. Bizopoulos, A. T. Tzallas,
     workload recognition using EEG signals and machine learning: A                       P. A. Angelidis, and D. G. Tsalikakis, ‘‘Denoising simulated EEG
     review,’’ IEEE Trans. Cognit. Develop. Syst., vol. 14, no. 3, pp. 799–818,           signals: A comparative study of EMD, wavelet transform and Kalman
     Sep. 2022.                                                                           filter,’’ in Proc. 13th IEEE Int. Conf. Bioinf. BioEngineering, Nov. 2013,
[34] A. Craik, Y. He, and J. L. Contreras-Vidal, ‘‘Deep learning for                      pp. 1–4.
     electroencephalogram (EEG) classification tasks: A review,’’ J. Neural          [55] X.-B. Qin, Y.-Z. Zhang, M.-T. Huang, and M. Wang, ‘‘EEG sig-
     Eng., vol. 16, no. 3, Apr. 2019, Art. no. 031001.                                    nal recognition based on wavelet transform and neural network,’’
[35] Y. Roy, H. Banville, I. Albuquerque, A. Gramfort, T. H. Falk, and                    in Proc. Int. Symp. Comput., Consum. Control (IS3C), Jul. 2016,
     J. Faubert, ‘‘Deep learning-based electroencephalography analysis: A                 pp. 523–526.
     systematic review,’’ J. Neural Eng., vol. 16, no. 5, Aug. 2019,                 [56] A. Egambaram, N. Badruddin, V. S. Asirvadam, and T. Begum,
     Art. no. 051001.                                                                     ‘‘Comparison of envelope interpolation techniques in empirical mode
[36] M. Hassan and S. Md. Rabiul Islam, ‘‘Design and implementation of pre-               decomposition (EMD) for eyeblink artifact removal from EEG,’’ in
     processing chip for brain computer interface machine,’’ in Proc. Int. Conf.          Proc. IEEE EMBS Conf. Biomed. Eng. Sci. (IECBES), Dec. 2016,
     Robot., Elect. Signal Process. Techn. (ICREST), Jan. 2019, pp. 428–433.              pp. 590–595.
[37] D. Candia-Rivera, V. Catrambone, and G. Valenza, ‘‘The role of elec-            [57] J. Vosskuhl, T. P. Mutanen, T. Neuling, R. J. Ilmoniemi, and
     troencephalography electrical reference in the assessment of functional              C. S. Herrmann, ‘‘Signal-space projection suppresses the tACS artifact
     brain–heart interplay: From methodology to user guidelines,’’ J. Neurosci.           in EEG recordings,’’ Frontiers Hum. Neurosci., vol. 14, Dec. 2020,
     Methods, vol. 360, Aug. 2021, Art. no. 109269.                                       Art. no. 536070.
[38] J. Medeiros, R. Couceiro, J. Castelhano, M. C. Branco, G. Duarte,               [58] B. U. Westner, S. S. Dalal, A. Gramfort, V. Litvak, J. C. Mosher,
     C. Duarte, J. Durães, H. Madeira, P. Carvalho, and C. Teixeira, ‘‘Software           R. Oostenveld, and J.-M. Schoffelen, ‘‘A unified view on beamformers
     code complexity assessment using EEG features,’’ in Proc. 41st Annu. Int.            for M/EEG source reconstruction,’’ NeuroImage, vol. 246, Feb. 2022,
     Conf. IEEE Eng. Med. Biol. Soc. (EMBC), Jul. 2019, pp. 1413–1416.                    Art. no. 118789.


## 23486                                                                                                                                              VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

 [59] M. Uji, N. Cross, F. B. Pomares, A. A. Perrault, A. Jegou, A. Nguyen,            [78] N. Mashhadi, A. Z. Khuzani, M. Heidari, and D. Khaledyan, ‘‘Deep
      U. Aydin, J.-M. Lina, T. T. Dang-Vu, and C. Grova, ‘‘Data-driven                      learning denoising for EOG artifacts removal from EEG signals,’’ in Proc.
      beamforming technique to attenuate ballistocardiogram artefacts in                    IEEE Global Humanitarian Technol. Conf. (GHTC), Oct. 2020, pp. 1–6.
      electroencephalography–functional magnetic resonance imaging without             [79] Y. Yu, X. Si, C. Hu, and J. Zhang, ‘‘A review of recurrent neural networks:
      detecting cardiac pulses in electrocardiography recordings,’’ Hum. Brain              LSTM cells and network architectures,’’ Neural Comput., vol. 31, no. 7,
      Mapping, vol. 42, no. 12, pp. 3993–4021, 2021.                                        pp. 1235–1270, Jul. 2019.
 [60] A. Bera, N. Das, and M. Chakraborty, ‘‘Optimal filtering of single channel       [80] R. C. Staudemeyer and E. R. Morris, ‘‘Understanding LSTM—A
      EEG data using linear filters,’’ in Proc. 6th Int. Conf. Bio Signals, Images,         tutorial into long short-term memory recurrent neural networks,’’ 2019,
      Instrum. (ICBSII), Feb. 2020, pp. 1–6.                                                arXiv:1909.09586.
 [61] X. Chen, X. Xu, A. Liu, M. J. McKeown, and Z. J. Wang, ‘‘The use                 [81] M. T. Sadiq, X. Yu, Z. Yuan, and M. Z. Aziz, ‘‘Motor imagery BCI
      of multivariate EMD and CCA for denoising muscle artifacts from few-                  classification based on novel two-dimensional modelling in empirical
      channel EEG recordings,’’ IEEE Trans. Instrum. Meas., vol. 67, no. 2,                 wavelet transform,’’ Electron. Lett., vol. 56, no. 25, pp. 1367–1369, 2020.
      pp. 359–370, Feb. 2018.                                                          [82] M. T. Sadiq, X. Yu, Z. Yuan, M. Z. Aziz, N. U. Rehman, W. Ding,
 [62] N. Bailey, M. Biabani, A. Hill, A. Miljevic, N. Rogasch, B. McQueen,                  and G. Xiao, ‘‘Motor imagery BCI classification based on multivariate
      O. Murphy, and P. Fitzgerald, ‘‘Introducing RELAX: An automated                       variational mode decomposition,’’ IEEE Trans. Emerg. Topics Comput.
      pre-processing pipeline for cleaning EEG data—Part 1: Algorithm and                   Intell., vol. 6, no. 5, pp. 1177–1189, Oct. 2022.
      application to oscillations,’’ Clin. Neurophysiol., vol. 149, pp. 178–201,       [83] M. T. Sadiq, X. Yu, Z. Yuan, F. Zeming, A. U. Rehman, I. Ullah,
      May 2023.                                                                             G. Li, and G. Xiao, ‘‘Motor imagery EEG signals decoding by multi-
                                                                                            variate empirical wavelet transform-based framework for robust brain–
 [63] I. Winkler, S. Haufe, and M. Tangermann, ‘‘Automatic classification of
                                                                                            computer interfaces,’’ IEEE Access, vol. 7, pp. 171431–171451, 2019.
      artifactual ICA-components for artifact removal in EEG signals,’’ Behav.
      Brain Functions, vol. 7, p. 30, Dec. 2011.                                       [84] R. Oostenveld, P. Fries, E. Maris, and J.-M. Schoffelen, ‘‘FieldTrip:
                                                                                            Open source software for advanced analysis of MEG, EEG, and invasive
 [64] M. Jas, D. A. Engemann, Y. Bekhti, F. Raimondo, and A. Gramfort,
                                                                                            electrophysiological data,’’ Comput. Intell. Neurosci., vol. 2011, pp. 1–9,
      ‘‘Autoreject: Automated artifact rejection for MEG and EEG data,’’
                                                                                            Jan. 2011.
      NeuroImage, vol. 159, pp. 417–429, Oct. 2017.
                                                                                       [85] Y. Liu, Y. Yu, Z. Ye, M. Li, Y. Zhang, Z. Zhou, D. Hu, and
 [65] P. Bloniasz, ‘‘Artifact subspace reconstruction (ASR) for electroen-                  L.-L. Zeng, ‘‘Fusion of spatial, temporal, and spectral EEG signatures
      cephalography artifact removal must be optimized for each unique                      improves multilevel cognitive load prediction,’’ IEEE Trans. Human-
      dataset,’’ Qeios, 2022.                                                               Mach. Syst., vol. 53, no. 2, pp. 357–366, Apr. 2023.
 [66] C. Chang, S. Hsu, L. Pion-Tonachini, and T. Jung, ‘‘Evaluation of artifact       [86] J. Rodrigues, M. Weiß, J. Hewig, and J. J. B. Allen, ‘‘EPOS: EEG
      subspace reconstruction for automatic artifact components removal in                  processing open-source scripts,’’ Frontiers Neurosci., vol. 15, Jun. 2021,
      multi-channel EEG recordings,’’ IEEE Trans. Biomed. Eng., vol. 67,                    Art. no. 660449.
      no. 4, pp. 1114–1121, Apr. 2020.                                                 [87] A. Pedroni, A. Bahreini, and N. Langer, ‘‘Automagic: Standardized
 [67] V. V. Nikulin, G. Nolte, and G. Curio, ‘‘A novel method for reliable and              preprocessing of big EEG data,’’ NeuroImage, vol. 200, pp. 460–473,
      fast extraction of neuronal EEG/MEG oscillations on the basis of spatio-              Oct. 2019.
      spectral decomposition,’’ NeuroImage, vol. 55, no. 4, pp. 1528–1535,             [88] M. T. Sadiq, X. Yu, Z. Yuan, M. Z. Aziz, S. Siuly, and W. Ding, ‘‘Toward
      Apr. 2011.                                                                            the development of versatile brain–computer interfaces,’’ IEEE Trans.
 [68] M. S. Hossain, S. Mahmud, A. Khandakar, N. Al-Emadi,                                  Artif. Intell., vol. 2, no. 4, pp. 314–328, Aug. 2021.
      F. A. Chowdhury, Z. B. Mahbub, M. B. I. Reaz, and M. E. H. Chowdhury,            [89] D. Moher, A. Liberati, J. Tetzlaff, and D. G. Altman, ‘‘Preferred
      ‘‘MultiResUNet3+: A full-scale connected multi-residual unet model to                 reporting items for systematic reviews and meta-analyses: The PRISMA
      denoise electrooculogram and electromyogram artifacts from corrupted                  statement,’’ Int. J. Surg., vol. 8, no. 5, pp. 336–341, 2010.
      electroencephalogram signals,’’ Bioengineering, vol. 10, no. 5, p. 579,          [90] V. Grubov, A. Badarin, and V. Maksimenko, ‘‘Analysis of information

## 2023.                                                                                 perception and processing during long-term and intense cognitive load

 [69] M. T. Sadiq, H. Akbari, S. Siuly, Y. Li, and P. Wen, ‘‘Alcoholic EEG                  using combined EEG and NIRS,’’ in Proc. Int. Conf. Nonlinearity, Inf.
      signals recognition based on phase space dynamic and geometrical                      Robot. (NIR), Dec. 2020, pp. 1–2.
      features,’’ Chaos, Solitons Fractals, vol. 158, May 2022, Art. no. 112036.       [91] S. M. Salaken, I. Hettiarachchi, L. Crameri, S. Hanoun, T. Nguyen, and
 [70] X. Xu, Y. Zhang, R. Zhang, and T. Xu, ‘‘Patient-specific method for                   S. Nahavandi, ‘‘Evaluation of classification techniques for identifying
      predicting epileptic seizures based on DRSN-GRU,’’ Biomed. Signal                     cognitive load levels using EEG signals,’’ in Proc. IEEE Int. Syst. Conf.
      Process. Control, vol. 81, Mar. 2023, Art. no. 104449.                                (SysCon), Aug. 2020, pp. 1–8.
 [71] A. Voulodimos, N. Doulamis, A. Doulamis, and E. Protopapadakis,                  [92] M. Elkerdawy, M. Elhalaby, A. Hassan, M. Maher, D. Shawky, and
      ‘‘Deep learning for computer vision: A brief review,’’ Comput. Intell.                A. Badawi, ‘‘Building cognitive profiles of learners using EEG,’’ in Proc.
      Neurosci., vol. 2018, pp. 1–13, Feb. 2018.                                            11th Int. Conf. Inf. Commun. Syst. (ICICS), Apr. 2020, pp. 027–032.
                                                                                       [93] K. Pollmann, O. Stefani, A. Bengsch, M. Peissner, and M. Vukelić,
 [72] H. Zhang, C. Wei, M. Zhao, Q. Liu, and H. Wu, ‘‘A novel convolutional
                                                                                            ‘‘How to work in the car of the future?: A neuroergonomical study
      neural network model to remove muscle artifacts from EEG,’’ in Proc.
                                                                                            assessing concentration, performance and workload based on subjective,
      IEEE Int. Conf. Acoust., Speech Signal Process. (ICASSP), Jun. 2021,
                                                                                            behavioral and neurophysiological insights,’’ in Proc. CHI Conf. Hum.
      pp. 1265–1269.
                                                                                            Factors Comput. Syst., New York, NY, USA, 2019, pp. 1–14.
 [73] Y. An, H. K. Lam, and S. H. Ling, ‘‘Auto-denoising for EEG signals
                                                                                       [94] V. Parekh, M. Bilalpur, C. V. Jawahar, S. Kumar, S. Winkler, and
      using generative adversarial network,’’ Sensors, vol. 22, no. 5, p. 1750,
                                                                                            R. Subramanian, ‘‘Investigating the generalizability of EEG-based
      Feb. 2022.
                                                                                            cognitive load estimation across visualizations,’’ in Proc. 20th Int. Conf.
 [74] W. Sun, Y. Su, X. Wu, and X. Wu, ‘‘A novel end-to-end 1D-ResCNN                       Multimodal Interact., Adjunct, New York, NY, USA, 2018, pp. 1–5.
      model to remove artifact from EEG signals,’’ Neurocomputing, vol. 404,           [95] J. F. Vargas, B. Zhou, H. Bello, and P. Lukowicz, ‘‘Brainwear: Towards
      pp. 108–121, Sep. 2020.                                                               multi-modal garment integrated EEG,’’ in Proc. ISWC, New York, NY,
 [75] C. Yildirim, ‘‘A review of deep learning approaches to EEG-based                      USA, 2021, pp. 113–118.
      classification of cybersickness in virtual reality,’’ in Proc. IEEE Int. Conf.   [96] J.-H. Kwon, E. Kim, C.-H. Im, and D.-W. Kim, ‘‘Classification of
      Artif. Intell. Virtual Reality (AIVR), Dec. 2020, pp. 351–357.                        different cognitive load using electroencephalogram(EEG): Preliminary
 [76] F. Havugimana, M. B. Muhammad, K. A. Moinudin, and M. Yeasin,                         study,’’ in Proc. Joint 10th Int. Conf. Soft Comput. Intell. Syst. (SCIS) 19th
      ‘‘Predicting cognitive load using parameter-optimized CNN from spatial–               Int. Symp. Adv. Intell. Syst. (ISIS), Dec. 2018, pp. 205–208.
      spectral representation of EEG recordings,’’ in Proc. 20th IEEE Int. Conf.       [97] M. Beiramvand, T. Lipping, N. Karttunen, and R. Koivula, ‘‘Mental
      Mach. Learn. Appl. (ICMLA), Dec. 2021, pp. 710–715.                                   workload assessment using low-channel prefrontal EEG signals,’’ in
 [77] F. Lotte, L. Bougrain, A. Cichocki, M. Clerc, M. Congedo, A. Rakotoma-                Proc. IEEE Int. Symp. Med. Meas. Appl. (MeMeA), Jun. 2023, pp. 1–5.
      monjy, and F. Yger, ‘‘A review of classification algorithms for EEG-based        [98] Y. Kwak, K. Kong, W. Song, B. Min, and S. Kim, ‘‘Multilevel feature
      brain–computer interfaces: A 10 year update,’’ J. Neural Eng., vol. 15,               fusion with 3D convolutional neural network for EEG-based workload
      Apr. 2018, Art. no. 031005.                                                           estimation,’’ IEEE Access, vol. 8, pp. 16009–16021, 2020.

VOLUME 12, 2024                                                                                                                                                   23487

---

                                                               K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

 [99] W. Zhang and Q. Liu, ‘‘Using the center loss function to improve deep          [118] M. O. Zhuravlev, R. V. Ukolov, A. E. Runnova, and A. A. Titova, ‘‘The
      learning performance for EEG signal classification,’’ in Proc. 10th Int.             method of spatial–temporal analysis of various oscillational modes in the
      Conf. Adv. Comput. Intell. (ICACI), Mar. 2018, pp. 578–582.                          EEG brain activity,’’ in Proc. Int. Conf. Quality Manage., Transp. Inf.
[100] M. Jiménez-Guarneros and P. Gómez-Gil, ‘‘Custom domain adaptation:                   Secur., Inf. Technol. (IT&QM&IS), Sep. 2020, pp. 562–565.
      A new method for cross-subject, EEG-based cognitive load recognition,’’        [119] A. Kujur, A. Bhattacharya, G. Sharma, and J. Kumar, ‘‘Prediction of
      IEEE Signal Process. Lett., vol. 27, pp. 750–754, 2020.                              workload under distraction using supervised learning algorithms,’’ in
[101] S. Kuanar, V. Athitsos, N. Pradhan, A. Mishra, and K. R. Rao, ‘‘Cognitive            Proc. 3rd Int. Conf. Issues Challenges Intell. Comput. Techn. (ICICT),
      analysis of working memory load from EEG, by a deep recurrent neural                 Nov. 2022, pp. 1–5.
      network,’’ in Proc. IEEE Int. Conf. Acoust., Speech Signal Process.            [120] M.-K. Jung, H. Kim, S. Lee, J. B. Kim, and D.-J. Kim, ‘‘Interpretability of
      (ICASSP), Apr. 2018, pp. 2576–2580.                                                  hybrid feature using graph neural networks from mental arithmetic based
[102] F. Havugimana, K. A. Moinudin, and M. Yeasin, ‘‘Deep learning                        EEG,’’ in Proc. 11th Int. Winter Conf. Brain-Comput. Interface (BCI),
      framework for modeling cognitive load from small and noisy EEG data,’’               Feb. 2023, pp. 1–5.
      IEEE Trans. Cogn. Developmental Syst., early access, 2023.                     [121] O. Ortiz, D. Blustein, and U. Kuruganti, ‘‘Test-retest reliability of
[103] J. Mercier, K. Whissell-Turner, A. Paradis, and I. Avaca, ‘‘Good                     time-domain EEG features to assess cognitive load using a wireless dry-
      vibrations: Tuning a systems dynamics model of affect and cognition                  electrode system,’’ in Proc. 42nd Annu. Int. Conf. IEEE Eng. Med. Biol.
      in learning to the appropriate frequency bands of fine-grained temporal              Soc. (EMBC), Jul. 2020, pp. 2885–2888.
      sequences of data: Frequency bands of affect and cognition,’’ in Proc.         [122] M. M. Swerdloff and L. J. Hargrove, ‘‘Identifying the onset of increased
      9th Int. Conf. Softw. Develop. Technol. Enhancing Accessibility Fighting             cognitive load using event-related potentials in electroencephalography,’’
      Info-Exclusion, New York, NY, USA, 2021, pp. 194–202.                                in Proc. 10th Int. IEEE/EMBS Conf. Neural Eng. (NER), May 2021,
[104] D. Shakti, S. Saha, V. Sardana, P. Akula, C. M. Ananda, and S. Tewary,               pp. 909–912.
      ‘‘EEG as a tool to measure cognitive load while playing sudoku: A              [123] G. Zhu, F. Zong, H. Zhang, B. Wei, and F. Liu, ‘‘Cognitive load
      preliminary study,’’ in Proc. 3rd Int. Conf. Electron., Mater. Eng. Nano-            during multitasking can be accurately assessed based on single channel
      Technology (IEMENTech), Aug. 2019, pp. 1–5.                                          electroencephalography using graph methods,’’ IEEE Access, vol. 9,
[105] T. Kosch, A. Schmidt, S. Thanheiser, and L. L. Chuang, ‘‘One does not                pp. 33102–33109, 2021.
      simply RSVP: Mental workload to select speed reading parameters using          [124] E. M. Barrella, C. Cowan, J. Girdner, M. K. Watson, and R. Anderson,
      electroencephalography,’’ in Proc. CHI Conf. Hum. Factors Comput.                    ‘‘Measuring connections: Engineering students’ cognitive activities and
      Syst., New York, NY, USA, 2020, pp. 1–13.                                            performance on complex tasks,’’ in Proc. IEEE Frontiers Educ. Conf.
[106] V. Yoghourdjian, Y. Yang, T. Dwyer, L. Lawrence, M. Wybrow, and                      (FIE), Oct. 2019, pp. 1–8.
      K. Marriott, ‘‘Scalability of network visualisation from a cognitive           [125] H. Yagura, H. Tanaka, T. Kinoshita, H. Watanabe, S. Motomura,
      load perspective,’’ IEEE Trans. Vis. Comput. Graphics, vol. 27, no. 2,               K. Sudoh, and S. Nakamura, ‘‘Analysis of selective attention processing
      pp. 1677–1687, Feb. 2021.                                                            on experienced simultaneous interpreters using EEG phase synchroniza-
[107] X. Meng, W. Zheng, and K. Huang, ‘‘Cognitive load evaluation of                      tion,’’ in Proc. 42nd Annu. Int. Conf. IEEE Eng. Med. Biol. Soc. (EMBC),
      human-computer interface based on EEG multi-dimensional feature,’’                   Jul. 2020, pp. 66–69.
      in Proc. IEEE 25th Int. Conf. Intell. Transp. Syst. (ITSC), Oct. 2022,         [126] M. Z. Baig and M. Kavakli, ‘‘Analyzing novice and expert user’s cognitive
      pp. 1536–1541.                                                                       load in using a multi-modal interface system,’’ in Proc. 26th Int. Conf.
[108] Y. Liang, W. Liang, J. Qu, and J. Yang, ‘‘Experimental study on EEG with             Syst. Eng. (ICSEng), Dec. 2018, pp. 1–7.
      different cognitive load,’’ in Proc. IEEE Int. Conf. Syst., Man, Cybern.       [127] Y. Ahmed, J. Gaber, H. A. Gabbar, and J. Ren, ‘‘EEG-based integrated
      (SMC), Oct. 2018, pp. 4351–4356.                                                     solution for drivers and safe transportation,’’ in Proc. IEEE 4th Int.
[109] Z. Song, M. Li, L. Wu, Y. Wu, G. Xu, F. Lin, and W. Liao, ‘‘An adaptive-             Conf. Cybern., Cognition Mach. Learn. Appl. (ICCCMLA), Oct. 2022,
      load classifier based on cognitive load similarity,’’ IEEE Sensors J.,               pp. 227–232.
      vol. 23, no. 18, pp. 21978–21988, Sep. 2023.                                   [128] E. Alyan, S. Arnau, J. E. Reiser, S. Getzmann, M. Karthaus, and
[110] M. Bilalpur, M. Kankanhalli, S. Winkler, and R. Subramanian, ‘‘EEG-                  E. Wascher, ‘‘Decoding eye blink and related EEG activity in realistic
      based evaluation of cognitive workload induced by acoustic parameters                working environments,’’ IEEE J. Biomed. Health Inform., vol. 27, no. 12,
      for data sonification,’’ in Proc. 20th ACM Int. Conf. Multimodal Interact.,          pp. 5745–5754, Dec. 2023.
      New York, NY, USA, 2018, pp. 315–323.                                          [129] D. Pulver, P. Angkan, P. Hungler, and A. Etemad, ‘‘EEG-based
[111] R. Spender, T. C. Davies, and S. D. Pinder, ‘‘Detecting changes in                   cognitive load classification using feature masked autoencoding and
      cognitive load through audified EEG,’’ in Proc. IEEE Region 10 Conf.                 emotion transfer learning,’’ in Proc. 25th Int. Conf. Multimodal Interact.,
      (TENCON), Dec. 2021, pp. 289–292.                                                    New York, NY, USA, 2023, pp. 190–197.
[112] K. Tamura, T. Okamoto, M. Oi, A. Shimada, K. Hatano, M. Yamada,                [130] A. Aygun, B. Lyu, T. Nguyen, Z. Haga, S. Aeron, and M. Scheutz,
      M. Lu, and S. Konomi, ‘‘Pilot study to estimate ‘difficult’ area in                  ‘‘Cognitive workload assessment via eye gaze and EEG in an interactive
      e-learning material by physiological measurements,’’ in Proc. 6th ACM                multi-modal driving task,’’ in Proc. Int. Conf. Multimodal Interact.,
      Conf. Learn. @ Scale, New York, NY, USA, 2019, pp. 1–4.                              New York, NY, USA, 2022, pp. 337–348.
[113] S. Ahmed, Md. A. A. Walid, and M. Islam, ‘‘EEG-based cognitive                 [131] D. He, B. Donmez, C. C. Liu, and K. N. Plataniotis, ‘‘High cognitive load
      load assessment in MATLAB GUI and impact on learning system,’’ in                    assessment in drivers through wireless electroencephalography and the
      Proc. 2nd Int. Conf. Adv. Inf. Commun. Technol. (ICAICT), Nov. 2020,                 validation of a modified N-back task,’’ IEEE Trans. Human-Mach. Syst.,
      pp. 484–487.                                                                         vol. 49, no. 4, pp. 362–371, Aug. 2019.
[114] M. H. Fard, K. Petrova, N. Kasabov, and G. Y. Wang, ‘‘Studying transfer        [132] T. Zhou, J. S. Cha, G. Gonzalez, J. P. Wachs, C. P. Sundaram, and
      of learning using a brain-inspired spiking neural network in the context             D. Yu, ‘‘Multimodal physiological signals for workload prediction in
      of learning a new programming language,’’ in Proc. IEEE Asia–Pacific                 robot-assisted surgery,’’ ACM Trans. Hum.-Robot Interact., vol. 9, no. 2,
      Conf. Comput. Sci. Data Eng. (CSDE), Dec. 2021, pp. 1–6.                             pp. 1–26, Jan. 2020.
[115] N. Peitek, A. Bergum, M. Rekrut, J. Mucke, M. Nadig, C. Parnin,                [133] L. Gerry, B. Ens, A. Drogemuller, B. Thomas, and M. Billinghurst,
      J. Siegmund, and S. Apel, ‘‘Correlates of programmer efficacy and                    ‘‘Levity: A virtual reality system that responds to cognitive load,’’ in
      their link to experience: A combined EEG and eye-tracking study,’’ in                Proc. CHI Conf. Hum. Factors Comput. Syst., New York, NY, USA, 2018,
      Proc. 30th ACM Joint Eur. Softw. Eng. Conf. Symp. Found. Softw. Eng.,                pp. 1–6.
      New York, NY, USA, Nov. 2022, pp. 120–131.                                     [134] K. Gupta, R. Hajika, Y. S. Pai, A. Duenser, M. Lochner, and
[116] H. Hijazi, J. Duraes, R. Couceiro, J. Castelhano, R. Barbosa, J. Medeiros,           M. Billinghurst, ‘‘In AI we trust: Investigating the relationship between
      M. Castelo-Branco, P. de Carvalho, and H. Madeira, ‘‘Quality evaluation              biosignals, trust and cognitive load in VR,’’ in Proc. 25th ACM Symp.
      of modern code reviews through intelligent biometric program compre-                 Virtual Reality Softw. Technol., New York, NY, USA, 2019, pp. 1–10.
      hension,’’ IEEE Trans. Softw. Eng., vol. 49, no. 2, pp. 626–645, Feb. 2023.    [135] M. Ahmadi, H. Bai, A. Chatburn, M. A. Najatabadi, B. C. Wünsche, and
[117] A. Diwakar, T. Kaur, C. Ralekar, and T. K. Gandhi, ‘‘Deep learning                   M. Billinghurst, ‘‘Comparison of physiological cues for cognitive load
      identifies brain cognitive load via EEG signals,’’ in Proc. IEEE 17th India          measures in VR,’’ in Proc. IEEE Conf. Virtual Reality 3D User Interfaces
      Council Int. Conf. (INDICON), Dec. 2020, pp. 1–5.                                    Abstr. Workshops (VRW), Mar. 2023, pp. 837–838.


## 23488                                                                                                                                                VOLUME 12, 2024


---

K. Kyriaki et al.: Comprehensive Survey of EEG Preprocessing Methods for Cognitive Load Assessment

[136] K. Gupta, R. Hajika, Y. S. Pai, A. Duenser, M. Lochner, and                                         DIMITRIOS KOUKOPOULOS received the
      M. Billinghurst, ‘‘Measuring human trust in a virtual assistant using                               Diploma degree in computer engineering and
      physiological sensing in virtual reality,’’ in Proc. IEEE Conf. Virtual                             informatics from the University of Patras, Greece,
      Reality 3D User Interfaces (VR), Mar. 2020, pp. 756–765.                                            the M.Sc. degree in communications and signal
[137] S. Baceviciute, A. Mottelson, T. Terkildsen, and G. Makransky,                                      processing from the Department of Electrical
      ‘‘Investigating representation of text and audio in educational VR using                            Engineering and Electronics, Imperial College
      learning outcomes and EEG,’’ in Proc. CHI Conf. Hum. Factors Comput.                                of Science, Technology and Medicine, and the
      Syst., New York, NY, USA, 2020, pp. 1–13.
                                                                                                          University of London, U.K., and the Ph.D. degree
[138] M. M. Swerdloff and L. J. Hargrove, ‘‘Quantifying cognitive load using
                                                                                                          in computer engineering and informatics from
      EEG during ambulation and postural tasks,’’ in Proc. 42nd Annu. Int.
                                                                                                          the University of Patras. He was a Faculty
      Conf. IEEE Eng. Med. Biol. Soc. (EMBC), Jul. 2020, pp. 2849–2852.
[139] A. Nakamura, Y. Suzuki, S. Yano, and T. Nomura, ‘‘EEG activity related     Member with the Department of Cultural Heritage Management and New
      to decrease in persistency of gait cycle variability during distracted     Technologies, University of Patras, from 2013 to 2019; the University of
      walking,’’ in Proc. IEEE 3rd Global Conf. Life Sci. Technol. (LifeTech),   West Greece, from 2008 to 2013; and in other tertiary education institutions.
      Mar. 2021, pp. 183–184.                                                    He is currently an Associate Professor with the Department of History and
[140] A. Qayyum, I. Faye, A. S. Malik, and M. Mazher, ‘‘Assessment of            Archaeology, University of Patras. He participated as a researcher in many
      cognitive load using multimedia learning and resting states with deep      EU and national-funded projects. He is the author of more than 75 papers
      learning perspective,’’ in Proc. IEEE-EMBS Conf. Biomed. Eng. Sci.         in well-known international journals, such as Theoretical Computer Science,
      (IECBES), Mali, Dec. 2018, pp. 600–605.                                    ACM Transactions on Computer Systems, Journal of Parallel and Distributed
[141] P. Bashivan, G. M. Bidelman, and M. Yeasin, ‘‘Spectrotemporal dynamics     Computing, Journal of Educational Computing Research, Multimedia
      of the EEG during working memory encoding and maintenance predicts         Tools and Applications, and Heritage, and conferences, such as Euromed,
      individual behavioral capacity,’’ Eur. J. Neurosci., vol. 40, no. 12,      IMET, SPAA, HiPC, and DISC. His research interests include algorithms,
      pp. 3774–3784, Dec. 2014.                                                  trustworthy multimedia networks, and cultural technology. He has served as
[142] W. L. Lim, O. Sourina, and L. P. Wang, ‘‘STEW: Simultaneous task EEG       a member of the program committee in various conferences and as a reviewer
      workload data set,’’ IEEE Trans. Neural Syst. Rehabil. Eng., vol. 26,      in many journals. He is an Editor of Handbook for Applications in Cultural
      no. 11, pp. 2106–2114, Nov. 2018.
                                                                                 Heritage Environments.
[143] X. Yu, M. Z. Aziz, M. T. Sadiq, Z. Fan, and G. Xiao, ‘‘A new framework
      for automatic detection of motor and mental imagery EEG signals for
      robust BCI systems,’’ IEEE Trans. Instrum. Meas., vol. 70, pp. 1–12,
      2021.
[144] N. Salimi, M. Barlow, and E. Lakshika, ‘‘Mental workload classification
      using short duration EEG data: An ensemble approach based on
      individual channels,’’ in Proc. IEEE Symp. Ser. Comput. Intell. (SSCI),
      Dec. 2019, pp. 393–398.
[145] H. Akbari, M. T. Sadiq, M. Payan, S. S. Esmaili, H. Baghri, and
      H. Bagheri, ‘‘Depression detection based on geometrical features
      extracted from SODP shape of EEG signals and binary PSO,’’ Traitement
      du Signal, vol. 38, no. 1, pp. 13–26, Feb. 2021.
[146] H. Akbari, M. T. Sadiq, N. Jafari, J. Too, N. Mikaeilvand, A. Cicone,
      and S. Serra-Capizzano, ‘‘Recognizing seizure using Poincaré plot of
      EEG signals and graphical features in DWT domain,’’ Bratislava Med.
      J., vol. 124, pp. 12–24, Jan. 2023.                                                                   CHRISTOS A. FIDAS received the Diploma
                                                                                                            degree in electrical and computer engineering and
                                                                                                            the Ph.D. degree in information systems from
                                                                                                            the University of Patras, Greece. He is currently
                                                                                                            an Associate Professor with the Department of
                          KONSTANTINA KYRIAKI received the B.S.                                             Electrical and Computer Engineering, University
                          degree in applied informatics from the University                                 of Patras, and an Expert Member of the Inter-
                          of Macedonia, Thessaloniki, Greece, in 2002,                                      national Federation for Information Processing
                          and the M.S. degree in information systems                                        (IFIP) on the TC-13 Human-Computer Interaction
                          from The University of Sheffield, Sheffield, U.K.,                                Group. He has an extensive publication record
                          in 2004.                                               in reputable scientific journals and conferences, and has been granted a
                             She is currently a Research Assistant with the      patent. His research interests include information systems, emphasizing
                          Interactive Technologies Laboratory, Department        human–computer interaction, usable-security, and cultural heritage. He has
                          of Electrical and Computer Engineering, Uni-           received several scientific awards and research grants for his contributions
                          versity of Patras, Patras, Greece. Her research        to the field. For more information, visit the link (http://cfidas.info).
interests include working memory and EEG analysis.

VOLUME 12, 2024                                                                                                                                        23489

---