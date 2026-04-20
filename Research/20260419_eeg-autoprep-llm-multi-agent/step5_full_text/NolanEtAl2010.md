---
citation_key: "NolanEtAl2010"
title: "FASTER: Fully Automated Statistical Thresholding for EEG Artifact Rejection"
authors: "H. Nolan; R. Whelan; R. Reilly"
year: 2010
doi: "10.1016/j.jneumeth.2010.07.015"
arxiv_id: ""
journal: "Journal of Neuroscience Methods"
source: "publisher PDF [user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 5.0
cluster: "eeg_preprocessing_expert"
pdf_file: "full_pdf/Nolan2010.pdf"
---

# FASTER: Fully Automated Statistical Thresholding for EEG Artifact Rejection

**Authors**: H. Nolan, R. Whelan, R. Reilly
**Year**: 2010
**Journal/Venue**: Journal of Neuroscience Methods
**DOI**: [10.1016/j.jneumeth.2010.07.015](https://doi.org/10.1016/j.jneumeth.2010.07.015)

> **Screening**: Tier 1 · composite 5.0 · cluster `eeg_preprocessing_expert` · FASTER — seminal fully-automated EEG artifact pipeline.

---

## Full Text (extracted from PDF)

Journal of Neuroscience Methods 192 (2010) 152–162

                                                                     Contents lists available at ScienceDirect

                                                      Journal of Neuroscience Methods
                                                journal homepage: www.elsevier.com/locate/jneumeth

FASTER: Fully Automated Statistical Thresholding for EEG artifact Rejection夽
H. Nolan 1 , R. Whelan ∗,1 , R.B. Reilly
Trinity Center for Bioengineering, Trinity College Dublin, Ireland

a r t i c l e          i n f o                             a b s t r a c t

Article history:                                           Electroencephalogram (EEG) data are typically contaminated with artifacts (e.g., by eye movements). The
Received 4 May 2010                                        effect of artifacts can be attenuated by deleting data with amplitudes over a certain value, for example.
Received in revised form 9 July 2010                       Independent component analysis (ICA) separates EEG data into neural activity and artifact; once iden-
Accepted 10 July 2010
                                                           tiﬁed, artifactual components can be deleted from the data. Often, artifact rejection algorithms require
                                                           supervision (e.g., training using canonical artifacts). Many artifact rejection methods are time consuming
Keywords:
                                                           when applied to high-density EEG data. We describe FASTER (Fully Automated Statistical Thresholding
Electroencephalography
                                                           for EEG artifact Rejection). Parameters were estimated for various aspects of data (e.g., channel variance)
Evoked potentials, visual
Artifact detection
                                                           in both the EEG time series and in the independent components of the EEG: outliers were detected and
Electro-oculogram                                          removed. FASTER was tested on both simulated EEG (n = 47) and real EEG (n = 47) data on 128-, 64-, and
Electromyogram                                             32-scalp electrode arrays. FASTER was compared to supervised artifact detection by experts and to a vari-
Independent component analysis                             ant of the Statistical Control for Dense Arrays of Sensors (SCADS) method. FASTER had >90% sensitivity
Digital signal processing                                  and speciﬁcity for detection of contaminated channels, eye movement and EMG artifacts, linear trends
                                                           and white noise. FASTER generally had >60% sensitivity and speciﬁcity for detection of contaminated
                                                           epochs, vs. 0.15% for SCADS. FASTER also aggregates the ERP across subject datasets, and detects outlier
                                                           datasets. The variance in the ERP baseline, a measure of noise, was signiﬁcantly lower for FASTER than
                                                           either the supervised or SCADS methods. ERP amplitude did not differ signiﬁcantly between FASTER and
                                                           the supervised approach.
                                                                                                                               © 2010 Elsevier B.V. All rights reserved.


## 1. Introduction                                                                               One simple and computationally inexpensive approach to eye

                                                                                           and muscle movement artifact detection and rejection involves
   The event-related potential (ERP) is computed by aggregating                            deleting portions of the data with artifacts (e.g., EOG data with
across time-locked electroencephalograms (EEG) epochs. Artifacts                           amplitudes ±75 ␮V). However, this can potentially lead to a large
– such as eye and muscle movements (measured by electro-                                   loss of data, consequently reducing the quality of the ERP. Elec-
oculograms (EOG) and electromyograms (EMG), respectively), and                             trodes with consistently poor signal quality are typically removed
electrode displacement – can be orders of magnitude greater than                           and then recreated using interpolation from the remaining elec-
the ERP, thereby greatly distorting the signal. For example, EEG sig-                      trodes, which effectively reduces the spatial resolution of the EEG.
nals are in the order of tens of ␮V whereas EOG and EMG signals                            Therefore, several methods of removing eye and muscle movement
are in the order of hundreds of ␮V. In addition to eye and muscle                          artifacts while retaining EEG data have been proposed (Croft and
movement artifacts, poor scalp contact for a particular electrode                          Barry, 2000; Moretti et al., 2003; Schlögl et al., 2007).
will produce consistently bad data for the duration of the record-                            There are extant methods for detection of artifacts in high-
ing. Other artifacts include spurious electrical activity picked up by                     density EEG data, many of which are applicable only to speciﬁc
the EEG ampliﬁer, and current drift.                                                       artifact types (e.g., eye movement artifacts). Some methods for
                                                                                           artifact detection have a broader scope, however. For exam-
                                                                                           ple, the Statistical Control of Artifacts in Dense Arrays Studies
                                                                                           (SCADS) method, fully described in Junghöfer et al. (2000), used
 夽 This study was partly funded by an Enterprise Ireland grant to R.B. Reilly
                                                                                           thresholding methods to detect artifacts. In this approach, several
(eBiomed: eHealthCare based on Biomedical Signal Processing and ICT for Integrated
Diagnosis and Treatment of Disease), an Irish Research Council for Science Engineer-
                                                                                           editing matrices, containing parameters such as standard devia-
ing and Technology Postgraduate scholarship to H. Nolan, and by Science Foundation         tion (SD), maximum gradient, and maximum amplitude value, are
Ireland (09/RFP/NE2382).                                                                   constructed for each channel within each epoch. Thresholds are
  ∗ Corresponding author at: Trinity Center for Bioengineering, Trinity College
                                                                                           calculated for each parameter across whole epochs, whole chan-
Dublin, Rm 22, Printing Hall Trinity College Dublin, Dublin, Ireland.
                                                                                           nels, and single channels in single epochs using a non-parametric
Tel.: +353 1 8964214; fax: +353 1 6795554.
     E-mail addresses: Robert.whelan@tcd.ie, whelanrob@gmail.com (R. Whelan).              formula to measure the spread of the distribution. Whole chan-
  1
     These two authors contributed equally to this manuscript.                             nels, whole epochs, or single channels within single epochs whose

0165-0270/$ – see front matter © 2010 Elsevier B.V. All rights reserved.
doi:10.1016/j.jneumeth.2010.07.015

---

                                                   H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162                                              153

Fig. 1. A section of a dataset with simulated artifacts added (top) and after removal with FASTER (bottom). Two EOG artifacts and one EMG portion added to the data are
highlighted. These have been removed in the bottom panel. A number of noise-contaminated channels are also present in the top panel, which have been corrected in the
lower panel. This represents a 100% sensitivity (i.e. all artifacts removed) and 100% sensitivity (i.e. no uncontaminated channels or epochs removed) in the three epochs
shown.

parameters exceeded the thresholds are removed (epochs) or inter-                       quently full unsupervised automation is not possible with these
polated (channels).                                                                     methods.
     Another approach to artifact detection involves the use of                             In short, methods have been developed for removing various
independent component analysis (ICA), which is widely available                         types of artifacts from EEG. However, as many are application
through the EEGLAB software suite (Delorme and Makeig, 2004).                           dependant, or focused on a single type of artifact, it can be difﬁcult
ICA is a computational method that separates time series data into                      to choose which approach(es) to take. Furthermore, all approaches
statistically independent component (IC) waveforms. ICA outputs                         involve at least some degree of supervision for classiﬁcation of arti-
a matrix that transforms EEG data to IC data, and its inverse matrix                    facts. Given the trend towards ever-denser EEG arrays, such artifact
to transform IC data back to EEG data. These matrices give informa-                     rejection methods are time consuming. We describe here a method
tion about an IC’s spatial properties, and the data gives information                   called Fully Automated Statistical Thresholding for EEG artifact
about the IC’s temporal activity. Data recorded from scalp elec-                        Rejection (FASTER) in which raw data are imported, bad channels
trodes can be considered summations of EEG data and artifact,                           removed, epochs extracted, artifacts detected and removed using
which are independent of each other: ICA is therefore potentially                       ICA, subjects’ data aggregated, and data sets from subjects with
a useful methodology to separate artifact from EEG signal (Jung et                      unacceptably artifact-contaminated detected data are removed.
al., 2000; Vorobyov and Cichocki, 2002). There is, however, a need                      This fully automated, unsupervised approach – with raw EEG data
to classify the resulting components as either artifactual or neural                    as the input and epoched, artifact-attenuated data as the output –
(Bian et al., 2006). If detected, artifactual ICs can then be subtracted                would therefore be of use to the many researchers who collect EEG
from the recorded data and the remaining data can be remixed.                           data.
Several methods for detecting and rejecting artifacts based on ICA                          With any new method of processing EEG data, and in partic-
have been described previously in the literature. Some of these                         ular for a fully automated, unsupervised method, it is essential to
approaches can be limited by the requirement for the detection pro-                     quantify the improvement of signal-to-noise and the rate of artifact
cess to be trained from predeﬁned artifacts (i.e. supervised), which                    detection against other established methods. In addition, meth-
are not always available, or may not be generalizable (Delorme et                       ods suitable for dense EEG arrays may not be applicable to lower
al., 2007; Jung et al., 1998; Schlögl et al., 2007; Yandong et al., 2006).              density arrays, and this applicability needs to be tested also. For
For example, eye movement artifacts vary in shape, amplitude                            example, the ability to detect outliers is improved with increasing
and length between subjects. The training procedure is generally                        sample size and the number of independent components that can
carried out manually from visually identiﬁed artifacts, and conse-                      be estimated robustly is a function of the number of data points.

---

154                                         H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162

Therefore, we tested FASTER in a number of scenarios. We com-                   a feedback loop, which drives the average potential of the sub-
pared the FASTER and SCADS methods on 128-, 64-, and 32-scalp                   ject (the Common Mode voltage) as close as possible to the
electrode arrays simulated EEG data with simulated artifacts. The               analogue-to-digital reference voltage in the AD-box (the analogue-
advantage of testing an artifact rejection method on simulated data             to-digital reference can be considered the virtual ground of
is that the sensitivity and speciﬁcity of the detection algorithms can          the ampliﬁer). For a detailed description of the referencing and
be quantiﬁed. While simulated data are useful, however, they often              grounding conventions used by the BiosemiTM active electrode sys-
contain artifacts with known properties (e.g., EOG amplitude of at              tem, the interested reader is referred to the following website:
least 80 ␮V). In contrast, real EEG data contain a variety of arti-             http://www.biosemi.com/faq/cms&drl.htm.
facts whose properties are unknown. Therefore, we compared real
128-channel EEG data from 47 subjects analyzed using the FASTER                 3. Methods for artifact detection and removal
method, artifacts detected visually by trained individuals, and with
SCADS. FASTER was also compared with SCADS on 64- and 32-scalp                  3.1. Method overview
electrode array subsets of the real data to test the effect of using
fewer data points.                                                                 We describe here the general approach to artifact detection
                                                                                and removal, in order to give the reader an overview of the pro-
                                                                                cedure. The details of each particular method are described in

## 2. Methods for EEG data collection/simulation

                                                                                subsequent sections. The real datasets were converted to EEGLAB
                                                                                format and then referenced to Fz – this was chosen as it was

## 2.1. Simulated data

                                                                                common to the 128-, 64- and 32-channel datasets. The EEG data
                                                                                were ﬁltered ofﬂine using equiripple ﬁlters between 1 Hz and 95 Hz
   Forty-seven sets of simulated data were created. These
                                                                                with a notch ﬁlter at 50 Hz (bandwidth 6 Hz) to remove mains
consisted of 200 epochs of data simulated from P3 dipoles
                                                                                interference. Channels were analyzed for artifacts (using either
using the BESA Dipole Simulator program (which is found
                                                                                FASTER, SCADS, or supervised rejection), and any contaminated
at http://www.besa.de/updates/tools/), which then had artifacts
                                                                                channels were interpolated. Data were then epoched from −500 ms
added at random. The procedure for creating artifacts was derived
                                                                                to 1500 ms, and baseline corrected from −200 ms to 0 ms. Epochs
from Delorme et al. (2007). In order to create contaminated chan-
                                                                                were analyzed for artifacts (using either FASTER, SCADS, or super-
nels, white noise was added to a random number of channels (range
                                                                                vised rejection), and any contaminated epochs were removed from
0–5). The white noise was of RMS amplitude randomly selected
                                                                                the dataset. The data were referenced to the average of all scalp
to be 1–10 times that of the channel itself. A random number of
                                                                                electrodes.
the 200 epochs (range 0–15) had a high-amplitude (30–150 ␮V)
                                                                                   For FASTER and supervised processing, ICA was then performed
low frequency (1–3 Hz) wave added to all channels to simulate an
                                                                                on the dataset, and the resulting ICs were analyzed for artifacts.
electrode-shift artifact. The position of all artifacts was recorded
                                                                                Contaminated ICs were subtracted from the dataset. After this,
and the data were then processed. The pre-artifact data and post-
                                                                                for FASTER and SCADS processing, each channel per epoch was
processing data were compared for the duration of each artifact to
                                                                                analyzed for artifacts, and if found to be contaminated, was inter-
assess the degree of artifact removal. Fig. 1 displays an example of
                                                                                polated. Finally, for all methods, the ERP of each dataset was taken,
data pre- and post-artifact removal.
                                                                                baseline corrected from −200 ms to 0 ms (as absolute values of the
                                                                                EEG may have changed following IC removal), and concatenated to

## 2.2. Real data                                                                  make a grand average dataset. For FASTER and supervised methods,

                                                                                each subject’s ERP was analyzed for artifacts, and if found to be of
    Forty-seven datasets from healthy controls from a visual odd-               poor quality, removed from the average.
ball paradigm were analyzed (mean age = 37.6 years, 28 males). ERP
data were recorded in a soundproofed room using the ActiveTwo                   3.2. FASTER
BiosemiTM electrode system from 134 electrodes (128-scalp elec-
trodes) organized according the 10-5 system (Oostenveld and                        Data artifacts were detected and corrected in ﬁve aspects of the
Praamstra, 2001) digitized at 512 Hz. The vertical and horizontal               EEG data: channels, epochs, ICs, single-channel single-epochs, and
electro-oculograms were recorded bilaterally from approximately                 aggregated data (i.e. across subjects). Fig. 2 displays a ﬂowchart

## 3 cm below the eye and from the outer canthi, respectively. An                  showing each step of the FASTER method. For each aspect, statistical

additional two electrodes were placed on the mastoids bilaterally.              parameters of the data were calculated. The metric that deﬁned
    Subjects observed blue circles, separated by an inter-stimulus              contaminated data was a Z-score of ±3 for that parameter (this is a
interval of 2 s, presented for 205 trials in a pseudorandom order.              deﬁnition of an outlier). For example, a channel whose variance had
Frequent non-target (80%) and infrequent target (20%) circles were              a Z-score of 3 would be deemed to be contaminated. Various other

## 2 cm or 4 cm in diameter, respectively. Subjects were instructed                methods for thresholding were considered (and rejected), and are

to press a button as quickly as possible following a target stimu-              discussed in the supplemental methods section.
lus. This type of oddball task typically evokes a positive deﬂection               For the mathematical descriptions of the properties, the follow-
in the ERP with a latency of approximately 300 ms following the                 ing conventions apply:
target stimulus. This is called the P3/P300 component. These data
were acquired with the understanding and written consent of each                n = 1, 2, . . ., N indicates a speciﬁc channel (N is the number of
subject, the approval of St. Vincent’s University Hospital Ethics                             channels in the dataset)
Committee, and in compliance with national legislation and the                  e = 1, 2, . . ., E indicates a speciﬁc epoch (E is the number of epochs
Code of Ethical Principles for Medical Research Involving Human                               in the dataset)
Subjects of the World Medical Association (Declaration of Helsinki).            c = 1, 2, . . ., C indicates a speciﬁc IC (C is the number of components
    All data were recorded from a BiosemiTM ActiveTwo 128-                                    in the dataset)
channel EEG system at 512 Hz. The BiosemiTM system replaces                     xn            indicates the data in channel n
the ground electrodes used in conventional systems with two                     xne           indicates the data in channel n within epoch e
separate electrodes: Common Mode Sense active electrode and                     xct           indicates the temporal data in component c
Driven Right Leg passive electrode. These two electrodes form                   xcs           indicates the spatial data in component c

---

H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162   155

  Fig. 2. A ﬂowchart detailing each step of the FASTER method.

---

156                                        H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162

                                                                                                                        
s2 x      indicates the variance of data                                         Parameter 5: xne − xn  , the deviation from the channel aver-
                                                                                                             N
x       indicates taking the mean of data                                      age in epoch e
xN      indicates taking the mean of data across channels                        3.2.2.3. Subject movement also produces EMG interference. A
xE      indicates taking the mean of data across epochs                        high variance will reﬂect such activity, and so the third parameter
EOG1,2,3,4 the EOG electrodes                                                    calculated was thevariance.
F(x)      power spectrum (calculated using MATLAB’s pwelch func-                 Parameter 6: Sx2ne , the variance in epoch e
                                                                                                               N
          tion)

## 3.2.3. IC artifacts


## 3.2.1. Channel artifacts                                                          The Infomax (Bell and Sejnowski, 1995) algorithm was employed

    An electrode or subset of electrodes in an EEG dataset may move            to perform the ICA decomposition. The number of data points
during an EEG session, resulting in bad contact with the scalp and             needed to ﬁnd C stable components from ICA is typically kC2
therefore a poor quality signal. More rarely, electrodes may also              for each data channel, where k is a multiplier. The k value was
have mechanical faults, for example frayed wiring, which can par-              set to 25, as recommended in (Onton et al., 2006). For exam-
tially or wholly degrade the signal received. Such electrodes can              ple, our real data were of length 512 × 205 = 104960 points, given
produce erratic signals. To classify channels as artifactual, three            128-scalp channels, 4 EOG channels and 2 mastoid channels, the
parameters of each channel were calculated:                                    maximum possible number of ICs would be 134. However, this

## 3.2.1.1. The ﬁrst parameter was the mean of the channel’s cor-             would not have met the k = 25 criterion, which would necessi-

relation coefﬁcients with other channels. Most channels, especially            tate 25 × (134)2 = 448900 data points. Therefore, the value of C was
in a high-density system, should correlate highly with neighboring             reduced to Cpca by performing Principal Component Analysis (PCA)
channels. Therefore, a channel with contaminated data will likely              on the EEG data and keeping only the ﬁrst Cpca principal compo-
have a low correlation with other channels.                                    nents (Shlens, 2005). Cpca was calculated as:
              N                                                                                
                         rxn ,xm                                                                       L
Parameter 1:       m=1
                     N
                           , the mean correlation coefﬁcient of chan-          Cpca = ﬂoor                         ,
                                                                                                       k
nel n, where rxn ,xm is the Pearson correlation coefﬁcient between
channels n and m

## 3.2.1.2. Alternatively, a contaminated channel may correlate                 where L is the length of the EEG dataset (in samples), and ﬂoor

quite well with other channels, but have a higher variance (due to             indicates rounding down to the nearest integer.
additive noise) and therefore the second parameter is the variance                This reduces the rank of the data and so a smaller number of ICs
of the channel.                                                                are computed. Interpolation of channels also reduces the rank of
Parameter 2: Sx2n , the variance of channel n                                  the data, and so Cpca was corrected to account for this:

## 3.2.1.3. The third parameter was the Hurst exponent. The Hurst                                                                             

exponent is a measure of long-range dependence within a signal.                                                        L
                                                                               Cpca = min       ﬂoor                       , N − Ninterpolated       ,
Human phenomena such as EEG have values of H ≈ 0.7, and signals                                                        k
that deviate from this number are more likely to be artifacts (for
more details see Appendix A).                                                  where N was the original number of channels and Ninterpolated was
Parameter 3: Hxn , the Hurst exponent of channel n                             the number of channels interpolated in the channel interpolation
  The above parameters were corrected for reference offset using               step.
the method described in (Junghöfer et al., 2000). Channels iden-                  ICA often produces ICs which consist entirely of artifactual data.
tiﬁed as contaminated were removed and data at this electrode                  These can then be subtracted from the dataset, leaving EEG data
were reconstructed by interpolating from neighboring electrodes                without the artifact. To classify ICs, ﬁve parameters were computed.
using the EEGLAB 7 spherical spline interpolation function.                       3.2.3.1. To identify artifacts caused by eye blinks (vertical EOG,
                                                                               VEOG) or saccades (horizontal EOG, HEOG), the correlation coefﬁ-

## 3.2.2. Epoch artifacts                                                         cients of each IC time series with the four recorded EOG (two VEOG

   An epoch in an EEG dataset may at times be contaminated                     and two HEOG) data channels was calculated, and the maximum
with all-channel noise, typically caused by subject movement, and              absolute value was taken as the ﬁrst parameter. The absolute was
subsequent physical movement of the electrodes. To detect such                 taken to account for possible differences in polarity between the
epochs, 3 parameters were computed for each channel within the                 EOG channel data and the IC time series.
                                                                                                                                  
epoch.
                                                                                 Parameter 7: max(rxct ,xEOG
                                                                                                                                  

## 3.2.2.1. The movement of electrodes on the scalp results in                                                             1,2,3,4

                                                                                                                                   ), the maximum of the absolute
a change in impedance between the scalp and the electrodes,                      correlation coefﬁcient between component c time-course and EOG
which consequently affects the electrode voltage offsets. This off-              channels
set change contaminates epochs, and can be identiﬁed by its high                   3.2.3.2. Another common type of artifact singled out by ICA is
amplitude. To detect this contamination, the ﬁrst parameter com-                 a short, high-amplitude, single-electrode offset, often termed a
puted was the amplitude range of the epoch.                                      “pop-off”. An IC consisting of a pop-off has spatial data which
                                                                                 shows activity in a single-channel and none otherwise. This is
                                                                               reﬂected in a high kurtosis value in the spatial data, as kurtosis
Parameter 4: max(xne ) − min(xne ) , the amplitude range in
                                        N                                        measures the peakedness of data. The second parameter computed
epoch e
                                                                                 was the kurtosis of the spatial data.

## 3.2.2.2. Shifting electrodes may also produce less extreme move-                                     4

ments that may not have sufﬁcient amplitude range to exceed the                    Parameter 8:           − 3, where i gives the ith central moment of
                                                                                                       2
                                                                                                           2
threshold of a Z-score equal to 3, but still contaminate an epoch.               the spatial data, is the equation for kurtosis of the spatial informa-
This type of artifact may be reﬂected in a high deviation of that                tion in component c
epoch’s average value from the average values across all chan-                      3.2.3.3. There is typically white noise in the acquired data due
nels. The second parameter computed was the deviation from each                  to hardware properties. White noise has a close-to-ﬂat frequency
channel’s average value.                                                         power spectrum, as opposed to EEG components which have a 1/f

---

                                                   H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162                                   157

power spectrum distribution. Residual white noise may remain                                3.2.5.4. Property 19: max(xEOG1,2,3,4e ), the maximum value in the
after ﬁltering, albeit with a very low contribution. Independent                        EOG channels in epoch e.
components consisting of white noise were identiﬁed by calculat-                            Thresholds were calculated for each parameter, and any epoch
ing the slope of the spectrum over the low-pass ﬁlter band as the                       (i.e. subject) that surpassed that threshold was considered contam-
third parameter.                                                                       inated and removed from the grand average ﬁle.
                  dF(xct )   
Parameter 9:        df        fLP1 < f < fLP2 , the mean slope of the

## 3.3. SCADS

power spectrum of the component c time-course, between the
band edges of the low-pass ﬁlter band                                                       The SCADS method was implemented following the description

## 3.2.3.4. The fourth parameter estimated was the Hurst exponent.                       in (Junghöfer et al., 2000): data were converted to a single refer-

Parameter 10: Hxct , the Hurst exponent of component c time-                            ence (Fz, as this was the reference chosen for data using the FASTER
course                                                                                  method). Editing matrices were composed, consisting of the maxi-

## 3.2.3.5. The ﬁfth parameter was the median gradient value,                            mum, standard deviation, and maximum gradient of each channel

which is above threshold if the IC contains considerable high-                          in each epoch. Limits were computed using the non-parametric
frequency content, was also calculated for each IC time series.                         formula to detect contaminated channels and channels in epochs.
                             d(xct )
Parameter 11: median           dt
                                       , the median slope of the component              Contaminated channels were interpolated using spherical splines.
c time-course                                                                           Data were converted to average reference. Editing matrices were
                                                                                        recomposed. At this stage, Junghöfer recommends visual identiﬁ-
                                                                                        cation of remaining artifacts in channels within epochs. To make

## 3.2.4. Single-channel, single-epoch artifacts

                                                                                        this a fully automated process and thus a valid comparison with
    Following the previous three steps, a high percentage of artifacts
                                                                                        the FASTER method, this visual identiﬁcation was substituted with
will have been removed. Some small transient artifacts may remain
                                                                                        the 3 Z-score threshold used by the FASTER method. Epochs with 10
on single channels, within single epochs – for example, short bursts
                                                                                        or more contaminated channels were deemed bad, as suggested by
of white noise due to transient electrical faults, or electrodes that
                                                                                        Junghöfer. They were removed from the dataset. Remaining con-
lost contact during a recording and were not sufﬁciently noisy to be
                                                                                        taminated channels in epochs were interpolated using spherical
detected as bad channels. Such artifacts were corrected by interpo-
                                                                                        splines.
lating single channels within single epochs, using spherical splines.
To detect the artifacts, four parameters were computed for each

## 3.4. Supervised, expert artifact identiﬁcation

channel within each epoch.

## 3.2.4.1. The ﬁrst parameter was the variance, to detect single

                                                                                            Contaminated epochs, contaminated channels and artifactual
channels in single epochs with additive noise.
                                                                                        ICs were identiﬁed by seven trained individuals, all of whom
                                                                                        had extensive EEG processing experience and who were currently
Parameter 12: Sx2ne , the variance of channel n in epoch e                              engaged in high-density EEG research. The raw data were ﬁltered

## 3.2.4.2. The second was the median gradient, to detect other                          and epoched, and the participants were then instructed to list the

high-frequency activity.                                                                epochs and channels they believed were artifact-contaminated.
                             d(xne )
Parameter 13: median           dt
                                       , the median slope of the channel n              This was done by visual identiﬁcation, using EEGLAB software,
in epoch e                                                                              which allows users to scroll through EEG data. They were also

## 3.2.4.3. The third was the amplitude range of the channel, to                         instructed to list any datasets they believed to be contaminated

detect pop-offs.                                                                        to the extent that artifact removal would not improve the quality
Parameter 14: max(xne ) − min(xne ), the amplitude range of chan-                       of the data. Such datasets were not used to calculate the average. In
nel n in epoch e                                                                        the remaining datasets, the listed artifacts were removed, and ICA

## 3.2.4.4. Fourth, in order to detect electrical drift, the deviation                   was performed on the data. Participants were then instructed to

of the mean amplitude in the epoch for each channel from the                            list any ICs which they believe were artifact-contaminated, which
whole-channelmean                                                                      were subtracted from the data. Each participant analyzed between
                     amplitude was calculated.                                         4 and 9 datasets each.
Parameter 15: xne − xn , the deviation from the channel average
of channel n in epoch e

## 4. Artifact removal quantiﬁcation


## 3.2.5. Contaminated datasets

                                                                                            The simulated data results were calculated from 47 ﬁles. We
    After each ﬁle had been processed, a grand average dataset was
                                                                                        attempted to quantify the performance of each method by using
created (i.e. all subjects’ data were aggregated) so that each epoch
                                                                                        metrics of sensitivity and speciﬁcity. The ﬁrst, sensitivity, was the
was the ERP of a processed ﬁle. In a typical EEG study there are often
                                                                                        percentage of true artifacts that were detected. For example, if there
subjects whose data are contaminated by artifacts to the extent
                                                                                        were 100 artifact-contaminated epochs in a dataset, and 50 of these
that their data are not a true reﬂection of neural processes, and
                                                                                        contaminated epochs were detected then the sensitivity would
therefore distort the grand average data. These subjects’ data are
                                                                                        be 50%. The second, speciﬁcity, is the percentage of artifact-free
often removed entirely from the grand average. In order to identify
                                                                                        EEG data that was wrongly classiﬁed as contaminated by arti-
these subjects, the epoch artifact detection method was repeated
                                                                                        facts. For example, if there were 100 artifact-free epochs and 5 of
for the grand average:                                                                these were wrongly classiﬁed as contaminated then the speciﬁcity

## 3.2.5.1. Parameter 16: max(xne ) − min(xne ) , the amplitude

                                                     N                                  would be 95%. The formulae for artifact detection were calculated
range in epoch e.             2                                                       using the following formulae: sensitivity = detected artifacts/total

## 3.2.5.2. Parameter 17: Sxne , the variance in epoch e.

                                     N                                              contaminated data; speciﬁcity = 1 − (detected false artifacts/total

## 3.2.5.3. Parameter 18:   xne − xn  , the deviation from the                        uncontaminated data). Fig. 3 displays an example of the effect of

                                       N
channel average in epoch e.                                                             different levels of sensitivity.
   An additional parameter – the maximum absolute value of the                              In order to quantify the performance of the artifact removal
EOG channels in the ERP – was computed for each epoch in order                          method on real data, a metric for measuring artifact contribution to
to determine whether eye movement artifacts remained.                                   EEG was deﬁned as the variance in the 500 ms baseline prior to the

---

158                                                  H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162

Fig. 3. The ERPs calculated from simulated data with a different amount of artifacts present. (A) The ERP from the dataset before artifact addition. (B) The ERP after addition
of all artifact types (see text for details). (C) The ERP at 50% sensitivity. (D) The ERP after complete removal of all artifacts (i.e. a 100% sensitivity).

stimulus presentation (Handy et al., 2003). This variance should be                       5.1.1. Channel artifacts
lower in datasets with fewer artifacts. This metric has the advantage                         Wilcoxon Signed Rank tests showed that there was a signiﬁ-
of making no assumptions about the signal content. The disadvan-                          cantly higher channel detection sensitivity for the SCADS method
tage is that a signal with lower amplitude has lower variance, and                        compared to FASTER using 128 channels (Z = 2.701, p < 0.01). This
therefore any method that removed all data would have perfect                             signiﬁcance was not present using 64 or 32 channels. Analysis of the
performance. Therefore, P3 amplitude was also reported, in order                          channel detection speciﬁcity of each method, shows that FASTER
to demonstrate that the EEG signal was not being attenuated. The                          had a signiﬁcantly higher speciﬁcity than SCADS using 128-, 64- and
percentage of epochs removed was also recorded, as a measure of                           32- channel datasets (Z = 5.375, Z = 5.517, Z = 5.907, respectively,
data retention. These measures were compared for each processing                          p < 0.001).
method.
    Type 1 error probability was set at .05, pcorrected was set using                     5.1.2. Epoch artifacts
Bonferroni correction for multiple comparisons adjusted for corre-                           Wilcoxon Signed Rank tests showed that there was a signiﬁ-
lation among dependent variables (see Appendix A).                                        cant improvement in the performance of the FASTER method over
                                                                                          SCADS for epoch detection sensitivity using 128-, 64- and 32- chan-
                                                                                          nels (Z = 5.381, Z = 5.408, Z = 5.315, respectively, p < 0.001). SCADS

## 5. Results                                                                                had a signiﬁcantly higher speciﬁcity than FASTER using 128-, 64-

                                                                                          and 32- channel datasets (Z = 5.304, Z = 5.304, Z = 5.304, respec-

## 5.1. Simulated data                                                                       tively, p < 0.001).


   Due to the non-normal distribution of the detection rates,                             5.1.3. Eye and muscle movement artifacts
Wilcoxon Signed Ranks tests were conducted. Table 1 displays the                             A Wilcoxon Signed Rank test showed signiﬁcant improvement
results of the simulated data analysis.                                                   in EOG removal percentage using the FASTER method compared

Table 1
The percentage of artifacts removed for each method and array size.

  Method        No. channels       Percentage of artifacts removed

                                   Channels              Epochs                EOG (%)       EMG (%)        Discontinuities (%)      Linear trends (%)       White noise (%)
                                   Sensitivity,          Sensitivity,
                                   speciﬁcity (%)        speciﬁcity (%)

  FASTER      128                  94.47, 98.96          60.24, 97.53          98.99         99.91          82.97                    93.04                   92.93
               64                  97.02, 98.48          61.83, 97.54          99.07         99.19          94.68                    97.02                   95.30
               32                  5.88, 96.81           58.64, 97.49          97.64         94.17          93.61                    95.59                   91.29

  SCADS       128                  100, 96.42            0.15, 99.99           11.69         99.73          79.43                    91.19                   98.13
               64                  100, 94.10            0.15, 99.99           14.03         98.27          87.43                    93.00                   96.59
               32                  5.88, 84.50           0.15, 99.99           18.31         95.36          83.33                    93.22                   96.53

---

                                                 H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162                                                159

Table 2
The median baseline variance and mean amplitude and the % of Staepochs removed for each method and array size.

 Method                         No. channels                   Baseline variance (␮V)                      P3 amplitude (␮V)                      Epochs removed (%)

 FASTER                       128                              0.193                                         7.417                                3.2
                               64                              0.207                                         7.746                                3.1
                               32                              0.208                                         8.387                                3.3

 SCADS                        128                              0.252                                         6.990                                2.6
                               64                              0.241                                         6.931                                2.4
                               32                              0.217                                         7.732                                2.4

 Supervised                   128                              0.321                                         6.885                                3.3

 Raw                          128                              0.575                                       14.943                                 –
                               64                              0.745                                       26.481                                 –
                               32                              0.538                                       12.263                                 –

                                                                                      Fig. 5. The baseline variance of different array sizes between FASTER, SCADS and
Fig. 4. A comparison of EOG removal percentages between FASTER and SCADS. Error
                                                                                      supervised. Values shown are median and error bars display the interquartile range.
bars represent standard error of the mean.

                                                                                      statistics were employed. A Friedman test comparing baseline vari-
with the SCADS methods for datasets of 128, 64 and 32 channels
                                                                                      ances of FASTER, SCADS and supervised for 128 channels was
(Z = 5.905, Z = 5.841, Z = 5.754, respectively, p < 0.001). Bonferroni
                                                                                      signiﬁcant (p < .001). Follow up Wilcoxon tests showed that the
correction for 3 comparisons was used. A Wilcoxon Signed Rank test
                                                                                      baseline variances for FASTER were signiﬁcantly lower than either
showed no signiﬁcant difference in removal percentage between
                                                                                      SCADS or supervised (Z = 4.85, p < .001; Z = 3.55, p < .001, respec-
FASTER and SCADS methods for simulated EMG artifacts. Fig. 4 dis-
                                                                                      tively). The baseline variance for SCADS was signiﬁcantly lower
plays the percentage of eye movement artifacts that were removed
                                                                                      than for the supervised method (Z = 4.31, p < .001). There were no
for each method.
                                                                                      signiﬁcant differences in baseline variance between FASTER and
                                                                                      SCADS when 64 channels were analyzed, nor were there differences

## 5.1.4. Single-channel, single-epoch artifacts                                         between FASTER and SCADS when 32 channels were analyzed.

    For linear trends, a Wilcoxon Signed Rank test showed a signiﬁ-                       In order to compare the effect of array size within methods,
cant improvement in removal percentage using the FASTER method                        we compared baseline variances of the common channels for each
compared with the SCADS methods for the 64-channel array only                         array size. Alpha was set at pcorrected = .0418. The FASTER method
(Z = 3.330, p < 0.005). For white noise, a Wilcoxon Signed Rank test                  showed no signiﬁcant differences in baseline variances depend-
showed a signiﬁcantly lower removal percentage using the FASTER                       ing on the number of channels processed. The SCADS method
method compared with the SCADS method for datasets of 128 and                         had a lower baseline variance using 64 channels vs. 128 chan-

## 32 channels (Z = 2.691, p < 0.05, Z = 3.02, p < 0.01, respectively). For              nels (Z = 3.77, p < .0418), when using 32 channels vs. 128 channels

discontinuities, a Wilcoxon Signed Rank test showed no signiﬁ-                        (Z = 3.42, p < .0418) and using 32 channels vs. 64 channels (Z = 2.13,
cant difference in removal percentage between FASTER and SCADS                        p < .0418).
methods.

## 5.2.2. P3 amplitude


## 5.2. Real data                                                                            Shapiro–Wilk tests of normality showed that the amplitude

                                                                                      data were normally distributed, and therefore parametric statis-
   Table 2 displays the results from the analysis of the real data.                   tics were used. FASTER produced a P3 with a signiﬁcantly
                                                                                      higher amplitude compared to supervised processing, with alpha

## 5.2.1. Baseline variance                                                              set at pcorrected = 0.0446 (t(38) = 2.201, pcorrected < 0.0446). Paired

   To compare baseline variances across methods, the median                           t-tests (alpha set at pcorrected = 0.0411) showed a signiﬁcantly
value was taken across channels for each dataset. These data are                      higher P3 amplitude for FASTER vs. SCADS using 64 electrodes
displayed in Fig. 5.                                                                  (t(42) = 2.773, pcorrected < 0.0411), and signiﬁcantly higher P3 laten-
   A Shapiro–Wilk test of normality showed that the baseline vari-                    cies (alpha set at pcorrected = 0.0371) for FASTER for 128, 64 and 32
ances were non-normally distributed. Therefore, non-parametric                        electrodes (t(42) = 2.803, t(42) = 2.642, t(43) = 3.684, respectively,

---

160                                                  H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162

Fig. 6. Butterﬂy plots of ERPs after various processing methods. (A) Supervised processing. (B) FASTER processing. (C) SCADS processing. (D) Filter only. The late frontal
component present in C is due to uncorrected EOG artifacts. A 30 Hz low-pass ﬁlter was applied for display only.

pcorrected < .0371). Fig. 6 displays butterﬂy plots of ERPs after var-                   formance of FASTER simulated data were analyzed using FASTER
ious processing methods and Fig. 7 displays the ERP to the target                        and a variant of SCADS, which is a similar statistical method of arti-
stimulus at Pz.                                                                          fact detection. Furthermore, real data were analyzed using FASTER,
                                                                                         SCADS, and by supervised detection. FASTER was also tested across

## 5.2.3. Contaminated subject removal                                                      different numbers of scalp electrodes (128, 64 and 32). The results

    From a total of 47 subjects, FASTER identiﬁed 4 subjects as con-                     of the analysis of the simulated data showed that FASTER had gener-
taminated in the 128-channel dataset, 4 in the 64-channel dataset,                       ally high sensitivity and speciﬁcity for detection of artifacts. FASTER
and 2 in the 32-channel dataset. In order to test the effect of iden-                    had >90% sensitivity and speciﬁcity for detection of contaminated
tifying contaminated subjects in smaller sample sizes, sub-sets of                       channels, eye and muscle movement artifacts, linear trends and
the data (ranging from 10 to 47 subjects, with random inclusion                          white noise. SCADS had a signiﬁcantly higher sensitivity to chan-
of subjects) were generated. The composition of each sub-set was                         nel artifacts than FASTER using 128 channels. However, speciﬁcity
shufﬂed 100 times and the number of contaminated subjects was                            was signiﬁcantly higher for FASTER vs. SCADS across array sizes.
recorded for each sample size. Fig. 8 displays these data.                               FASTER generally had >60% sensitivity and speciﬁcity for detection
                                                                                         of contaminated epochs, versus 0.15% for SCADS. ERP amplitude

## 6. Discussion                                                                            was signiﬁcantly high for FASTER versus the supervised approach.

                                                                                         FASTER was effective in attenuating artifacts in 128-, 64-, and 32-
   The aim of this study was to quantify the utility of FASTER –                         scalp electrode arrays.
a fully automated statistical thresholding method for EEG artifact                           One assumption of FASTER is that uncontaminated EEG parame-
rejection, which also incorporates ICA. In order to quantify the per-                    ter distributions should be distributed normally, or approximately
                                                                                         normally. This assumption may be violated if low numbers of

Fig. 7. ERP to the target stimulus at Pz. The black line is after FASTER processing,
the gray line is after SCADS processing. Dashed lines represent standard deviation.      Fig. 8. The number of subjects removed by FASTER as a function of number of
A 15 Hz low-pass ﬁlter was applied for display only.                                     subjects present.

---

                                            H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162                                                 161

data points are employed. The results from the real and simu-                    select the folder containing the raw data and FASTER will out-
lated datasets show that FASTER worked effectively on datasets                   put an artifact-attenuated, grand-averaged dataset. Alternatively,
with 128-, 64- and 32-scalp electrodes. However, the sensitivity                 researchers who prefer to process EEG data using their favored
for contaminated channels decreased dramatically, from 94.47% for                approach may choose to use FASTER to conduct a ﬁrst pass of their
128-scalp electrodes and 97.02% for 64-scalp electrodes to 5.88% for             data. Furthermore, given the diversity of signal-processing meth-
32-scalp electrodes. This may be a result of using simulated data                ods applied to EEG data (e.g., different criteria for artifact rejection),
(where the artifact distribution is normal), as the number of con-               the use of FASTER may help standardize the approach to EEG anal-
taminated channels was lower in the 32-electrode datasets, and                   ysis. It is worth noting that the baseline variance of supervised
a result of using statistical thresholding, as the threshold calcula-            processed data was itself quite variable (nearly twice as high as
tion was based on a smaller sample size and consequently variance                FASTER), indicating that even researchers experienced in EEG anal-
among channels was increased. This issue also occurred with the                  ysis can vary in their degree of artifact rejection. Our intention is to
SCADS method. The performance on the detection of other artifacts,               integrate FASTER into the EEGLAB (Delorme and Makeig, 2004) pro-
such as eye and muscle movement artifacts, was largely unaffected                cessing software as a plugin, with the source code for FASTER freely
by the number of channels. The SCADS method had a 100% sensi-                    available. EEGLAB is a popular, free, software tool that is already
tivity to channel artifacts for 128- and 64-electrode datasets, but              used by many researchers. The default settings in this plugin will
its speciﬁcity dropped as the number of channels decreased, from                 correspond to the values employed in the present study. However,
96.42% for 128-scalp electrodes to 84.91% for 32-scalp electrodes.               the user will be able to manipulate any of the settings described
This resulted in an average of 4 uncontaminated channels being                   in this manuscript via a graphical user interface. This plugin will
interpolated for 32-electrode sets.                                              include the option to display the baseline variance of each dataset.
    We did not test FASTER on datasets with fewer than 32 channels.              Further work on FASTER could include the addition of artifacts for
The number of components returned from an ICA decomposition                      removal of further artifact types, e.g., MRI artifacts.
is equal to or less than the number of channels used: hence, com-                    The aim of this paper was to demonstrate a fully automated,
ponent independence may decrease as the number of electrodes                     unsupervised method for EEG artifact detection and rejection. The
decreases. It is possible that FASTER may be effective at removing               data from this study show that FASTER can reliably detect artifacts
artifacts at lower electrode densities, but if so used, consideration            commonly found in EEG data and may even be superior to super-
must be taken that components may also contain both artifact and                 vised detection for some metrics. It is hoped that FASTER will be of
EEG data, and so some EEG data may be lost. Similarly, the perfor-               use to the EEG research community.
mance of the channel detection is unknown.
    A novel feature of FASTER is that subjects with consistently poor            Appendix A.
data are rejected from the grand average on objective criteria. This
method may be optimal for studies with large numbers of subjects                 • The Hurst exponent is a measure of long-range dependence
(as outliers are more easily identiﬁed). However, FASTER can detect                within a signal, with a range of 0–1. It can be thought of as the
contaminated subjects in samples with 12 or more subjects.                         tendency of a signal to promote trends or not. Discussions of its
    FASTER generally outperformed modiﬁed SCADS on our data                        estimation can be found in Bardet et al. (2003) and Mielniczuk
(both real and simulated). We analyzed our data using SCADS in                     and Wojdy (2007). Human phenomena such as EEG have val-
order to provide a comparison between statistical thresholding                     ues of H ≈ 0.7, and so it can be used as a measure for detecting
methods. It should be noted, however, that SCADS was not designed                  non-biological EEG data (Vorobyov and Cichocki, 2002; Bian et al.,
with unsupervised full automation as a goal. It is likely that SCADS               2006). To detect channels with a large amount of non-biological
would have performed better had some element of supervision                        noise, Hurst exponents were estimated using MATLAB’s wfmbesti
been involved. A key feature of FASTER was the application of a                    function (the discrete second order derivative estimate was
statistical thresholding method to ICA data, and the use of ICA to                 used).
subtract the EOG contribution to the EEG data. It seems that the                 • The equation used for Bonferroni correction with correlated
combination of statistical thresholding and ICA may result in an                   dependent variables was:
effective method for artifact detection.
    The present set of benchmarking tests were conducted with data                                       1 − r̄
from healthy subjects on an oddball task (designed to evoke a P3                   ˛new = ˛old r̄ +
                                                                                                           N
ERP). It remains to be seen how FASTER will generalize to data from
psychiatric or neurologic patients, older adults, or from children. In             where ˛new was the new effective signiﬁcance value; ˛old was
addition, future work could examine FASTER with data from other                    the original signiﬁcance value (e.g. 0.05); r̄ was the mean Pearson
ERP paradigms, such as mismatch negativity (MMN), which typ-                       correlation coefﬁcient among all dependent variables; N was the
ically have smaller amplitudes than P3. Paradigms such as MMN                      number of comparisons made.
tend to have shorter epoch lengths, which may also inﬂuence the
ability of FASTER to detect artifacts. Initial data from our labora-
tory suggest that FASTER can effectively analyze MMN data from                   Appendix B. Supplementary data
patients with Parkinson’s disease.
    The computational requirements of the FASTER method are gen-                    Supplementary data associated with this article can be found, in
erally low, with the exception of the ICA decomposition, which can               the online version, at doi:10.1016/j.jneumeth.2010.07.015.
take some time. In this study, we used the Infomax ICA algorithm,
processed under 64-bit MATLAB, and the entire processing proto-                  References
col took up to an hour per dataset on a 64-bit dual-core machine
                                                                                 Bardet J-M, Lang G, Oppenheim G, Philippe A, Stoev S, Taqqu MS. Semi-parametric
running Linux Ubuntu, of which approximately 40 min was the ICA
                                                                                     estimation of the long-range dependence parameter: a survey. In: Birkhäuser,
decomposition time. Using a different ICA algorithm, for example                     editor. Theory and applications of long-range dependence; 2003. p. 557–
the FastICA algorithm, and/or a compiled binary implementation                       77.
of the method would increase the speed.                                          Bell AJ, Sejnowski TJ. An information-maximization approach to blind separation
                                                                                     and blind deconvolution. Neural Comp 1995;7:1129–59.
    A key beneﬁt of FASTER is that its use does not require the user             Bian N-Y, Wang B, Cao Y, Zhang L. Automatic removal of artifacts from EEG data using
to have any knowledge of signal processing. The user can simply                      ICA and exponential analysis. Adv Neural Networks – ISNN 2006;2006:719–26.

---

162                                                    H. Nolan et al. / Journal of Neuroscience Methods 192 (2010) 152–162

Croft RJ, Barry RJ. Removal of ocular artifact from the EEG: a review. Clin Neurophys      Mielniczuk J, Wojdy P. Estimation of Hurst exponent revisited. Comput Stat Data
    2000;30:5–19.                                                                              Anal 2007;51:4510–25.
Delorme A, Makeig S. EEGLAB: an open source toolbox for analysis of single-trial           Moretti DV, Babiloni F, Carducci F, Cincotti F, Remondini E, Rossini PM, et al. Com-
    EEG dynamics including independent component analysis. J Neurosci Methods                  puterized processing of EEG-EOG-EMG artifacts for multi-centric studies in EEG
    2004;134:9–21.                                                                             oscillations and event-related potentials. Int J Psychophysiol 2003;47:199–216.
Delorme A, Sejnowski TJ, Makeig S. Enhanced detection of artifacts in EEG data             Onton J, Makeig S, Christa N, Wolfgang K. Information-based modeling of event-
    using higher-order statistics and independent component analysis. Neuroimage               related brain dynamics. Prog Brain Res 2006:99–120.
    2007;34:1443–9.                                                                        Oostenveld R, Praamstra P. The ﬁve percent electrode system for high-resolution
Handy TC, Grafton ST, Shroff NM, Ketay S, Gazzaniga MS. Graspable objects                      EEG and ERP measurements. Clin Neurophys 2001;112:713–9.
    grab attention when the potential for action is recognized. Nat Neurosci               Schlögl A, Keinrath C, Zimmermann D, Scherer R, Leeb R, Pfurtscheller G. A fully
    2003;6:421–7.                                                                              automated correction method of EOG artifacts in EEG recordings. Clin Neurophys
Jung T-P, Humphries C, Lee T-W, Makeig S, McKeown MJ, Iragui V, et al. Extended                2007;118:98–104.
    ICA removes artifacts from electroencephalographic recordings. In: Proc 1997           Shlens J. A tutorial on principal component analysis; 2005.
    conf on Adv. in neural info. proc. systems 10. Denver, CO, United States: MIT          Vorobyov S, Cichocki A. Blind noise reduction for multisensory signals using
    Press; 1998.                                                                               ICA and subspace ﬁltering, with application to EEG analysis. Biol Cybern
Jung T-P, Makeig S, Humphries C, Lee T-W, McKeown MJ, Iragui V, et al. Removing                2002;86:293–303.
    electroencephalographic artifacts by blind source separation. Psychophysiology         Yandong L, Zhongwei M, Wenkai L, Yanda L. Automatic removal of the eye blink
    2000;37:163–78.                                                                            artifact from EEG using an ICA-based template matching approach. Physiol Meas
Junghöfer M, Elbert T, Tucker DM, Rockstroh B. Statistical control of artifacts in dense       2006:425.
    array EEG/MEG studies. Psychophysiology 2000;37:523–32.

---