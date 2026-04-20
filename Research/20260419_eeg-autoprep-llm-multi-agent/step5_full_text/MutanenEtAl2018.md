---
citation_key: "MutanenEtAl2018"
title: "Automatic and robust noise suppression in EEG and MEG: The SOUND algorithm"
authors: "Tuomas P. Mutanen; Johanna Metsomaa; Sara Liljander; Risto J. Ilmoniemi"
year: 2018
doi: "10.1016/j.neuroimage.2017.10.021"
arxiv_id: ""
journal: "NeuroImage"
source: "publisher PDF [user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 4.5
cluster: "eeg_preprocessing_expert"
pdf_file: "full_pdf/Mutanen2018.pdf"
---

# Automatic and robust noise suppression in EEG and MEG: The SOUND algorithm

**Authors**: Tuomas P. Mutanen, Johanna Metsomaa, Sara Liljander, Risto J. Ilmoniemi
**Year**: 2018
**Journal/Venue**: NeuroImage
**DOI**: [10.1016/j.neuroimage.2017.10.021](https://doi.org/10.1016/j.neuroimage.2017.10.021)

> **Screening**: Tier 1 · composite 4.5 · cluster `eeg_preprocessing_expert` · SOUND algorithm — another canonical automated method.

---

## Full Text (extracted from PDF)

NeuroImage 166 (2018) 135–151

                                                                        Contents lists available at ScienceDirect

                                                                                   NeuroImage
                                                  journal homepage: www.elsevier.com/locate/neuroimage

Automatic and robust noise suppression in EEG and MEG: The
SOUND algorithm
Tuomas P. Mutanen a, b, *, 1, Johanna Metsomaa a, b, 1, Sara Liljander a, c, Risto J. Ilmoniemi a, b
a
    Department of Neuroscience and Biomedical Engineering, Aalto University School of Science, P.O. Box 12200, FI-00076, AALTO, Finland
b
    BioMag Laboratory, HUS Medical Imaging Center, Helsinki University Hospital, P.O. Box 340, FI-00029, HUS, Finland
c
    Department of Clinical Neurophysiology, Jorvi Hospital, HUS Medical Imaging Center, Helsinki University Central Hospital, P.O. Box 800, FI-00029, HUS, Finland

A R T I C L E I N F O                                         A B S T R A C T

Keywords:                                                     Electroencephalography (EEG) and magnetoencephalography (MEG) often suffer from noise- and artifact-
Electroencephalography                                        contaminated channels and trials. Conventionally, EEG and MEG data are inspected visually and cleaned
Magnetoencephalography                                        accordingly, e.g., by identifying and rejecting the so-called ”bad” channels. This approach has several short-
Artifacts                                                     comings: data inspection is laborious, the rejection criteria are subjective, and the process does not fully utilize all
Noise                                                         the information in the collected data.
Wiener estimation
                                                                 Here, we present noise-cleaning methods based on modeling the multi-sensor and multi-trial data. These ap-
Cross-validation
                                                              proaches offer objective, automatic, and robust removal of noise and disturbances by taking into account the
Minimum-norm estimation
                                                              sensor- or trial-speciﬁc signal-to-noise ratios.
                                                                 We introduce a method called the source-estimate-utilizing noise-discarding algorithm (the SOUND algorithm).
                                                              SOUND employs anatomical information of the head to cross-validate the data between the sensors. As a result,
                                                              we are able to identify and suppress noise and artifacts in EEG and MEG. Furthermore, we discuss the theoretical
                                                              background of SOUND and show that it is a special case of the well-known Wiener estimators. We explain how a
                                                              completely data-driven Wiener estimator (DDWiener) can be used when no anatomical information is available.
                                                              DDWiener is easily applicable to any linear multivariate problem; as a demonstrative example, we show how
                                                              DDWiener can be utilized when estimating event-related EEG/MEG responses.
                                                                 We validated the performance of SOUND with simulations and by applying SOUND to multiple EEG and MEG
                                                              datasets. SOUND considerably improved the data quality, exceeding the performance of the widely used channel-
                                                              rejection and interpolation scheme. SOUND also helped in localizing the underlying neural activity by preventing
                                                              noise from contaminating the source estimates. SOUND can be used to detect and reject noise in functional brain
                                                              data, enabling improved identiﬁcation of active brain areas.

Introduction                                                                                            Common approaches to deal with noisy data are frequency-domain
                                                                                                    ﬁltering and the visual identiﬁcation and rejection of poor-quality sen-
    Electroencephalography (EEG) and magnetoencephalography (MEG)                                   sors or data segments (e.g., Styliadis et al., 2014; Van der Meer et al.,
are non-invasive functional imaging methods that are able to record post-                           2013; Tewarie et al., 2014; Dominguez et al., 2014). However, the fre-
synaptic neural activity with excellent temporal resolution. Because MEG                            quency range of the noise may not have well-speciﬁed limits, or the noise
and EEG sensors are very sensitive, they are highly susceptible to noise                            spectra and the neural spectra of interest may overlap (Herrmann and
contamination (Ferree et al., 2001; Vrba and Robinson, 2001), which                                 Demiralp, 2005; Jensen and Colgin, 2007; Monto et al., 2008). Second,
may lead to erroneous interpretations of the cortical activity. We present                          visual inspection of the data is laborious, and making rejection decisions
an effective way to clean noisy EEG/MEG signals by optimally utilizing                              is highly subjective. Finally, rejecting sensors always reduces the data
the multi-sensor data with the help of Wiener estimation. The suggested                             dimensionality (amount of information), which cannot be regained even
technique makes use of the bioelectromagnetic model of the head to                                  if interpolation is used to reconstruct the data.
distinguish noise from neural signals.                                                                  We present an objective and robust methodology to quantify noise

    * Corresponding author. Aalto University School of Science, Department of Neuroscience and Biomedical Engineering, Espoo, P.O. Box 12200, FI-00076, AALTO, Finland.
      E-mail address: tuomas.mutanen@aalto.ﬁ (T.P. Mutanen).
    1
      These authors have contributed equally to this work.

https://doi.org/10.1016/j.neuroimage.2017.10.021
Received 6 June 2017; Accepted 10 October 2017
Available online 20 October 2017
1053-8119/© 2017 Elsevier Inc. All rights reserved.

---

T.P. Mutanen et al.                                                                                                                   NeuroImage 166 (2018) 135–151

levels in different parts of the data and to correct the measured signals in         very sensitive to violations of these assumptions.
a way that optimally utilizes the gathered multidimensional information.                 As EEG noise cannot be estimated from an empty-room measurement,
We call this approach the source-estimate-utilizing noise-discarding algo-           we here concentrate on studying the performance of SOUND and general
rithm (the SOUND algorithm, hereafter referred to as SOUND). SOUND                   Wiener estimation with EEG. We illustrate through sample datasets how
detects noise automatically by assessing, with the help of a forward                 SOUND improves EEG signal quality. With simulations, we demonstrate
model, how well the signal in each channel can be predicted from the rest            that SOUND improves SNR, is robust against modeling errors, and can
of the signals. Each sensor is then corrected based on the signal-to-noise-          improve source localization. We compare the performance of SOUND to
ratio (SNR) values of all the recording sensors.                                     the most commonly applied method, the channel rejection and interpo-
    We show that SOUND is a special case of a more general class of                  lation, as well as to SNS. As a proof of concept, we show that SOUND can
Wiener estimators, which minimize the mean-squared error in estimating               also be used to clean evoked MEG data.
the noiseless signal. In addition to SOUND, an alternative Wiener-
estimation approach, which can be computed based only on the recor-                  Methods
ded data samples, is discussed. In this paper, we refer to this general
technique as data-driven Wiener (DDWiener). By applying the DDWiener                     In this section, we explain the theoretical basis for the methods and
approach to event-related responses, we illustrate how the noise in in-              describe how we measured, simulated, and analyzed the data.
dividual trials can be automatically detected and taken into account so                  We use the following notation: an upper-case bold character denotes a
that the SNR of the estimated evoked response is maximized. The pre-                 matrix, a lower-case bold character denotes a vector, and a non-bolded,
sented data-correction methods work automatically and without                        italic character refers to a scalar. An element in the ith row and jth col-
completely rejecting any dimension in the data.                                      umn of matrix X is denoted by xi;j . We use the subscript notation x⋅;j to
    For MEG analysis, powerful noise-cleaning techniques that utilize                indicate that we take the jth column vector of matrix X. To simplify the
physical principles to separate noise from the multi-sensor signals, e.g.,           notation, instead of xi;⋅ , we use xi to indicate the ith row vector of ma-
signal-space separation (SSS) (Taulu et al., 2004; Taulu and Kajola, 2005)           trix X.
and the generalized side lobe canceller (Mosher et al., 2009), have been                 The subscript ≠i means inclusion of all the rows or columns of a
taken into use. Another common approach in MEG is to measure the                     matrix/vector except the ith one. Hence, x≠i;j is the jth column vector of
environmental noise signals from an empty MEG room prior to subject                  matrix X from which the element xi;j has been excluded, X≠i refers to a
entering the recording space. The noisy signal-space directions can then             submatrix of X, where the ith row has been excluded, and X≠i;≠j refers to a
be rejected from the actual data, e.g., by using signal-space projection             submatrix of X, where the ith row and the jth column have
(SSP) (Uusitalo and Ilmoniemi, 1997).                                                been excluded.
    SSP can be used to clean certain EEG artifacts (M€aki and Ilmoniemi,
2011; Mutanen et al., 2016), but it is often difﬁcult to determine the               The SOUND algorithm
poor-quality signal directions as the empty-room measurement is not
possible. In practice, the most common approach to tackle the sensor-                   Here, we introduce the SOUND algorithm, which makes use of the
speciﬁc noise is to identify and reject the noisy channels and to inter-             multidimensional nature of the data; we estimate the reliability of each
polate the data in the rejected channels using, e.g., the spherical-spline           sensor, given measurements in all the other sensors, and clean the
basis functions (Perrin et al., 1989) or source modeling (Mutanen                    measured data accordingly.
et al., 2016; Nieminen et al., 2016). One may also build a surrogate                    Both EEG and MEG quantify brain activity by measuring electro-
model that describes the brain-derived and the artifactual EEG simulta-              magnetic ﬁelds created by post-synaptic currents, which form the source
neously to clean the data (Litvak et al., 2007; Berg and Scherg, 1994); for          currents of the signal. The signals measured by S sensors at T time in-
this purpose, the artifact topographies need to be deﬁned, e.g., with the            stants (samples) can be written as
help of principal component analysis.
    If the data contain artifacts that can be characterized by few topog-            Y ¼ Y þ N ¼ LJ þ N ;                                                       (1)
raphies and the corresponding time-domain samples arise from non-
Gaussian distributions, independent components analysis (ICA) may                    where Y and Y are S  T matrices containing the noisy and the noise-free
also be useful in cleaning the data (Vigario, 1997; Korhonen et al., 2011).         signals, respectively, and N is an S  T noise matrix. Y can be expressed
Artifactual ICA components are often identiﬁed and rejected manually                 as a matrix product between the S  J lead-ﬁeld matrix L and the J  T
but also some automatic methods have been suggested, e.g., FASTER                    source-current matrix J, J being the number of all the sources. The
(Nolan et al., 2010), which uses a set of predeﬁned artifactual features to          element ls;j in L describes the sensitivity of sensor s to source j, while jj ,
categorize the obtained ICA components into brain and noise compo-                   the jth row of J, contains the waveform of source j.
nents. However, it is not always true that the noise sources follow the                  Our goal is to estimate Y from Y. To achieve this, we ﬁrst attempt to
assumptions of ICA.
                                                                                     construct the minimally noisy source estimates, b     J, and then use b J in
    All the above-mentioned EEG-correction techniques require that the
contaminated data are conﬁned to only a few channels or signal-space                 reconstructing the cleaned versions of the sensor signals, b Y. Note that J
directions, which are identiﬁable based on the amplitudes or the distri-             may also include uninteresting brain activity, which generates so-called
butions of the data samples. It should be noted that these techniques                neural-noise signals. However, our goal here is not to separate the
decrease the dimensionality of the data and they may require a notable               neural-noise component from the data. We wish to minimize the amount
amount of heuristic knowledge.                                                       of noise and artifacts (of extracranial origin), N, leaking into the source
    Possibly, the algorithm closest to SOUND is Sensor Noise Suppression             estimate bJ.
(SNS) (De Cheveigne and Simon, 2008), which corresponds to DDWiener                     If we knew how the noise is distributed in the sensor space, i.e., the
in the sensor space. As SOUND, SNS detects noise in MEG and EEG                      noise covariance matrix Σ, we should emphasize the most reliable signal
channels by comparing the signal in each sensor to the rest of the sensor            directions in the estimation of source currents J. We achieve this by
traces. In SNS, each sensor signal is replaced by that part of the original          multiplying Eq. (1) from left with Σ1=2 , which corresponds to whitening
signal belonging to the signal subspace spanned by the other sensor                  the data with respect to the noise:
signals. SNS works well with noise that is completely uncorrelated across             1=2                  
different sensors as well as uncorrelated with the brain signal, but it is            Σ                               ~¼~
                                                                                             Y ¼ Σ1=2 LJ þ Σ1=2 N ¼ Y LJ þ ~
                                                                                                                             N;                                 (2)

                                                                               136

---

T.P. Mutanen et al.                                                                                                                                          NeuroImage 166 (2018) 135–151

where ~
      Y, ~
         L, and ~
                N are the whitened versions of the signal, lead-ﬁeld, and                        1. Re-reference the data to a selected good-quality sensor. Make an
noise matrix, respectively. From Eq. (2), J can be estimated as the                                 initial guess for b
                                                                                                                      Σ in the chosen reference system.
Tikhonov-regularized minimum-norm estimate (MNE)2:                                               2. Iterate the estimations of the values σb s ; s 2 1; 2; …; S, using Eqs. (2),
                                                                                                    (3), (5), and (6); at each step a new value for σb s is obtained according
     T      
b    ~L
  ~T L
J¼L    ~ þ λI 1 Y:
                 ~                                                                   (3)            to
                                                                                                          sﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃ
                                                                                                           XT 
      The regularization parameter λ can be selected, e.g.,                                                                                 2
                                                                                                                    t¼1
                                                                                                                         ys;t  ls jb    ⋅;t
             T                                                                                 σb s ¼                                            ; where
             ~L
       trace L ~                                                                                                             T
λ ¼ λ0           ;                                                                   (4)                                   
            S                                                                                    jb⋅;t ¼ L
                                                                                                         ~T L
                                                                                                          ≠s
                                                                                                                    ~ T þ λI 1 y
                                                                                                               ~ ≠s L
                                                                                                                      ≠s        ~ ≠s;t :

where S is the number of sensors and λ0 is a tuning scalar that can be                               Update b         σ 21 ; …; σ
                                                                                                             Σ ¼ diagðb         b 2S Þ after each iteration and re-whiten the
heuristically chosen, e.g., based on the SNR, λ0 ¼ 1=SNR (Lin                                    original data.
et al., 2006).
    To use Eq. (3), we obviously need to know Σ. If we assume that the                           3. Repeat step 2 until b
                                                                                                                        Σ has converged.
noise is uncorrelated across the sensors, the noise covariance matrix
becomes diagonal, Σ ¼ diagðσ 21 ; …; σ 2S Þ, and it is sufﬁcient to estimate                         To monitor the convergence of Σ,    b we can compute the relative
the noise level σ s in each sensor s. The diagonality assumption simpliﬁes                       changes in the sensor-speciﬁc noise levels between two consecutive full
the interpretation of Eqs. (2) and (3); when estimating J, we give more                          iteration rounds. When the relative change in all the channels is less than
weight to those sensors that have better SNR.                                                    a desired threshold, e.g., 1%, the iteration can be terminated.
    If we knew y s;t , the noiseless measurement in sensor s at time t, then                         We can take the ﬁnal estimate for the noise covariance matrix and use
the noise level in s could be computed simply as                                                 it to whiten the original data (as in Eq. (2)). As the ﬁnal step, we use the
     sﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃ                                                          noise-suppressed source estimates to construct the cleaned versions of
      PT                          2
           t¼1 ys;t  ys;t
                                                                                                 the sensor-space signals (Eq. (6)). Thus, the ﬁnal cleaned version of the
σs ¼                                    :                                            (5)         data can be written as
                     T
                                                                                                         1=2 T  1=2 T 1=2      1 1=2
   Provided that we are able to estimate the source currents reliably, we                        b ¼L b
                                                                                                 Y        Σ    L Σ b    LL b
                                                                                                                           Σ     þ λI Σ b     Y;
can estimate the noise-free sensor signal y s;t by                                                            1=2 T 1=2                                                          (7)
                                                                                                              b
                                                                                                 λ ¼ λ0 trace Σ       b
                                                                                                                   LL Σ       S:
by s;t ¼ ls jb⋅;t :                                                                  (6)
                                                                                                 Relation between SOUND and Wiener estimation
Substituting yb s;t to Eq. (5) results in the noise estimate σ
                                                             bs .
    Next, we discuss how Eqs. (2)–(6) can be used to cross-validate the                              In the previous section, we showed how SOUND can be used to es-
signals measured by different sensors. Let us evaluate the noise level of                        timate noise levels in EEG/MEG channels and to suppress the noise
sensor s0 using Eq. (5). We look for the most likely value for y s0 ;t , given the               accordingly. SOUND is closely related to Wiener estimation (or Wiener
measurements of all the other sensors y 0 . Thus, we ﬁrst ﬁnd jb by                              ﬁltering). In this framework, the Wiener ﬁlter estimates a single-sensor
                                                ≠s ;t                          ⋅;t
              ~¼Y            ~¼L
                   ~ ≠s0 and L   ~≠s0 into Eq. (3). We can then estimate the                     signal as a linear combination of all the recorded EEG/MEG traces to
substituting Y
                                                                                                 minimize the mean-squared error (MSE). Assuming in Eq. (1) that the
noiseless signal in s0 by using Eq. (6) and, subsequently, the noise level in
                                                                                                 noise has a diagonal covariance matrix and that the sources are inde-
the same sensor by using Eq. (5).
                                                                                                 pendent and identically distributed (i.i.d.), SOUND can be shown to
     We may next continue evaluating the noise level in any other sensor
                                                                                                 correspond to the Wiener estimator for the noiseless signals, thus
s00 in an identical way. As we now have quantiﬁed the noise level in
                                                                                                 providing an optimal solution in the MSE sense (see Appendix A
sensor s0 , we can take this into account by updating b Σ and whitening the                      for details).
original data again to improve jb⋅;t (Eq. (2) and (3)). From the improved                            The Wiener estimator can also be computed based on the measured
version of bj , we now estimate the noise in sensor s00 .
                      ⋅;t
                                                                                                 data samples only, when no information on the underlying head model
                                                                                                 (lead ﬁelds) is available. For this alternative implementation, the noise is
    The obvious problem is that in order to estimate the noise in sensor s0 ,
                                                                                                 again assumed uncorrelated across the sensors, and the sample Wiener
we need to know the noise levels in all the other sensors. We solve this
                                                                                                                   sample
issue by evaluating each sensor several times in an iterative fashion, al-                                 bs
                                                                                                 estimate, y                , becomes (See Appendix A for the derivation)
ways updating bΣ based on the latest noise estimates. Step by step, the                                                          1
noise covariance matrix estimates, and thus, the sensor-signal estimates                         b
                                                                                                 ys
                                                                                                   sample
                                                                                                          ¼ ys ðY≠s ÞT Y≠s ðY≠s ÞT Y≠s :                                              (8)
become more accurate. In the next section, we show a suitable initial                               To make Eq. (8) more stable, Tikhonov regularization is often used
guess for b
          Σ that can be used to launch the iteration.                                            according to (Foster, 1961) as
    To ensure that the suggested cross-validation scheme works properly,
                                                                                                                                          1
EEG data should be referenced to a good-quality channel prior to the                             b
                                                                                                 ys
                                                                                                   sample
                                                                                                          ðγÞ ¼ ys ðY≠s ÞT Y≠s ðY≠s ÞT þ γI Y≠s ;                                     (9)
iteration. Otherwise, the noise of the chosen reference channel leaks to
all the channels, violating the assumption of non-correlated noise. We                           where γ needs to be tuned to a sufﬁcient level to guarantee that the
present an automatic way to choose a suitable reference channel in the                           matrix is invertible. In particular, γ should be appropriately adjusted
next section.                                                                                    when the number of channels approaches or even exceeds the number of
    All in all, the noise levels can now be determined by using the                              samples. Otherwise, the rest of the sensor signals might also explain the
following iterative scheme (See also Fig. 1 for a visual illustration of                         noise in sensor s. The signals over all the sensors can be corrected by
the iteration):                                                                                  applying Eq. (9) once to each sensor s separately. We here refer to this
                                                                                                 approach, in general, as the data-driven Wiener estimation
                                                                                                 method (DDWiener).
 2
    When the noise covariance is not known, the MNE operator in Eq. (3) is often used               In the previous section, we saw that an initial guess for the noise
without pre-whitening.                                                                           covariance matrix is needed to start SOUND. A natural way is to use

                                                                                           137

---

T.P. Mutanen et al.                                                                                                                                      NeuroImage 166 (2018) 135–151

Fig. 1. Representation of one iteration step in SOUND. We evaluate the noise level in the circled channel. By using all the other channels, we obtain an MNE from which we can estimate
the signal in the circled channel. The noise is estimated as the difference between the estimated and the measured signal. We update the noise covariance matrix, b
                                                                                                                                                                  Σ, and re-whiten the data
with respect to the most recent noise estimate to improve the accuracy for the next iteration step.

                                                                                                           vﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃﬃ
DDWiener to ﬁrst estimate the noise covariance matrix (Eqs. (9) and (5)).                                  uP 
                                                                                                           u T yðsÞ  ybðsÞ 2
With EEG data, the optimal reference channel with least noise can also be                         ðsÞ
                                                                                                           t t¼1 i;t                   i;t
found with DDWiener.                                                                             σi ¼                                              :                                  (11)
                                                                                                                                T
   Both Wiener estimators, SOUND and DDWiener, clean signals utiliz-
ing the multi-sensor information and assuming diagonal noise structure.                             The obtained trial-level noise information can be utilized in subse-
The difference between these methods is that SOUND takes additional                              quent data analysis, e.g., in computing the average evoked response. The
advantage of the information in the lead-ﬁeld matrix. Thus, SOUND can                            averaged EEG response yðsÞ  ave in sensor s is

be expected to be more robust against noise whose covariance matrix is                                  P          ðsÞ
not perfectly diagonal.                                                                                   i αs;i yi
                                                                                                 yðsÞ ¼  P             ;                                                              (12)
                                                                                                             i αs;i
                                                                                                  ave
   When estimating the noiseless sensor signal with the aid of the other
channels, DDWiener corresponds to SNS (De Cheveigne and Simon,
2008) up to the regularization term (Eq. (8) vs. (9), See Appendix A for                         where αs;i is the weight of trial i. Conventionally, αs;i gets either the value
details). However, as seen in the next section, DDWiener is a general                            1 or 0 depending on whether the trial i is accepted or not, respectively.
Wiener method that can be applied to multiple problems.                                             If we know how the noise is distributed across the trials, the optimal
                                                                                                                                                            ðsÞ
                                                                                                 choice to minimize the power of the noise3 in yave is actually
Using Wiener estimation to detect and remove trial-level noise
                                                                                                                           2
                                                                                                                      ðsÞ
                                                                                                 αs;i ¼ 1            σi         :                                                     (13)
    The strength of DDWiener (Eq. (9)) is that it can be applied to any
multivariate data with a sufﬁcient number of samples. For instance,
                                                                                                     Similar weighting has also been suggested by, e.g., Davila and Mobin
identifying and rejecting contaminated EEG and MEG trials is still mostly
                                                                                                 (1992), Bezerianos et al. (1995), and John et al. (2001) with the
based on visual inspection, although some automatic methods exist (e.g.,
                                                                                                 distinction that, here, the weights of the trials are obtained by the
Jas et al., 2017). Next, to showcase how powerful and ﬂexible Wiener
                                                                                                 DDWiener-based noise estimates. The suggested DDWiener methodology
ﬁltering can be in EEG and MEG data analysis, we illustrate how
                                                                                                 is also related to robust averaging (Ashburner et al., 2012), implemented
DDWiener can be used to detect noisy EEG or MEG trials. Consequently,
                                                                                                 in the SPM toolbox (http://www.ﬁl.ion.ucl.ac.uk/spm/software/spm12/
the averaged event-related responses can be computed so that the noise
                                                                                                 ), which uses an iterative scheme to ﬁnd optimal weights in Eq. (12) by
contamination is minimized.
                                                                                                 evaluating the distance of different samples to the median.
    We consider event-related data consisting of R trials measured by
sensor s. The samples are collected into an R  T data matrix YðsÞ , where
each row corresponds to the signal in sensor s in one trial. Again, we aim                       Computation of the lead ﬁelds
                                                 ðsÞ
at reconstructing the noiseless signal Y ¼ YðsÞ  NðsÞ , where NðsÞ is the
R  T noise matrix. Making the assumption that the noise is uncorrelated                            When testing SOUND, we used both lead ﬁelds based on the subjects’
both across the trials and with the noiseless signal, DDWiener can be used                       individual anatomy (hereafter referred to as realistic) and simpliﬁed lead
in a similar way as in Eq. (9) to get an estimate for the noiseless signal in                    ﬁelds based on a spherical head model.
trial i:                                                                                            The realistic lead ﬁelds were computed using the boundary element
                                                                                                 method (BEM) and a conductivity model that included the subject-
                T           T 1
                                                                                                 speciﬁc scalp, inner and outer skull, and gray-matter–white-matter sur-
b ðsÞ
y
       ðsÞ
  i ¼ yi
             ðsÞ
            Y≠i
                    ðsÞ   ðsÞ      ðsÞ
                   Y≠i Y≠i þ γI Y≠i :                                               (10)
                                                                                                 faces. For the simulation studies, the source space was discretized in
                                                                                                 terms of 5120 current dipoles equally spread on the gray-matter–white-
    To estimate the noise level in trial i in the sensor s, we use                               matter surface, the dipoles being normal with respect to the surface. For

                                                                                                                                                                     P 2 ðsÞ 2
                                                                                                                                                                       α ðσ Þ
                                                                                                   3
                                                                                                        Here, the noise power of an averaged response is deﬁned as    P
                                                                                                                                                                      i s;i i
                                                                                                                                                                                2 .
                                                                                                                                                                     ð i αs;i Þ

                                                                                           138

---

T.P. Mutanen et al.                                                                                                                                     NeuroImage 166 (2018) 135–151

cleaning the real-life MEG data with SOUND, the source space consisted                              that, with increasing NCI, the noise began to resemble the background
of 1640 freely oriented dipoles, while for MEG localization we used an                              neural activity in EEG, i.e., the neural noise. The detailed mathematical
8200-dipole model. For the TMS–EEG source localization we used a                                    description of constructing the noise is given in Appendix B.
model consisting of 5120 freely oriented dipoles. The relative conduc-
tivities of the brain, skull, and skin were 1, 1/50, and 1, respectively. In                        Evaluating the accuracy of SOUND
the simulations, we also tested the sensitivity of SOUND to head-model                                  We cleaned the simulated datasets by using SOUND and evaluated its
inaccuracies: we changed the relative skull conductivity to either lower                            accuracy and robustness as follows.
(1/100) or higher (1/25) than the skull conductivity of the model that                                  SOUND was applied according to Section The SOUND algorithm. The
was used to simulate the neural signals. The surfaces were based on T1-                             reference electrode was chosen to be the channel with the lowest noise
weighted magnetic resonance images of the subject. We used Freesurfer                               level according to Eqs. (9) and (5). An initial guess for the noise
(Fischl, 2012) to segment the gray-matter–white-matter surface and                                  covariance matrix in the new reference was then obtained by using again
                                                                                                                                               
BrainSuite (Shattuck and Leahy, 2002) to segment the scalp and skull                                Eqs. (9) and (5). For i.i.d. sources cov Y ¼ λ1 LLT . Therefore, the reg-
surfaces. The lead ﬁelds were computed with the combination of the                                  ularization constant in Eq. (3) was set according to
MNE software (Gramfort et al., 2014) and the BEM MATLAB toolbox                                                                 bYb T Þ, where Y
                                                                                                                                               b is the latest estimated noiseless
                                                                                                    λ ¼ traceðLLT Þ=traceðT 1 Y
(Stenroos and Sarvas, 2012). For more details of our segmentation
                                                                                                    data from the previous SOUND iteration.
pipeline, see Mutanen et al. (2016).
                                                                                                        To assess the sensitivity of SOUND to modeling errors, we tested four
    The concentric spherical head model consisted of the brain, skull, and
                                                                                                    different types of lead-ﬁeld matrices. Three of the lead-ﬁeld matrices
scalp volume, which had outer radii of 81, 85, and 88 mm, respectively.
                                                                                                    were based on the same anatomical geometry as was used to simulate the
The relative conductivities were 1, 1/50, and 1, respectively. The lead
                                                                                                    neural sources (we refer to these models as realistic). However, we set the
ﬁelds for the spherical head model were computed as explained in
                                                                                                    relative skull conductivity to be 1/100, 1/50, and 1/25 of the brain/scalp
Mutanen et al. (2016).
                                                                                                    conductivity. In the forward model that was used to simulate the neural
                                                                                                    sources, the corresponding value was 1/50. In addition, we tested the use
Simulation analysis                                                                                 of a spherical-head-model-based lead-ﬁeld matrix with the relative skull
                                                                                                    conductivity 1/50 to assess the importance of geometrical accuracy.
    We validated the performance of SOUND by applying it to several                                     To evaluate the accuracy of noise cancellation of SOUND, the relative
simulated EEG sets with various noise characteristics. The simulated data                           noise reduction (rNR) was computed as the relative change in the noise
were generated according to Eq. (1). The number of sensors in the                                   amplitudes between the original and the corrected data:
simulated data was 60, following a standard 10–20 EEG-electrode sys-                                                                     ,
tem; the number of time points was 146. The neural data Y ¼ LJ were                                                  X σs  σc            X σs
                                                                                                                                     s
generated by eight dipolar sources, which were located in the frontal,                              rNR ¼ 100%                                     ;                           (14)
                                                                                                                      s
                                                                                                                              νs           s
                                                                                                                                               νs
parietal, temporal, and occipital lobe of the left hemisphere. There were
two dipoles in each lobe, one of which was situated superﬁcially on top of
                                                                                                    where σ s and σ cs are the standard deviations of the noise in channel s
a gyrus and the other one about 1 cm deeper in a sulcus. The waveforms
                                                                                                    before and after cleaning, respectively, and νs is the standard deviation of
(rows of J) and the dipole locations are shown in Fig. 2. The lead ﬁeld
                                                                                                    the noiseless signal in the same channel. After cleaning, the noise was
matrix resulting from these dipoles was computed according to a realistic
                                                                                                    deﬁned as y b s  ys . The rNR parameter is 0% if none of the noise is
head model, which was constructed based on the MRI of a 26-year-old
                                                                                                    removed, whereas it becomes 100% if the signal is perfectly corrected.
female who had given her written consent.
                                                                                                       We also quantiﬁed how much SOUND helps in source localization.
    The simulated noise was Gaussian and independent of Y. The power
                                                                                                    The source estimates were computed by Eq. (3) utilizing the ﬁnal b        Σ
and the covariance matrix of the noise were adjusted separately. Since
                                                                                                    provided by the iteration. To evaluate the accuracies of the source esti-
the noise covariance matrix of measured EEG/MEG may not perfectly
                                                                                                    mates, we quantiﬁed the source localization error (SLE) as the weighted
fulﬁll the diagonality assumption, we investigated how sensitive SOUND
                                                                                                    average distance of the distributed source estimates with respect to the
is to different degrees of correlated noise. The noise was randomized
                                                                                                    correct dipole locations by
using 60 independent noise sources. In the simulated EEG data, each
noise source was recorded by a ﬁxed number of channels. Here, this                                                "                                #
                                                                                                            1X 8

## 1       X                 

number is called the noise correlation index (NCI). When NCI ¼ 1, each                              SLE ¼          P            jbn;tm rn  rdm 2 ;                           (15)
noise source was measured by one of the channels only, and thus, the                                        8 m¼1      b
                                                                                                                     n j n;tm n
noise was completely uncorrelated across the channels. As NCI increased,
the amount of correlation increased, the noise being correlated across all                          where n runs over all the cortical locations used in the source estimation,
the sensors at NCI ¼ 60. An additional challenge for the methods was                                rdm is the location of simulated dipole m whose waveform is at its
                                                                                                    maximum at time tm , bj    is the estimated dipole amplitude at the loca-
                                                                                                                              n;tm
                                                                                                    tion rn and time tm , and ||||2 is the L2 norm. The SLE values were only
                                                                                                    computed when using the realistic head models.
                                                                                                        The simulations were run with several values for NCI (1, 3, and 9) and
                                                                                                    SNR (0.33, 1, 3, and 9), SNR being deﬁned by
                                                                                                                  T
                                                                                                            trace YY
                                                                                                    SNR ¼                 :                                                     (16)
                                                                                                            traceðNNT Þ
                                                                                                       For every SNR and NCI, the simulation was run 100 times, each time
                                                                                                    with a new noise covariance matrix. The quality measures rNR and SLE
                                                                                                    were averaged over the 100 simulations.
Fig. 2. Simulated neural source locations and the corresponding source waveforms. The
colored circles depict the cortical locations of the sources. The dashed curves show the
                                                                                                    Comparing SOUND with other methods
waveforms of the deep sources (about 1 cm inwards along the sulcus from each circle),
whereas the solid curves illustrate the waveforms of the superﬁcial sources located exactly            When performing source localization based on EEG/MEG, the
at the circles.                                                                                     Tikhonov-regularized MNE by Eq. (3) is commonly used without pre-

                                                                                              139

---

T.P. Mutanen et al.                                                                                                                                NeuroImage 166 (2018) 135–151

whitening (e.g., Hauk, 2004; Komssi et al., 2004; Hauk and Pulvermüller,                          is prone to suffer from large noise and artifact signals (Ilmoniemi and
2004; Moratti and Keil, 2005). Therefore, we compared the SLE values                              Kicic, 2010; Ilmoniemi et al., 2015). Here, single-pulse TMS was targeted
(Eq. (15)) obtained when using SOUND to those obtained with the non-                              to the right primary motor cortex, to the representation area of the left
whitened version of the Tikhonov-regularized estimation. We refer to                              abductor pollicis brevis muscle. In total, 100 epochs of single-TMS-pulse-
this approach as the L2 -regularized MNE. Contrary to SOUND, in L2                                evoked EEG were recorded, with a 60-electrode TMS-compatible EEG
regularization, the noise levels are assumed to be equal across all the                           system (Nexstim Plc., Finland), the bandwidth and sampling frequency
sensors. Because we know the SNR of the simulated data, we can directly                           being 0–350 Hz and 1450 Hz, respectively.
use this knowledge to set the regularization parameter in Eqs. (3) and (4)
using λ0 ¼ 1=SNR, as suggested by Lin et al. (2006). The lead-ﬁeld matrix                         AD–ERP data
used in the L2 -regularized estimation was the same as the one used to                               The second sample dataset comes from an event-related potential
simulate the neural EEG signals. This ”inverse crime”4 was permitted in                           (ERP) study where an Alzheimer's disease (AD) patient (female, age 73
order to get the best possible L2 -regularized estimate for the comparison.                       years) received auditory stimuli via headphones. The data were
    When analyzing EEG/MEG data, it is common practice to reject ’bad’                            contaminated by muscle and movement artifacts caused by the patient's
