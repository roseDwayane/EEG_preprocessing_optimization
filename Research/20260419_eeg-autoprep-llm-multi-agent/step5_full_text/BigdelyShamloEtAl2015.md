---
citation_key: "BigdelyShamloEtAl2015"
title: "The PREP pipeline: standardized preprocessing for large-scale EEG analysis"
authors: "Nima Bigdely-Shamlo; Tim Mullen; Christian Kothe; Kyung-min Su; Kay A. Robbins"
year: 2015
doi: "10.3389/fninf.2015.00016"
arxiv_id: ""
journal: "Frontiers in Neuroinformatics"
source: "publisher PDF [user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 5.0
cluster: "eeg_preprocessing_expert"
pdf_file: "full_pdf/Bigdely-Shamlo2015.pdf"
---

# The PREP pipeline: standardized preprocessing for large-scale EEG analysis

**Authors**: Nima Bigdely-Shamlo, Tim Mullen, Christian Kothe, Kyung-min Su, Kay A. Robbins
**Year**: 2015
**Journal/Venue**: Frontiers in Neuroinformatics
**DOI**: [10.3389/fninf.2015.00016](https://doi.org/10.3389/fninf.2015.00016)

> **Screening**: Tier 1 · composite 5.0 · cluster `eeg_preprocessing_expert` · PREP pipeline — gold-standard expert pipeline (the Comparison in PICO).

---

## Full Text (extracted from PDF)


## METHODS

                                                                                                                                               published: 18 June 2015
                                                                                                                                         doi: 10.3389/fninf.2015.00016

                                             The PREP pipeline: standardized
                                             preprocessing for large-scale EEG
                                             analysis
                                             Nima Bigdely-Shamlo 1 , Tim Mullen 1 , Christian Kothe 1, 2 , Kyung-Min Su 3 and
                                             Kay A. Robbins 3*
                                             1
                                              Syntrogi Inc., San Diego, CA, USA, 2 Swartz Center for Computational Neuroscience, University of California, San Diego, La
                                             Jolla, CA, USA, 3 Department of Computer Science, University of Texas at San Antonio, San Antonio, TX, USA

                                             The technology to collect brain imaging and physiological measures has become
                                             portable and ubiquitous, opening the possibility of large-scale analysis of real-world
                                             human imaging. By its nature, such data is large and complex, making automated
                                             processing essential. This paper shows how lack of attention to the very early stages
                                             of an EEG preprocessing pipeline can reduce the signal-to-noise ratio and introduce
                                             unwanted artifacts into the data, particularly for computations done in single precision.
                                             We demonstrate that ordinary average referencing improves the signal-to-noise ratio,
                                             but that noisy channels can contaminate the results. We also show that identification
                                             of noisy channels depends on the reference and examine the complex interaction of
                                             filtering, noisy channel identification, and referencing. We introduce a multi-stage robust
                                             referencing scheme to deal with the noisy channel-reference interaction. We propose a
                           Edited by:
                    Arjen Van Ooyen,         standardized early-stage EEG processing pipeline (PREP) and discuss the application
            VU University Amsterdam,         of the pipeline to more than 600 EEG datasets. The pipeline includes an automatically
                          Netherlands
                                             generated report for each dataset processed. Users can download the PREP pipeline as
                         Reviewed by:
                    Adam R. Ferguson,        a freely available MATLAB library from http://eegstudy.org/prepcode.
University of California San Francisco,
                                             Keywords: EEG, artifact, preprocessing, EEGLAB, BCILAB, machine learning, big data
                                  USA
                    Andreas Widmann,
       University of Leipzig, Germany

                   *Correspondence:

## Introduction

                       Kay A. Robbins,
   Department of Computer Science,
                                             Traditional EEG experiments typically collect data from a limited number of subjects in a controlled
   University of Texas at San Antonio,       environment with the purpose of discovering similarities and differences in subject response as
   One UTSA Circle, San Antonio, TX          a few experimental parameters are varied. Recent improvements in technology and recognition
                          78249, USA         of the potential applications of real-world brain imaging using EEG supported by physiological
                 kay.robbins@utsa.edu        monitoring are shifting experimental paradigms toward large-scale data collection under more
                                             loosely controlled conditions (Liao et al., 2012; Ortiz-Rosario and Adeli, 2013).
           Received: 22 March 2015              In addition to technology advances, the recognition of the significant inter- and intra-subject
            Accepted: 02 June 2015
                                             variability in EEG, as well as the variety of possible environmental interactions that might
           Published: 18 June 2015
                                             significantly affect brain behavior, have given impetus to large-scale testing of generalizability
                             Citation:       across subjects and paradigms. On the analysis side, new methods in machine learning rely on the
Bigdely-Shamlo N, Mullen T, Kothe C,
                                             transfer of knowledge from data acquired under one set of conditions to learn patterns or to classify
 Su K-M and Robbins KA (2015) The
         PREP pipeline: standardized
                                             data acquired in another situation. Large-scale use of transfer learning requires “interoperability”
   preprocessing for large-scale EEG         of data collections. The machine learning community has also recognized that most algorithms
   analysis. Front. Neuroinform. 9:16.       require large amounts of data in order to achieve the prediction accuracies needed for real-world
       doi: 10.3389/fninf.2015.00016         applications.

Frontiers in Neuroinformatics | www.frontiersin.org                                1                                                   June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                   Preprocessing EEG for large-scale analysis

   Efforts to pool data acquired under a variety of experimental         should maintain the original data in a format suitable for input
conditions face several roadblocks due to lack of standards for          into this pipeline. Thus, if the pipeline is later modified, the
data preparation. Researchers must worry about the accuracy of           owners of the repository can rerun the processing and produce
the time synchronization, particularly for experiments recording         a new fully documented release of the repository.
additional data streams in conjunction with EEG. Real-world                 The depositable preprocessing pipeline consists of three steps:
imaging, and longer recording sessions in general, are prone to          perform an initial clean-up, determine and remove a robust
many more “technical errors” as well as to subject-generated             reference signal, and interpolate the bad channels (channels with
artifacts. Finally, the original experimenter is likely to have          a low recording SNR). The output consists of the EEG data
retained multiple versions of the data preprocessed in an                saved in an EEGLAB EEG structure along with auxiliary files to
undocumented manner.                                                     make the events, channels and metadata easily available for input
   The importance of standardization and automatization is               in systems other than MATLAB. We provide source functions,
starting to be recognized (Keil et al., 2014). Gross et al.              built on standard HDF5 libraries to read both the data and the
(2013) lay out extensive guidelines for handling MEG data,               metadata in MATLAB, R, Python, Java, and C. In this way, users
including recommendations for processing approaches, caveats,            can import data into other systems for computing. Users can run
and reporting requirements for a variety of applications.                the preprocessing through EEGLAB as a plugin, as a standalone
Although some of these standards are also applicable to EEG,             function, or as part of the containerized pipeline.
artifact removal and validation of processing approaches remain             The PREP pipeline has an additional reporting capability
a long-standing open problem for EEG. While most researchers             that produces a pdf document for each data set. The report
perform filtering, referencing, and artifact removal prior to            summarizes the dataset characteristics and identifies potentially
further analysis, the process is by no means standardized or             bad sections of the signal for further analysis. The pipeline
automated.                                                               uses some simple heuristics that allow researchers to assess
   The lack of standardization of data preparation presents a            quickly whether a particular dataset might have issues. When
dilemma for researchers who wish to share data or to combine             dealing with hundreds or potentially thousands of datasets,
data from multiple collections for analysis. Machine-learning            such a capability is important. When a particular dataset shows
algorithms are notoriously sensitive to preprocessing and feature        anomalous downstream results, the researcher can examine the
normalization. Common transformation techniques such as                  reports for unusual features or behavior that would indicate
independent component analysis (ICA) are also quite sensitive            experimental artifacts. Additional utility functions provide
to data preparation. Although features such as correlation or            summaries of an entire data collection and identify potential
spectral features can be somewhat self-normalizing, amplitude-           issues. The following subsections discuss each step (initial clean-
based features often vary dramatically in scale from headset to          up, referencing, and interpolation) in more detail. We found a
headset and from session to session. While normalization can             complicated interaction between high-pass filtering, line noise
reduce cross session/subject/headset variations, normalization of        removal, and referencing, which we describe below in more
data contaminated by large experimentally generated artifacts            detail.
does not generally improve the signal-to-noise ratio and                    The remainder of this paper describes the proposed PREP
frequently results in mis-training and poor performance from             preprocessing pipeline, explains the reasoning behind the
machine learning algorithms.                                             decisions made at each point, and demonstrates the effectiveness
   This paper reports on our efforts to develop a standardized,          of the approach in a variety of situations. Section Early
completely automated and hopefully non-controversial early-              Stage Preprocessing (PREP) describes the pipeline components.
stage preprocessing pipeline (the PREP pipeline) that detects            Section Reporting and Some Example Results shows examples
and removes certain experimentally generated artifacts. We               of the types of anomalies that can occur in individual datasets,
distinguish externally generated experimental artifacts such as          and Section Summary Measures presents examples of collection
electrical interference from subject-generated artifacts such as         summaries. Section Other Tests reports the results of applying
eye blinks or muscle activations, which may contain information          the pipeline to EEG with synthetically generated bad channels
about subject state. Researchers could remove these subject-             and examines the downstream effects of the pipeline on
generated artifacts by applying additional processing pipelines to       classification. Section Discussion summarizes the results and
the preprocessed data.                                                   offers some concluding remarks. It should be emphasized that
   A primary goal of this work is to produce EEG data in                 this pipeline only performs very early-stage preprocessing and
a standardized, “depositable” format suitable for large-scale            does not preclude additional automated preprocessing. We
downstream analysis across multiple collections. By “depositable”        return to this issue in Section Discussion.
we mean a format that analysts would find acceptable as
input for most applications in lieu of raw data. Many of the             Early Stage Preprocessing (PREP)
decisions made are open to debate. However, adoption of some
standardized format is necessary for progress in large-scale             The philosophy of the PREP pipeline is to perform preprocessing
machine learning applications of EEG. Raw data provides too              needed to standardize the data into a form that is useful for a
rough and undocumented an interface for effective automated              variety of applications, while preserving as much of the signal as
downstream processing. Two key decisions support this effort:            possible. Unfortunately, specialization and standardization may
the pipeline should be completely automated and the repository           conflict with respect to collection development, and there can be

Frontiers in Neuroinformatics | www.frontiersin.org                  2                                           June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                   Preprocessing EEG for large-scale analysis

a complex interaction between exact choice of preprocessing such         resolution. Such tapers are ideal for isolating spectral energy
as filtering and downstream behavior (Widmann and Schröger,              within frequency bands, even for short time windows. By
2012). On the other hand, providing collections that only have           default, we use a taper bandwidth (TBW) of 2 Hz in each
raw data and no standardized preprocessed data is problematic            4-s sliding window (W), which contains N sample points.
for exactly the same reason.                                             The Slepian tapers are created by calling dpss(N, TBW*W/2,
    A major goal of large-scale collection development is to             TBW*W–1) where dpss is the discrete prolate spherical
test the robustness of approaches and to compare neurological            sequence function from the MATLAB Signal Processing
phenomena across subjects and experiments. Such comparisons              Toolbox.
need to start from well-documented analysis-ready base data                  The cleanline method fits a frequency-domain regression
sets. A critical step for automated large-scale processing is            model to estimate the amplitude and phase of a deterministic
the identification and removal of bad channels, since many               sinusoid of a specified frequency, embedded in locally white
algorithms will fail in the face of egregiously bad signals. As          noise. This is an idealized model of sinusoidal line noise
described below, there is a complicated interaction between              of unknown phase and amplitude. A Thompson F-test
bad channels and referencing. PREP performs automated noise              assesses whether the complex amplitude is significantly non-
removal, bad channel detection, and referencing in a way that            zero. If the amplitude is significant (p < 0.01), the
allows users to specialize the data to particular applications           method reconstructs the time-domain sinusoid for the line
without having to work with the raw data.                                noise frequencies. The method stitches together results from
    A summary of the PREP pipeline is:                                   successive overlapping windows by using a sigmoidal weighted
                                                                         average specified by a smoothing parameter tau (100 by

## 1. Remove line-noise without committing to a filtering strategy.

                                                                         default). Finally, the method subtracts this fitted signal

## 2. Robustly reference the signal relative to an estimate of the

                                                                         from the data. We repeat this process (a maximum of 10
   “true” average reference.
                                                                         iterations by default) until the sinusoid amplitude for the

## 3. Detect and interpolate bad channels relative to this reference.

                                                                         specified frequencies is not significantly different from the

## 4. Retain sufficient information to allow users to re-reference

                                                                         background.
   using another method or to undo interpolation of a particular
                                                                             In practice, the exact line frequency is unknown and variable.
   channel.
                                                                         Following Mitra and Pesaran, we apply the regression model
While the steps seem simple, we demonstrate the variety of               across a range of frequencies centered on each candidate
issues that arise when these steps are not performed uniformly           line-noise frequency and select the frequency that maximizes
across datasets. The PREP pipeline also provides very detailed           the Thompson F-statistic. The range is +/− fScanBandwidth,
summary information and visualizations that allow researchers            which is 2 Hz by default. The user must provide a rough
to identify unusual features at a glance. The remainder of this          estimation of the line frequencies or use the defaults of 60 Hz
section discusses the components of the PREP pipeline and their          with harmonics that are multiples of 60 up to the Nyquist
interactions.                                                            frequency. The advantage of this approach over notch filtering
                                                                         is that it removes only deterministic line components, while
Line Noise Removal                                                       preserving “background” spectral energy. The sliding window
Many analysts automatically perform a notch filter at 60 Hz to           estimation further allows for non-stationarities in the phase
remove line noise. Such notch filters often use a notch width            and amplitude of the line component. The PREP pipeline
of 10 Hz or larger, resulting in significant signal distortion in        function encapsulates this denoising functionality in the function
frequencies between 50 and 70 Hz. This distortion should not be          cleanLineNoise.
an issue for analyses that immediately apply a low-pass filter to            Figure 1 shows examples of channel spectra before and after
the signal, say at 40 Hz, but may preclude certain high-frequency        application of cleanLineNoise for two EEG datasets from the same
studies. Some studies have also shown that non-causal low-               collection using a Biosemi 64-channel EEG headset. The channel
pass filtering can significantly change ERP onsets (Vanrullen,           in Figure 1A had narrow noise peaks, and cleanLineNoise was
2011; Rousselet, 2012). In addition, Barnett and Seth (2011) have        able to remove spectral peaks at 60 and 180 Hz below the
shown that filtering, particularly low pass filtering, can have a        significance level with little distortion in the overall spectrum.
damaging impact on Granger causality and other connectivity                  The cleanLineNoise function reduced the 60 and 180 Hz
computations.                                                            peaks of the channel in Figure 1B, but the algorithm could
   Mitra and Pesaran (1999) suggest a multi-taper                        not deal with the underlying spectral distortions at these
decomposition approach for identifying and removing line                 frequencies. This channel had narrow spectral peaks at 120
noise components while minimizing background signal                      and 240 Hz, which the algorithm did successfully remove.
distortion. We leverage routines from the cleanline EEGLAB               The cleanLineNoise function also reduced a designated 212 Hz
plugin developed by Mullen (2012), which extends functionality           spectral peak. Although cleanLineNoise was not able to clean
from the open source Chronux toolbox (Mitra and Bokil,                   this spectrum, the corresponding channel failed all of the noisy
2007). This method traverses the data using a short sliding              channel detection criteria at the next stage. Robust referencing
window (4 s with a 1-s slide by default). The method transforms          subsequently replaced the channel with its interpolated value.
the data in each window into the frequency domain using a                The ringing behavior of Figure 1B is typical of channels with
set of Slepian or multi-tapers with a predetermined spectral             large, non-stationary spectral artifacts.

Frontiers in Neuroinformatics | www.frontiersin.org                  3                                           June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                             Preprocessing EEG for large-scale analysis

 FIGURE 1 | Selected channel spectra from 64-channel Biosemi EEG             removal. (A) A channel with sharp peaks at 60 and 180 Hz. (B) A channel
 before and
         after
                line noise removal. Spectral power is in units of           contaminated by non-stationary transformer noise. This channel is
 10log10 µV2 . Data was high-pass filtered at 1 Hz prior to line noise       interpolated at a later stage in the pipeline.

High-pass Filtering-line Noise Removal                                       and therefore removal of long-term trend prior to spectral
Interaction                                                                  estimation can improve estimation and interpretation of the
In the original version of the pipeline, we high-pass filtered at            signal spectrum. EEG signals often exhibit large temporal non-

## 1 Hz before removing line noise. The signals of Figure 1 have                stationarities due to drift, which affect subsequent analyses.

been high-pass filtered prior to line-noise removal. However, our            Figures 2A–C show three examples (channels 1, 18, and 7) from
users were concerned about the effect of high-pass filtering on              the same session using a 64-channel Biosemi headset recorded
ERP and connectivity analyses. These concerns and a series of                over 10 min. Channel 1, which follows a linear trajectory over
articles about the perils of filtering for ERP processing (Vanrullen,        the entire period, has a correlation of 0.997 with a best-fit line
2011; Acunzo et al., 2012; Rousselet, 2012; Widmann and                      whose slope is approximately 8. In contrast, channel 18 has a
Schröger, 2012; Widmann et al., 2014; Tanner et al., 2015) caused            correlation of −0.039 with a best-fit line of slope −0.028 over this
us to re-evaluate the approach. We decided that it would be better           period. Channel 18 exhibits large-scale non-stationarities over a
to perform line noise removal as well as referencing and bad                 shorter time scale than does channel 1. Channel 7, another typical
channel interpolation without committing to a particular high-               channel, has a correlation of −0.838 and a slope of −0.855.
pass filtering strategy. This section discusses the consequences of              While the presence of drift in EEG is well known, the lack
that strategy.                                                               of consistency of the drift across time and channels and its
   Extensive tests showed that the line-noise removal algorithms             effect on order of computations and round-off may not be fully-
do not perform well if done without prior high-pass filtering                appreciated. Figure 2F shows a plot of the correlation of channel
or trend removal. As with other Fourier transform approaches,                signal with its best-fit line vs. the slope of that line for the 64 EEG
multi-taper spectral estimation assumes signal stationarity,                 channels of this session. The sigmoidal shape is typical across

Frontiers in Neuroinformatics | www.frontiersin.org                      4                                                  June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                 Preprocessing EEG for large-scale analysis

 FIGURE 2 | Raw data from three channels taken from a single                      line corresponds to the spectrum of original data. Thick gray line
 session recorded using a 64-channel Biosemi headset. Voltages                    corresponds to data high-pass filtered at 0.3 Hz followed by line noise
 are in 
        units of
               microvolts. Spectral power is calculated in units of              removal. Blue line corresponds to data cleaned of line noise then
 10log10 µV2 . (A) A channel that is highly correlated (0.997) with its           high-pass filtered at 0.3 Hz. Red line corresponds to data where line
 linear trend line (shown in red). (B) A channel that is weakly                   noise removal and subsequent filtering are applied after removal of the
 anti-correlated (−0.039) with its linear trend line (shown in red). (C) A        global best-fit linear trend. (E) Power spectrum of channel shown in (B)
 channel that is anti-correlated (−0.838) with its linear trend line (shown       shown as in part (D). (F) Correlation of all of the channels in this
 in red). (D) Power spectrum of the channel shown in (A). Medium gray             dataset with their best-fit line vs. the slope of that best-fit line.

headsets and sessions, however there is no consistency in the                     power spectra corresponding to the signals of Figures 2A,B,
details with respect to channel and headset. Some sessions have                   respectively. The medium gray line (“Original”) is the power
all channels on one side or the other of the curve, while others                  spectrum of the original signal without any processing, while the
are mixed. High-pass filtering removes this non-stationarity, but                 thick gray line (“Filter Line”) shows the signal after high-pass
pipelines that perform any operations prior to high-pass filtering                filtering at 0.3 Hz followed by line noise removal. The blue line
should take this drift into account. In particular, referencing done              shows the result of removing line noise and then performing
in single precision prior to high pass filtering is dominated by this             the high-pass filter. The multi-taper removal algorithm relies on
effect and does not achieve the desired removal of common noise                   significance testing and cannot detect line noise with sufficient
sources.                                                                          precision when there are large spectral effects due to non-
    These long-term signal non-stationarities also affect the multi-              stationarity. When the signal is subsequently high-pass filtered,
taper line noise removal algorithm. Figures 2D,E show the                         a large spectral peak remains (“Line Filter”).

Frontiers in Neuroinformatics | www.frontiersin.org                           5                                                June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                     Preprocessing EEG for large-scale analysis

    The red lines in Figures 2D,E are the result of subtracting the           To mitigate the interaction between referencing and bad
linear trend line from the signal, followed by line noise removal,        channels, we introduce a robust referencing algorithm. The
followed by high-pass filtering (“Model - LF”). After removing            premise of robust referencing is that noisy channels can
the trend, the multi-taper procedure is able to detect and remove         irrecoverably contaminate the signal when preprocessing applies
line noise adequately.                                                    average referencing prior to bad channel detection. In order to
    We obtain essentially the same results if we high-pass the            get a consistent reference and to detect bad channels uniformly,
original signal, remove line noise from the high-passed signal,           one has to estimate the true average reference when there are no
and capture the signal that was removed. We subtract the                  bad channels. Figure 3 shows some examples of the difference
captured noise signal from the original signal to obtain a                between average reference and robust average reference from
“cleaned” unfiltered signal. If we subsequently high-pass filter          a collection of 80 EEG datasets acquired from a 32-channel
the cleaned unfiltered signal, we find the line noise has been            Neuroscan headset. The ordinary average reference is the average
removed as though the signal had been filtered prior to line              of the EEG channels after line noise removal. The robust average
noise removal. The result is similar for a 1 Hz high-pass filter.         reference procedure, described in more detail below, tries to
The PREP pipeline uses this strategy for its line noise removal           estimate the true average of the EEG channels after removing
to avoid committing to a filtering strategy for the final pipeline        contamination by bad channels. The left column plots the robust
output.                                                                   average reference vs. the ordinary average reference. The right
    The PREP pipeline uses the EEGLAB pop_eegfiltnew function             column displays the difference between the average reference and
contributed to the EEGLAB distribution by Andreas Widmann                 the robust average reference as a function of time. If PREP does
for this stage. We use the default filter settings and a 1 Hz high-       not detect any bad channels, these two reference signals will be
pass cutoff. We also note that double precision computation is            identical. The graph in the left column will be a 45◦ , and the
essential because round off in single precision quickly destroys          graph on the right will be a horizontal line. All of the datasets
any natural commutativity of the linear operations. Many                  displayed in Figure 3 have been filtered at 1 Hz for display
EEGLAB functions routinely call the EEGLAB eeg_checkset                   purposes.
function, which converts EEG data to single precision by default.             Figure 3A shows the results for a dataset whose average and
A user can override these defaults by setting option_single               robust average references have a 0.996 correlation. Although the
to false using the pop_editoptions function. The top-level                correlation between the two references is high, the reference
functions in the PREP library automatically set option_single to          variability can still be as large as 20% of the signal at
false and consistently maintain double precision computations             different times during the experiment. Ultimately, the PREP
throughout.                                                               pipeline interpolated two channels of this dataset during robust
                                                                          referencing.
Referencing                                                                   Figure 3B shows a dataset whose average and robust reference
Some EEG headsets (such as Neuroscan) use amplifiers that apply           have a correlation of 0.248. The variability is due to a single,
common mode rejection directly, while other headsets (such as             very noisy channel that had intermittent behavior of dropouts
Biosemi) require that researchers subtract a reference in post            and large amplitude variations. Here, robust referencing makes
processing to achieve optimal signals. Common choices for a               a significant difference throughout the entire dataset.
reference signal include the signal at a particular channel, a                Figure 3C shows a dataset whose average and robust reference
mastoid channel, the average of two mastoid channels, or the              have a correlation of 0.171. Again, the very noisy reference
overall signal average. We have found all of these choices to be          pattern is due to a single intermittent channel. The preprocessing
problematic. For either mastoid or ordinary average referencing,          pipeline interpolated a single channel of this dataset after robust
poor contact of an EEG sensor can increase the respective                 referencing.
signal variance by several orders of magnitude relative to other              Figure 4 compares the actual signal after average reference
channels and thereby contaminate the entire dataset. Removing             (top panel) and robust average reference (bottom panel) for
the average of all of the channels somewhat mitigates this effect,        a typical time segment for the dataset shown in Figure 3B.
but does not eliminate the problem. The average can be highly             Ultimately, the preprocessing pipeline interpolated four channels
skewed by a single outlier.                                               of this dataset during robust referencing. The proposed robust
   Using mastoid referencing is problematic for large-scale               referencing approach produces the same results as average
analysis for several reasons. Many researchers do not record              referencing if there are no bad channels.
mastoids at all and the actual recording locations may vary
across experiments that do record mastoids. In addition, using            Overview of the Referencing Procedure
a mastoid reference introduces a single point of failure—a loose          The premise of robust referencing is that bad channels should
mastoid at any point during the session can introduce enormous            be computed after data has been referenced to a reference signal
artifacts. We also found that average referencing produces data           that is maximally similar to the true average of the signal, i.e.,
with different statistics than mastoid referencing does. These            if none of the channels were bad. This approach allows the
differences influence the consistency of downstream operations.           algorithms to consistently apply thresholds (which are mostly
Several authors (Essl and Rappelsberger, 1998; Hu et al., 2010)           z-score based) without contamination by low recording SNR
have demonstrated the impact that referencing has on bivariate            signals. The algorithm proceeds in two phases: estimate the
measures such as correlation, phase synchrony, and coherence.             true signal mean and use the signal referenced by this mean to

Frontiers in Neuroinformatics | www.frontiersin.org                   6                                            June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                              Preprocessing EEG for large-scale analysis

 FIGURE 3 | A comparison of ordinary average reference and                    reference (with no bad channel interpolation) on the vertical axis and the
 robust average referencing in three 32-channel Neuroscan                     robust average reference on the horizontal axis. The right graph shows
 datasets. Datasets have been high-pass filtered at 1 Hz. Each row            the difference between the ordinary and robust average references as a
 corresponds to a different dataset from the same collection. Points on       function of time. (A) Example where correlation between the two is
 the graph correspond to individual time points in their respective           0.996. (B) Example where correlation is 0.248. (C) Example where
 datasets. The left graph in each row shows the ordinary average              correlation is 0.171.

find the “real” bad channels and interpolate. To summarize the                   newMean = mean of EEG with all current badChannels
referencing procedure:                                                           interpolated
                                                                                 EEGTemp = EEG − newMean
Phase 1: Estimate the true signal mean                                           iterations = iterations + 1;
EEGTemp = EEG – initial robust estimate of mean (median by
                                                                              end repeat
default)
                                                                              referenceSignal = mean of EEG with current list of bad channels
badChannels = [];
                                                                              interpolated
iterations = 0;
repeat
                                                                              Phase 2: Find the bad channels relative to true mean
   Detect bad channels for EEGTemp using findNoisyChannels                    and interpolate
   Add any newly detected bad channels to badChannels                            EEG = EEG – referenceSignal
   break from loop if badChannels didn’t change or iteration                     Detect bad channels for EEG using findNoisyChannels
   criteria has been met                                                         EEG = EEG with bad channels interpolated in EEG

Frontiers in Neuroinformatics | www.frontiersin.org                       7                                                  June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                               Preprocessing EEG for large-scale analysis

 FIGURE 4 | Comparison of the ordinary and robust average references for the dataset of Figure 3B. (A) Example signal after ordinary average referencing.
 (B) Same signal using robust average referencing. The data has been high-pass filtered at 1 Hz.

   referenceCorrection = mean EEG                                                Detecting Noisy or Outlier Channels
   EEG = EEG – referenceCorrection                                               Several stages of the pipeline require the detection of bad
   referenceSignal = referenceSignal + referenceCorrection                       or outlier channels. The current version of the noisy channel
                                                                                 detector uses four primary measures: extreme amplitudes
For most EEG datasets, the iteration of phase 1 is unnecessary                   (deviation criterion), lack of correlation with any other channel
as the algorithm interpolates all bad channels on the first step.                (correlation criterion), lack of predictability by other channels
However, extremely noisy channels may skew even the initial                      (predictability criterion), and unusual high frequency noise
robust statistics used in the algorithm, and the z scores adjust                 (noisiness criterion). Several of the criteria use a robust z score,
once the algorithm interpolates extreme channels. The second                     replacing the mean by the median and the standard deviation
phase of the algorithm allows “channel forgetting,” since exactly                by the robust standard deviation (0.7413 times the interquartile
which channels the algorithm accumulates as bad can depend                       range). The algorithm also detects channels that contain any
on what the initial estimate of the reference is. Detecting bad                  NaN (not-a-number) data or that have significant periods with
channels relative to the “true mean” allows a much more                          constant values or very small values.
uniform approach to setting thresholds needed for automated                         The deviation criterion calculates the robust z score of the
processing.                                                                      robust standard deviation for each channel. Channels designated

Frontiers in Neuroinformatics | www.frontiersin.org                          8                                               June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                              Preprocessing EEG for large-scale analysis

as bad-by-deviation have a robust z score greater than 5. This                 The deviation criteria works well for detection of unusually
strategy accounts for differences in amplitude across datasets             high amplitudes, but does not work well for extremely low, non-
and does not identify channels that capture eye-blinks and most            zero amplitudes. Furthermore, once PREP subtracts a reference
muscle activity as noisy. We also calculate a robust amplitude             signal, these low-SNR channels will essentially contain the
adjusted z score for each channel in small, non-overlapping time           channel mean and may no longer have a low amplitude or
windows (1 s by default), using the overall robust median and the          poor correlation. To handle this case, we designate channels
overall robust standard deviation in the z-score calculation. We           that fail both the bad-by-correlation and bad-by-HF-noise as bad-
retain the windowed values for downstream use in the reporting             by-lowSNR channels. Once it detects such a channel, the PREP
functions.                                                                 pipeline puts the channel in the class of unusable channels,
    The correlation criterion is based on the observation that the         such as those containing invalid data values (bad-by-NaN) and
low frequency portion of EEG signals is somewhat correlated                sections with a constant value (bad-by-NoData). PREP removes
(but not too correlated) among channels. Using signals low-                these channels from consideration and interpolates throughout
pass filtered at 50 Hz, we calculate the correlation of each               without having to redetect these channels as bad.
channel with the other channels in small, non-overlapping time                 The selection of default parameters in the various detection
windows (1 s by default). We calculate the maximum absolute                methods was determined empirically and tested on a variety of
correlation as the 98th percentile of the absolute values of               different datasets using temporary high pass filtering at 1 Hz. All
the correlations with the other channels in each window. The               of the calculations reported here use the default settings.
algorithm designates a channel as bad-by-correlation if this
maximum correlation is less than a threshold (0.4 by default)              Interpolation of Bad Channels
for a certain percentage of the windows (1% by default). We also           The PREP pipeline uses the spherical option of EEGLAB
retain the individual maximum correlations in each window for              eeg_interp function for channel interpolation. This function uses
downstream reporting.                                                      Legendre polynomials up through degree 7. To test this choice,
    The predictability criterion also relies on the channel                we compared this interpolation method with the v4 option and
correlations of the low frequency portion of EEG signals.                  two other spherical interpolation functions, including the one
Although the bad-by-correlation measure effectively detects most           used in RANSAC. We applied a rank sum test on the correlation
bad channels, there are some situations in which channels “go              of the interpolated channel with the actual channel and found no
bad together.” We use the RANSAC (random sample consensus)                 significant difference between the three spherical interpolation
method (Fischler and Bolles, 1981) to select a random subset of            methods. The v4 option performed significantly worse. The
(so far) good channels to predict the behavior of each (excluded           results were not sensitive to whether a block of channels was
from subset) channel in small non-overlapping time windows                 removed in the immediate vicinity of the bad channel or whether
(5 s by default). The implementation is based on functions in              the interpolation was done in ICA space and projected back. As
BCILAB (Kothe and Makeig, 2013).                                           expected correlations for interpolated channels on the cap edges
    The bad-by-RANSAC channels behave in a manner poorly                   were not as good as those for channels in the interior.
predicted by the other channels. Before applying RANSAC,
we remove channels designated as noisy by other methods.                   Computational Considerations
We then select a random subset of predictor channels for                   Table 1 summarizes the computational costs of various stages
each channel (25% by default). If not enough channels remain               in the preprocessing pipeline for a typical dataset. The second
to form the required subsets, the algorithm terminates. The                and third columns indicate complexity of the algorithm as the
RANSAC algorithm uses a method of spherical splines for                    number of channels and frames becomes large. As indicated by
estimating scalp potential based on algorithms proposed by                 the table, our implementation is able to take advantage of the
Perrin et al. (1989). Bad-by-RANSAC channels have a correlation            significant parallelism present in various stages of the algorithm.
less than a threshold (0.75 by default) with their RANSAC-                 The line-noise removal time is essentially linear in the number
predicted time courses on more than a certain fraction of                  of channels and windows, but also depends on the number and
the windows (0.4 by default). The RANSAC default window                    size of significant frequency peaks. The correlation calculations
size is 4 s.                                                               dominate the robust reference time, but this time also depends
    The noisiness criterion of signal quality uses a robust estimate
of the ratio of the power of the high frequency components
                                                                           TABLE 1 | Parallelism and performance for preprocessing pipeline.
to the power in the low frequency components. We apply a

## 50 Hz low pass FIR filter to separate the low and high frequency           Step          Channels Frames Parallelism                  Time (s)      Time (s)

components. We define the noisiness as the ratio of the median                           (c)         (n)                              no parfor with parfor
absolute deviation of the high frequency component over the low
frequency component for each channel and compute a robust                  High-pass     O(c)        O(n)       EP by channel            10            10
                                                                           filter
z score relative to all of the channels. Channels designated as
bad-by-HF-noise have a robust z score greater than 5. As with              Line noise    O(c)        O(n)       EP by channel            492           50

amplitude, we calculate a robust noise adjusted z score for each           Reference     O(c2 )      O(n)       EP by time window        121           32

channel in small, non-overlapping time windows (1 s by default)            Times are for processing a 64-channel Biosemi dataset with 313,856 frames. EP stands
and save the windowed z scores for downstream reporting.                   for embarrassingly parallel.

Frontiers in Neuroinformatics | www.frontiersin.org                    9                                                     June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                    Preprocessing EEG for large-scale analysis

on whether the dataset requires multiple iterations of the average                    results for each dataset and a link to the more detailed
reference procedure to remove all noisy channels. We ran the                          report. Figures 3, 5–7 are from this report. At the end of a
algorithms using MATLAB version 2014a and EEGLAB version                              preprocessing run, the pipeline stores the status information
13.4.4b on a Dell Precision T7610 Windows 7 machine with                              in the EEG.etc.noiseDetection structure of the EEGLAB EEG
two Xeon 2.6 GHz processors and a total of 12 cores. We                               structure. The noiseDetection structure includes the reference
obtained a speedup of almost 10 for the line noise portion of                         signal, a list of the channels identified as bad as well as the window
the calculation. The speedup for the referencing portion was                          statistics for the bad channel measures. These window statistics
about 3.5.                                                                            allow users to detect anomalous behavior in small time windows,
                                                                                      which can be useful in identifying bad epochs. The structure also
                                                                                      retains the original signals for interpolated channels, so that users
Reporting and Some Example Results                                                    can choose not to interpolate in particular epochs downstream.
The specific examples in this paper come from application of                              The preprocessing suite also has functions for extracting
the PREP pipeline to a number of collections. One collection                          the statistics from an entire collection as well as visualization
(B64) uses a 64-channel Biosemi EEG headset and consists of                           functions and issue reports listing datasets that are likely to be

## 18 subjects performing a visual oddball task. This collection was                     problematic after referencing. In this way, a user can quickly scan

a part of a larger, multi-headset comparison study performed                          for issues in very large collections. We extracted the figures in this
at the Army Research Laboratory in Aberdeen MD (Hairston                              section from the individual data reports.
et al., 2014; Ries et al., 2014). Another collection (N32) uses a                         Functions are also provided in a separate toolbox
33-channel Neuroscan and consists of 40 subjects in 80 sessions                       (“VisLab/EEG-HDF5-Tools,”2 ) to store the results in an
performing a lane-keeping task with and without a motion                              HDF5 file (“The HDF Group—Information, Support, and
platform. This collection was contributed from an extensive                           Software,”3 ) that is readable by any tool that supports HDF5.
archive of driving studies performed at the National Chiao Tung                       EEG-HDF5-Tools package includes source functions to read
University by C-T Lin and his collaborators (Chuang et al., 2012,                     these files in MATLAB, R, Python, and C. A researcher can
2014a,b). Statistics in the summary figures are also included for                     include the appropriate source library in their own applications
a task load study (N40) during shooting performed by Kerick                           to read the data and metadata in these formats. The referencing
and collaborators at the Army Research Laboratory using a 40-                         procedure depends critically on the detection of bad or noisy
channel Neuroscan headset (Kerick et al., 2007). The collection                       channels. As explained in Section Detecting Noisy or Outlier
consisted of 9 sessions for each of 14 subjects for 126 datasets. We                  Channels, we use four main criteria: deviation, correlation,
also analyzed the publicly available 109-subject motor imagery                        predictability, and noisiness.
dataset (C64) contributed by Shalk and colleagues to Physionet                            As mentioned above, PREP produces a PDF report detailing
(Goldberger et al., 2000; Schalk et al., 2004). This collection of                    the results of referencing and bad channel detection. These

## 1526 datasets contains 14 sessions for each of 109 subjects using                     reports allow users to see at a glance where the issues

a 64-channel BCI2000 headset.                                                         are in the dataset. Figure 5 shows the different scalp maps
   The PREP pipeline uses bad channel interpolation in a central                      produced during the automatic reporting. The columns represent
way. We tried the pipeline on some low-density headset data                           the three collection points for statistics retained in the
such as acquired from a 9-channel ABM headset with detectors                          EEG.etc.noiseDetection.reference structure: the original data, the
only on the top of the head, as well as a 14-channel Emotiv                           data after referencing but before bad channel interpolation, and
headset with detectors only on the forehead. While the statistics                     the final version of the data after interpolation and referencing.
looked very reasonable after application of the PREP pipeline,                        The rows of the figure correspond to different quantities that
we feel that researchers should proceed with caution when there                       PREP reports. Each scalp map labels the relevant bad channels
are not enough channels to cover the head for accurate channel                        for that point annotated by the cause of the issue (NaN = “n,” No
interpolation.                                                                        data = “z,” Dropout = “d,” Correlation = “c,” Deviation = “+,”
   We also applied the pipeline to the public data released for the                   Predictability = “?,” Noisiness = “x,” low SNR = “s”). PREP uses
KaggleBCI competition (“Description—BCI Challenge @ NER                               the same color scaling for all maps in a row, so that users can
2015 |Kaggle,”1 ). This data consisted of 5 sessions for each of                      compare them.

## 26 subjects (130 datasets) using 56 passive Ag/AgCl EEG sensors                           All of the graphs from Figures 5, 6 come from the same

(Margaux et al., 2012). The data was referenced to the nose prior                     64-channel Biosemi dataset. The first row shows the median
to being released. The PREP pipeline did well on this collection,                     over 1-s windows of the z-scores of the robust channel
although some of the overall summary measures (described in the                       deviation. Because the deviation is always positive, it is usually
next section) were shifted slightly relative to other collections.                    not possible to obtain large negative z scores. However,
   The optional prepPipelineReport, which is designed to be                           this dataset shows a patch of four posterior channels with
run after prepPipeline, produces a summary of statistics and                          very low deviation. The signals from these channels appear
visualizations at each step. The reporting functions create                           flat relative to the other channels when viewed on a scroll
an HTML summary file that has a brief synopsis of the                                 2 VisLab/EEG-HDF5-Tools., (n.d.). Retrieved February 5, 2015, from https://

                                                                                      github.com/VisLab/EEG-HDF5-Tools

## 1 Description—BCI Challenge @ NER 2015 |Kaggle., (n.d.). Retrieved January 11,        3 The HDF Group—Information, Support, and Software., (n.d.). Retrieved


2015, from https://www.kaggle.com/c/inria-bci-challenge                               December 29, 2014, from http://www.hdfgroup.org.

Frontiers in Neuroinformatics | www.frontiersin.org                              10                                               June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                        Preprocessing EEG for large-scale analysis

 FIGURE 5 | Scalp map visualizations of noisy channel                     cause (c, correlation, x, noise, ?, RANSAC, s, low SNR). The three
 characteristics for a 64-channel Biosemi dataset produced by             columns correspond to the three stages in the robust reference
 the PREP reporting facility. Each graph indicates channel                procedure (original signal, after reference but before interpolation,
 positions by dots and labels only those channels found to be bad.        and final). Each row corresponds to a different measure (see text).
 In each case the channel label is followed by an indicator of            Color scales are consistent across the rows.

plot. While these channels do not fail the deviation criterion               The second row of Figure 5 shows the average of the
(|z-score|> 5), they fail both the correlation (c) and noisiness          largest (98-th percentile) absolute correlation of each channel
criteria (x). PREP identifies these channels as having low                with any other channel in 1-s windows. When channel signals
SNR (s) and designates them as unusable. In downstream                    contain a large common additive noise component, this value
iterations, PREP sets their deviation z score to zero, so                 will be very close to 1.0. However, the four noisy channels
they appear in green, but designates these channels as low                have a much lower maximum correlation with any other
SNR (s).                                                                  channel.

Frontiers in Neuroinformatics | www.frontiersin.org                  11                                               June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                        Preprocessing EEG for large-scale analysis

 FIGURE 6 | Examples of time measures available in the PREP                            corresponds to a value computed in a 4-s window. (C) Number of channels
 reporting facility. Graphs correspond to the data set of Figure 5. (A)                that failed the HF noise criterion. Each point corresponds to a value
 Number of channels that failed the channel correlation criterion as a function        computed in a 1-s window. (D) Voltage difference in microvolts between
 of time. Each point corresponds to a value computed in a 1-s window. (B)              average and robust reference as a function of time. Each point corresponds
 Number of channels that failed the RANSAC criterion. Each point                       to a data point in the dataset.

    The bad-by-correlation criterion requires that the channel                         The four channels with low SNR have a noisiness z score of
have a low correlation in a certain percentage of the windows                          around 15. In the final stage, PREP classifies the T7 edge channel
(1% for PREP defaults). The third row of Figure 5 shows                                as noisy. However, as the map color shows, this channel has a
the percentage of windows in which the channel was bad-by-                             noisiness z score very close to the borderline cutoff of 5.0.
correlation. The color scale goes from dark blue for 0% and                               In most cases, no bad channels remain after the PREP
saturates at deep red at 2% bad. The first map in row shows that                       pipeline has processed the data. However, occasionally an edge
the four channels are bad for at least 2% of the windows. The two                      channel will be on the borderline, usually through the correlation
red areas on the rim of the map are an artifact of the extrapolation                   or noisiness criterion. PREP provides additional visualizations
used for the color map and do not contain any channels.                                of the specific windows in which channels are bad to help
    The fourth row of Figure 5 shows the fraction of time that                         researchers understand the nature of these issues. Figures 6A–C
RANSAC projections poorly predict channel signals. Once PREP                           present examples of these visualizations. Each visualization
removes the reference along with common additive noise, such                           shows each window using a point. A + represents the original
unpredictability often comes more distinguishable. RANSAC                              signals (column 1 of Figure 5), a × represents the signals before
fails to predict channel F8 about 70% of the time. PREP adds                           interpolation but after referencing (column 2 of Figure 5), and an
this channel to its interpolation list for the final interpolation.                    o represents the final signal (column 3 of Figure 5). The vertical
Note that interpolation tends to represent channels on the edge                        axis displays the number of channels that fail the particular
of the cap less accurately than interior channels, and so PREP                         criterion. Each point on these graphs represents a window.
tends to detect borderline edge channels as bad more frequently                           Figure 6A shows the bad-by-correlation criterion. Most
than other channels. However, 70% is a very large percentage and                       windows have one or more channels failing the correlation
unlikely to represent a borderline event.                                              criterion. Figure 6B shows the bad-by-ransac criteria. We see that
    The final row represents the z score of the ratio of high                          T7 fails RANSAC in almost all windows before interpolation (the
frequency power (>50 Hz) and low frequency power (1-50 Hz).                            green ×s). Figure 6C shows the bad-by-HF-noise criterion. At

Frontiers in Neuroinformatics | www.frontiersin.org                               12                                                  June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                 Preprocessing EEG for large-scale analysis

 FIGURE 7 | Cumulative probability distribution of the maximum                   correlations of [original = 0.92; before interp = 0.86; final = 0.88]. (C)
 absolute correlation (i.e., 98th percentile) for each channel with other        64-channel Biosemi dataset of Figures 1B, 4. This dataset has mean max
 channels in 1-s time windows. (A) 32-channel Neuroscan dataset plotted          abs window correlations of [original = 0.89; before interp = 0.85; final =
 in Figure 3A. This dataset has mean max abs window correlations of              0.86] (D) A 64-channel Biosemi dataset with a large number of bad channels
 [original = 0.93; before interp = 0.85; final = 0.86]. (B) 32-channel           due to low correlation. This dataset has mean max abs window correlations
 Neuroscan dataset of Figure 3B. This dataset has mean max abs window            of [original = 0.79; before interp = 0.78; final = 0.87].

least four channels fail in nearly every window in the original                  32-channel Neuroscan dataset whose references were plotted
signal. However, four channels (P1, P3, POz, PO3) fail both                      in Figure 3A. This dataset is relatively clean. Although PREP
noisiness and correlation in the original signal, PREP designates                interpolated two channels, the correlation between the ordinary
them as unusable and removes them from further consideration.                    average reference and the robust average reference was 0.995.
Hence, they don’t appear in the plots as bad. The correlation                    Average referencing reduces the mean of the distribution from
and noisiness criteria use 1-s windows, while RANSAC uses 4-                     0.93 to 0.86. After interpolation the mean increases slightly to
s windows. Hence, Figure 6B appears to have fewer points than                    0.88. This dataset had already been mastoid referenced prior to
Figures 6A,C.                                                                    submission to our repository.
   Figure 6D shows the time course of the difference between the                     Figures 7B,C correspond to the 32-channel Neuroscan
ordinary average reference with no channel interpolation and the                 dataset of Figure 3B and the 64-channel Biosemi dataset
robust reference with channel interpolation. This shows a very                   of Figure 1B, respectively. Both datasets exhibit some low-
small difference between the two, indicating that the dataset is                 correlation channel windows before referencing, but referencing
relatively clean and does not have major issues. This result is in               brings the cumulative distributions in line with the cleaner data
clear contrast to the examples of the right column of Figure 3.                  of Figure 7A. Both of these datasets had a single very bad channel
   Referencing generally removes common additive noise, which                    whose low correlations with other channels is reflected by the left
usually reduces the overall maximum channel correlations.                        tail in the data before referencing. Figure 7D corresponds to a
Figure 7 presents a more detailed look at the cumulative                         64-channel Biosemi dataset that had 19 bad channels distributed
distributions of channel correlations before referencing, after                  over the headset. The mean of the distribution before any
referencing but before interpolation, and after final interpolation              referencing is 0.79. After referencing but before interpolation, the
for four example datasets. The distribution consists of the values               mean is 0.78. After bad channel interpolation, the mean becomes
of the 98th percentile of the maximum absolute correlation for                   0.87 and the cumulative correlation of this dataset was virtually
each channel in each window. Figure 7A corresponds to the                        indistinguishable from the others.

Frontiers in Neuroinformatics | www.frontiersin.org                         13                                                  June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                     Preprocessing EEG for large-scale analysis

   It should also be emphasized that the robust referencing                technique applied. The mastoid channels for this data collection
does not deal with any of the subject-generated artifacts such as          were relatively clean and gave robust deviations that were similar
muscle and eye movements. Bad epoch removal is not part of the             to those of robust referencing. However, both the original and the
referencing procedure. However, the reporting mechanism keeps              average reference had some significant outliers. The maximum
statistics over 1-s windows and researchers can easily use these           absolute correlation for mastoid referencing was higher than for
statistics to flag potentially bad segments.                               robust referencing.
                                                                               Figure 8B shows N32, which was referenced to the mastoids
Summary Measures                                                           during acquisition. The mastoid references show a distinctly
                                                                           higher maximum correlation and the robust deviations are more
One goal of the PREP pipeline is to produce quick summary                  widely spread. Figure 8C shows N40, the shooter collection
measures that allow analysts to determine quickly whether                  that was referenced to one of the mastoids during acquisition.
a particular dataset might have issues. We have developed                  This data collection was more noisy than those datasets
several useful heuristics for detecting issues in the data. We             acquired under more controlled laboratory conditions. The
provide individual dataset and collection summaries that allow             robust reference values are nicely clustered, while the deviations
researchers to pinpoint issues in large datasets and dataset               for mastoid referenced datasets are widely spread. Both N32 and
collections. The runStatistics reads a collection of processed             N40 were referenced during acquisition, so unreferenced original
datasets and creates a statistics structure and an issues report.          data wasn’t available for comparison.
The criteria we currently use to flag datasets with serious issues             Figure 8D shows the C64 motor imagery collection available
include:                                                                   on Physionet. The documentation for this dataset did not specify
                                                                           the referencing status of the raw data, so we label the data
• Robust referencing does not move the mean of the median
                                                                           as C64-org. However, the statistics are consistent with mastoid
  max channel correlation closer to [0.80, 0.91] if not initially
                                                                           referencing. There is a considerable spread in both average
  in the interval.
                                                                           referencing (C64-ave) and the original referencing (C64-org)
• The mean of the max channel correlation is above 0.91 and
                                                                           when compared with robust referencing (C64-rob). Compare the
  the median of the max channel correlation is greater than 0.95
                                                                           scales on the four plots.
  after robust referencing.
                                                                               Figure 9 shows similar information in a scaled format for
• Robust referencing interpolated more than 25% of the
                                                                           comparison across the collections. The shapes correspond to
  reference channels.
                                                                           specific data collections, while the colors correspond to the type
The createCollectionStatistics function takes a list of files as           of reference. The horizontal axes show the mean maximum
input and produces a statistical collection summary. The                   channel correlation as in Figure 8. The vertical axis shows the
showNoisyStatitics function produces summary visualizations                robust channel deviation ratio. If D is a c × w array containing
for the collection from the statistical summary. The                       the 0.7413 times the interquartile ranges of data in w windows
runCollectionComparison script compares collection summary                 for c channels, the robust deviation ratio is the robust standard
statistics across collections and produces summary graphics                deviation of D divided by the median of D. Figure 9 represents
similar to those of Figures 8, 9.                                          each data set by the overall median of this ratio.
   PREP provides several other functions to show additional                    Figure 9A shows a composite of all of the datasets from the
visualizations of the collection as a whole and in the context             four collections using the same color and plotting scheme as in
of other collections. Two measures used throughout are the                 Figure 8. The inset in Figure 9A shows the overall collection
maximum absolute correlation and the robust window deviation.              medians. Figures 9B–E show the individual plots for B64, N32,
Both are window measures. If a dataset consists of c channels              N40, and C64, respectively. The robust referencing (shown in
and w windows (1-s by default), both measures are c × w arrays.            black) is better clustered with fewer outliers and overlaps well
The maximum absolute correlation holds the maximum absolute                among the four collections.
value of the correlation of each channel with other channels in the            To summarize:
window, while the robust window deviation is 0.7413 times the
interquartile range of the channel in the window. Two summary              • Mastoid referencing has very different statistics than either
measures of the dataset are the overall mean of the maximum                  average referencing or robust referencing. The mean max
absolute correlation and the overall median of the robust window             window correlation is generally higher and the SDR/MED
deviation.                                                                   ratios of deviation are generally lower in mastoid referencing.
   Figure 8 compares these two summary measures for different              • Robust referencing and averaging referencing have similar
referencing schemes for four of the data collections described at            statistics, provided that there are no extremely bad channels.
the beginning of Section Reporting and Some Example Results.               • Comparisons of robust referencing across collections show no
Figure 8A shows B64, which included mastoid channels and was                 statistical differences in the correlation or ratio measure and
initially unreferenced (B64-org). We referenced this collection              some difference in channel deviation measure.
by averaging the mastoids (B64-mas) and by calculating the                 • Performing a mastoid reference initially and then later re-
average of the EEG channels (B64-ave). We compared this to the               referencing using either average or robust reference produces
result of the robust referencing procedure (B64-rob). Each point             essentially the same results as if no mastoid referencing had
on the graph represents a dataset with a different referencing               been done.

Frontiers in Neuroinformatics | www.frontiersin.org                   14                                           June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                         Preprocessing EEG for large-scale analysis

 FIGURE 8 | Mean max absolute window correlation vs. median robust                    shapes outlined in red represent overall medians for the corresponding data
 window channel deviation for different referencing schemes. Each                     collections. (A) B64 is an 18 subject 64-channel dataset (circles). (B) N32 is
 unfilled point represents a data set. Blue points correspond to data that was        an 80 session 40 subject driving simulation using a 32-channel Neuroscan
 originally unreferenced or whose original reference status is unknown. Green         headset (squares). (C) N40 is a 14-subject 126 session data collection
 points correspond to mastoid referenced datasets, and gray points                    acquired using a 40-channel Neuroscan headset (up triangles). (D) C64 is a
 correspond to average referenced datasets. Black points correspond to                109-subject 1526 session data collection acquired using a 64-channel
 datasets after robust referencing with channel interpolation. The large solid        BCI2000 headset (down triangles).

• The order of performing mastoid referencing relative to                             (a.) Adding Gaussian noise with an amplitude 8 times channel
  filtering and line noise removal makes essentially no                                    standard deviation.
  difference.                                                                         (b.) Lowering (to one-tenth) amplitude, simulating a weak
                                                                                           electrical connection.
Again, we emphasize that these statements only hold true when
                                                                                      (c.) Temporally shuffling the data and making the channel
all arithmetic is done in double precision with no intervening
                                                                                           maximally uncorrelated with other channels while having
conversions.
                                                                                           the same amplitude.
                                                                                      (d.) Replacing the data in two channels of the session by
                                                                                           amplitude-normalized copies of a single, highest amplitude
Other Tests                                                                                (often eye or muscle-dominated), channel selected from
                                                                                           another dataset repeated or trimmed to the length of the
Tests of Bad Channel Detection with Synthetic
                                                                                           current session. This made the two channels fully correlated,
Data                                                                                       simulating the worst-case scenario where an external noise
In order to evaluate the accuracy of the noisy channel detection                           source produces highly correlated noisy channels with no
procedure that underpins the robust reference, we applied                                  change in signal amplitude.
findNoisyChannels to datasets with synthetically generated noisy
channels. To generate noisy channels, we selected raw data from                       Table 2 shows the number of channels containing different types
five sessions of the 32-channel Neuroscan collection, high-pass                       of synthetic noise.
filtered at 1 Hz and removed line noise. These datasets had no                           We then applied our noisy channel detection to the modified
visibly noisy channels, and the noisy channel detection algorithm                     data from these five sessions after the data had been high-
did not flag any bad channels. We then introduced a number of                         passed filtered at 1 Hz and line noise removed. Table 3 shows
noisy channels into each dataset using the following methods:                         a comparison of the channels detected by the pipeline as noisy

Frontiers in Neuroinformatics | www.frontiersin.org                              15                                                     June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                   Preprocessing EEG for large-scale analysis

 FIGURE 9 | Mean max absolute window correlation vs. the median                    points represent average referenced datasets. Black points represent
 of the robust window deviation ratio for four collections. Each                   robust referenced datasets with channel interpolation. (A) An overplotting
 unfilled symbol represents a data set in a collection. The collections are        of all datasets. The inset displays the collection medians. (B) B64 is an
 distinguished by shape: circle (B64) square (N32), up triangle (N40), and         18 subject 64-channel dataset. (C) N32 is an 80 session 40 subject
 down triangle (C64). The corresponding filled symbols, also outlined in           driving simulation using a 32-channel Neuroscan headset. (D) N40 is a
 red, give the median of the statistic for that collection. Blue points            14-subject 126 session data collection acquired using a 40-channel
 represent data that was originally unreferenced or whose reference is             Neuroscan headset. (E) C64 is a 109-subject 1526 session data
 unknown. Green points represent mastoid referenced datasets, and gray             collection acquired using a 64-channel BCI2000 headset.

to the simulated ground truth. The findNoisyChannels detection                     Effect of Pipeline on Downstream Calculations
function had a high (81%) sensitivity [true positive rate =                        To test the effect of filtering and referencing on downstream
TP/(TP + NP)] and a high (97%) specificity [true negative rate =                   applications, we looked two simple classification problems:
TN/(TN + FP)].                                                                     single-subject (SS) classification and leave-one-subject-out
   We also compared the detection performance of PREP                              (LOSO) classification for the 18-subject 64-channel Biosemi
with pop_rejchan function available in EEGLAB package. We                          data collection described above. The experiment uses a visual
individually tried all three measures for noisy channel detection                  oddball paradigm. The datasets consist of 30–35 target events
available for this function (Kurtosis, Probability, and Spectrum)                  and roughly seven times the number of non-target events. The
as shown in Table 4. In all cases this function did not detect                     datasets were epoched into 1-s epochs.
most of simulated ground truth noisy channels and had a                               For these tests, we used two well-known classifiers: linear
poor (7% or less) sensitivity (compared to 81% or higher for                       discriminant analysis (LDA) and hierarchical discriminant
PREP).                                                                             analysis (HDCA) (Marathe et al., 2014). For LDA, the features

Frontiers in Neuroinformatics | www.frontiersin.org                           16                                                  June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                                    Preprocessing EEG for large-scale analysis

TABLE 2 | Number of channels containing different types of                                               drawn samples (30 samples from each class). The test set from
synthetically-generated noise for noisy channel detection tests.                                         each subject also consisted of 60 samples (30 samples from each
Session         Noisy       Gaussian         Low             Temporally          Fully correlated
                                                                                                         class) at random. Each test sample was classified by majority vote
            channels         noise         amplitude             shuffled             noise
                                                                                                         of the classifiers built from the other subjects. The tests are the
                                                                                                         average of 10 repeats.
5                7             3                 1                  1                   2                    Table 5 shows the results of the tests. The table indicates
14               7             3                 1                  1                   2                the complicated relationships between filtering, referencing, and
30               8             4                 1                  1                   2                dimension reduction. Referencing generally improves the results.
31               10            5                 1                  2                   2                For example, the AUC for SS LDA goes from 56.3 to 66.0 for
68               10            5                 1                  2                   2                robust referencing with a 1 Hz high pass filter. The AUC goes
                                                                                                         from 69.6 to 71.3 for LOSO. The results for 0.3 Hz high-pass
All datasets had 32 channels and were taken from the N32 collection.
                                                                                                         filtering are similar, but the AUCs are generally lower.
                                                                                                             HDCA also shows some improvement with robust
TABLE 3 | Comparison between detected and simulated ground-truth                                         referencing, particularly for LOSO. However, HDCA appears to
noisy channels out of 160 channels total.                                                                be very sensitive to the selection of high-pass filter cutoff, doing
                                                                                                         much better for a high-pass cutoff of 1 Hz than a high-pass cutoff
Session           Noisy             True             False                True           False
                                                                                                         of 0.3 Hz. HDCA fails for robust referencing without PCA to
                channels        positive          positive              negative        negative
                                                                                                         remove linearly dependent channels. Users should be aware of
                                    (TP)             (FP)                 (TN)              (FN)
                                                                                                         this when applying algorithms that require matrices to be of
5                     7               5                0                    25                2          full rank.
14                    7               5                0                    25                2              The results illustrate the importance of testing algorithms with
30                    8               8                0                    24                0          different filtering strategies and of not committing to a filtering
31                    10              8                2                    20                2
                                                                                                         cutoff during preprocessing.
68                    10              8                1                    21                2
                                                                                                             A concern about average/robust referencing for P300 analysis
                                                                                                         is that it removes a portion of the signal common to all channels
Total                 42             34                3                  115                 8          that is not noise, but neural signal. To test this, we applied LDA
                                                                                                         with PCA reduction to dimension 20 to the robust reference
                                                                                                         signal and to the average of the mastoids in the unreferenced
TABLE 4 | Comparison between noisy channel detection performance of
                                                                                                         signal. We found that SS LDA classification on the above data
EEGLAB pop_rejchan with different options and the detection
performance of PREP pipeline.                                                                            collection using only the robust reference signal as a feature
                                                                                                         gives an AUC of 77.9 when the signal is filtered at 0.3 or at
Detection          True       False        True            False        Sensitivity Specificity          1 Hz. This result indicates that although it may be noisy, the
method           positive positive negative negative                                                     reference signal contains information about the task and may be
                     (TP)     (FP)         (TN)            (FN)                                          useful as an additional feature in downstream machine learning
                                                                                                         tasks.
PREP                  34        3           115              8             81%           97%
                                                                                                             There is also a commonly held belief that, because their
pop_rejchan           0         5           113             42              0%           96%
                                                                                                         placement, mastoids do not contain as much neural signal and
(kurtosis)
                                                                                                         therefore better capture additive common noise. To test this idea,
pop_rejchan           3         0           118             39              7%          100%
(probability)
                                                                                                         we applied LDA after PCA (dimension 20) to the single time
pop_rejchan           0         0            0              42              0%          100%
                                                                                                         series that is the average of the two mastoids. The mastoid signals
(spectrum)                                                                                               high-pass filtered gave a single subject AUC of 82.6 when filtered
                                                                                                         at 0.3 Hz and 82.4 when filtered at 1 Hz. The results from Table 5
                                                                                                         did not include mastoid channels.
consisted of vectors of length 64 × 512 = 32, 768. LDA + PCA                                                 As the results of Table 5 show, filtering and referencing
uses PCA on each subject to reduce the feature vector dimension                                          can affect downstream analysis in unpredictable ways. HDCA
to 50. HDCA divides an epoch into sub windows of 1/8 s,                                                  is particularly sensitive to the filtering frequency both in SS
resulting in feature vectors of size 64 × 64. HDCA-PCA reduces                                           and across-subject classification. The results also show that the
the channel numbers to 45 from 64 in order to remove linear                                              mastoid electrodes carry important information, as does the
dependencies between channels due to interpolated channels.                                              reference signal. This particular data collection had very clean
Thus, the feature vectors are 45 × 64 = 2880.                                                            mastoid recordings. However, for large-scale cross-collection
   The SS classification tests randomly select 30 non-target and                                         analysis, mastoid references may not be available or may

## 30 target events and run the classification test with 54 training                                        be unreliable. The PREP pipeline stores the robust average

samples and six test samples. The results were the average of                                            reference of the raw signal in the EEG structure in the field
repeating the process 50 times.                                                                          EEG.etc.noiseDetection.referenceSignal as part of its reporting.
   The LOSO voting classification test uses each of the 18 subjects                                      Users can add the signal back in and reference to the mastoids
as the test subject. For each test subject, we built classifiers from                                    or use the information for feature augmentation if desired.
the other 17 subjects using balanced training sets of 60 randomly                                        However, as shown by Figures 8, 9, it is important to use

Frontiers in Neuroinformatics | www.frontiersin.org                                                 17                                            June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                                     Preprocessing EEG for large-scale analysis

TABLE 5 | Effect of referencing, filtering, and dimension reduction on classification accuracy for the 18-subject 64-channel Biosemi visual oddball
experiment.

Signal type                                                                                         Classifier

                                        LDA                            LDA + PCA(50 dim.)                               HDCA                             HDCA + PCA(45 ch.)

                               SS              LOSO                 SS                  LOSO                     SS              LOSO                 SS                 LOSO

HP 0.3 Hz                     56.8              68.5               86.8                  74.6                    75.5             71.6               75.8                 77.9
HP 1.0 Hz                     56.3              69.6               87.3                  75.7                    90.7             82.2               91.1                 84.6
HP 0.3 Hz + RR                63.5              69.5               89.3                  78.1                    fail              fail              78.5                 79.3
HP 1.0 Hz + RR                66.0              71.3               90.5                  79.1                    fail              fail              91.7                 86.5

Values are reported as AUC. SS, single subject classification; LOSO, leave-one-subject-out classification; RR, robust referencing with channel interpolation.

a consistent referencing method when doing multi-collection                                     and white noise. FASTER is optimized for ERP analyses. TAPEEG
analysis.                                                                                       (Hatz et al., 2015) combines several automated procedures
                                                                                                from Fieldtrip and FASTER with additional special-purpose
                                                                                                functions in order to detect bad channels, bad epochs, and
Discussion                                                                                      bad ICA activations. DETECT (Lawhern et al., 2013) uses
                                                                                                machine-learning techniques based on auto-regressive features
Raw data often requires extensive curation and identification                                   to identify artifacts of various types, including eye movements,
in order to be usable for analysis. In addition, preprocessing                                  jaw clenching and other muscle artifacts. Safieddine et al. (2012)
steps can be quite computationally intensive. A key step for                                    have proposed muscle artifact removal techniques based on ICA
mining EEG across large collections is to develop a standardized                                and on EMD (empirical mode decomposition). Kothe et al. have
preprocessing pipeline that allows researchers to perform a                                     proposed Artifact Subspace Reconstruction (ASR), a method that
variety of analyses without reference to the raw data. Such a                                   removes high-variance artifacts from a dataset by comparison to
pipeline can provide the basis for sharing data across laboratories                             a relatively artifact-free data segment (Mullen et al., 2013). ASR
and could be the starting point for EEG repository and API efforts                              is capable of running online in real time.
such as HeadIT (headit.org), COINS (Scott et al., 2011), GNode                                      The difficulty with adopting any of the artifact removal
(Sobolev et al., 2014), and EEGBase (Moučekk et al., 2014).                                    pipelines as a preprocessing standard is that each makes
    EEG preprocessing has generally focused on bad                                              processing decisions that may preclude use of the data across the
channel/epoch identification and removal. Methods/pipelines                                     full spectrum of applications. The goal of PREP is to perform
for EEG preprocessing often assume referencing and high pass                                    just enough preprocessing to make the data usable for automated
filtering as a starting point for processing and seldom document                                processing by normalizing data statistics across collections. PREP
these early steps in any detail. This work has demonstrated                                     accomplishes this task by a careful application of line noise
that systematic early-stage identification and interpolation of                                 removal, bad channel detection, and referencing. PREP defers
channels with “non-EEG” behavior is important for normalizing                                   high-pass filtering to downstream processes because filtering is
EEG statistics across data collections. Processing methods that                                 a low-cost operation, and many analyses are sensitive to the exact
interpolate channels should keep a record of these channels                                     choice of filters. The data resulting from the PREP pipeline shows
with the data, since many downstream analysis algorithms                                        more uniform statistical behavior across a variety of headsets
assume that the channel data is linearly independent. The                                       and experimental paradigms. Thus, PREP data provides a solid
PREP pipeline keeps a complete record of the interpolation,                                     foundation for building large-scale EEG repositories. Users can
algorithm parameters, and signal statistical characteristics in                                 download the PREP pipeline as freely-available MATLAB library
the EEG.etc.noiseDetection structure and stores this structure                                  from http://eegstudy.org/prepcode. Users should also have the
as a separate HDF5 file for use by other tools. One key design                                  MATLAB Signal Processing Toolbox.
decision for PREP was to defer the selection of high-pass filter
to downstream users in order to maximize the usefulness of
PREP’ed data across applications.                                                               Acknowledgments
    A number of pipeline-type toolboxes for artifact detection
and removal are available as EEGLAB plugins, each addressing                                    The authors wish to gratefully acknowledge our many
a particular preprocessing aspect. ADJUST (Mognon et al.,                                       collaborators on the CAN-CTA project, especially Dave Hairston,
2011) uses ICA to remove features associated with various                                       Vernon Lawhern, and Scott Kerick of the Army Research
stereotypical artifacts, particularly eye blinks, eye movements,                                Laboratory, CT Lin, Tzyy-Ping Jung, Chun-Hsiang Chuang, and
and discontinuities. The FASTER pipeline (Nolan et al., 2010)                                   Jung-Tai King of National Chiao Tung University, as well as
uses a combination of statistical thresholding and ICA to identify                              Tony Johnson and Michael Dunkel of DCS Corporation. Cassidy
and remove contaminated channels and bad epochs, particularly                                   Matousek developed the graphical user interface for the PREP
those associated with eye movements, muscle artifacts, trends,                                  EEGLAB plugins. Vicente Andrade and Jeremy Cockfield wrote

Frontiers in Neuroinformatics | www.frontiersin.org                                       18                                                        June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                                     Preprocessing EEG for large-scale analysis

the HDF5 conversion functions. The research was sponsored                                       not be interpreted as representing the official policies, either
by the Army Research Laboratory and was accomplished under                                      expressed or implied, of the Army Research Laboratory or
Cooperative Agreement Number W911NF-10-2-0022 and                                               the U.S Government. The U.S Government is authorized to
NIH grant 1R01MH084819-03. The views and the conclusions                                        reproduce and distribute reprints for Government purposes
contained in this document are those of the authors and should                                  notwithstanding any copyright notation herein.

References                                                                                      Liao, L.-D., Lin, C.-T., McDowell, K., Wickenden, A. E., Gramann, K.,
                                                                                                    Jung, T.-P., et al. (2012). Biosensor technologies for augmented brain-
Acunzo, D. J., MacKenzie, G., and van Rossum, M. C. W. (2012). Systematic biases                    computer interfaces in the next decades. Proc. IEEE, 100, 1553–1566. doi:
   in early ERP and ERF components as a result of high-pass filtering. J. Neurosci.                 10.1109/JPROC.2012.2184829
   Methods 209, 212–218. doi: 10.1016/j.jneumeth.2012.06.011                                    Marathe, A. R., Ries, A. J., and McDowell, K. (2014). Sliding HDCA: single-
Barnett, L., and Seth, A. K. (2011). Behaviour of Granger causality under filtering:                trial EEG classification to overcome and quantify temporal variability. IEEE
   theoretical invariance and practical application. J. Neurosci. Methods 201,                      Trans. Neural Syst. Rehabil. Eng. 22, 201–211. doi: 10.1109/TNSRE.2014.23
   404–419. doi: 10.1016/j.jneumeth.2011.08.010                                                     04884
Chuang, C.-H., Ko, L.-W., Jung, T.-P., and Lin, C.-T. (2014a). Kinesthesia                      Margaux, P., Emmanuel, M., Sébastien, D., Olivier, B., and Jérémie, M.
   in a sustained-attention driving task. Neuroimage 91, 187–202. doi:                              (2012). Objective and subjective evaluation of online error correction
   10.1016/j.neuroimage.2014.01.015                                                                 during P300-based spelling. Adv. Hum. Comput. Interact. 2012:e578295. doi:
Chuang, C.-H., Ko, L.-W., Lin, Y.-P., Jung, T.-P., and Lin, C.-T. (2014b).                          10.1155/2012/578295
   Independent component ensemble of EEG for brain-computer                                     Mitra, P., and Bokil, H. (2007). Observed Brain Dynamics, 1st Edn. Oxford; New
   interface. IEEE Trans Neural Syst. Rehabil. Eng. 22, 230–238. doi:                               York: Oxford University Press. doi: 10.1093/acprof:oso/9780195178081.001.
   10.1109/TNSRE.2013.2293139                                                                       0001
Chuang, S.-W., Ko, L.-W., Lin, Y.-P., Huang, R.-S., Jung, T.-P., and Lin, C.-                   Mitra, P. P., and Pesaran, B. (1999). Analysis of dynamic brain imaging data.
   T. (2012). Co-modulatory spectral changes in independent brain processes                         Biophys. J. 76, 691–708. doi: 10.1016/S0006-3495(99)77236-X
   are correlated with task performance. Neuroimage 62, 1469–1477. doi:                         Mognon, A., Jovicich, J., Bruzzone, L., and Buiatti, M. (2011). ADJUST: an
   10.1016/j.neuroimage.2012.05.035                                                                 automatic EEG artifact detector based on the joint use of spatial and temporal
Essl, M. M., and Rappelsberger, P. (1998). EEG cohererence and reference signals:                   features. Psychophysiology 48, 229–240. doi: 10.1111/j.1469-8986.2010.01061.x
   experimental results and mathematical explanations. Med. Biol. Eng. Comput.                  Mouček, R., Ježek, P., Vařeka, L., Řondík, T., Brůha, P., Papež, V., et al. (2014).
   36, 399–406. doi: 10.1007/BF02523206                                                             Software and hardware infrastructure for research in electrophysiology. Front.
Fischler, M. A., and Bolles, R. C. (1981). Random sample consensus: a paradigm for                  Neuroinform. 8:20. doi: 10.3389/fninf.2014.00020
   model fitting with applications to image analysis and automated cartography.                 Mullen, T. (2012). NITRC: CleanLine: Tool/Resource Inf o. Available online at:
   Commun. ACM 24, 381–395. doi: 10.1145/358669.358692                                              http://www.nitrc.org/projects/cleanline (Accessed March 22, 2015).
Goldberger, A. L., Amaral, L. A. N., Glass, L., Hausdorff, J. M., Ivanov, P. C., Mark,          Mullen, T., Kothe, C., Chi, Y. M., Ojeda, A., Kerth, T., Makeig, S., et al. (2013).
   R. G., et al. (2000). PhysioBank, physiotoolkit, and physionet components                        Real-time modeling and 3D visualization of source dynamics and connectivity
   of a new research resource for complex physiologic signals. Circulation 101,                     using wearable EEG. Conf. Proc. IEEE Eng. Med. Biol. Soc. 2013, 2184–2187.
   e215–e220. doi: 10.1161/01.CIR.101.23.e215                                                       doi: 10.1109/EMBC.2013.6609968
Gross, J., Baillet, S., Barnes, G. R., Henson, R. N., Hillebrand, A., Jensen, O., et al.        Nolan, H., Whelan, R., and Reilly, R. B. (2010). FASTER: fully automated statistical
   (2013). Good practice for conducting and reporting MEG research. Neuroimage                      thresholding for EEG artifact rejection. J. Neurosci. Methods 192, 152–162. doi:
   65, 349–363. doi: 10.1016/j.neuroimage.2012.10.001                                               10.1016/j.jneumeth.2010.07.015
Hairston, W. D., Whitaker, K. W., Ries, A. J., Vettel, J. M., Bradford, J.                      Ortiz-Rosario, A., and Adeli, H. (2013). Brain-computer interface technologies:
   C., Kerick, S. E., et al. (2014). Usability of four commercially-oriented                        from signal to action. Rev. Neurosci. 24, 537–552. doi: 10.1515/revneuro-
   EEG systems. J. Neural Eng. 11, 046018. doi: 10.1088/1741-2560/11/4/                             2013-0032

## 046018                                                                                       Perrin, F., Pernier, J., Bertrand, O., and Echallier, J. F. (1989). Spherical splines

Hatz, F., Hardmeier, M., Bousleiman, H., Rüegg, S., Schindler, C., and Fuhr, P.                     for scalp potential and current density mapping. Electroencephalogr. Clin.
   (2015). Reliability of fully automated versus visually controlled pre- and post-                 Neurophysiol. 72, 184–187. doi: 10.1016/0013-4694(89)90180-6
   processing of resting-state EEG. Clin. Neurophysiol. 126, 268–274. doi: 10.1016/             Ries, A. J., Touryan, J., Vettel, J., McDowell, K., and Hairston, W. D. (2014).
   j.clinph.2014.05.014                                                                             A comparison of electroencephalography signals acquired from conventional
Hu, S., Stead, M., Dai, Q., and Worrell, G. A. (2010). On the recording                             and mobile systems. J. Neurosci. Neuroeng. 3, 10–20. doi: 10.1166/jnsne.20
   reference contribution to EEG correlation, phase synchorony, and                                 14.1092
   coherence. IEEE Trans. Syst. Man Cybern. B Cybern. 40, 1294–1304. doi:                       Rousselet, G. A. (2012). Does filtering preclude us from studying ERP time-
   10.1109/TSMCB.2009.2037237                                                                       courses? Front. Psychol. 3:131. doi: 10.3389/fpsyg.2012.00131
Keil, A., Debener, S., Gratton, G., Junghöfer, M., Kappenman, E. S., Luck, S. J.,               Safieddine, D., Kachenoura, A., Albera, L., Birot, G., Karfoul, A., Pasnicu, A.,
   et al. (2014). Committee report: publication guidelines and recommendations                      et al. (2012). Removal of muscle artifact from EEG data: comparison between
   for studies using electroencephalography and magnetoencephalography.                             stochastic (ICA and CCA) and deterministic (EMD and wavelet-based)
   Psychophysiology 51, 1–21. doi: 10.1111/psyp.12147                                               approaches. EURASIP J. Adv. Signal Process. 2012, 127. doi: 10.1186/1687-6180-
Kerick, S. E., Hatfield, B. D., and Allender, L. E. (2007). Event-related cortical                  2012-127
   dynamics of soldiers during shooting as a function of varied task demand.                    Schalk, G., McFarland, D. J., Hinterberger, T., Birbaumer, N., and Wolpaw, J. R.
   Aviat. Space Environ. Med. 78(Suppl. 5), B153–B164. Available online                             (2004). BCI2000: a general-purpose brain-computer interface (BCI) system.
   at:       http://www.ingentaconnect.com/content/asma/asem/2007/00000078/                         IEEE Trans. Biomed. Eng. 51, 1034–1043. doi: 10.1109/TBME.2004.827072
   A00105s1/art00024?token=00571dd86a5569be709d867232d45232b6d2438384                           Scott, A., Courtney, W., Wood, D., De la Garza, R., Lane, S., Wang, R.,
   25749665676553568293c62207d673f582f6bb060b80e                                                    et al. (2011). COINS: an innovative informatics and neuroimaging tool
Kothe, C. A., and Makeig, S. (2013). BCILAB: a platform for brain-computer                          suite built for large heterogeneous datasets. Front. Neuroinform. 5:33. doi:
   interface development. J. Neural Eng. 10, 056014. doi: 10.1088/1741-                             10.3389/fninf.2011.00033
   2560/10/5/056014                                                                             Sobolev, A., Stoewer, A., Leonhardt, A., Rautenberg, P. L., Kellner, C. J., Garbers, C.,
Lawhern, V., Hairston, W. D., and Robbins, K. (2013). DETECT: a MATLAB                              et al. (2014). Integrated platform and API for electrophysiological data. Front.
   toolbox for event detection and identification in time series, with                              Neuroinform. 8:32. doi: 10.3389/fninf.2014.00032
   applications to artifact detection in eeg signals. PLoS ONE 8:e62944. doi:                   Tanner, D., Morgan-Short, K., and Luck, S. J. (2015). How inappropriate high-pass
   10.1371/journal.pone.0062944                                                                     filters can produce artifactual effects and incorrect conclusions in ERP studies

Frontiers in Neuroinformatics | www.frontiersin.org                                        19                                                       June 2015 | Volume 9 | Article 16

---

Bigdely-Shamlo et al.                                                                                                          Preprocessing EEG for large-scale analysis

   of language and cognition. Psychophysiology. doi: 10.1111/psyp.12437. [Epub         Conflict of Interest Statement: The authors declare that the research was
   ahead of print].                                                                    conducted in the absence of any commercial or financial relationships that could
Vanrullen, R. (2011). Four common conceptual fallacies in mapping the                  be construed as a potential conflict of interest.
   time course of recognition. Percept. Sci. 2:365. doi: 10.3389/fpsyg.2011.

## 00365                                                                               Copyright © 2015 Bigdely-Shamlo, Mullen, Kothe, Su and Robbins. This is an open-

Widmann, A., and Schröger, E. (2012). Filter effects and filter artifacts              access article distributed under the terms of the Creative Commons Attribution
   in the analysis of electrophysiological data. Front. Psychol. 3:233. doi:           License (CC BY). The use, distribution or reproduction in other forums is permitted,
   10.3389/fpsyg.2012.00233                                                            provided the original author(s) or licensor are credited and that the original
Widmann, A., Schröger, E., and Maess, B. (2014). Digital filter design for             publication in this journal is cited, in accordance with accepted academic practice.
   electrophysiological data – a practical approach. J. Neurosci. Methods. doi:        No use, distribution or reproduction is permitted which does not comply with these
   10.1016/j.jneumeth.2014.08.002                                                      terms.

Frontiers in Neuroinformatics | www.frontiersin.org                               20                                                     June 2015 | Volume 9 | Article 16

---