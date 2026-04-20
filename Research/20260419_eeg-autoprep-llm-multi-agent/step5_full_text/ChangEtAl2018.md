---
citation_key: "ChangEtAl2018"
title: "Evaluation of Artifact Subspace Reconstruction for Automatic EEG Artifact Removal"
authors: "Chi-Yuan Chang; Sheng-Hsiou Hsu; Luca Pion-Tonachini; Tzyy-Ping Jung"
year: 2018
doi: "10.1109/embc.2018.8512547"
arxiv_id: ""
journal: "2018 40th Annual International Conference of the IEEE EMBC"
source: "publisher PDF [user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 5.0
cluster: "eeg_preprocessing_expert"
pdf_file: "full_pdf/Chang2018.pdf"
---

# Evaluation of Artifact Subspace Reconstruction for Automatic EEG Artifact Removal

**Authors**: Chi-Yuan Chang, Sheng-Hsiou Hsu, Luca Pion-Tonachini, Tzyy-Ping Jung
**Year**: 2018
**Journal/Venue**: 2018 40th Annual International Conference of the IEEE EMBC
**DOI**: [10.1109/embc.2018.8512547](https://doi.org/10.1109/embc.2018.8512547)

> **Screening**: Tier 1 · composite 5.0 · cluster `eeg_preprocessing_expert` · ASR evaluation — parameter-sensitivity reference for the HPO axis.

---

## Full Text (extracted from PDF)

Evaluation of Artifact Subspace Reconstruction
                              for Automatic EEG Artifact Removal
                 Chi-Yuan Chang, Student Member, IEEE, Sheng-Hsiou Hsu, Student Member, IEEE,
                  Luca Pion-Tonachini, Student Member, IEEE, and Tzyy-Ping Jung, Fellow, IEEE

   Abstract— One of the greatest challenges that hinder the de-                  identify and reject the artifact-related independent compo-
coding and application of electroencephalography (EEG) is that                   nents (ICs) [7]. However, the ICA-based methods were less
EEG recordings almost always contain artifacts – non-brain                       effective in removing transient, non-biological artifacts such
signals. Among existing automatic artifact-removal methods,
artifact subspace reconstruction (ASR) is an online and real-                    as abrupt impedance changes due to headset motions and
time capable, component-based method that can effectively                        were computationally expensive and generally for offline
remove transient or large-amplitude artifacts. However, the                      analyses.
effectiveness of ASR and the optimal choice of its parameter                        To address the challenges, Kothe and Jung [8] proposed
have not been evaluated and reported, especially on real EEG                     the artifact subspace reconstruction (ASR) approach, which
data. This study systematically validates ASR on ten EEG
recordings in a simulated driving experiment. Independent                        is an automatic, online-capable, component-based artifact
component analysis (ICA) is applied to separate artifacts from                   removal method that could be useful in removing transient or
brain signals to allow a quantitative assessment of ASR’s effec-                 large-amplitude artifacts. ASR is similar to principal compo-
tiveness in removing various types of artifacts and preserving                   nent analysis (PCA)-based method in which large-variance
brain activities. Empirical results show that the optimal ASR                    components are rejected and channel data are reconstructed
parameter is between 10 and 100, which is small enough to
remove activities from artifacts and eye-related components and                  from remaining components. The main difference is that
large enough to retain signals from brain-related components.                    ASR automatically identifies and utilizes clean portions of
With the appropriate choice of the parameter, ASR can be a                       data to determine thresholds for rejecting components. Al-
powerful and automatic artifact removal approach for offline                     though recent studies [1] [9] have indicated the potential use
data analysis or online real-time EEG applications such as                       of ASR as a powerful data-cleaning method, the effectiveness
clinical monitoring and brain-computer interfaces.
                                                                                 of ASR and the guidelines for choosing its parameter have
                         I. I NTRODUCTION                                        never been reported or validated, especially on real EEG data.
   Electroencephalography (EEG) has been widely used in                             This study systematically validates the effectiveness of
the fields of neuroscience [1], clinical assessment [2], and                     ASR on ten EEG recordings from ten subjects performing
brain-computer interfaces. One of the greatest challenges                        a simulated driving experiment, where artifacts induced by
that hinders the decoding and application of EEG is that                         EEG headset motions and activities from eye-blink, eye-
EEG recordings are almost always contaminated by artifacts                       movement, and scalp muscle are present. We first character-
such as electrode impedance changes caused by headset                            ize the performance of ASR with different cutoff parameters
motion as well as eye-blink, eye-movement, neck and scalp                        that determine the rejection thresholds. Next, we apply ICA
muscle activities. Traditionally, these artifacts were removed                   to separate artifacts and brain signals, which allows the
manually by visual inspection [3], which could be time-                          quantitative assessment of ASR’s effectiveness in removing
consuming, laborious, subjective, and not feasible in online                     various types of artifacts and in preserving brain activities.
and real-time applications [4].                                                  Finally, we report the cross-subject results and provide
   To automate the artifact removal process, earlier meth-                       insights into the optimal choice of ASR’s parameter.
ods used channel-based statistical-thresholding approaches                                        II. M ATERIALS AND M ETHODS
to remove abnormal activities [5] or adaptive filters with                       A. Dataset and data preprocessing
additional reference channels to regress out targeted artifacts
[6]. But these methods either could not reconstruct clean data                      To evaluate ASR, we used an EEG dataset collected
or require auxiliary channels. Another popular approach is                       from 10 subjects performing a sustained attention task in a
to separate artifacts from brain signals using independent                       driving simulator [10]. In the 90-min experiment, the subjects
component analysis (ICA) [3] and then apply classifiers to                       responded to randomly presented lane-departure events by
                                                                                 steering the car back to the cruising position as soon as
   C.-Y. Chang and S.-H. Hsu contribute equally to this work.                    possible. Therefore, we expected the presence of intermittent
   This work was supported in part by a gift fund, KreutzKamp TMS RES            artifacts in the EEG data such as from electrical interference,
F- 2467, to TPJ and the Army Research Laboratory through the Cooperative
Agreement under Grant W911NF-10-2-0022.                                          EEG headset motions, and activities from neck and scalp
   C.-Y. Chang, S.-H. Hsu, and T.-P. Jung are with Dept. of Bioengineering       muscle, eye-blink, and eye movement. For each subject, 32-
(BIOE) and Swartz Center for Computational Neuroscience (SCCN) of                channel EEG data were recorded by a NeuroScan System at
University of California, San Diego (UCSD).
   L. Pion-Tonachini is with Dept. of Electrical and Computer Engineering        500 Hz sampling rate. The electrodes (Ag/AgCl) were placed
and SCCN of UCSD.                                                                on the scalp according to the international 10-20 system.

978-1-5386-3646-6/18/$31.00 ©2018 IEEE                                     1242
       Authorized licensed use limited to: National Tsing Hua Univ.. Downloaded on April 20,2026 at 06:04:47 UTC from IEEE Xplore. Restrictions apply.

---

   To remove high-frequency noise, the EEG data were                            C. Evaluating performance of ASR using ICA
cleaned by a band-pass FIR filter (0.5-100 Hz) and then                             We apply ICA to evaluate the effectiveness of ASR
were down-sampled to 250 Hz. Next, we removed chan-                             for removing artifact while preserving brain signals. ICA
nels with mostly negligible activity (flat line threshold: 5),                  assumes EEG data x can be modeled as a linear mixture A
noisy signals (noisy line threshold: 4), or a poor correlation                  of statistically independent sources s (x = As) and learns an
with adjacent channels (correlation threshold: 0.8) using                       unmixing matrix W such that the independent components
clean rawdata, an EEGLAB plug-in function [11].                                 (ICs) recover the original sources y = W x ≈ s. ICA has
                                                                                been widely used for separating stereotyped brain processes
B. Artifact Subspace Reconstruction (ASR)
                                                                                and various types of artifacts such as muscle, eye-blink, and
   The mathematical derivation and technical details of ASR                     lateral eye-movement activities [3]. In this study, we employ
are available in [8][9]. Here, we briefly describe the three-                   extended Infomax ICA [12], which is available in the runica
step ASR process and emphasize some of its key aspects and                      function in EEGLAB.
advantages.                                                                         Based on the ICA decompositions of ASR-cleaned data,
   In the first step, ASR automatically selects clean portions                  we can quantitatively assess the extent to which ASR af-
of EEG signals based on the distribution of signal variance.                    fects the activities of the brain and artifactual ICs in the
Specifically, ASR calculates channel-wise root-mean-square                      following two ways. Firstly, we compute the component-wise
(RMS) values on each 1-second window, z-scores the values                       correlation coefficients of the best-matched ICs between ICA
for each channel across the windows, identifies clean win-                      decompositions of EEG data with and without ASR clean-
dows in which the z-scored values are within -3.5 and 5.5,                      ing, i.e. Corr(A(k) , A(∞) ) where k refers to ASR’s cutoff
and concatenates the clean windows to obtain calibration data                   parameter and k = ∞ refers to no ASR correction, using the
XC . It is worth noting that the length of selected calibration                 Hungarian method in the matcorr function in EEGLAB. This
data may vary depending on the noise level of the data.                         enables the examination of whether artifact ICs are removed
   In the second step, ASR determines the rejection criteria                    and whether brain ICs are retained. Secondly, we select
on the principal-component (PC) space of the calibration                        stereotyped ICs from A(∞) , apply the corresponding spatial
data and obtains thresholds based on the distribution of the                    filters W (∞) = (A(∞) )† to ASR-cleaned data X (k) , calculate
signal variance on that space. Specifically, ASR computes                       the IC activations Y (k) = W (∞) X (k) , and compare the
                                                                                                                           (k)          (∞)
the covariance matrix of XC , a square (mixing) matrix MC                       power reduction for each IC (i.e., Var(Yi ) − Var(Yi )).
where MC MCT = Cov(XC ), and eigenvalue decomposition                           This allows us to examine the effectiveness of ASR for
of MC = VC DC VCT where VC and DC contain eigenvectors                          reducing the activities of artifactual ICs and preserving that
and eigenvalues respectively. Once the data are projected                       of brain ICs.
onto the component space YC = VCT ·XC , ASR calculates the
mean µi and standard deviation σi of RMS values across all                                       III. R ESULTS AND D ISCUSSION
0.5-second windows of YC for each component i, and then                         A. Overall effects of ASR cleaning
defines rejection thresholds as Ti = µi + k · σi where k is a
                                                                                   Fig. 1 shows the percentage of data points modified by
user-defined (cutoff) parameter.
                                                                                ASR (i.e. rejecting at least one component) and the average
   In the third and final step, ASR applies an eigenvalue
                                                                                of the variance reduction of the data before and after ASR
decomposition to the covariance matrix of EEG segments
                                                                                cleaning using different cutoff parameters k from a sample
Cov(X) = V DV T along a sliding window with window
                                                                                subject. As expected, ASR modified more data points and
size of 0.5 seconds and a step size of 0.25 seconds. In
                                                                                removed more signal variance when lower k was applied.
each window, ASR identifies the PCs (eigenvector, Vj ) with
                                                                                When k = 100, less than 3% of data was modified, yet it
variance (eigenvalue, Dj ) larger thanPthe rejection thresholds
                                                T                               accounted for more than 10% of variance reduction. This
Ti projected from VC onto V : Dj > i (Ti VCi      Vj )2 . Finally,
                                                                                indicates abnormal, large-amplitude artifacts were removed,
ASR reconstructs the clean window data using the equation:
                                                                                which were unlikely to be brain signals. When k = 10–20,
                             T
            Xclean = MC · (Vtrunc MC )† · V T · X                               the two curves crossed over between 60% to 75% which
                                                                                matched the percentage of non-calibration data (61%). When
         T                                                                      k = 5–7, as previously suggested in [9], nearly 90% of data
where Vtrunc   refers to truncated eigenvectors retaining only
un-rejected PCs. It is important to note that ASR is not                        was modified and up to 80% of the variance was reduced,
simply rejecting PCs but rejecting projected PCs defined by                     implying both artifacts and brain signals could be removed
V T MC .                                                                        and the thresholds might be too aggressive.
   The Matlab scripts for performing ASR are available as an
open-source plug-in function clean rawdata() in EEGLAB                          B. Changes in ICA decompositions
[11]. While many parameters can be optimized, the most                             To evaluate what types of signals were removed by ASR,
important user-defined parameter is the cutoff parameter k                      Fig. 2(A) plots the changes, in terms of component-wise
for determining the rejection thresholds. This study aims to                    correlation coefficients, in ICA decompositions of the EEG
characterize the effectiveness of ASR in removing artifacts                     data from the same subject as a function of cutoff parameters
and how k affects its performance.                                              k. Fig 2(B) shows the corresponding IC scalp maps, i.e. the

                                                                          1243
      Authorized licensed use limited to: National Tsing Hua Univ.. Downloaded on April 20,2026 at 06:04:47 UTC from IEEE Xplore. Restrictions apply.

---

Fig. 1: The percentage of data modification (blue) and vari-
ance reduction (red) by ASR with different cutoff parameters
for a sample subject.

spatial distribution of each source activities over the scalp
channels, of the ICA decomposition of the EEG data without
ASR cleaning, which serves as the template to be compared                       Fig. 2: (A) Component-wise correlation coefficients of the
with.                                                                           best-matched ICs between ICA decomposition of the EEG
   When ICs in Fig. 2(A) were sorted in decreasing order                        data without ASR cleaning (template ICs) and those with
by average correlations, we found that those top ICs, which                     ASR cleaning using different ASR cutoff parameters. The
survived the rigorous cleaning of ASR with a small k, were                      IC index is sorted by the coefficients average across cutoff
likely to be associated with brain activities (IC3, 4, 6 and                    parameters. (B) The scalp maps of the template ICs.
8). These ICs were characterized by spatially homogeneous
scalp maps [13]. On the contrary, those ICs which disap-
peared when the k was smaller than 70 to 100 were likely to                        As for the other likely-artifact ICs (red), their average
account for artifacts due to single-channel noises (IC22, 27,                   power was up to 10 times smaller than that of the brain-
and 29) or localized muscle activities (IC23), characterized                    related ICs in the raw data, mainly because those artifacts
by isolated or sporadic scalp maps. Interestingly, the ICs                      were sporadic events. Fig. 3(B) shows that when k = 100 the
accounting for eye-blink (IC1) and eye-movement (IC5)                           power of likely-artifact ICs could be reduced down to 5% to
activities were also consistently present when different k’s                    25% of original values while the activities of brain-related
were used, indicating that ASR could not completely remove                      ICs (blue) remained nearly intact. It is worth noting that IC2
eye-related activities. As a variance-based artifact removal                    is an exception and further investigation is required.
method, ASR might be limited in removing artifact beyond                           Although ASR with a lower k value could remove more
the point where the power of the artifact is comparable to                      eye and artifact activities, the power of brain-related ICs
that of brain signals.                                                          (blue) could also be affected. Fig. 3(B) shows that when
                                                                                k < 100, the power of the selected brain ICs started to
C. Changes in IC activities                                                     decrease. When k = 5–7, as previously suggested in [9], those
                                                                                brain ICs retained only 40% to 80% of their original power.
   To further quantify how different types of signals were                      Nevertheless, the brain ICs still preserved larger portions of
removed by ASR, we manually selected some of the stereo-                        activities compared with the eye and the other ICs.
typed ICs in Fig. 2B that corresponded to the brain, eye                           In summary, ASR with k = 10–100 is recommended, where
and other likely-artifact activities and computed their source                  the artifact-like ICs and their activities could be effectively
activities retained after ASR cleaning with different cutoff                    removed. Within this range, it is the trade-off between
parameters as described in Section II-C. Fig. 3(A) shows the                    removing eye-related activities and retaining brain-related
results and Fig. 3(B) plots the percentage of the retained                      signals. Although only the result of a single subject was
power of the selected ICs after ASR. As shown in Fig. 3(A),                     reported due to page-limit, these results of other subjects
the power of the eye-related ICs (green) was 5 to 15 times                      were comparable.
larger than that of the brain-related ICs (blue) in the raw data,
but ASR started to reduce the eye activities when the cutoff                    D. Cross-subject analysis
parameter k was smaller than 100. When k reached 10, more                          Fig. 4 plots the cross-subject results shown in Fig. 1 for
than 90% of the power was removed (Fig. 3(B)), with the                         the ten subjects. We found that the overall effects of ASR
retaining power comparable to that of the brain-related ICs.                    cleaning, in terms of the portion of data repaired and the
Hence, even though the eye ICs were still found in Fig. 2, the                  percentage of variance reduced, were similar to the sample
power of the eye activities have been significantly reduced                     subject’s results (Fig. 1). For example, ASR with k = 100
after ASR cleaning.                                                             could effectively remove abnormal large-amplitude artifacts,

                                                                          1244
      Authorized licensed use limited to: National Tsing Hua Univ.. Downloaded on April 20,2026 at 06:04:47 UTC from IEEE Xplore. Restrictions apply.

---

                                                                                Fig. 4: The percentage of data modification (blue) and vari-
                                                                                ance reduction (red) by ASR with different cutoff parameters
                                                                                average across 10 subjects. The shaded area shows the
                                                                                standard deviation across subjects.

                                                                                related ICs. With the appropriate choice of the parameter,
                                                                                ASR can be a powerful artifact removal approach and can be
                                                                                applied to automatic data cleaning for offline data analysis or
                                                                                online real-time EEG applications such as clinical monitoring
                                                                                and brain-computer interfaces.
                                                                                                             R EFERENCES
                                                                                 [1] F. Artoni, C. Fanciullacci, F. Bertolucci, A. Panarese, S. Makeig,
                                                                                     S. Micera, and C. Chisari, “Unidirectional brain to muscle connec-
                                                                                     tivity reveals motor cortex control of leg muscles during stereotyped
                                                                                     walking,” NeuroImage, vol. 159, pp. 403–416, 2017.
                                                                                 [2] A. Steiger, U. von Bardeleben, T. Herth, and F. Holsboer, “Sleep
Fig. 3: (A) The power of source activities of selected ICs in                        eeg and nocturnal secretion of cortisol and growth hormone in male
                                                                                     patients with endogenous depression before treatment and after recov-
Fig. 2 when different ASR cutoff parameters were applied.                            ery,” J. of Affective Disorders, vol. 16, no. 2-3, pp. 189–195, 1989.
These ICs were manually classified into the brain (blue),                        [3] T.-P. Jung, S. Makeig, C. Humphries, T.-W. Lee, M. J. McKeown,
eye (green), and others (red). The scalp maps and indexes                            V. Iragui, and T. J. Sejnowski, “Removing electroencephalographic
                                                                                     artifacts by blind source separation,” Psychophysiology, vol. 37, no. 2,
of those ICs are also shown. (B) The percentage of retained                          p. 163178, 2000.
power of source activities of the same selected ICs.                             [4] Urigüen, J. Antonio, and B. Garcia-Zapirain, “Eeg artifact
                                                                                     removalstate-of-the-art and guidelines,” J. of Neural Eng., vol. 12,
                                                                                     no. 3, 2015.
                                                                                 [5] M. Jas, D. Engemann, Y. Bekhti, F. Raimondo, and A. Gramfort,
and ASR with k = 5–7 might be too aggressive in removing                             “Autoreject: Automated artifact rejection for meg and eeg data,”
                                                                                     NeuroImage, vol. 159, pp. 417–429, 2017.
70% of the signal variance. However, the two curves crossed                      [6] A. Schlögl, C. Keinrath, D. Zimmermann, R. Scherer, R. Leeb, and
at k = 7 in Fig. 4 instead of k = 10–20 in Fig. 1. This                              G. Pfurtscheller, “A fully automated correction method of eog artifacts
indicates that inter-session variability existed, possibly due                       in eeg recordings,” Clin. Neurophysiol., vol. 118, pp. 98–104, 2007.
                                                                                 [7] Y. Zou, V. Nathan, and R. Jafari, “Automatic identification of artifact-
to differences in the level of artifact contaminations and the                       related independent components for artifact removal in eeg record-
portion selected as calibration data.                                                ings,” IEEE J. of Biomed. and Health Inform., vol. 20, no. 1, 2016.
                                                                                 [8] C. A. E. Kothe and T.-P. Jung, “Artifact removal techniques with signal
                        IV. C ONCLUSIONS                                             reconstruction,” U.S. Patent Application No. 14/895,440, 2014.
                                                                                 [9] T. R. Mullen, C. A. Kothe, M. Chi, A. Ojeda, T. Kerth, S. Makeig, T.-P.
   This study demonstrates that ASR is an effective automatic                        Jung, and G. Cauwenberghs, “Real-time neuroimaging and cognitive
                                                                                     monitoring using wearable dry eeg,” IEEE Trans. on Biomed. Eng.,
artifact removal approach, quantifies its effectiveness in                           vol. 62, pp. 2553–2567, 2015.
removing different types of signals using ICA, and provides                     [10] R.-S. Huang, T.-P. Jung, and S. Makeig, “Tonic changes in eeg power
insights into the optimal choice of its parameter. Applied to                        spectra during simulated driving,” Foundations of Augmented Cogni-
                                                                                     tion. Neuroergonomics and Operational Neuroscience, vol. 5638, pp.

## 10 EEG sessions from 10 subjects in a simulated driving                              394–403, 2009.

experiment, ASR with a mild threshold (k = 100) could ef-                       [11] A. Delorme and S. Makeig, “Eeglab: an open source toolbox for
fectively remove large-amplitude artifacts, yet ASR with the                         analysis of single-trial eeg dynamics including independent component
                                                                                     analysis,” J. of neurosci. methods, vol. 134(1), pp. 9–12, 2004.
previously suggested threshold (k = 5–7) was too aggressive.                    [12] T.-W. Lee, M. Girolami, and T. J. Sejnowski, “Independent component
Examining the ICA decompositions and activities of ASR-                              analysis using an extended infomax algorithm for mixed subgaussian
cleaned EEG data from one sample subject, we found that the                          and supergaussian sources,” Neural Comput., vol. 11, no. 2, pp. 417–
                                                                                     441, 1999.
optimal ASR cutoff parameter might be between 10 to 100,                        [13] A. Delorme, J. Palmer, J. Onton, R. Oostenveld, and S. Makeig,
which is small enough to remove activities from artifact and                         “Independent eeg sources are dipolar,” PLoS ONE, vol. 7, 2012.
eye-related ICs and large enough to retain signals from brain-

                                                                          1245
      Authorized licensed use limited to: National Tsing Hua Univ.. Downloaded on April 20,2026 at 06:04:47 UTC from IEEE Xplore. Restrictions apply.

---