channels and replace the original signal with some form of interpolation.                         inability to stay still, resulting in a signiﬁcant amount of correlated noise.
We evaluated how SOUND performs as compared to the popular spher-                                 The AD–ERP data consisted of auditory ERP responses evoked by a beep
ical spline interpolation (Perrin et al., 1989), which is generally recom-                        sound (the ﬁrst beep of a 4-beep train; 40 trains in total). The ERPs were
mended in the literature (Picton et al., 2000; Michel et al., 2004). The                          recorded by using a Cognitrace EEG system (eemagine Medical Imaging
implementation of the interpolation was used as given in Bio-                                     Solutions GmbH, Germany) with a 64-electrode EEG cap (WaveGuard,
electromagnetism MATLAB Toolbox [http://eeg.sourceforge.net/                                      eemagine Medical Imaging Solutions GmbH, Germany). The bandwidth
bioelectromagnetism.html, 15 September 2017]. In real life, channels                              of the ampliﬁer (Refa8-64 ampliﬁer, TMS International, The
can be rejected based on visual inspection or some heuristic, quantitative                        Netherlands) was limited to 0–138 Hz and the sampling frequency
criteria, see, e.g., the PREP pipeline (Bigdely-Shamlo et al., 2015) or the                       was 512 Hz.
recently published Autoreject (Jas et al., 2017). As the simulated noise
levels were known, here, we rejected a channel if its noise level (standard                       Visual evoked MEG data
deviation) was three times larger than the average noise level over all the                           The third sample dataset contains 160 epochs of visual evoked MEG
channels. The signals in the rejected channels were then reconstructed                            responses. The subject (male, age 29) observed ﬂashes of a checkerboard
with the spherical spline interpolation using all the remaining chan-                             pattern shown to the right visual ﬁeld. The studied MEG data contain
nel traces.                                                                                       some gradiometer signals that have rather high noise power if sufﬁcient
    Each simulated dataset was corrected by two different approaches:                             ﬁltering is not applied to the data. The data were measured with a 306-
SOUND with the spherical head model, which yields more approximative                              sensor MEG system with 204 planar gradiometers and 102 magnetome-
solutions than the realistic head geometry, and the spherical spline                              ters (Elekta Neuromag, Elekta Oy, Finland). The bandwidth of the
interpolation. The rNR values (Eq. (14)) were computed for both                                   ampliﬁer was 0.03–330 Hz and the sampling frequency was 1000 Hz.
methods and averaged over the interpolated channels.
    SOUND was also compared to SNS, which corresponds to DDWiener                                 Data analysis
in the sensor space, up to the regularization term. DDWiener was used as                              From each of the datasets, we extracted the epochs of interest (100 for
explained in Section Relation between SOUND and Wiener estimation and                             TMS–EEG, 40 for AD–ERP data, and 160 for MEG) including the time
SNS as described in the original work by De Cheveigne and Simon                                  points between 500 and 500 ms with respect to the stimulus onset. All
(2008). As SOUND, SNS and DDWiener were tested with different SNR                                 epochs were high-pass-ﬁltered from 1 Hz with a fourth-order Butter-
levels and degrees of correlated noise. After the simulation runs, the                            worth ﬁlter and then baseline-corrected with respect to the time interval
performance of SNS and DDWiener were quantiﬁed with rNR (Eq. (14)).                               500…0 ms . Next, we applied DDWiener to ﬁnd the trial-speciﬁc noise
                                                                                                  levels for all the sensors (Eq. (10) and (11)). The trial-speciﬁc noise levels
                                                                                                  were used to ﬁnd the estimate for the average evoked response in each
Demonstrating the presented methods with measured EEG and MEG data                                sensor (Eqs. (12) and (13)).
                                                                                                      We further analyzed the interval 50…300 ms and used SOUND to
    We veriﬁed the functioning of the DDWiener-based bad-quality-trial                            clean the obtained evoked responses. With the EEG data, we used Eqs. (5)
detection and SOUND with three different real-life datasets. All the                              and (8) to ﬁnd the least noisy sensor and referenced both the data and the
measurements followed the declaration of Helsinki. The EEG measure-                               lead ﬁelds to this sensor. When cleaning the EEG data, we decided to
ments were approved by the Coordinating Ethics Committee of the                                   validate the performance of SOUND with the spherical-head-model-
Hospital District of Helsinki and Uusimaa, whereas the MEG measure-                               based lead-ﬁeld matrix to assess whether a fairly simple head model
ment was approved by the Research Ethics Committee of Aalto Univer-                               would be sufﬁcient for SOUND to clean EEG. With MEG, it is well known
sity. For detailed information about the speciﬁc instruments, stimulus                            that a single spherical head model is not sufﬁcient to explain neuronal
setup, and recording parameters used in different measurements, please                            activity from all cortical locations (Crouzeix et al., 1999). Thus, when
refer to Supplementary material I.                                                                cleaning MEG signals we used the realistic head model based on the
                                                                                                  subject's magnetic-resonance images. Before running SOUND, the initial
TMS–EEG data                                                                                      guess for the noise covariance matrix was obtained with Eqs. (5) and (8).
    The ﬁrst sample dataset consists of transcranial-magnetic-stimulation                         When running SOUND, we let the noise-estimation iteration to continue
(TMS)-evoked EEG measured from a male subject (age 25). TMS can                                   until the relative change in all the channels was less than 1%. To ﬁnd a
activate a region of interest in the cortex by applying a rapidly changing                        suitable regularization parameter (Eqs. (3) and (4)) for SOUND, we tested
magnetic ﬁeld to the subject's head. The magnetic pulse induces an                                the values of λ0 from 104 to 103 in ten-fold steps.
electric ﬁeld strong enough to launch action potentials in the superﬁcial                             To evaluate quantitatively how SOUND affected the measured data,
cortex. Because of the strong magnetic pulse, concurrently measured EEG                           we computed the relative change in the SNR due to SOUND in
                                                                                                  each sensor:
  4
     The term inverse crime refers to simulation analysis that does not try to address
properly the ill-posed nature of the problem. As a consequence, the obtained results can
lead to overly optimistic interpretations. (Kaipio and Somersalo, 2006). For instance, in
reality, there are always modeling errors in constructing the lead-ﬁeld matrix.

                                                                                            140

---

T.P. Mutanen et al.                                                                                                                                      NeuroImage 166 (2018) 135–151

              kby s k2 kyls k2                                                                   low-pass-ﬁltered data.
                          l

                       ky k
              kby k         s 2                                                                      When studying the MEG data, we restricted the localization analyses
ΔSNRs ¼ 100%  s 2 l            ;                                                   (17)
                     kys k2                                                                      to the time interval of 0–100 ms after the visual stimulus, as it has been
                              kys k2                                                             shown that during this interval the primary visual MEG deﬂections can
                                                                                                 be modeled as focal dipolar sources (Portin et al., 1999). Now, the set of
where ys and y  b s are the signals of sensor s before and after SOUND,                          ﬁtted dipoles consisted of 8196 freely oriented dipoles, located on the
respectively, and the superscript l indicates that the signal has been low-                      gray-matter–white-matter surface. The source-localization procedure
pass-ﬁltered from 60 Hz. Because we know that in EEG and MEG neural                              was identical with the TMS–EEG data.
activity manifests itself mostly at low frequencies (Buzsaki and Draguhn,
2004; H€ am€al€
              ainen et al., 1993), whereas the non-neural noise has a much                       MATLAB demo package
                                                
broader effective frequency range, we use y1s 2 =kys k2 as an approxi-
mation for the SNR.                                                                                 We have prepared a MATLAB demo package that demonstrates how
    In addition to ΔSNR, we also quantiﬁed the amount of overcorrection                          SOUND and DDWiener can be used in practice together with the open-
of SOUND in each sensor (OCs) as the absolute value of the correlation                           access EEG analysis toolbox EEGLAB (Delorme and Makeig, 2004). The
coefﬁcient between the cleaned signal and the estimated noise:                                   demo package was implemented so that it works with open-access data
                                                                                                 available in the HeadIT EEG repository (Delorme et al., 2011), more
          yb s ðys  y
                     b s ÞT                                                                      precisely with the data measured in the ”Auditory Two-Choice Response
OCs ¼                         ;                                                     (18)
                       b s k2
          y s k2 kys  y
         kb                                                                                      Task with an Ignored Feature Difference” study [http://headit.ucsd.edu/
                                                                                                 studies/9d557882-a236-11e2-9420-0050563f2612,           15    September
where ys and y  b s are the original and cleaned signals measured by sensor                      2017]. To use the data, one has to accept the HeadIT Data Use Agreement
s, respectively. The more SOUND overcorrects the data (removes also                              and the applied Terms of Use. The description of the demo package as
signals of interest), the more the cleaned signal will correlate with the                        well as the corresponding download link can be found in Supplementary
estimated noise, i.e., the difference between the original and cleaned                           material II.
signal ðys  yb s Þ.
    After the quantitative analysis, the data were low-pass-ﬁltered from                         Validating SOUND with 12 open-access auditory evoked EEG datasets

## 100 Hz with a fourth-order Butterworth ﬁlter for visualization.

    Finally, we studied whether source localization could beneﬁt from                                In addition to the three sample datasets presented in this work, we
SOUND. For this analysis, we used the MEG and TMS–EEG data since the                             validated the functioning of SOUND with the 12 auditory evoked datasets
corresponding magnetic-resonance images of the subjects were available.                          freely accessible in the HeadIT EEG repository (Delorme et al., 2011).
For both data, we tested whether focal cortical activity could explain                           The studied datasets came from the ”Auditory Two-Choice Response Task
some aspects of the measured data by ﬁtting a current dipole to the early                        with an Ignored Feature Difference” study [http://headit.ucsd.edu/
EEG/MEG deﬂections. With the TMS–EEG data, we restricted the analysis                            studies/9d557882-a236-11e2-9420-0050563f2612,           15    September
to the time interval of 2–20 ms after the TMS onset, as the ﬁrst 2 ms are                        2017]. The data analysis of the 12 open-access datasets was based on the
blocked by the TMS-compatible ampliﬁer and it is well known that the                             MATLAB demo package, provided in Supplementary material II. We
TMS-evoked activity can spread from M1 to other brain regions after                              compared the performance of SOUND to the spatial DDWiener, as well as

## 20 ms (Ilmoniemi et al., 1997; Komssi et al., 2002). The ﬁtted dipoles                           to SNS. Because it is impossible to know the ground truth of the true

were freely oriented and laid on the gray-matter–white-matter surface                            noiseless EEG of the studied datasets, we used four different measures,
formed by 5120 equally spread grid points. The localization was done                             adapted from (Nolan et al., 2010), to quantify the signal quality before
separately at each studied time point; each dipole was ﬁtted to the data                         and after the different cleaning methods. For more details about the
by using the method of least squares with no prior knowledge of the                              analysis, see Supplementary material III.
noise. The dipole producing the best goodness of ﬁt (GOF) (Kaukoranta
et al., 1986) was considered to be the best representation for the neuronal                      Results
current. The dipole ﬁt was considered reliable if GOF exceeded 0.90. The
same source localization was done both to the noisy and cleaned                                  Results with the simulated data
TMS-evoked data. The dipole search was applied to the
                                                                                                    Among the tested methods (SOUND, SNS, and spherical spline

Fig. 3. Example case of SOUND estimation (SNR ¼ 1, and the signals from the noise sources are correlated across three channels). A: The noisy (red curves) and the cleaned (black curves)
signals are shown in the sensor layout as seen from above, with the nose pointing upwards. B: The topographies and the scatter plot illustrate the correspondence of the simulated and the
estimated noise levels in all the channels.

                                                                                           141

---

T.P. Mutanen et al.                                                                                                                                    NeuroImage 166 (2018) 135–151

Fig. 4. Performance of SOUND, SNS, and spline-interpolation in removing the simulated noise. A: The dot-and-dash lines represent the SOUND results when using the lead-ﬁeld matrix
with the true skull conductivity value (1/50); the upper and lower boundaries of the shaded areas indicate the corresponding results when using too low (1/100) or too high (1/25) skull
conductivity values, respectively. Note that the rNR values provided by SNS and DDWiener are visually inseparable. B: Here, the rNR values were computed across the spline-interpolated
(noisiest) channels only, whereas in the panel A, the rNR values were computed over all the channels.

interpolation), SOUND with the realistic head model was the most robust                         the correlation coefﬁcient being 0.98. In a few channels, the noise levels
technique in cleaning the added noise. With an example simulation (with                         were slightly overestimated.
parameters SNR ¼ 1 and NCI ¼ 3) shown in Fig. 3, we illustrate how                                 SOUND was robust with respect to small amounts of correlation,
contaminated signals were effectively detected and cleaned by SOUND.                            which can be seen in Fig. 4A. Moreover, incorrect values of the skull
The true and the estimated noise levels (Fig. 3B) were very well in line,                       conductivity had only a minor effect on the performance of SOUND. The

Fig. 5. Source-localization accuracies of SOUND and L2 -regularized MNE solutions. A: Example source localization results with the simulated EEG data (same dataset as in Fig. 3). The
green circles indicate the true source locations, and the color maps show the estimated source amplitude distributions, thresholded at 30% of the maximum. B: Source-localization error
(SLE) results. The dot-and-dash lines present the SOUND results with the true skull conductivity (1/50). The shaded areas indicate how much the SLE was maximally worsened by incorrect
skull conductivities (either too low, i.e., 1/100, or too high, i.e., 1/25).

                                                                                          142

---

T.P. Mutanen et al.                                                                                                                                        NeuroImage 166 (2018) 135–151

Fig. 6. DDWiener estimate of the noise distribution across different TMS–EEG trials. A: The color map shows the estimated noise level at each sensor and in each trial. The arrows show the
representative examples of the trials identiﬁed as highly noisy by DDWiener (i–vii). B: Time courses of noisy channels in the speciﬁc trials (i–vii). The black curves show the measured
signals, whereas the gray curves show the corresponding DDWiener estimates. The red segments in the time courses highlight the likely reason for the high noise score in that particular
trial, showing the moments when the difference between the measured and estimated signals is greater than in 99% of all the collected samples.

results of SNS did not depend on the SNR, but in contrast to SOUND, SNS                          localization errors, the difference to the correct model being about
was highly sensitive to the noise correlation structure (Fig. 4A): When the                      2.5 mm at maximum. SOUND-based source localization was robust
noise was uncorrelated (i.e., NCI ¼ 1), SNS yielded the best rNR among                           against small amounts of correlation in the noise.
all the tested methods, but even a small amount of correlation over the
channels (i.e., NCI ¼ 3) caused rNR to drop to as low as 2%. As can be                           Results with the measured EEG and MEG data
expected from the mathematical comparison of SNS and DDWiener (see
Appendix A for details), these two methods produced practically iden-                                DDWiener succeeded well in ﬁnding contaminated trials. A
tical results, the mean absolute difference in rNR across all conditions
being 0.11% (See Fig. 4A).
    SOUND performed better with the realistic head model than with the
spherical head model, regardless of the tested simulation parameters or
skull conductivity (Fig. 4A). However, the difference between the real-
istic and spherical head models was considerably smaller when the SNR
of the data was low.
    SOUND with the spherical head model was compared against the
commonly used spherical spline interpolation (Fig. 4B). The channels to
be interpolated were selected as described in Section Comparing SOUND
with other methods. About 4–6 channels were rejected and interpolated in
each simulation. In comparison to the interpolation, SOUND uncovered
the noise-free signals more accurately for all the tested simulation pa-
rameters, especially with the high SNR values, as indicated by the
rNR results.
    The L2 -regularized source localization showed biasing towards
cortical locations below the noisy channels, whereas SOUND was robust
with respect to noise (Fig. 5A). The source-localization accuracy of
SOUND was better than that of L2 regularization for all the tested
simulation parameters, except for the highest SNR and NCI values, as
illustrated in Fig. 5B. The enhanced accuracy of SOUND compared to L2                            Fig. 7. Performance of SOUND in cleaning the TMS–EEG data with different values of the
regularization became more apparent as the SNR and/or the correlation                            regularization parameter λ0 . A: SOUND-elicited change in SNR (ΔSNR) averaged over
of the noise decreased. Unlike with the L2 -regularized estimation,                              channels and plotted as a function of λ0 . B: The overcorrection of SOUND (Eq. (18)) shown
decreasing SNR did not seem to worsen notably the source-estimation                              as a function of λ0 . The dashed vertical line in A and B indicates the choice for λ0 , which
                                                                                                 provides the best compromise between maximizing the SNR and minimizing the
results by SOUND when the NCI was 1 or 3. When using SOUND, both too
                                                                                                 overcorrection.
low and too high skull conductivities led to slightly increased source-

                                                                                           143

---

T.P. Mutanen et al.                                                                                                                                     NeuroImage 166 (2018) 135–151

Fig. 8. Cleaning the TMS–EEG data with SOUND. A: The original TMS-evoked EEG referenced to electrode CP3. B: The same responses after applying SOUND. C: The corrected data in the
average reference. D: On the left, the topographic map shows the estimated sensor-speciﬁc noise levels. In the middle column, we see the noisiest channels in the original EEG (CP3 being
the reference). In the rightmost column, we see the corresponding channels after the SOUND correction.

representative image obtained from the TMS–EEG data is shown in Fig. 6.                             Because of the very high noise amplitude in several channels, the SNR
The visual inspection of the trials showed that DDWiener was sensitive                          of the MEG data was improved by 990%, on average. In the 233
to, e.g., ocular artifacts. Compared to visual inspection, DDWiener was                         improved sensors the mean ΔSNRs was 1300%, while the decrease in
fast in estimating the noise in different trials: evaluation of 100                             SNR in the 73 remaining sensors was only 16%. On average, the OC
TMS–EEG, 40 AD–ERP, and 160 MEG trials took 11, 0.7, and 119 s,                                 across the sensors was 0.33.
respectively, with a standard desktop computer.                                                     Also qualitatively, SOUND performed well. The TMS-evoked re-
    SOUND was clearly able to improve the signal quality of each of the                         sponses before SOUND are shown in Fig. 8A, where artifactual and noisy
recorded datasets. The performance of SOUND as a function of the reg-                           channels are clearly visible. SOUND was able to detect and remove the
ularization parameter for the TMS–EEG data is shown in Fig. 7. For all the                      noise while retaining the clean channels intact (Fig. 8B). SOUND was
three datasets, the choice of λ0 ¼ 0:1 yielded the best compromise be-                          able to detect several types of defects (e.g., baseline shifts, transient ar-
tween improving SNR and minimizing overcorrection. With the                                     tifacts, and line noise) and correct all the channels successfully, yielding
TMS–EEG data, the average ΔSNRs was 7%. In total, the SNR among the                             coherent EEG data. Figs. 9A and B visualize through butterﬂy and

## 36 improved channels increased by 12%, while the corresponding result                           topographic plots how SOUND removes the noise and helps to highlight

among the remaining 23 channels was only 2%. With the choice of                                four early TMS-evoked deﬂections at 4, 17, 27, and 48 ms after the onset
λ0 ¼ 0:1, SOUND did not seem to overcorrect the data severely, the mean                         of TMS.
overcorrection index (OC) being 0.33 (the max. value for OC is 1).                                  The AD–ERP data were noticeably cleaner after SOUND. Although the
    With the AD–ERP data, SOUND improved SNR, on average, by 5%;                                muscle artifacts were clearly correlated across the frontal channels,
the average increase in the SNR among the 45 improved channels was                              SOUND was able to reduce the noise levels considerably, especially in the
8%, whereas the average decrease among the rest 18 channels was 2%.                            most contaminated channels (See Fig. 10). With MEG, SOUND corrected
With the AD–ERP data, OC of SOUND was a bit higher than with the                                the noisy gradiometers while retaining the signals in the uncontaminated
TMS–EEG data, i.e., on average 0.44.                                                            magnetometers. The longitudinal-gradiometer signals are presented

                                                                                          144

---

T.P. Mutanen et al.                                                                                                                                NeuroImage 166 (2018) 135–151

                                                                                                        When cleaning the EEG sample datasets, ﬁve full iteration rounds
                                                                                                    were enough for SOUND to converge to the requested level. With MEG,

## 11 iterations were required. With the TMS–EEG, AD–ERP, and MEG data,

                                                                                                    SOUND fully converged in 20, 30, and 50 iterations, respectively,
                                                                                                    after which the noise-estimate changes were merely numeric
                                                                                                    ( 1014 %). The changes in the noise-estimates as a function of the
                                                                                                    iteration step are illustrated in Fig. 12. The resulting cleaned data were
                                                                                                    practically identical regardless of whether iteration was continued until
                                                                                                    true convergence or stopped at the suggested 1%-criterion. For the 60-
                                                                                                    and 64-sensor EEG data, it took less than 5 s for a standard desktop
                                                                                                    computer to perform SOUND, whereas with the 306-sensor MEG data the
                                                                                                    corresponding time was 105 s.

                                                                                                    Results with the open-access EEG data

                                                                                                        According to the visual and quantitative analysis, SOUND performed
                                                                                                    robustly with the open-access datasets. Overall, SOUND was sensitive to
                                                                                                    different outlier EEG activities, correcting the signals in the contaminated
                                                                                                    EEG channels to a level that could be expected from neuronal activity.
                                                                                                    Compared to DDWiener, SOUND was much more efﬁcient in detecting
                                                                                                    and correcting the outlier activity. Neither DDWiener nor SOUND,
                                                                                                    seemed to overcorrect the channel signals that more likely reﬂected
                                                                                                    intracranial post-synaptic-currents. With these speciﬁc datasets, both
                                                                                                    SOUND and DDWiener clearly outperformed SNS. See Supplementary
                                                                                                    material II for the detailed description of the quantitative analysis, as
                                                                                                    well as the corresponding results.


## Discussion


                                                                                                        In this work, we introduced methods, most importantly SOUND, to
                                                                                                    clean EEG/MEG data. SOUND takes a novel approach to identify and
                                                                                                    separate the neural and noisy data based on their spatiotemporal char-
                                                                                                    acteristics. We have provided a theoretical basis for SOUND and tested its
                                                                                                    functioning under several conditions using both simulated and measured
                                                                                                    data. Here, we discuss some implications of the obtained results.

                                                                                                    Practical considerations on cleaning EEG/MEG signals by Wiener
                                                                                                    estimation

                                                                                                        Inspecting data visually can be laborious. Since the presented noise-
                                                                                                    cleaning approaches work automatically and require only seconds to
                                                                                                    few minutes of computational time, they can considerably save the data-
Fig. 9. Effects of SOUND to the TMS–EEG data quality. A: Original data. B: The same data            processing time. Therefore, projects with large populations, e.g., some
after SOUND. The top panels of (A) and (B) show the butterﬂy plot of the data before and
                                                                                                    clinical studies (Bresnahan and Barry, 2002), can signiﬁcantly beneﬁt
after cleaning. The vertical red dashed lines in the top panels of (A) and (B) indicate the
latencies of the early deﬂections that were identiﬁed from the cleaned data. The topog-             from the Wiener estimation methods. In less-cooperative subject groups,
raphies illustrate the EEG voltage maps at the identiﬁed deﬂection latencies. C: The                such as children or neurological patients, rejecting trials and/or channels
location of the best-ﬁtting dipole (GOF > 0.9) at 18 ms after TMS.                                  completely may lead to an unrepresentative amount of data. Using
                                                                                                    Wiener estimation would enable the utilization of most of the collected
in Fig. 11.                                                                                         data and prevent valuable recordings from being wasted.
    With the assumption that the early TMS-evoked EEG deﬂections                                        SOUND requires very little user input: once the conductivity model
mainly reﬂect focal cortical activity close to the stimulation target, it                           for the head is chosen, SOUND has only one degree of freedom; the
seems that SOUND was able to improve the source localization consid-                                regularization parameter may need to be ﬁne-tuned for the measured
erably (Fig. 9C). When the dipole search was done with the original                                 data. In this work, we showed an example of how a proper value can be
TMS–EEG data, no reliable dipole ﬁts were found as the GOF always                                   found in a data-driven fashion.
remained under 0.7. After SOUND, the best-matching dipole was found                                     When cleaning the visual evoked MEG data with SOUND, we did not
in the stimulated hemisphere, at 17–20 ms after the TMS pulse, 2 cm                                 take possible head movements into account. If the subject is prone to
away from the TMS target (GOF > 0:9).                                                               move inside the MEG helmet, the head movement can be corrected with
    As with the TMS–EEG data, no reliable dipole ﬁts were found for the                             SOUND using the magnetic-ﬁeld realignment approach suggested by
MEG data before the SOUND correction (throughout the studied time                                   Numminen et al. (1995) and Uutela et al. (2001).
interval, GOF < 0:78). After SOUND, two dipoles were found in the left                                  In this work, SOUND was applied to evoked responses. If the noise is
visual cortex, at 53–75 ms and 79–83 ms after the stimulus presented to                             expected to be non-stationary across the trials, SOUND can also be used
the right visual ﬁeld (GOF > 0:9 for both dipoles). This is in line with                            to clean each trial separately. The cost of this approach is the lengthened
previous ﬁndings in the literature (Portin et al., 1999). The dipole ﬁt at                          computing time. On the other hand, if the noise can be assumed sta-
65 ms is illustrated in Fig. 11.                                                                   tionary across the trials, but the user wishes to retain the trial-level de-
                                                                                                    tails, a much faster approach exists; one can estimate the noise

                                                                                              145

---

T.P. Mutanen et al.                                                                                                                NeuroImage 166 (2018) 135–151

                                               Fig. 10. The AD–ERP data before and after correcting it with SOUND.

covariance matrix from the average data, scale the the obtained noise               many source localization methods, e.g., MNE (Lin et al., 2006) and
covariance matrix by multiplying it by the number of trials, and clean              beamformer techniques (Moiseev et al., 2011). Alternatively, SOUND can
each trial accordingly using Eq. (7).                                               be used to preprocess the data for source localization.
                                                                                        There have been several suggestions on how to estimate and utilize
                                                                                    the noise covariance matrix in MEG/EEG analysis. It is a common
SOUND as a preprocessing step for various types of EEG/MEG analysis
                                                                                    approach to measure the magnetic ﬁelds in an empty MEG room and
                                                                                    whiten the actual MEG data with respect to the empty-room data
    In the simulations, SOUND performed at least as well as the combined
                                                                                    (Gramfort et al., 2014; Engemann and Gramfort, 2015; Niso et al., 2016).
channel-rejection and interpolation scheme. As using SOUND is faster
                                                                                    For EEG, such empty-room recordings are not possible and the noise is
and requires much less heuristic knowledge than the visual inspection of
                                                                                    often estimated from the baseline data (Parra et al., 2005; Engemann and
the channels, SOUND is a good candidate to clean contaminated sensors
                                                                                    Gramfort, 2015). For using empty-room or baseline recordings to esti-
in the preprocessing stage.
                                                                                    mate the noise, we have to assume that the noise will remain the same
    SOUND is able to preserve the rank of the data even if the dimen-
                                                                                    before and during the actual measurement. In many cases, e.g., with
sionality of the noise is equal to the number of the sensors. Using several
                                                                                    TMS–EEG data, such an assumption is obviously not valid. With SOUND,
other noise cancellation techniques, e.g., ICA or SSP, removing noise that
                                                                                    we estimate the noise covariance matrix directly from the time window
is present in all the signal-space directions would completely ﬂatten the
                                                                                    of interest utilizing the physical forward model.
measured signals. Because SOUND retains the rank, many data analysis
                                                                                        Engemann and Gramfort (2015) studied systematically several
methods are applicable subsequent to SOUND.
                                                                                    data-driven approaches to estimate the noise covariance matrix that,
    A considerable amount of EEG and MEG research is based on the
                                                                                    unlike SOUND, do not assume diagonal noise structure. Especially those
sensor-space analysis (e.g., Hong et al. (2004); Ferreri et al. (2011)). If
                                                                                    noise-covariance-estimation methods that did not assume diagonality
only a few sensors cover the region of interest, even a small number of
                                                                                    nor constant noise variance across the sensors required a large number of
rejected channels can be highly problematic. SOUND utilizes multi-
                                                                                    data samples to work properly. On the contrary, SOUND was shown to
sensor recordings and smoothly replaces noisy sensor signals with the
                                                                                    work with a relatively small number of samples. Note that the estimation
best possible estimates.
                                                                                    of the noise covariance matrix is only an intermediate step of SOUND, the
    Measurement noise and the signals of interest can heavily overlap in
                                                                                    main goal being the cleaning of the contaminated data. If it is possible to
the frequency domain (Whitham et al., 2007; Goncharova et al., 2003).
                                                                                    accurately estimate the full noise covariance with off-diagonal elements,
Because SOUND rejects noise without making any assumptions of the
                                                                                    e.g., by applying some robust covariance-estimation method (Campbell,
frequency content of the noise, several Fourier-analysis related methods
                                                                                    1980; Rousseeuw, 1984; Ledoit and Wolf, 2004; Maronna et al., 2006;
are applicable subsequent to SOUND. For instance, some connectivity
                                                                                    Khan et al., 2007; Nguyen and Welsch, 2010; Huber, 2011) to a data
measures, such as partial directed coherence (Baccala and Sameshima,
                                                                                    segment purely consisting of noise, then one can directly use Eq. (7) to
2001), are computed within a particular frequency range of interest.
                                                                                    clean the data.
    In addition to sensor-space analysis, different source localization or
blind source separation (BSS) approaches can be useful for interpreting
EEG/MEG data. However, these techniques are sensitive to noise (Bertero             Modeling assumptions of SOUND
et al., 1988; Ikeda and Toyama, 2000; Onton et al., 2006). SOUND pro-
vides estimates for the noise covariance matrices that can be utilized in              When using SOUND, we made the following modeling assumptions:

                                                                              146

---

T.P. Mutanen et al.                                                                                                                                      NeuroImage 166 (2018) 135–151

Fig. 11. Effects of SOUND on the MEG data quality. A: The signals in the longitudinal gradiometers before (red curves) and after (black curves) SOUND. B: Magniﬁed ﬁgures of a set of
gradiometers over visual cortex. C: Topographic maps showing the original signal values in the longitudinal gradiometers at 65 ms after the stimulus (the latency indicated by the vertical
dashed lines in B). D: The corresponding topographies after SOUND. E: The dipole matching best the cleaned signals at 65 ms after the visual stimulus.

Fig. 12. Convergence of the noise-estimation iteration in the three measured datasets. The black curves show the changes in the sensor-speciﬁc noise estimates relative to the estimates in
the previous step. The plots show that after few dozens of iterations the changes in the noise estimates are only numeric.

(1) the noise correlation matrix is diagonal, (2) the head conductivity                          SOUND to work. This is due to the fact that SOUND also utilizes the in-
model is known, and (3) the neural sources are i.i.d. The third assump-                          formation of the neural sources in the form of the lead-ﬁeld matrix. The
tion is not mandatory. If there is prior information on the underlying                           simulations also suggest that the conductivity values in the head need to
source distribution, it can be easily included in Eq. (3) in the form of the                     be known only approximately to obtain good data-correction accuracy.
source covariance matrix (Lin et al., 2006), leading to more accurate data                       The use of realistic geometry was more advantageous compared to the
correction. Furthermore, the assumptions (1) and (2) do not need to be                           spherical head model. However, also the spherical-head-model-based
fully correct to achieve a good outcome in the noise cancellation.                               SOUND proved to work clearly better than the spherical spline interpo-
    Unlike with SNS, the noise does not have to be perfectly diagonal for                        lation. When using SOUND to clean data with poor SNR, the effects of the

                                                                                           147

---

T.P. Mutanen et al.                                                                                                                         NeuroImage 166 (2018) 135–151

head-model inaccuracies were less pronounced.                                         robust averaging, implemented in the SPM toolbox.
    The simulations showed that SOUND may overestimate noise am-
plitudes in some channels possibly leading to overcorrection. This                    Conclusion
overcorrection most likely takes place in channels that are not sur-
rounded by a sufﬁcient number of neighboring sensors, or in channels                      We introduced a method called SOUND that robustly identiﬁes and
that measure mostly signals from very superﬁcial sources. Indeed, su-                 suppresses noise and artifacts in EEG. We showed mathematically that,
perﬁcial sources generate high-spatial-frequency components in the                    when assuming diagonal noise structure, SOUND provides an optimal
sensor space, which might be incorrectly identiﬁed as noise during the                estimate for the noiseless EEG/MEG signals, with minimum MSE.
SOUND iteration. In addition, if the used sensor array is much sparser                Furthermore, through simulations, we showed that SOUND is to some
than the arrays studied in this work, it is possible that SOUND attenuates            extent robust against the violation of this assumption.
the signals of interest more as the information gathered by different                     SOUND is completely automatic up to deﬁning the regularization
sensors becomes less correlated. The overcorrection might be managed                  parameter. We showed a strategy to deﬁne this parameter from the data.
by tuning the amount of regularization. In terms of source localization               In addition to SOUND, we showed how general Wiener estimators can be
accuracy, SOUND was beneﬁcial, also with the superﬁcial sources, sug-                 used in a data-driven fashion to clean the measured multi-sensor and
gesting that overestimation of noise is not crucial if the focus is mainly on         multi-trial data. The suggested methods provide quantitative, objective,
localizing the neural sources.                                                        and efﬁcient ways to preprocess and clean the gathered data. We vali-
                                                                                      dated the performance of the presented methods in practice by analyzing
Comparison of SOUND to existing methods                                               several real-life datasets.
                                                                                          Along with this publication, we provide a MATLAB demo package
    In this work, we concentrated in comparing SOUND with the channel-                that demonstrates how the presented methods can be applied in practice.
rejection and interpolation approach, which is a commonly used method                 The description of the package and the download link can be found in the
to clean noisy channels (e.g., Julkunen et al. (2011); Casarotto et al.               Supplementary material II. In the future, we are willing to help to include
(2013); Atluri et al. (2016)). The channel-rejection-and-interpolation                these techniques to some freeware MATLAB toolbox, such as EEGLAB.
scheme is also used in many signal-processing pipelines and algo-
rithms, such as PREP and Autoreject (Jas et al., 2017). In addition, we               Acknowledgments
compared SOUND to a previously presented method, SNS, which shares
several conceptual and theoretical similarities with SOUND.                              We thank Prof. Jukka Sarvas, Prof. Lauri Parkkonen, Dr. Matti Sten-
    In the literature, there are suggestions for full EEG and MEG signal-             roos, and Dr. Jaakko Nieminen for valuable suggestions regarding the
processing pipelines (Nolan et al., 2010; Gramfort et al., 2014; Bigdely-             manuscript. In addition, we would like to thank Prof. Sarvas for
Shamlo et al., 2015). Comparing SOUND directly to these pipelines is                  providing tools for the MATLAB demo package. This study was supported
difﬁcult because SOUND is designed for a speciﬁc noise-rejection step,                by the Academy of Finland (Grant No. 283105), the Finnish Cultural
the bad-channel detection and rejection. In the future, one should verify             Foundation (Grant No. 00150064, 00161149, 00140634, and
how SOUND could be optimally integrated to some already established                   00160630), the Foundation for Aalto University Science and Technology,
EEG/MEG analysis pipelines and/or analysis toolboxes, such as EEGLAB.                 the Kymenlaakso Regional fund of the Finnish Cultural Foundation
    In addition to SOUND, we discussed the DDWiener-based approaches                  (35162142), and the Finnish Brain Foundation.
to tackle EEG and MEG noise. As a proof of concept, we showed how                        Some datasets used for this study were downloaded from the HeadIT
DDWiener can be utilized in ﬁnding the trial-speciﬁc noise levels. Ac-                Data Repository (http://www.headit.org), supported by grants to the
cording to visual inspection, DDWiener performed well. We did not,                    HeadIT (R01-MH084819) and EEGLAB (5-R01-NS047293-08) funded by
however, compare the performance of this approach to a related method,                the National Institutes of Health, U.S.A.

Appendices.

A. Wiener estimation for cleaning noise in multi-sensor data

    Here, we show that SOUND corresponds to Wiener estimation of the noiseless EEG/MEG signals. We also explain how the data-driven version of the
Wiener estimator (Eq. (8)) is obtained, and that this approximation corresponds to Sensor Noise Suppression (SNS) (De Cheveigne and Simon, 2008).
    We aim at estimating Y from the noisy data, expressed in Eq. (1), assuming that N is uncorrelated with Y and that the correlation matrix of N is
diagonal. Again, we wish to ﬁnd an estimate for the signal in sensor s using the data recorded by all the other sensors. If we know the correlation matrix
of the data, C ¼ corrðYÞ, and the cross-correlation vector r≠s;s between Y≠s and ys , we can use Wiener estimation (or ﬁltering) (Hayes, 2009) to ﬁnd an
estimate for the noiseless data in the sensor s by

b Wiener
y s         b s ÞT Y≠s
         ¼ ðw
                                                                                                                                                                   (A.1)
b s ¼ ðC≠s;≠s Þ1 r≠s;s ;
w

                                                                                                        PT                           2
                                b s is found so that the corresponding mean-squared error, T 1
where the optimal weight vector w                                                                                      b s ÞT y≠s;t
                                                                                                         t¼1 y s;t  ð w                  , has been minimized. Wiener
                                                      b s since the mean-square-error increases only in proportion to the square of the deviants from the
estimation is a robust method against small errors in w
optimal weights.
   For the measured data described in Eq. (1), the data correlation matrix is found to be C  T 1 ðLJ þ NÞðLJ þ NÞT  LΓLT þ Σ, Γ and Σ being the
source and noise correlation matrices, respectively. The corresponding cross-correlation vector between Y and ys can be written as
r⋅;s  T 1 ðLJ þ NÞðls JÞT  LΓlTs . Since the expectation values of the noise and the recorded data are assumed zero, their correlation matrices are
identical with the corresponding covariance matrices. In practice, the source correlation matrix is commonly not known, and hence, the sources are

                                                                                148

---

T.P. Mutanen et al.                                                                                                            NeuroImage 166 (2018) 135–151

assumed independent and identically distributed (i.i.d.), leading to Γ ¼ λ2 I, where λ2 is the source variance. Thus,

C≠s;≠s ¼ λ2 L≠s LT≠s þ Σ≠s;≠s
                                                                                                                                                      (A.2)
r≠s;s ¼ λ2 L≠s lTs :
    Substituting these identities into Eq. (A.1) yields the estimate
                                      1
b i:i:d:
y s      ¼ ls LT≠s L≠s LT≠s þ λ2 Σ≠s;≠s Y≠s
                            1                                                                                                                       (A.3)
¼ ls L ~T L       ~T þ λ2 I Y
              ~≠s L             ~ ≠s ;
         ≠s         ≠s

where the latter form is written in terms of whitened data (Eq. (2)).
    We see that Eq. (A.3) actually corresponds to combining Eqs. (3) and (6) in the same way as used by SOUND in the iterative estimation of the noise
covariance matrix. After the iterations, SOUND takes into account all the measured data and the ﬁnal estimated noise covariance matrix to reconstruct
cleaned EEG using Eq. (7). Thus, the ﬁnal step of SOUND corresponds to building the Wiener estimator for Y using all the sensor signals as the esti-
mator input.
    An alternative approach for implementing the Wiener estimator is to use the collected data samples for computing the sample correlation matrix of
the data C≃T 1 YYT . Since the noise correlation matrix is diagonal, r≠s;s ¼ c≠s;s . This can be used to simplify the expression for the weight vector in
Eq. (A.1):

b s ¼ ðC≠s;≠s Þ1 c≠s;s :
w                                                                                                                                                     (A.4)
    Note that this simpliﬁcation would not be possible if the sth sensor was included in the input of the estimator. Substituting this approximation for b
                                                                                                                                                         ws
in Eq. (A.1) yields
                                1
b sample
y s      ¼ ys ðY≠s ÞT Y≠s ðY≠s ÞT Y≠s :                                                                                                               (A.5)

   This approach can be seen to be data-driven since it uses only the recorded data to estimate the noiseless signals.
   It is straightforward to show that Eq. (A.5) corresponds to SNS algorithm (De Cheveigne and Simon, 2008), which replaces each noisy channel by its
regression on the subspace formed by the other channels. We express the ≠s rows of the data in terms of singular-value decomposition (SVD),
Y≠s ¼ USVT , where the columns of U and V contain the left and right singular vectors, respectively, and S holds the singular values on its K ﬁrst diagonal
entries. The column vectors of V form a complete orthonormal basis for all the possible signals in the rows of Y, whereas the K ﬁrst columns span only
the subspace needed for explaining the measured signals in sensors ≠s.
   With the help of SVD, Eq. (A.5) can be written as:
                       h           i
                     T            T 1
b sample
y s      ¼ ys ðUSVT Þ USVT ðUSVT Þ     USVT
                                                                                                                                                      (A.6)
                     1
¼ ys VST ðSST Þ SVT :

    If SST is not invertible, one may use its generalized inverse. In either case, the estimate becomes:

             X
             K
b sample
y s      ¼
                                   T
                   ðys v⋅;k Þðv⋅;k Þ ;                                                                                                                (A.7)
             k¼1

which is the mathematical expression for SNS.

B. Generating the noise for the simulated data

    Here, we describe how the correlation structure of the simulated noise, with T samples and S sensors, was controlled. We ﬁrst randomized T samples
of an S-variate Gaussian random noise vector with zero mean and identity covariance matrix and collected them in an S  T noise matrix ε, where each
row represents the activity (waveform) of one noise source. In the sensor space, the noise sources were mixed by matrix A, yielding the noise signals
N ¼ Aε. If the ith column of A has m non-zero elements, the noise signals become correlated across the corresponding m channels.
    Based on this reasoning, the noise was generated by

N ¼ Aε ¼ ðBðmÞ ∘L Þ ε ;                                                                                                                               (B.1)

where ∘ denotes the entry-wise matrix product and BðmÞ is a binary matrix with m elements in each column equal to 1 (the remaining elements being
zero). Thus, the signals from each noise source were correlated across m channels. We call m the noise correlation index (NCI). When NCI ¼ 1, the
resulting noise covariance matrix is diagonal, whereas, when NCI approaches S, the noise becomes correlated across an increasing number of sensors
and starts to resemble neural noise with covariance matrix Σ ¼ LLT . Thus, as NCI increases, the data correction becomes increasingly difﬁcult for
SOUND. For a ﬁxed NCI (m), the non-zero elements in the columns of BðmÞ were randomly chosen for each simulation.

Appendix C. Supplementary data

    Supplementary data related to this article can be found at https://doi.org/10.1016/j.neuroimage.2017.10.021.

                                                                            149

---

T.P. Mutanen et al.                                                                                                                                                 NeuroImage 166 (2018) 135–151

References                                                                                               Ilmoniemi, R.J., Kicic, D., 2010. Methodology for combined TMS and EEG. Brain Topogr.
                                                                                                              22, 233–248.
                                                                                                         Ilmoniemi, R.J., Virtanen, J., Ruohonen, J., Karhu, J., Aronen, H.J., Katila, T., 1997.
Ashburner, J., Barnes, G., Chen, C.-C., Daunizeau, J., Flandin, G., Friston, K., Kiebel, S.,
                                                                                                              Neuronal responses to magnetic stimulation reveal cortical reactivity and
    Kilner, J., Litvak, V., Moran, R., Penny, W., Razi, A., Stephan, K., Tak, S., Zeidman, P.,
                                                                                                              connectivity. NeuroReport 8, 3537–3540.
    Gitelman, D., Henson, R., Hutton, C., Glauche, V., Mattout, J., Phillips, C., 2012.
                                                                                                         Jas, M., Engemann, D.A., Bekhti, Y., Raimondo, F., Gramfort, A., 2017. Autoreject:
    SPM12 Manual. Functional Imaging Laboratory, Wellcome Trust Centre for
                                                                                                              automated artifact rejection for MEG and EEG data. NeuroImage 159, 417–429.
    Neuroimaging, Institute of Neurology, UCL.
                                                                                                         Jensen, O., Colgin, L.L., 2007. Cross-frequency coupling between neuronal oscillations.
Atluri, S., Frehlich, M., Mei, Y., Dominguez, L.G., Rogasch, N.C., Wong, W.,
                                                                                                              Trends Cognitive Sci. 11, 267–269.
    Daskalakis, Z.J., Farzan, F., 2016. TMSEEG: a MATLAB-based graphical user interface
                                                                                                         John, M.S., Dimitrijevic, A., Picton, T.W., 2001. Weighted averaging of steady-state
    for processing electrophysiological signals during transcranial magnetic stimulation.
                                                                                                              responses. Clin. Neurophysiol. 112, 555–562.
    Front. Neural Circuits 10.
                                                                                                         Julkunen, P., Jauhiainen, A.M., K€   on€onen, M., P€a€akk€
                                                                                                                                                                  onen, A., Karhu, J., Soininen, H.,
Baccala, L.A., Sameshima, K., 2001. Partial directed coherence: a new concept in neural

## 2011. Combining transcranial magnetic stimulation and electroencephalography may

    structure determination. Biol. Cybern. 84, 463–474.
                                                                                                              contribute to assess the severity of Alzheimer's disease. Int. J. Alzheimer’s Dis. 2011.
Berg, P., Scherg, M., 1994. A multiple source approach to the correction of eye artifacts.
                                                                                                         Kaipio, J., Somersalo, E., 2006. Statistical and Computational Inverse Problems. Springer
    Electroencephalogr. Clin. Neurophysiology 90, 229–241.
                                                                                                              Science & Business Media.
Bertero, M., De Mol, C., Pike, E.R., 1988. Linear inverse problems with discrete data: II.
                                                                                                         Kaukoranta, E., H€am€al€ainen, M., Sarvas, J., Hari, R., 1986. Mixed and sensory nerve
    Stability and regularisation. Inverse Probl. 4, 573–594.
                                                                                                              stimulations activate different cytoarchitectonic areas in the human primary
Bezerianos, A., Laskaris, N., Fotopoulos, S., Papathanasopoulos, P., 1995. Data dependent
                                                                                                              somatosensory cortex SI. Exp. Brain Res. 63, 60–66.
    weighted averages for recording of evoked potential signals. Electroencephalogr.
                                                                                                         Khan, J.A., Van Aelst, S., Zamar, R.H., 2007. Robust linear model selection based on least
    Clin. Neurophysiology/Evoked Potentials Sect. 96, 468–471.
                                                                                                              angle regression. J. Am. Stat. Assoc. 102, 1289–1299.
Bigdely-Shamlo, N., Mullen, T., Kothe, C., Su, K.-M., Robbins, K.A., 2015. The PREP
                                                                                                         Komssi, S., Aronen, H.J., Huttunen, J., Kes€aniemi, M., Soinne, L., Nikouline, V.V.,
    pipeline: standardized preprocessing for large-scale EEG analysis. Front.
                                                                                                              Ollikainen, M., Roine, R.O., Karhu, J., Savolainen, S., Ilmoniemi, R.J., 2002. Ipsi- and
    Neuroinformatics 9, 16.
                                                                                                              contralateral EEG reactions to transcranial magnetic stimulation. Clin. Neurophysiol.
Bresnahan, S.M., Barry, R.J., 2002. Speciﬁcity of quantitative EEG analysis in adults with
                                                                                                              113, 175–184.
    attention deﬁcit hyperactivity disorder. Psychiatry Res. 112, 133–144.
                                                                                                         Komssi, S., Huttunen, J., Aronen, H.J., Ilmoniemi, R.J., 2004. EEG minimum-norm
Buzsaki, G., Draguhn, A., 2004. Neuronal oscillations in cortical networks. Science 304,
                                                                                                              estimation compared with MEG dipole ﬁtting in the localization of somatosensory
    1926–1929.
                                                                                                              sources at S1. Clin. Neurophysiol. 115, 534–542.
Campbell, N.A., 1980. Robust procedures in multivariate analysis I: robust covariance
                                                                                                         Korhonen, R.J., Hernandez-Pavon, J.C., Metsomaa, J., M€aki, H., Ilmoniemi, R.J.,
    estimation. Appl. Stat. 231–237.
                                                                                                              Sarvas, J., 2011. Removal of large muscle artifacts from transcranial magnetic
Casarotto, S., Canali, P., Rosanova, M., Pigorini, A., Fecchio, M., Mariotti, M., Lucca, A.,
                                                                                                              stimulation-evoked EEG by independent component analysis. Med. Biol. Eng.
    Colombo, C., Benedetti, F., Massimini, M., 2013. Assessing the effects of
                                                                                                              Comput. 49, 397–407.
    electroconvulsive therapy on cortical excitability by means of transcranial magnetic
                                                                                                         Ledoit, O., Wolf, M., 2004. A well-conditioned estimator for large-dimensional covariance
    stimulation and electroencephalography. Brain Topogr. 26, 326–337.
                                                                                                              matrices. J. Multivar. Analysis 88, 365–411.
Crouzeix, A., Yvert, B., Bertrand, O., Pernier, J., 1999. An evaluation of dipole
                                                                                                         Lin, F.-H., Belliveau, J.W., Dale, A.M., H€am€al€ainen, M.S., 2006. Distributed current
    reconstruction accuracy with spherical and realistic head models in MEG. Clin.
                                                                                                              estimates using cortical orientation constraints. Hum. Brain Mapp. 27, 1–13.
    Neurophysiol. 110, 2176–2188.
                                                                                                         Litvak, V., Komssi, S., Scherg, M., Hoechstetter, K., Classen, J., Zaaroor, M., Pratt, H.,
Davila, C.E., Mobin, M.S., 1992. Weighted averaging of evoked potentials. IEEE Trans.
                                                                                                              Kahkonen, S., 2007. Artifact correction and source analysis of early
    Biomed. Eng. 39, 338–345.
                                                                                                              electroencephalographic responses evoked by transcranial magnetic stimulation over
De Cheveign  e, A., Simon, J.Z., 2008. Sensor noise suppression. J. Neurosci. Methods 168,
                                                                                                              primary motor cortex. NeuroImage 37, 56–70.
    195–202.
                                                                                                         M€aki, H., Ilmoniemi, R.J., 2011. Projecting out muscle artifacts from TMS-evoked EEG.
Delorme, A., Makeig, S., 2004. EEGLAB: an open source toolbox for analysis of single-trial
                                                                                                              NeuroImage 54, 2706–2710.
    EEG dynamics including independent component analysis. J. Neurosci. Methods 134,
                                                                                                         Maronna, R.A., Martin, R.D., Yohai, V.J., 2006. Robust Statistics. John Wiley & Sons.
    9–21.
                                                                                                         Michel, C.M., Murray, M.M., Lantz, G., Gonzalez, S., Spinelli, L., de Peralta, R.G., 2004.
Delorme, A., Mullen, T., Kothe, C., Acar, Z.A., Bigdely-Shamlo, N., Vankov, A., Makeig, S.,
                                                                                                              EEG source imaging. Clin. Neurophysiol. 115, 2195–2222.

## 2011. EEGLAB, SIFT, NFT, BCILAB, and ERICA: new tools for advanced EEG

                                                                                                         Moiseev, A., Gaspar, J.M., Schneider, J.A., Herdman, A.T., 2011. Application of multi-
    processing. Comput. Intell. Neurosci. 2011, 10.
                                                                                                              source minimum variance beamformers for reconstruction of correlated neural
Dominguez, L.G., Radhu, N., Farzan, F., Daskalakis, Z.J., 2014. Characterizing long
                                                                                                              activity. NeuroImage 58, 481–496.
    interval cortical inhibition over the time-frequency domain. PloS One 9, e92354.
                                                                                                         Monto, S., Palva, S., Voipio, J., Palva, J.M., 2008. Very slow EEG ﬂuctuations predict the
Engemann, D.A., Gramfort, A., 2015. Automated model selection in covariance estimation
                                                                                                              dynamics of stimulus detection and oscillation amplitudes in humans. J. Neurosci. 28,
    and spatial whitening of MEG and EEG signals. NeuroImage 108, 328–342.
                                                                                                              8268–8272.
Ferree, T.C., Luu, P., Russell, G.S., Tucker, D.M., 2001. Scalp electrode impedance,
                                                                                                         Moratti, S., Keil, A., 2005. Cortical activation during Pavlovian fear conditioning depends
    infection risk, and EEG data quality. Clin. Neurophysiol. 112, 536–544.
                                                                                                              on heart rate response patterns: an MEG study. Cognitive Brain Res. 25, 459–471.
Ferreri, F., Pasqualetti, P., M€a€
                                 att€a, S., Ponzo, D., Ferrarelli, F., Tononi, G., Mervaala, E.,
                                                                                                         Mosher, J.C., Hamalainen, M.S., Pantazis, D., Hui, H.B., Burgess, R.C., Leahy, R.M., 2009.
    Miniussi, C., Rossini, P.M., 2011. Human brain connectivity during single and paired
                                                                                                              Generalized sidelobe canceller for magnetoencephalography arrays. In: Biomedical
    pulse transcranial magnetic stimulation. NeuroImage 54, 90–102.
                                                                                                              Imaging: from Nano to Macro, 2009. ISBI’09. IEEE, pp. 149–152. IEEE International
Fischl, B., 2012. FreeSurfer. NeuroImage 62, 774–781.
                                                                                                              Symposium on.
Foster, M., 1961. An application of the Wiener-Kolmogorov smoothing theory to matrix
                                                                                                         Mutanen, T.P., Kukkonen, M., Nieminen, J.O., Stenroos, M., Sarvas, J., Ilmoniemi, R.J.,
    inversion. J. Soc. Industrial Appl. Math. 9, 387–392.

## 2016. Recovering TMS-evoked EEG responses masked by muscle artifacts.

Goncharova, I.I., McFarland, D.J., Vaughan, T.M., Wolpaw, J.R., 2003. EMG
                                                                                                              NeuroImage 139, 157–166.
    contamination of EEG: spectral and topographical characteristics. Clin. Neurophysiol.
                                                                                                         Nguyen, T.-D., Welsch, R.E., 2010. Outlier detection and robust covariance estimation
    114, 1580–1593.
                                                                                                              using mathematical programming. Adv. Data Analysis Classif. 4, 301–334.
Gramfort, A., Luessi, M., Larson, E., Engemann, D.A., Strohmeier, D., Brodbeck, C.,
                                                                                                         Nieminen, J.O., Gosseries, O., Massimini, M., Saad, E., Sheldon, A.D., Boly, M., Siclari, F.,
    Parkkonen, L., H€  am€al€ainen, M.S., 2014. MNE software for processing MEG and EEG
                                                                                                              Postle, B.R., Tononi, G., 2016. Consciousness and cortical responsiveness: a within-
    data. NeuroImage 86, 446–460.
                                                                                                              state study during non-rapid eye movement sleep. Sci. Rep. 6, 30932.
H€am€al€
       ainen, M., Hari, R., Ilmoniemi, R.J., Knuutila, J., Lounasmaa, O.V., 1993.
                                                                                                         Niso, G., Rogers, C., Moreau, J.T., Chen, L.-Y., Madjar, C., Das, S., Bock, E., Tadel, F.,
    Magnetoencephalography—theory, instrumentation, and applications to noninvasive
                                                                                                              Evans, A.C., Jolicoeur, P., et al., 2016. OMEGA: the open MEG archive. NeuroImage
    studies of the working human brain. Rev. Mod. Phys. 65, 413.
                                                                                                              124, 1182–1187.
Hauk, O., 2004. Keep it simple: a case for using classical minimum norm estimation in the
                                                                                                         Nolan, H., Whelan, R., Reilly, R., 2010. FASTER: fully automated statistical thresholding
    analysis of EEG and MEG data. NeuroImage 21, 1612–1621.
                                                                                                              for EEG artifact rejection. J. Neurosci. Methods 192, 152–162.
Hauk, O., Pulvermüller, F., 2004. Neurophysiological distinction of action words in the
                                                                                                         Numminen, J., Ahlfors, S., Ilmoniemi, R., Montonen, J., Nenonen, J., 1995.
    fronto-central cortex. Hum. Brain Mapp. 21, 191–201.
                                                                                                              Transformation of multichannel magnetocardiographic signals to standard grid form.
Hayes, M.H., 2009. Statistical Digital Signal Processing and Modeling. John Wiley & Sons.
                                                                                                              IEEE Trans. Biomed. Eng. 42, 72–78.
Herrmann, C.S., Demiralp, T., 2005. Human EEG gamma oscillations in neuropsychiatric
                                                                                                         Onton, J., Westerﬁeld, M., Townsend, J., Makeig, S., 2006. Imaging human EEG dynamics
    disorders. Clin. Neurophysiol. 116, 2719–2733.
                                                                                                              using independent component analysis. Neurosci. Biobehav. Rev. 30, 808–822.
Hong, L.E., Summerfelt, A., McMahon, R., Adami, H., Francis, G., Elliott, A.,
                                                                                                         Parra, L.C., Spence, C.D., Gerson, A.D., Sajda, P., 2005. Recipes for the linear analysis of
    Buchanan, R.W., Thaker, G.K., 2004. Evoked gamma band synchronization and the
                                                                                                              EEG. NeuroImage 28, 326–341.
    liability for schizophrenia. Schizophrenia Res. 70, 293–302.
                                                                                                         Perrin, F., Pernier, J., Bertrand, O., Echallier, J.F., 1989. Spherical splines for scalp
Huber, P.J., 2011. Robust statistics. In: International Encyclopedia of Statistical Science.
                                                                                                              potential and current density mapping. Electroencephalogr. Clin. Neurophysiology
    Springer, pp. 1248–1251.
                                                                                                              72, 184–187.
Ikeda, S., Toyama, K., 2000. Independent component analysis for noisy data—MEG data
                                                                                                         Picton, T.W., Bentin, S., Berg, P., Donchin, E., Hillyard, S.A., Johnson, R., Miller, G.A.,
    analysis. Neural Netw. 13, 1063–1074.
                                                                                                              Ritter, W., Ruchkin, D.S., Rugg, M.D., Taylor, M.J., 2000. Guidelines for using human
Ilmoniemi, R.J., Hernandez-Pavon, J.C., M€akel€a, N.N., Metsomaa, J., Mutanen, T.P.,
                                                                                                              event-related potentials to study cognition: recording standards and publication
    Stenroos, M., Sarvas, J., 2015. Dealing with artifacts in TMS-evoked EEG. In:
                                                                                                              criteria. Psychophysiology 37, 127–152.
    Engineering in Medicine and Biology Society (EMBC), 2015 37th Annual
    International Conference of the IEEE. IEEE, pp. 230–233.

                                                                                                   150

---

T.P. Mutanen et al.                                                                                                                                         NeuroImage 166 (2018) 135–151

Portin, K., Vanni, S., Virsu, V., Hari, R., 1999. Stronger occipital cortical activation to              spanning trees in Multiple Sclerosis: an MEG source-space study. NeuroImage 88,
     lower than upper visual ﬁeld stimuli Neuromagnetic recordings. Exp. Brain Res. 124,                 308–318.
     287–294.                                                                                       Uusitalo, M.A., Ilmoniemi, R.J., 1997. Signal-space projection method for separating MEG
Rousseeuw, P.J., 1984. Least median of squares regression. J. Am. Stat. Assoc. 79,                       or EEG into components. Med. Biol. Eng. Comput. 35, 135–140.
     871–880.                                                                                       Uutela, K., Taulu, S., H€am€al€ainen, M., 2001. Detecting and correcting for head
Shattuck, D.W., Leahy, R.M., 2002. BrainSuite: an automated cortical surface                             movements in neuromagnetic measurements. NeuroImage 14, 1424–1431.
     identiﬁcation tool. Med. Image Anal. 6, 129–142.                                               Van der Meer, M.L., Tewarie, P., Schoonheim, M.M., Douw, L., Barkhof, F., Polman, C.H.,
Stenroos, M., Sarvas, J., 2012. Bioelectromagnetic forward problem: isolated source                      Stam, C.J., Hillebrand, A., 2013. Cognition in MS correlates with resting-state
     approach revis(it)ed. Phys. Med. Biol. 57, 3517–3535.                                               oscillatory brain activity: an explorative MEG source-space study. NeuroImage Clin.
Styliadis, C., Ioannides, A.A., Bamidis, P.D., Papadelis, C., 2014. Amygdala responses to                2, 727–734.
     valence and its interaction by arousal revealed by MEG. Int. J. Psychophysiol. 93,             Vigario, R.N., 1997. Extraction of ocular artefacts from EEG using independent
     121–133.                                                                                            component analysis. Electroencephalogr. Clin. Neurophysiology 103, 395–404.
Taulu, S., Kajola, M., 2005. Presentation of electromagnetic multichannel data: the signal          Vrba, J., Robinson, S.E., 2001. Signal processing in magnetoencephalography. Methods
     space separation method. J. Appl. Phys. 97, 124905.                                                 25, 249–271.
Taulu, S., Kajola, M., Simola, J., 2004. Suppression of interference and artifacts by the           Whitham, E.M., Pope, K.J., Fitzgibbon, S.P., Lewis, T., Clark, C.R., Loveless, S.,
     signal space separation method. Brain Topogr. 16, 269–275.                                          Broberg, M., Wallace, A., DeLosAngeles, D., Lillie, P., Hardy, A., Fronsko, R.,
Tewarie, P., Hillebrand, A., Schoonheim, M., Van Dijk, B.W., Geurts, J.J.G., Barkhof, F.,                Pulbrook, A., Willoughby, J.O., 2007. Scalp electrical recording during paralysis:
     Polman, C.H., Stam, C.J., 2014. Functional brain network analysis using minimum                     quantitative evidence that EEG frequencies above 20 Hz are contaminated by EMG.
                                                                                                         Clin. Neurophysiol. 118, 1877–1888.

                                                                                              151

---