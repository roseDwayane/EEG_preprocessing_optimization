---
citation_key: "GabardDurnamEtAl2018"
title: "The Harvard Automated Processing Pipeline for Electroencephalography (HAPPE): Standardized Processing Software for Developmental and High-Artifact Data"
authors: "Laurel J. Gabard-Durnam; Adriana S. Méndez Leal; Carol L. Wilkinson; April R. Levin"
year: 2018
doi: "10.3389/fnins.2018.00097"
arxiv_id: ""
journal: "Frontiers in Neuroscience"
source: "publisher PDF [user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 5.0
cluster: "eeg_preprocessing_expert"
pdf_file: "full_pdf/Gabard-Durnam2018.pdf"
---

# The Harvard Automated Processing Pipeline for Electroencephalography (HAPPE): Standardized Processing Software for Developmental and High-Artifact Data

**Authors**: Laurel J. Gabard-Durnam, Adriana S. Méndez Leal, Carol L. Wilkinson, April R. Levin
**Year**: 2018
**Journal/Venue**: Frontiers in Neuroscience
**DOI**: [10.3389/fnins.2018.00097](https://doi.org/10.3389/fnins.2018.00097)

> **Screening**: Tier 1 · composite 5.0 · cluster `eeg_preprocessing_expert` · HAPPE pipeline — canonical automated pipeline, direct comparison.

---

## Full Text (extracted from PDF)

TECHNOLOGY REPORT
                                                                                                                                         published: 27 February 2018
                                                                                                                                       doi: 10.3389/fnins.2018.00097

                                            The Harvard Automated Processing
                                            Pipeline for Electroencephalography
                                            (HAPPE): Standardized Processing
                                            Software for Developmental and
                                            High-Artifact Data
                                            Laurel J. Gabard-Durnam 1*, Adriana S. Mendez Leal 1 , Carol L. Wilkinson 1 and
                                            April R. Levin 1,2
                                            1
                                              Laboratories of Cognitive Neuroscience, Division of Developmental Medicine, Boston Children’s Hospital, Harvard Medical
                                            School, Harvard University, Boston, MA, United States, 2 Department of Neurology, Boston Children’s Hospital, Boston, MA,
                         Edited by:
                                            United States
                    Arnaud Delorme,
     UMR5549 Centre de Recherche
Cerveau et Cognition (CerCo), France
                                            Electroenchephalography (EEG) recordings collected with developmental populations
                         Reviewed by:
                                            present particular challenges from a data processing perspective. These EEGs have a
                       Fabrizio De Carli,
     Istituto di Bioimmagini e Fisiologia   high degree of artifact contamination and often short recording lengths. As both sample
                  Molecolare (CNR), Italy   sizes and EEG channel densities increase, traditional processing approaches like manual
                     Andrey R. Nikolaev,
                    KU Leuven, Belgium
                                            data rejection are becoming unsustainable. Moreover, such subjective approaches
                       Camillo Porcaro,     preclude standardized metrics of data quality, despite the heightened importance of such
  Istituto di Scienze e Tecnologie della
                                            measures for EEGs with high rates of initial artifact contamination. There is presently
          Cognizione (ISTC) - CNR, Italy
                            Andras Eke,     a paucity of automated resources for processing these EEG data and no consistent
       Semmelweis University, Hungary       reporting of data quality measures. To address these challenges, we propose the Harvard
                  *Correspondence:          Automated Processing Pipeline for EEG (HAPPE) as a standardized, automated pipeline
             Laurel J. Gabard-Durnam
    laurel.gabarddurnam@gmail.com;
                                            compatible with EEG recordings of variable lengths and artifact contamination levels,
                laurel.gabard-durnam        including high-artifact and short EEG recordings from young children or those with
               @childrens.harvard.edu
                                            neurodevelopmental disorders. HAPPE processes event-related and resting-state EEG
                                            data from raw files through a series of filtering, artifact rejection, and re-referencing steps
                    Specialty section:
          This article was submitted to     to processed EEG suitable for time-frequency-domain analyses. HAPPE also includes a
               Brain Imaging Methods,       post-processing report of data quality metrics to facilitate the evaluation and reporting
                a section of the journal
             Frontiers in Neuroscience      of data quality in a standardized manner. Here, we describe each processing step in
         Received: 02 October 2017
                                            HAPPE, perform an example analysis with EEG files we have made freely available, and
        Accepted: 06 February 2018          show that HAPPE outperforms seven alternative, widely-used processing approaches.
        Published: 27 February 2018
                                            HAPPE removes more artifact than all alternative approaches while simultaneously
                              Citation:
                                            preserving greater or equivalent amounts of EEG signal in almost all instances. We also
Gabard-Durnam LJ, Mendez Leal AS,
Wilkinson CL and Levin AR (2018) The        provide distributions of HAPPE’s data quality metrics in an 867 file dataset as a reference
       Harvard Automated Processing         distribution and in support of HAPPE’s performance across EEG data with variable artifact
  Pipeline for Electroencephalography
   (HAPPE): Standardized Processing
                                            contamination and recording lengths. HAPPE software is freely available under the terms
      Software for Developmental and        of the GNU General Public License at https://github.com/lcnhappe/happe.
                     High-Artifact Data.
                Front. Neurosci. 12:97.     Keywords: EEG, electroencephalography, automated, pipeline, artifact removal, data quality, EEG processing,
       doi: 10.3389/fnins.2018.00097        development

Frontiers in Neuroscience | www.frontiersin.org                                   1                                             February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                         Automated Processing Pipeline for Electroencephalography

INTRODUCTION                                                               majority of the EEG recording, reducing experimental power
                                                                           and sacrificing the neurophysiologically relevant aspects of
Electroencephalography (EEG) is a sensitive means to                       EEG also contained within the rejected segments (Tran et al.,
noninvasively capture neurophysiological activity with clinical            2004; Tierney et al., 2012; Cuevas et al., 2014; Gabard-Durnam
and basic science utility across a number of fields. However,              et al., 2015). Moreover, the emerging focus on collecting larger
during acquisition, the EEG signal is contaminated by both                 datasets through repositories and large-scale studies along with
experimental artifacts like electrical interference and electrode          the use of higher-density EEG nets make manual data selection
displacement, and participant-induced artifacts like eye and               increasingly impractical as a processing strategy (Bigdely-Shamlo
muscle movements. These artifact signals are in many cases far             et al., 2015). Currently, there is an unmet and growing need
more prominent than the neurophysiological signal, significantly           for automated processing tools suitable for EEG recordings like
distorting EEG as a measure of brain function if left uncorrected          those generated by these populations.
(Cuevas et al., 2014; Keil et al., 2014). Therefore, a series of               The purpose of the Harvard Automated Preprocessing
post-acquisition processing transformations are typically applied          Pipeline for EEG (HAPPE) is to provide an automated,
to the EEG signal to address these artifacts and prepare the               standardized approach for processing these classes of EEG data.
data for analyses, including filtering, artifact removal, and              Specifically, HAPPE is designed for data with high levels of
signal re-referencing (Keil et al., 2014). However, the pipelines          artifact or very short recording length (on the scale of several
and parameters for EEG processing vary across studies with                 minutes), although the pipeline may appropriately be used with
little standardization. For example, one common artifact                   longer or less-contaminated data. HAPPE integrates Matlab-
removal approach is labor and training-intensive researcher                based (The Mathworks, Inc.) code with freely available academic
selection of uncontaminated EEG data, the criteria for which is            software, including EEGLAB functions (Delorme and Makeig,
partially subjective and therefore inconsistent across individuals.        2004), to automatedly batch process resting-state and event-
Standardized, automatable EEG processing pipelines thus offer              related EEG data from raw format to corrected signal prepared
several advantages, including uniform application of artifact              for analyses in the frequency domain. HAPPE comprises both a
removal criteria, efficient workflow with large sample sizes, and          fully-automated and semi-automated setting so that users may
the facilitation of data comparisons across studies, labs and              visualize processing performance on individual EEG files at
sites in multi-institution projects. Accordingly, software tools           multiple stages in the semi-automated setting, and adjust user
automating various stages of EEG processing have become a                  inputs if desired, before running the complete dataset through
methodological focus (e.g., PREP, Bigdely-Shamlo et al., 2015,             the fully-automated pipeline. The following sections detail each
FASTER, Nolan et al., 2010, ADJUST, Mognon et al., 2011,                   of the proposed HAPPE pipeline’s processing steps and post-
TAPEEG, Hatz et al., 2015, ASR, Mullen et al., 2013, MARA,                 processing report metrics, demonstrate HAPPE’s effectiveness
Winkler et al., 2014, SASICA, Chaumon et al., 2015), but they              under variable conditions of EEG artifact and recording length
have largely been developed and tested on healthy adult EEG                by including an analysis of 10 developmental files, and compare
data with low levels of artifact contamination (Nolan et al., 2010;        HAPPE’s performance to that of seven alternative, widely-used
Mognon et al., 2011; Mullen et al., 2013; Bigdely-Shamlo et al.,           processing approaches.
2015; Chaumon et al., 2015; Hatz et al., 2015).
    Notably, EEG data from developmental populations like
infants, young children, and people with neurodevelopmental                THE HARVARD AUTOMATED
disorders present further challenges to extracting                         PREPROCESSING PIPELINE FOR EEG
uncontaminated signal. EEG signals from these populations
have the highest levels of artifact contamination (e.g., infants
                                                                           (HAPPE)
cannot follow instructions to refrain from moving their mouth              HAPPE EEG Inputs
or eyes during data collection), and protocols typically have far          HAPPE accommodates multiple types of EEG with different
shorter EEG collection times than those with healthy adults                acquisition parameters as inputs. HAPPE reads data in from
to accommodate reduced tolerance for testing (Tran et al.,                 EGI-exported (Electrical Geodesics, Inc.) Matlab files for resting-
2004; Cuevas et al., 2014). Moreover, additional polygraphic               state EEG, and the data may have differing identifying variable
measurements used to identify physiological artifacts, like EOG            names across files. HAPPE reads EGI-exported simple binary
electrodes, are not typically used during EEG acquisition with             files for event-related EEG presently. However, users can easily
developmental populations due to both reduced tolerance of their           modify the importing code to read any file format for any
acquisition and decreased signal quality. These factors combined           resting-state or event-related EEG that EEGLAB accepts. An
have made it difficult to directly apply contemporary processing           individual HAPPE run should include only resting-state data
approaches from the adult EEG literature, like independent                 or only event-related data, and users must specify one or the
component analysis (ICA), that require longer recordings to                other as the input file type. HAPPE is currently compatible with
most effectively parse artifact from signal (Makeig et al., 1996;          EEG layouts of 64 and 128 channels. Each run of HAPPE must
Delorme and Makeig, 2004; Albera et al., 2012; Grandchamp                  include files collected with the same channel layout (company
et al., 2012) (although see Zima et al., 2012; Piazza et al., 2016).       and electrode number) and users must specify the appropriate
However, the typical manual artifact rejection approaches                  channel layout in a given HAPPE run. Users who wish to
used for these developmental EEG data routinely remove the                 include different EEG channel layouts within a single pipeline

Frontiers in Neuroscience | www.frontiersin.org                        2                                        February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                    Automated Processing Pipeline for Electroencephalography

run can easily do so by accessing HAPPE through the Batch EEG                        8. Interpolation of bad channels
Automated Processing Platform (BEAPP) software, available                            9. Re-referencing
at https://github.com/lcnbeapp/beapp. HAPPE processes data
                                                                                     Below, the implementation of each processing step in HAPPE is
collected with any sampling rate, and files within a single run of
                                                                                     described in detail.
HAPPE may differ in their individual sampling rates. A schematic
of HAPPE’s processing steps, options, and outputs is provided
(Figure 1).                                                                          Filtering
   HAPPE consists of the following processing steps for EEG                          All files are subject to a 1 Hz high-pass filter. The filter removes
data:                                                                                non-stationary signal drift across the recording and serves as a
                                                                                     pre-processing step for the electrical noise removal and ICA steps

## 1. Filtering                                                                         that follow (Bigdely-Shamlo et al., 2015; Winkler et al., 2015). ICA


## 2. EEG channel subset selection                                                      has been shown to perform best at separating signals following a


## 3. Electrical (line) noise removal                                                   1–2 Hz high-pass filter on the data (Winkler et al., 2015). For files


## 4. Bad channel rejection                                                             collected with sampling rates equal to or greater than 500 Hz, the


## 5. Wavelet-enhanced thresholding (W-ICA)                                             1Hz filter is incorporated into a band-pass filter from 1 to 249 Hz


## 6. ICA with automated component rejection                                            to constrain the signal decomposed by ICA.


## 7. Automated segment rejection (optional)

   a. Segmentation (optional)                                                        Selection of EEG Channel Subset
   b. Interpolation of bad channels for each epoch (optional)                        Users must specify a subset of 19 channels corresponding to the
                                                                                     International 10–20 system electrodes (without the Cz reference
                                                                                     electrode) for their channel layout (for use later with automated
                                                                                     ICA artifact rejection) and any additional channels they wish
                                                                                     to be processed in HAPPE. Channels that are not provided
                                                                                     in the subset list are removed from subsequent processing
                                                                                     and cannot be recovered later. For example, for data from a
                                                                                     128-channel net where the user selects 50 channels, the post-
                                                                                     HAPPE processed data will contain only data for those 50
                                                                                     selected channels. Channel subset selection facilitates the use
                                                                                     of ICA within the context of short EEG recordings where
                                                                                     robust ICA decomposition is unlikely if all of the high-density
                                                                                     channels are inputs. Typically, ICA decomposes signal into the
                                                                                     same number of signal sources as net channels (assuming no
                                                                                     channel interpolation has occurred yet) (Makeig et al., 1996).
                                                                                     To generate a robust, stable ICA decomposition and avoid
                                                                                     overlearning in the data, there are recommended constraints
                                                                                     on how many channels may be decomposed given the length
                                                                                     and sampling rate of an EEG recording (Särelä et al., 2003).
                                                                                     Specifically, it is presently recommended that an EEG recording
                                                                                     have at least 30 ∗ (the number of channels)2 data samples to
                                                                                     undergo ICA decomposition (e.g., Onton and Makeig, 2006).
                                                                                     For example, an EEG acquired with a 128-channel net and
                                                                                     sampling rate of 500 Hz (500 samples/second) would need at
                                                                                     least 491,520 samples (30 ∗ 1282 samples), that is, 983.04 s of
                                                                                     recording (491,520 samples/500 Hz) to be reliably decomposed
                                                                                     with ICA.
                                                                                        However, short EEG recordings, like those usually captured
                                                                                     with developmental populations, and especially short EEG
                                                                                     recordings made with high-density channel layouts (e.g., 128, 256
                                                                                     channels), do not provide enough data samples for reliable ICA
                                                                                     decomposition without data dimension reduction. Therefore,
                                                                                     HAPPE implements channel subset selection to improve the
                                                                                     robustness of the ICA decomposition for these types of data. The
 FIGURE 1 | Schematic illustrating the HAPPE pipeline’s processing steps. The        number of channels that can be processed in a single HAPPE run
 intermediate output EEG files are indicated by the suffix added after that          will therefore depend on how long a user’s EEG recordings are
 specific processing step in the blue boxes. The user options for segmentation       and the sampling rate during acquisition. For example, selecting
 steps and visualizing several steps in HAPPE with the semi-automated setting
 are also indicated. Independent component analysis is abbreviated to ICA.

## 40 out of 128 channels to process abaseline EEG recording with a


## 250 Hz sampling rate would require 48,000 samples for adequate


Frontiers in Neuroscience | www.frontiersin.org                                  3                                         February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                            Automated Processing Pipeline for Electroencephalography

ICA (30 ∗ 402 = 48,000). A 5-min recording with 75,000 samples               degree of artifact coupled with often brief recording times would
would easily provide adequate data samples. The 19 channels                  lead to inefficient data sacrifice through this segment rejection
from the 10–20 electrodes must be included in the total number               approach (Cuevas et al., 2014). Therefore, HAPPE implements
of electrodes users select (i.e., in this example, the user may select       a wavelet-enhanced ICA (W-ICA) approach described below in
an additional 21 electrodes from their channel layout to include             detail as a preliminary step to correct for EEG artifact while
with the 10–20 electrodes in their channel subset). It should                retaining the entire length of the data file, before performing ICA
be noted that if the length and sampling rate of the EEG files               to reject artifact components. This approach of W-ICA followed
in a study permit ICA decomposition on the entire number of                  by ICA is supported by prior work showing that using wavelet-
channels, then the full set of channels may be entered in the user           thresholding approaches before ICA improves the resulting ICA
input as the channel “subset.”                                               decomposition of the EEG data (Rong-Yi and Zhong, 2005).
                                                                             The W-ICA step removes multiple classes of artifact, including
Electrical (Line) Noise Removal                                              eye and muscle-generated artifacts, high-amplitude artifacts (e.g.,
HAPPE removes electrical noise (e.g., 60 or 50 Hz artifact                   blinks), and signal discontinuities (e.g., electrodes losing contact
signal) from the EEG through the multi-taper regression                      with the scalp).
approach implemented by the CleanLine program (Mullen,                           W-ICA entails first performing an ICA decomposition of the
2012). Multi-taper regression can remove electrical noise without            EEG signal into components, after which all of the components’
sacrificing or distorting the underlying EEG signal in the nearby            timeseries are subjected to wavelet transform and thresholded
frequencies, drawbacks of the notch-filtering approach to line-              to remove artifact before all of the components’ timeseries
noise removal (Mitra and Pesaran, 1999). Specifically, HAPPE                 are translated back to EEG channel format (Castellanos and
applies CleanLine’s multi-taper regression with enabled scanning             Makarov, 2006). That is, all ICA components are subjected to the
for exact line-noise frequency near the user-specified frequency             wavelet thresholding to remove artifact within each component,
± 2 Hz, a 4-s window with a 1-s step size and a smoothing                    but no ICA components are entirely rejected at this stage in
tau of 100 during the fast Fourier transform, and a significance             the pipeline. Although the initial ICA insufficiently segregates
threshold of p = 0.01 for sinusoid regression coefficients during            the data into neural and artifact components for optimal ICA
electrical noise removal. Any remaining line-noise in the data               component rejection at this stage, artifact is more clustered into
after CleanLine regression is further addressed through the                  specific components compared to the raw channel-wise data.
wavelet-thresholding, ICA, and re-referencing (if average re-                Wavelet-thresholding the ICA-derived components, instead of
reference is selected) steps that follow.                                    the raw data, increases the contrast between artifact and neural
                                                                             signal magnitudes to circumvent tuning threshold parameters
Bad Channel Rejection                                                        while also improving W-ICA performance (Castellanos and
HAPPE identifies and removes channels, including channels                    Makarov, 2006). HAPPE performs the ICA step of W-ICA using
with high impedances or displacement during recording. HAPPE                 the extended Infomax algorithm to increase sensitivity to any
labels such channels as “bad channels,” and their data are not               remaining electrical noise and other sources with subgaussian or
included in further processing or analyses. HAPPE determines                 supergaussian activity distributions (Jung et al., 1998). Relative to
bad channels by evaluating the normed joint probability of the               other ICA algorithms and decomposition methods, the extended
average log power from 1 to 125 Hz across the user-specified                 Infomax algorithm has been shown to be an optimal approach
subset of included channels. Channels whose probability falls                for decomposing electrophysiological signals like EEG (Delorme
more than 3 standard deviations from the mean are removed                    et al., 2007).
as bad channels. The bad channel evaluation is performed twice                   The wavelet-thresholding step of W-ICA first subjects the
per data file, as channels that would otherwise be manually                  component time series to wavelet transform, which produces
identified as bad channels (e.g., no signal, displacement visually           a series of coefficients to describe the EEG signal. Here,
evident) were found to remain in the data after the initial                  stationary wavelet transform of the complete set of independent
joint probability evaluation, but were successfully identified               components is carried out using a Coiflets (level 5) wavelet. The
during the second evaluation during HAPPE development.                       Coiflets wavelet family was selected because it has been found to
Channels removed as bad channels have their data interpolated                provide optimal extraction of neural from artifact signal across
from nearby channels in a later processing step (after ICA                   both typical and epileptic EEG recordings (Gandhi et al., 2011).
decompositions) to preserve the complete user-selected channel               HAPPE decomposes data into detail coefficients for frequencies
set for post-processing analyses.                                            below approximately 125 Hz and above approximately 8 Hz (i.e.,
                                                                             the frequency resolution of the wavelet transform; although
Wavelet-Thresholding (W-ICA)                                                 HAPPE was not tested on EEG data with pathological waveforms,
For studies with lower levels of EEG artifact, data segments                 like epileptic EEG, HAPPE should preserve the low-frequency
with obvious artifact contamination, especially non-stereotyped              abnormalities like spike-and-slow wave complexes observed in
artifact (e.g., signal discontinuity), are commonly rejected before          these populations. Further testing on epileptic or other abnormal
performing ICA as an artifact rejection approach (Grin-Yatsenko              EEG data should be performed in the future to confirm HAPPE
et al., 2010; Piazza et al., 2016). The initial data rejection step          as a robust processing strategy for these cases). The coefficients
improves subsequent ICA segregation into artifact and neural                 are then subjected to thresholding, such that coefficients with
components. However, in developmental EEG data files, the high               values smaller than the threshold have their contribution to the

Frontiers in Neuroscience | www.frontiersin.org                          4                                         February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                         Automated Processing Pipeline for Electroencephalography

data substantially suppressed (similar to Rong-Yi and Zhong,              independent component, as briefly described below (and detailed
2005; Jansen, 2012). Thresholding in HAPPE is performed using             in Winkler et al., 2014).
the Matlab function ddencmp. The global, soft threshold is                    1. Mean local skewness: The first feature is mean local
determined automatically for each file using the signal’s variance        skewness in the data (a temporal feature calculated over 15 s
and length, following the formula:                                        increments). The local skewness feature identifies components
                                                                          with time series outliers, where higher skewness values indicate
                               median[abs (D)] p                          likely artifact (e.g., a component capturing blinks, or an electrode
             Threshold =                      ∗ 2 log(N)

## 0.6745                                 losing contact with the scalp).

where D is the set of detailed coefficients provided by the wavelet           The next three features all rely on information from the
transform, and N is the length of the ICA components                      frequency domain.
    This formula is a scaled version of the universal threshold               2. Log alpha power: The second feature is the average log
first proposed by Donoho and Johnstone (1994) that also                   power in the alpha band (defined as 8–13 Hz). Brain-derived
incorporates a robust estimate of the signal variance. Soft-              components typically manifest robust levels of alpha-band power,
thresholding (Donoho, 1995) has been implemented in prior                 whereas artifact-driven components do not (this feature does
studies of wavelet-thresholding electrophysiological data for             not flag any specific artifact types, but instead reflects a shared,
artifact rejection (e.g., Al-Qazzaz et al., 2017). As in prior W-         general feature of artifact components). The application of this
ICA studies, given that the magnitude of artifacts can be far             feature to developmental data is discussed in detail below.
greater than that of neurophysiological signals, the component                3. Lambda: The third feature, lambda, captures the degree
time series whose amplitudes are large enough to survive the              to which a component’s power spectrum deviates from
wavelet-thresholding are taken as the artifact timeseries (similar        the prototypical 1/f distribution observed in cerebral-derived
to Castellanos and Makarov, 2006). These artifact time series are         components. The power for six frequencies across the power
then subtracted from the pre-thresholded timeseries to remove             spectrum are sampled for each component to generate its
those artifacts from the EEG data.                                        spectrum power curve and calculate lambda. This feature is
                                                                          particularly sensitive to muscle artifact, which typically manifests
ICA with Automated Component Rejection                                    as a power spectrum with very poor fit to the 1/f distribution
After W-ICA removes some of the most severe artifacts, the EEG            (including sharply increased power in the higher frequencies like
data is more suitable for ICA decomposition with automated                beta and gamma after an initial decrease in power through the
component rejection to address the remaining artifacts. HAPPE             lower frequencies).
implements the ICA extended-Infomax algorithm as before.                      4. Fit error: Similarly, the fourth feature, fit error, represents
Automated component rejection is achieved through the                     the mean squared error of the approximation of the f distribution
Multiple Artifact Rejection Algorithm (MARA), a machine-                  to each component’s distribution specifically in the 8–15 Hz range
learning algorithm that evaluates the ICA-derived components              that captures alpha band power and the transition to beta band
(Winkler et al., 2011, 2014). Although other algorithms                   power. The fit error feature is nonspecific to artifact types but
exist to detect specific categories of artifact automatically             instead serves as a generalized marker of artifact probability.
(e.g., eye-movement artifact and signal discontinuities,                      The last two features make use of spatial information to detect
Mognon et al., 2011), MARA has been trained on manual                     artifactual components.
component classifications, and so captures the wide range                     5. Range within pattern: Specifically, the fifth feature, range
of artifact that manual rejection detects. MARA has proven                within pattern, takes the (log) difference between the largest and
especially effective at detecting and removing muscle artifact            smallest activation magnitudes across the scalp for a component,
components (see approach comparisons in section HAPPE                     where artifact components typically exhibit larger range within
Compared to Other Common Processing Approaches below).                    patterns (e.g., eye artifacts and muscle movement result in
Specifically, MARA evaluates each component on the 6                      concentrated areas of very high magnitude relative to the other
algorithm features described below and then assigns the                   electrodes’ magnitude, whereas cerebral-derived components
component a probability that it is dominated by artifact signal.          tend to have more consistent magnitudes across electrodes, and
This probability may be interpreted as the percent of artifact            thus smaller magnitude ranges).
contamination estimated to be in the component. As in the                     6. Current density norm: The final feature, current density
original applications of MARA, HAPPE automatically rejects                norm, makes use of the 10–20 channel locations input to MARA
any components with artifact probabilities greater than 0.5 (i.e.,        and reflects the solution to source-modeling the component
more than 50% likely to be an artifact component) (Winkler                using a model that was designed to fit cerebral-based activity
et al., 2011, 2014). Statistics for all retained components’              (the minimum current density norm value reflects the simplest
artifact probabilities are used to generate data quality metrics          source model that is most-likely to be cerebral activity). Since
detailed in section Median_Artifact_Probability_of_Kept_ICs               external artifacts were not meant to be modeled with this
Mean_Artifact_Probability_of_Kept_ICs           Range_Artifact_           approach, artifact-driven components return very high current
Probability_of_Kept_ICs Min_Artifact_Probability_of_Kept_ICs              density norms (reflecting overly complex source models). The
Max_Artifact_Probability_of_Kept_ICs below.                               current density norm feature is similarly non-specific to certain
   MARA uses 6 data features based on temporal, spectral,                 types of artifact components, but instead captures general artifact
and spatial information to assign artifact probability to an              probability.

Frontiers in Neuroscience | www.frontiersin.org                       5                                         February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                          Automated Processing Pipeline for Electroencephalography

   Together, these 6 features address a comprehensive range of             range, and deviation from mean amplitude), and the Z score
artifacts observed in independent components.                              (a measure of standard deviation from the mean) for each
   MARA was not trained specifically on developmental or                   channel in that segment is generated for each of the four
patient data, but several findings support its application in              metrics. Any channels with one or more Z scores that are greater
these contexts. First, the anatomical correlations of the 10–              than 3 standard deviations from the mean for an individual

## 20 electrodes that MARA uses to calculate its spatial features             segment are marked bad for that segment. These criteria

are highly consistent across infant and adult brains (Kabdebon             may identify segments with residual high-amplitude artifacts
et al., 2014). That is, comparable information is supplied to              (e.g., eye artifacts), electrode discontinuity (e.g., electrode has
MARA’s spatial features from the 10–20 electrodes regardless of            lost contact with the scalp temporarily), and muscle artifact.
age. Second, a potential concern during HAPPE development                  Subsequently, for each segment, the bad channels have their data
was that one of MARA’s spectral features evaluates EEG alpha               interpolated with spherical splines, as in FASTER. This allows
band power, where very young infants or clinical populations               users to maintain the maximum number of available segments,
may show a different frequency power peak than the alpha                   while still maximizing artifact rejection within individual
band observed in healthy adults (Stroganova et al., 1999;                  segments.
Lansbergen et al., 2011). However, empirically, even the youngest              Alternatively, for users with relatively long data files (for
infants tested (3 months of age) in the present dataset had                whom some segment rejection is less of a concern), or for
enough alpha power in the components to make use of this                   users who wish to avoid interpolating data within individual
MARA criterion appropriately. Indeed, the 3-month files in                 segments, the second optional step is segment rejection based
the example analysis below had the lowest rates of MARA                    on both amplitude and joint probability criteria. Amplitude-
component rejection in the sample. Variation in the alpha band             based rejection is useful for high-amplitude artifacts like eye
peaks was also preserved across the developmental datasets                 blinks, while joint probability-based rejection catches other
and was consistent within individual files before and after                classes of artifacts, especially high-frequency artifacts like muscle
MARA component rejection, suggesting alpha peaks were                      artifact. Together, these two criteria are an effective and time-
unperturbed during the component rejection algorithm. Lastly,              efficient combination for determining artifact-contaminated
the rates of MARA component rejection for the datasets run                 segments. This combination has previously been used with
through HAPPE were comparable to both the rejection rates                  developmental EEG data (Delorme et al., 2007; Piazza et al.,
for the adult data used to validate MARA (Winkler et al.,                  2016). Users specify an artifact amplitude threshold for the
2011, 2014) and to rates of manual component rejection with                amplitude-based rejection step, such that any segment with
developmental data decomposed with ICA (Piazza et al., 2016).              at least one channel whose amplitude crosses the threshold
HAPPE therefore includes MARA as a robust evaluation tool                  will be marked for rejection. The HAPPE default for the
for component rejection suitable for developmental and clinical            artifact threshold is 40 microvolts, reflecting the smaller overall
data.                                                                      signal amplitude that results from the wavelet-thresholding and
                                                                           ICA steps. However, users are encouraged to run the semi-
Segmentation (Optional)                                                    automated HAPPE setting on at least several files to visually
HAPPE includes an optional data segmentation step along with               check that this default amplitude results in appropriate segment
several additional artifact rejection steps to further optimize            rejection in their own datasets. Next, two joint probabilities
processing. For data with event markers (e.g., event-related EEG           are calculated with EEGLAB’s pop_jointprob function. The joint
data), data can be segmented around events as specified by user            probability of an electrode’s activity in a segment given that
inputs. For data without event markers (e.g., resting-state EEG),          same electrode’s activity in all other segments is calculated
regularly marked segments of any duration specified by the user            (single electrode probability), and the joint probability of an
are generated from the start of the EEG file for the duration of the       electrode’s activity in a segment given all other electrodes’
recording.                                                                 activities for that same segment is calculated (electrode group
   After segmentation, several additional artifact-reduction               probability). These joint probabilities are evaluated such that
options are available, although users may also segment their               any segment is marked for rejection when either (1) a
data without applying the following options. Post-segmentation             channel’s single electrode probability or (2) its electrode group
artifact reduction parameters that the user chooses may depend             probability is outside of 3 standard deviations from the mean are
on the number of available segments, as well as the extent of              marked for rejection. This criterion most successfully identified
artifact contamination remaining in individual segments after              segments with remaining high-frequency artifact during HAPPE
prior preprocessing steps.                                                 development. All segments marked from either the amplitude
   Users with relatively short data files, for whom segment                or joint probability criteria are then rejected simultaneously in
rejection would lead to an unacceptably low remaining number               a single step.
of segments for analysis, may choose an optional post-                         Notably, this segment rejection step may be runon all user-
segmentation step involving the interpolation of data for                  specified channels, or on asubset of channels for a specific
channels determined to be artifact-contaminated within each                region of interest (ROI). The ROI-channel subset option allows
individual segment, as implemented by FASTER software (Nolan               users to tailor segment rejection for a specific ROI analysis if
et al., 2010). Each channel in each segment is evaluated on                multiple ROIs were included in the channels selected for HAPPE
the four FASTER criteria (variance, median gradient, amplitude             processing.

Frontiers in Neuroscience | www.frontiersin.org                        6                                         February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                        Automated Processing Pipeline for Electroencephalography

Interpolation of Bad Channels                                             the emergence of Autism Spectrum Disorder (ASD) (see Tierney
For all HAPPE runs (regardless of segmentation options), any              et al., 2012) for detailed description of the project). Typically
channels removed during the bad channel rejection processing              developing infants (“Low Risk/No Autism” group), infants at
step are now subject to spherical interpolation (with Legendre            high risk for ASD by virtue of having an older sibling with
polynomials up to the 7th order) of their signal. Channel                 an ASD, but who did not go on to receive an ASD diagnosis
interpolation repopulates data for the complete channel subset            themselves (“High Risk/no Autism” group), and infants at high
specified by the user and reduces bias in re-referencing if               risk for ASD who did go on to receive an ASD diagnosis (“High
the average re-reference option is selected. The identity of all          Risk/Autism” group) contribute data to this sample. The project
interpolated channels, if any, for a file are recorded in HAPPE’s         was approved by the Institutional Review Board (the local ethics
processing report for users who wish to monitor the percentage            committee) at Boston University and Boston Children’s Hospital
or identity of interpolated channels in their datasets before             (#X06-08-0374), and was carried out with written informed
further analysis.                                                         consent from all caregivers prior to their child’s participation
                                                                          in the study. For each metric, the distribution of values across
Rereferencing                                                             this large sample is presented grouped by age, and separately, by
HAPPE’s final processing step is to re-reference the EEG data.            clinical risk status. The descriptive statistics for the entire 867
The user may specify either re-referencing using an average               file sample for all metrics are also provided in Table 2. These
across all channels (i.e., average re-reference) or using a channel       distributions may aid users in setting thresholds for removing
subset of one or multiple channels. For both re-referencing               files from further analysis due to poor data quality, and in
options, only channels within the user-specified channel set              comparing HAPPE performance in their own data to HAPPE
selected for HAPPE processing can be used for re-referencing.             performance with the present sample.
Rereferencing also reduces artifact signals that exist consistently
across electrodes, including residual line-noise.                         Number_Epochs_Post_Epoch_Rejection
                                                                          First, if the user selected the segment rejection option in HAPPE,
HAPPE EEG Outputs                                                         they may evaluate the number of data segments remaining post-
HAPPE generates several folders containing EEG files that are             rejection for each file to identify any files that cannot contribute
located within the user-specified folder of files for processing.         enough clean data to be included in further analyses (user
EEG files are saved out after several intermediate processing             discretion). The user may also easily tabulate the descriptive
steps so that users can explore in-depth and visualize how                statistics for remaining segments to report in their manuscript’s
those steps affected the EEG signal in their own datasets. The            Methods section (e.g., the mean and standard deviation of the
intermediate files include minimally-processed EEG data, post-            number of usable data segments per file in their study).
wavelet-thresholded data, data post-ICA with the component
information intact, post-component rejection EEG data, and                Percent_Good_Channels_Selected
if segmentation parameters are selected, files with post-                 Interpolated_Channel_IDs
segmentation EEG data. HAPPE outputs fully-processed files                Next, the percentage of channels contributing uninterpolated
that are suitable inputs for further analyses (e.g., time-                data (“good channels”) and the identity of interpolated channels
frequency decomposition) in one of several formats to increase            are provided. Users wishing to limit the amount of interpolated
compatibility with other software for data visualizations or              data in further analyses can easily identify files for removal
statistical analyses. HAPPE also outputs the HAPPE processing             using these two metrics. The distributions of the percent of
report (described below) for the file batch, and, if users ran            good channels for the developmental sample included here are
HAPPE in the semi-automated setting, an image for each EEG                visualized in Figure 2.
file containing the fully-processed EEG’s power spectrum.
                                                                          Number_ICs_Rejected
HAPPE Processing Report                                                   Percent_ICs_Rejected
For each run, HAPPE generates a report table of descriptive               The number and percent of the independent components
statistics and data metrics for each EEG file in the batch in a           rejected as artifact components by MARA after the post-wavelet-
single spreadsheet to aid in quickly and effectively evaluating           thresholded ICA decomposition are also given. These measures
pipeline performance and data quality across participants within          may be useful for evaluating how ICA with MARA performs on
or across studies (see example in Table 1). The report table with         the user’s data across files, since poor artifact segregation from
all of these metrics is provided as a .csv file in the “processed”        neural signal would result in MARA rejecting most components
folder generated during HAPPE.                                            consistently across files. The distributions of the percent of
    The data metrics are each briefly described below. In                 components rejected in the developmental sample included here
addition, to inform understanding about the distribution of               are visualized in Figure 3.
values for each metric that may be expected in a developmental
population, we provide descriptive distributions from a sample            Percent_Variance_Kept_of_Post_Waveleted_Data
of 867 developmental EEGs. This dataset includes EEGs from                A complementary metric to the component rejection variables
participants spanning 3 months to 36 months of age, and contains          is the measure of variance in the data retained after MARA
three participant groups as part of a larger, longitudinal study on       rejection relative to before MARA rejection of components. Here,

Frontiers in Neuroscience | www.frontiersin.org                       7                                        February 2018 | Volume 12 | Article 97

---

                                                  TABLE 1 | Example HAPPE processing report for the 10 files in the example dataset.

                                                  Filename            File_       Number_        Number_     Number_        Percent_   Interpolated_   Number_    Percent_   Percent_   Median_       Mean_       Range_         Min_      Max_artifact_
                                                                    length_      channels_       epochs_       good _        good _    channel_ IDs      Ics_       ICs_     variance_  artifact_    artifact_    artifact_    artifact_   probibility_
                                                                     in_sec     userSelected       post_     channels_     channels_                   rejected   rejected    kept_of_ probibility_ probibility_ probibility_ probibility_ of_
                                                                                                                                                                                                                                                           Gabard-Durnam et al.

                                                                                                  epoch _     selected      selected                                           post_    of_ kept_   of_ kept_     of_kept_     of_kept_ kept_
                                                                                                 rejection                                                                   waveleted_    ICs          ICs          ICs          ICs      ICs
                                                                                                                                                                                data

                                                  baselinEEG01      348.996          39             72            38                       C4            19         50         48.28      0.09529     0.13629      0.49321     0.00582    0.49903
                                                  baselineEEG04     188.996          39             80            36         92.31      FP1 FP2 T4       14        38.89       80.39      0.16189     0.15533      0.47391     0.00030    0.47421
                                                  baselineEEG05     163.996          39             34            35         89.74      E112 E117        13        37.14       79.08      0.01309     0.08033      0.46015     0.00025    0.46040
Frontiers in Neuroscience | www.frontiersin.org

                                                                                                                                         FP2 PZ
                                                  baselineEEG06     783.996          39             358           34         87.18      E112 E13          1         2.94       98.07      0.02761     0.05101      0.26725     0.00034    0.26758
                                                                                                                                        FP2 T4 T6
                                                  baselineEEG07     144.996          39             60            36         92.31      F8 FP1 T5         1         2.78       99.13      0.04811     0.04776      0.12606     0.00112    0.12717
                                                  baselineEEG08     278.998          39             131           33         84.62      E13 E4 F7        25        75.76       43.67      0.24807     0.20781      0.41921     0.00351    0.42272
                                                                                                                                        FP1 PZ T3
                                                  baselineEEG09     160.998          39             65            35         89.74     E112 E75 O1       25        71.43       24.25      0.08369     0.15050      0.45486     0.00381    0.45867
                                                                                                                                           O2
                                                  baselineEEG10     377.998          39             43            32         82.05     E112 E75 F7       14        43.75       83.82      0.11978     0.15529      0.46351     0.00072    0.46423
                                                                                                                                       O1 O2 PZ T6

## 8                                                 baselineEEG11     183.996          39             55            31         79.49      C4 E112          11        35.48       85.15      0.02869     0.07420      0.42093     0.00248    0.42341

                                                                                                                                       E118 E123
                                                                                                                                       FP1 FP2 PZ
                                                                                                                                           T6
                                                  baselineEEG12     283.996          39             91            35         89.74      E102 E112        22        62.86       35.67      0.17657     0.22590      0.41931     0.01900    0.43831
                                                                                                                                        E118 E98

                                                                                                                                                                                                                                                           Automated Processing Pipeline for Electroencephalography
February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                                    Automated Processing Pipeline for Electroencephalography

TABLE 2 | Descriptive statistics for data quality metrics in a developmental sample.

             File length         % Good channels              % ICs rejected           % Variance kept            Mean artifact probability            Median artifact probability

Mean           208.27                   91.65                      40.57                        67.14                          0.14                                   0.1
Std            125.45                    5.29                      12.4                         16.75                          0.05                                   0.07
25%            134                       89.7                      32.14                        56.84                          0.11                                   0.05
50%            166                       92.3                      40.54                        68.98                          0.14                                   0.09
75%            264                      94.87                      48.65                        79.09                          0.18                                   0.14

Sample size for the dataset is 867 EEG files. For each metric, the mean value (mean), standard deviation (std), and values corresponding to the 25th, 50th, and 75th percentile are given.

 FIGURE 2 | Percent good channels retained. The distribution of the percent of channels retained as good channels during channel rejection is shown as a function of
 age when the EEG was acquired (A), or clinical group status (B) for a developmental sample.

Frontiers in Neuroscience | www.frontiersin.org                                             9                                                  February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                    Automated Processing Pipeline for Electroencephalography

 FIGURE 3 | Percent of independent components (ICs) rejected. The distribution of the percent of independent components rejected by MARA after ICA
 decomposition is shown as a function of age when the EEG was acquired (A), or clinical group status (B) for a developmental sample.

the retained variance across all electrodes is calculated using                    useful to distinguish how much of the EEG signal was rejected
the compvar function (Delorme et al., 2001) in EEGLAB. The                         by MARA, although users should take into consideration that
amount of variance in the data that each independent component                     artifact signal contributes more than neural signal to the signal
accounts for can be dramatically different across components                       variance in the first place. The variance-kept and the rejected
for a file. Thus, a given percentage of components rejected does                   component metrics together may be used to set a tolerance
not necessarily indicate whether a small part of the EEG signal                    threshold (e.g., 20%) for the degree of data rejection with easy
or even the majority of the EEG signal was removed. This                           identification of files for removal from further analysis. For
relation is illustrated for the large developmental sample included                the distributions of the percent of EEG variance kept in the
here (Figure 4). Accordingly, the variance-kept metric may be                      developmental sample included here, see Figure 5.

Frontiers in Neuroscience | www.frontiersin.org                               10                                            February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                      Automated Processing Pipeline for Electroencephalography

                                                                                        quality metrics in manuscripts by providing these outputs already
                                                                                        tabulated and easily transformed into descriptive statistics for
                                                                                        inclusion. Users may also wish to include one or several of these
                                                                                        metrics as continuous nuisance covariates in statistical analyses
                                                                                        to better account for differences in data quality between files,
                                                                                        or verify whether there are statistically significant differences in
                                                                                        data quality post-processing between study groups of interest.
                                                                                        For further guidance about using the processing report metrics
                                                                                        to evaluate data, users may consult the HAPPE README file
                                                                                        distributed with HAPPE software.

                                                                                        EXAMPLE ANALYSIS WITH HAPPE
                                                                                        In this section, the specifications for and results from one run
                                                                                        of HAPPE with 10 developmental EEG files are provided. The
                                                                                        EEG files contributing to this example dataset may be freely
                                                                                        accessed through Zenodo at: https://zenodo.org/record/998965#.
                                                                                        WdBg2BNSxBw. Acquisition parameters for each of the 10 data
                                                                                        files are given in Table 3. In accordance with HAPPE’s aim
 FIGURE 4 | Relation between independent component (IC) rejection and the               to deliver a processing strategy compatible with short EEG
 percent of data variance retained. The relation between the percent of variance        recordings, the median length of the 10 sample EEG files is only
 in the EEG retained after MARA rejection of ICs (x-axis) and the percent of ICs        3.8 min (with files ranging from 2.4 to 13 min). The HAPPE
 rejected by MARA (y-axis) is shown for a developmental sample. The                     script with the configurations selected as run in this example
 distributions for each metric in the same sample are shown opposite the
                                                                                        is provided in Supplemental Materials (Please note that users
 labeled axes; top distribution is for percent of variance retained, right
 distribution is for percent of ICs rejected.                                           will still need to change the path specifying the folder with
                                                                                        the downloaded data to match the destination on their own
                                                                                        machines). This iteration of HAPPE was implemented with
                                                                                        MATLAB version 2017a and EEGLAB version 14.0.0b on an
                                                                                        iMac running OS X El Capitan (Version 10.11.6) with one 2.7
Median_Artifact_Probability_of_Kept_ICs                                                 GHz Intel Core i5 processor. This example analysis is included to
Artifact_Probability_of_Kept_ICs                                                        enable users to replicate HAPPE performance independently and
Range_Artifact_Probability_of_Kept_ICs                                                  to facilitate implementing HAPPE with their own datasets after
Min_Artifact_Probability_of_Kept_ICs                                                    working through this example.
Max_Artifact_Probability_of_Kept_ICs                                                        The following is a resting-state analysis of developmental
The final set of metrics provided by HAPPE include descriptive                          EEG data collected with HydroCel 128-channel Geodesic Sensor
statistics for the MARA-generated probabilities that the                                Nets (EGI, Eugene, OR). The 39-channel subset selected for
independent components surviving rejection are artifact-                                preprocessing contains bilateral frontal and temporal channels
contaminated (artifact probability metrics). It should be noted                         (in addition to the 10–20 channels), as these locations typically
that these values are derived before any segment rejection or                           have the most extreme artifact levels, and therefore provide
segment-level channel interpolation occurs, so these metrics will                       the greatest challenge to HAPPE’s performance. To illustrate
overestimate the artifact levels in the fully-processed data if either                  both the degree of artifact that occurs in these example files,
segment rejection or interpolation options have been selected.                          and HAPPE performance for the same EEGs, data during
Still, the artifact probability metrics, especially the median and                      the first 30 s of several EEGs is provided before and after
mean artifact probabilities, may inform which files remain                              HAPPE processing (Figure 8). HAPPE was run in the semi-
too artifact-contaminated to contribute to further analyses.                            automated setting to generate visualizations for each file at
Distributions for the median and mean artifact probabilities                            multiple steps in the pipeline (these visualizations for each
for the developmental sample included here are provided                                 example file are included in Supplemental Materials). Data were
(Figures 6, 7, respectively).                                                           segmented into 2-s long segments with the segment rejection
    Through this report table of metrics, HAPPE therefore aims to                       option selected, using artifact amplitude thresholds of −40 and
provide a rich, quantifiable, yet easily accessible way to effectively                  40 microvolts. Data were re-referenced using an average re-
evaluate data quality for even very large datasets in the context                       reference. It should be noted that during processing, ICA does
of automated processing. Visual examination of each file is not                         not return identical results each time it is run on the same
required, although it is available. Over and above the purposes                         data because the decomposition solution searching begins with
of rejecting files that no longer meet quality standards for a                          a randomly-generated weight matrix each time (Onton and
study and evaluating HAPPE performance on a given dataset,                              Makeig, 2006). Therefore users replicating these analyses on the
we also hope to encourage more rigorous reporting of data                               same data may find small discrepancies between their own set of

Frontiers in Neuroscience | www.frontiersin.org                                    11                                        February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                       Automated Processing Pipeline for Electroencephalography

 FIGURE 5 | Percent variance retained post-MARA rejection. The distribution of the percent of variance in the EEG signal retained after MARA rejection of independent
 components is shown as a function of age when the EEG was acquired (A), or clinical group status (B) for a developmental sample.

results and those described here with respect to percent variance                     user-selected channel subset for each file were retained as good
accounted for in each component, and MARA artifact probability                        channels for further processing. Only one file contained fewer
assigned to each component (and accordingly, the number of                            than 80% good channels (79%, baselineEEG11), with most of the
components rejected by MARA, the artifact probabilities of                            bad channels covering the right frontal region of interest (ROI)
remaining components, and the variance kept in the data post-                         for that file. This file may merit removal from further analysis
MARA). The HAPPE processing report for this example analysis                          depending on the ROI(s) to be examined (i.e., frontal ROIs or
is presented in Table 1.                                                              temporal ROIs). For this processing example exclusive of specific
    Data quality and HAPPE’s effectiveness for this dataset are                       statistical analyses, baselineEEG11 is retained.
first discussed by way of the HAPPE processing report metrics.                           Next, the effectiveness of W-ICA and ICA in segregating and
The first evaluation point for assessing data quality is the number                   rejecting artifact from the neurophysiological signal are evaluated
of channels contributing uninterpolated data to further analysis                      using the post-MARA data metrics. For this sample of 10 files,
(i.e., the good channels that weren’t rejected during processing).                    on average, 42% of the components were rejected per file during
In the present dataset, an average of 88% of the channels from the                    HAPPE, comparable to both the rate of MARA component

Frontiers in Neuroscience | www.frontiersin.org                                  12                                             February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                       Automated Processing Pipeline for Electroencephalography

 FIGURE 6 | Median artifact probability of retained EEG. The distribution of the median artifact probability value for retained independent components post-MARA
 rejection is shown as a function of age when the EEG was acquired (A), or clinical group status (B) for a developmental sample.

rejection in adult EEG (Winkler et al., 2014) and the rate of                         mean artifact probabilities of the retained components post-
manual component rejection with infant EEG data (Piazza et al.,                       MARA rejection was only 0.10 and .13, respectively, suggesting
2016). Moreover, following component rejection, 68% of the EEG                        W-ICA and ICA with MARA achieved robust segregation of
variance was retained per file on average, suggesting MARA-                           neurophysiological and artifact signals during the decomposition
based component rejection did not result in an unacceptable                           in the developmental dataset. No individual files post-MARA
level of data loss generally. Only one file (baselineEEG9) retained                   rejection had average or median artifact probabilities greater than
a minimal amount of variance post-MARA rejection (24%                                 0.30, or even a more conservative 0.25, therefore no files were
variance retained), meriting further review or visualization of                       considered for removal from further analyses based on residual
the data to determine whether it should be removed from post-                         artifact at this step in the pipeline.
processing analyses. (It was retained in the dataset for this                            Finally, the number of segments retained after the segment
example analysis). Additionally, on average, the median and                           rejection step, if selected, may be evaluated to determine

Frontiers in Neuroscience | www.frontiersin.org                                  13                                             February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                         Automated Processing Pipeline for Electroencephalography

 FIGURE 7 | Mean artifact probability of retained EEG. The distribution of the mean (average) artifact probability value for the retained independent components
 post-MARA rejection is shown as a function of age when the EEG was acquired (A), or clinical group status (B) for a developmental sample.

whether any files can no longer contribute sufficient data                             artifact contamination in the dataset, all 10 files were successfully
for further analyses. For the present sample, each EEG file                            processed in HAPPE with the potential for inclusion in further
was segmented into 2-s long windows and each segment was                               analyses.
evaluated for rejection. For the present sample, an average of                             Data quality may also be assessed subjectively for these 10
66% of the 2-s segments were retained per EEG file after this                          files by examining the EEG power spectrum for each file after
step. Post-segment rejection, no individual file had fewer than                        each processing step in HAPPE (see Figure 9). Post-HAPPE

## 20 retained segments (average number of retained segments                              processing, there is a dramatic reduction in the electrical noise

= 99), a sufficient number of segment samples for calculating                          signal (60 Hz spike) across the 10 files, relative to the earliest
power (Cuevas et al., 2014; Gabard-Durnam et al., 2015), so                            stages of processing. In several cases (especially baselineEEG06
no individual files were considered for removal from post-                             and baselineEEG07), alpha peaks in power, a normative feature
processing analyses. Therefore, despite initial high levels of                         of EEG power spectrums, are revealed post-HAPPE processing

Frontiers in Neuroscience | www.frontiersin.org                                   14                                              February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                    Automated Processing Pipeline for Electroencephalography

TABLE 3 | Acquisition parameters for a 10-file example dataset.                       excellent separation and rejection of artifacts from the EEG
                                                                                      signal of interest. Alternatively, approaches with either high or
EEG identifier    Participant      EEG length         EEG         EEG net size
                     age              (s)           sampling        (No. of
                                                                                      low percentages of variance and components retained alongside
                   (months)                         rate (Hz)      channels)          high levels of retained artifact indicate incomplete artifact
                                                                                      rejection. Student’s paired sample t-tests were performed on the
baselinEEG01            6              349             250            128             data metrics for formal comparisons between approaches. The
baselineEEG04          36              189             250            128             comparison between HAPPE and each alternative approach is
baselineEEG05          18              164             250            128             provided below (Figure 9B, and see Figure 10 for a summary of
baselineEEG06           3              784             250            128             each approach’s processing steps).
baselineEEG07           3              145             250            128
baselineEEG08          12              279             500            128             Independent Component Analysis (ICA)
baselineEEG09          12              161             500            128             The ICA alternative approach remains fully-automatable,
baselineEEG10          24              349             500            128             and simply removes the wavelet-thresholding step from the
baselineEEG11           9              184             250            128             processing sequence of HAPPE. That is, data are fed directly into
baselineEEG12           6              284             250            128             a single ICA decomposition for the purpose of rejecting artifact.
                                                                                      Like HAPPE, this alternative approach does not sacrifice any
                                                                                      data segments during artifact rejection, an appealing feature for
                                                                                      processing short data recordings. Data were processed in HAPPE
relative to the earliest processing steps. Moreover, baselineEEG12                    for the initial steps of filtering, channel subset selection, line
initially contained a very large amount of artifact, visible in                       noise removal through CCleanLine, and bad channel detection,
the power spectrum for frequencies greater than 20 Hz, that                           as these steps may all improve ICA decomposition performance
is robustly removed during HAPPE processing. Across the 10                            (Winkler et al., 2015). Where the wavelet-thresholding step
files, the power spectrums post-HAPPE processing appear more                          follows in HAPPE, data were instead extracted from the
uniform in shape and scale than those for the earliest processing                     HAPPE pipeline and input to ICA with the same extended
steps, where artifact contamination had not yet been addressed.                       Infomax algorithm settings as in HAPPE. MARA component
Therefore, through visual inspection of the power spectrums for                       rejection was then carried out using the same settings as in
the 10 example files, no individual file post-HAPPE processing                        HAPPE. Data post-MARA processing were then compared
appears to merit removal from further analyses. When HAPPE is                         to HAPPE post-MARA data (before segment rejection) (see
run in the semi-automated setting, as in this example analysis,                       Tables 4, 5).
users may monitor these power spectrum features generated                                 First, independent component rejection rates and retained
post-HAPPE processing for their own files as well.                                    variance were compared across approaches as an indicator of
                                                                                      how well the ICA segregated artifact from signal. The ICA
                                                                                      alternative approach rejected significantly more components
HAPPE COMPARED TO OTHER COMMON                                                        (86.3%) compared to HAPPE (42%) [t (9) = 5.31, p = 0.00058,
PROCESSING APPROACHES                                                                 n = 10]. For half of the files (5), only a single component
                                                                                      was preserved as neurophysiological signal, an unacceptably low
Here, HAPPE is compared to seven alternative processing                               retention rate. The ICA approach also removed a significantly
approaches for removing experimental and participant-induced                          greater amount of the variance from the data than HAPPE [t (9)
artifact with the same 10 developmental files. Of these alternative                   = 5.48, p = 0.00039, n = 10], leaving only 24.8% of the data’s
approaches, one (FASTER) is a comprehensive processing                                variance on average, barely above the rejection threshold for
pipeline that, like HAPPE, takes raw EEG files as inputs                              evaluating HAPPE. Next, to assess the quality of the retained
and produces fully-processed EEG data suitable for analyses.                          data post-MARA rejection across approaches, the median and
The remaining six alternative approaches consist of artifact-                         mean artifact probability metrics were compared. Despite the
rejection steps. Therefore, for these alternative artifact-rejection                  higher rates of component rejection, the remaining components
approaches, data are processed in HAPPE for all steps besides                         after the ICA alternative approach had median and mean artifact
the alternative rejection steps. Each approach’s performance is                       probabilities about twice as large as the components after HAPPE
evaluated using the data quality metrics provided in the HAPPE                        processing [median artifact probability: t (9) = 2.52, p = 0.0033,
processing report for consistency across methods (Figure 9B).                         n = 10; mean artifact probability: t (9) = 2.07, p = 0.068, n =
Specifically, the percent of independent components rejected by                       10]. Applying even the more liberal retained-artifact probability
each method and the percent of EEG variance retained after                            threshold of 0.3 used to evaluate HAPPE performance, the
component rejection metrics quantify EEG signal preservation                          ICA approach resulted in 3 files meeting criteria for removal
in the artifact rejection process (summarized in Table 4), while                      from further analyses, compared to 0 files in HAPPE. Overall,
the mean and median artifact probability metrics of retained                          the alternative ICA approach without an artifact rejection step
components index successful artifact rejection (summarized                            preceding it (like W-ICA in HAPPE) performed much more
in Table 5). The most successful approaches should combine                            poorly on the developmental files relative to HAPPE, rejecting
high percentages of retained EEG variance and components                              far more components but also retaining higher artifact levels in
with low artifact estimates in the retained data, indicating                          the data.

Frontiers in Neuroscience | www.frontiersin.org                                  15                                        February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                            Automated Processing Pipeline for Electroencephalography

 FIGURE 8 | EEG signal before and after HAPPE processing. Three files from the example dataset are shown (A-C) with 14 s of data extracted from the first 30 s of the
 recording. The EEG signal after minimal processing (i.e., filtering, channel subset selection, and average re-referencing) is shown in the left panel. The EEG signal after
 HAPPE processing as described in the example analysis results section is shown in the right panel. All scales are in microvolts.

Frontiers in Neuroscience | www.frontiersin.org                                      16                                               February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                            Automated Processing Pipeline for Electroencephalography

 FIGURE 9 | Results from HAPPE processing steps and comparison to alternative approaches. For each file in the example dataset, the EEG power (y-axis, in
 microvolts squared) across a range of EEG signal frequencies (x-axis) is shown as a function of several processing steps within HAPPE. Power spectrums are
 generated after the filtering step (filter), after basic preprocessing (filter, CleanLine, bad channel rejection), wavelet-enhanced independent component analysis (wavelet
 thresholding), independent component analysis with MARA rejection (ICA with MARA rejection), segment rejection for the retained data (segment rejection), and after
 the final channel interpolation and re-referencing steps (fully-processed) (A). All 8 approaches for artifact rejection are compared in terms of the percent EEG data
 variance retained (x-axis) and the average artifact level in the retained EEG data (y-axis), where optimal performance would place an approach near the bottom right
 corner of the chart, retaining most of the EEG variance with low levels of artifact (B).

Frontiers in Neuroscience | www.frontiersin.org                                      17                                               February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                                   Automated Processing Pipeline for Electroencephalography

TABLE 4 | Data quality metrics measuring the amount of EEG data that is retained post-processing compared for HAPPE and alternative approaches.

Filename                         Percent independent components rejected                                                Percent variance kept after rejection

                HAPPE         ICA       Manual ASR        ADJUST SASICA FASTER FASTER- HAPPE                   ICA       Manual ASR ADJUST SASICA FASTER FASTER-
                                                                                MARA                                                                      MARA

baselineEEG01     50          97.37     92.11     82.86    26.32    44.74    5.26       94.44          48.28    1.90       4.21    50.59    85.90    63.13     96.10      4.17
baselineEEG04 38.89           80.56     72.22     64.10    38.89    38.89    2.70       63.89          80.39   37.85      52.92    80.30    95.08    80.10     97.55     21.87
baselineEEG05 37.14           45.71     37.14     53.85    8.57     20.00    5.26       38.89          79.08   74.28      77.48    69.27    78.61    87.49     93.89     80.12
baselineEEG06     2.94        82.35     82.35     81.58    17.65    26.47    2.63       70.27          98.07   52.89      26.15    37.97    96.44    89.65     96.53     55.86
baselineEEG07     2.78        97.22      100      86.49    11.11    11.11    5.41       85.71          99.13    2.50        0      18.88    95.42    91.87     89.00     24.91
baselineEEG08 75.76           96.97     87.88     83.78    15.15    18.18    2.70       83.33          43.67    8.86      22.28    43.02    74.07    86.66     93.28     16.89
baselineEEG09 71.43           97.14     74.29     79.49    62.86    22.86    2.70       86.11          24.25    7.56      30.38    33.58    78.77    77.17     93.28     16.26
baselineEEG10 43.75           78.13     53.13     61.54    53.13    56.25    2.70       83.33          83.82   23.12      70.68    49.18    84.13    62.04     93.40     17.93
baselineEEG11 35.48           90.32     48.39     74.36    16.13    19.35    2.70       75.00          85.15   37.73       59.9    42.41    79.79    89.89     95.75     41.54
baselineEEG12 62.86           97.14     88.57     94.44    54.29    37.14    2.63       94.59          35.67    1.33      11.89    13.53    96.86    75.96     94.46      2.39

Dataset          42.10        86.29*** 73.61* 76.25** 30.41         29.50    3.47**     77.56** 67.75          24.80*** 35.59* 43.87* 86.51*         80.40    94.32*     28.19**
average

*p < 0.05. **p < 0.01. ***p < 0.001. Significant differences between approaches where HAPPE shows the more favorable result are bolded.

TABLE 5 | Data quality metrics measuring the amount of artifact retained post-processing in the EEG data compared for HAPPE and alternative approaches.

Filename                        Mean artifact probability of retained components                               Median artifact probability of retained components

                   HAPPE        ICA     Manual ASR ADJUST SASICA FASTER FASTER- HAPPE ICA Manual ASR ADJUST SASICA FASTER FASTER-
                                                                         MARA                                              MARA

baselineEEG01          0.14     0.25     0.41     0.18     0.41     0.28      0.87           0.35       0.10   0.25      0.43     0.19     0.26     0.11      0.93        0.35
baselineEEG04          0.16     0.20     0.15     0.20     0.27     0.30      0.63           0.22       0.16    0.2      0.12     0.18     0.20     0.19      0.78        0.29
baselineEEG05          0.08     0.28     0.21     0.25     0.35     0.35      0.46           0.25       0.01   0.34      0.18     0.26     0.10     0.10      0.41        0.28
baselineEEG06          0.05     0.21     0.36     0.30     0.03     0.03      0.67           0.31       0.03   0.22      0.43     0.27     0.03     0.02      0.76        0.38
baselineEEG07          0.05     0.45              0.26     0.04     0.04      0.79           0.36       0.05   0.45               0.24     0.04     0.05      0.89        0.34
baselineEEG08          0.21     0.13     0.23     0.32     0.66     0.69      0.82           0.30       0.25   0.13      0.20     0.28     0.76     0.77      0.94        0.32
baselineEEG09          0.15     0.26     0.21     0.25     0.52     0.63      0.82           0.30       0.08   0.26      0.20     0.23     0.46     0.83      0.94        0.36
baselineEEG10          0.16     0.1      0.24     0.14     0.13     0.14      0.82           0.31       0.12    0.1      0.31     0.03     0.08     0.08      0.95        0.36
baselineEEG11          0.07     0.35     0.25     0.33     0.23     0.23      0.71           0.23       0.03   0.41      0.23     0.45     0.04     0.03      0.86        0.22
baselineEEG12          0.23     0.12     0.33     0.15     0.47     0.57      0.89           0.27       0.18   0.12      0.33     0.15     0.37     0.56      0.96        0.27

Dataset average        0.13     0.23∓    0.26**   0.24*    0.31**   0.33**    0.75***        0.29***    0.10   0.25*     0.27*    0.23*    0.23∓    0.27∓     0.84***     0.32***

∓ p < 0.1. *p < 0.05. **p < 0.01. ***p < 0.001. Significant differences between approaches where HAPPE shows the more favorable result are bolded.

Manual Segment Rejection with ICA                                                                 HAPPE retained more EEG data than the manual rejection
(Manual)                                                                                      approach across all measures. First, as the manual approach
The manual alternative approach reintroduces artifact rejection                               involves segment rejection, the number of retained data segments
before the ICA decomposition and MARA rejection steps.                                        was compared to the retained segment count after the optional,
However, the manual approach is not automatable and results                                   automated segment rejection step in HAPPE. HAPPE retained
in data loss from files that already have short lengths. For                                  a significantly greater number of data segments relative to the
the manual approach, data files were processed in HAPPE for                                   manual segment rejection approach [t (9) = 3.11, p = 0.0125,
filtering, channel subset selection, line noise removal, and bad                              n = 10], preserving 2.9 times the number of segments retained
channel detection. Data was then removed from HAPPE and                                       through manual rejection (HAPPE mean segment number: 98.9;
segmented into 2-s segments for manual artifact rejection (by                                 manual segment number: 33.6). The manual approach left 3
an experimenter with extensive manual EEG processing training                                 files with fewer than 20 segments, which may be insufficient
who was also blind to the HAPPE results). After manual rejection,                             for further post-processing analyses. The manual approach also
each file was input to ICA (as in HAPPE) with MARA component                                  resulted in MARA rejecting significantly more ICA components
rejection.                                                                                    than HAPPE [t (9) = 3.02, p = 0.0145, n = 10], and retained

Frontiers in Neuroscience | www.frontiersin.org                                         18                                                  February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                         Automated Processing Pipeline for Electroencephalography

 FIGURE 10 | Schematic illustrating the HAPPE pipeline in relation to seven alternative processing approaches. Processing steps that are consistent across
 approaches, and implemented in HAPPE, are highlighted in light green. Processing steps that are unique to the alternative approaches are highlighted in light blue.
 Independent component analysis is abbreviated to ICA. Multiple Artifact Rejection Algorithm is abbreviated to MARA. Wavelet-thresholded ICA is abbreviated to
 W-ICA. Artifact Subspace Reconstruction is abbreviated to ASR. Fully Automated Statistical Thresholding for EEG artifact Rejection is abbreviated to FASTER.
 Automatic EEG artifact Detector based on the Joint Use of Spatial and Temporal features is abbreviated to ADJUST. SemiAutomated Selection of Independent
 Components for Artifact Correction in the EEG is abbreviated to SASICA.

significantly less data variance after component rejection [t (9) =                    (criteria set for evaluating HAPPE performance previously).
3.18, p = 0.0112, n = 10], keeping only about half of the variance                     Despite the higher rates of data rejection, the manual approach
retained through HAPPE on average. Indeed, 3 files processed                           also had median and mean artifact probabilities more than twice
with the manual approach did not retain the minimum of 20%                             as large as those obtained in HAPPE, [median artifact: t (8) = 3.15,
of the data variance to be included in post-processing analyses                        p = 0.0117, n = 9; mean artifact: t (8) = 3.42, p = 0.0070, n = 9].

Frontiers in Neuroscience | www.frontiersin.org                                   19                                              February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                         Automated Processing Pipeline for Electroencephalography

Accordingly, half of the files had artifact probabilities above            with artifact rejection steps implemented here at the channel,
the 0.3 threshold for rejection from further analyses. Therefore,          epoch, and independent component levels. For each rejection
in addition to the disadvantage of requiring manual input for              step, FASTER calculates statistical parameters for the data and
each file, the manual approach did not result in either greater            rejects channels, epochs, or components with Z-scores above a
retained data or better retained data quality compared with                pre-specified threshold as outliers (here the default settings of
HAPPE.                                                                     Z-scores of 3 were applied). FASTER’s single-channel, single-
                                                                           epoch interpolation step was not included in the comparison
Artifact Subspace Reconstruction (ASR)                                     to HAPPE because this option has been integrated into HAPPE
                                                                           (an optional segment rejection setting) with acknowledgement
with ICA                                                                   of FASTER for this capability. FASTER performs optimally with
The ASR approach interpolates artifact-contaminated regions
                                                                           higher numbers of data points and channels, and assumes normal
in continuous data, guided by a period of clean data within
                                                                           distributions of uncontaminated EEG data, conditions that may
the same file (here, clean data was determined by the ASR
                                                                           not be met with highly-contaminated, short EEG recordings.
algorithm). Although ASR remains fully-automatable, unlike
                                                                           FASTER also uses information from EOG channels as one
HAPPE, it is not appropriate for event-related EEG processing.
                                                                           means to reject independent components, but EOG channel
Still, the performance of ASR was compared to HAPPE for
                                                                           recordings are not typically performed with developmental
processing resting-state EEG data. Data were processed as in
                                                                           populations (including the present data files), which may
HAPPE for filtering, channel selection, and electrical noise
                                                                           further impair FASTER performance in this context. Here, data
removal steps. The ASR approach was then carried out with
                                                                           were passed through the channel selection and CleanLine line
EEGlab’s Clean_rawdata functions adopted from BCILAB (Kothe
                                                                           noise removal steps first as in HAPPE. Data were then input
and Makeig, 2013; Mullen et al., 2015). Clean_rawdata contains
                                                                           to FASTER, where filtering, channel rejection, segmentation
bad channel rejection and ASR artifact interpolation steps.
                                                                           (into regular 2-s epochs as in HAPPE), segment rejection,
Channels were removed if they were flat for more than 10 s
                                                                           and ICA with component rejection steps were performed. To
or had correlations below 0.8 with the other channels’ data.
                                                                           generate the retained artifact metrics for FASTER-processed data
Channels were not removed in the presence of line-noise due to
                                                                           for comparison across approaches, data were then classified
the prior use of CleanLine. ASR was used to interpolate artifact
                                                                           (but not rejected) according to the 6 artifact features in
“bursts” with variance more than 5 standard deviations different
                                                                           MARA.
from the automatedly detected clean data, as in prior work with
                                                                              The FASTER approach retained more data than HAPPE, but
clinical populations (Grummett et al., 2014). Data segments post-
                                                                           also retained much higher rates of artifact. Specifically, FASTER
interpolation were removed with a time-window rejection setting
                                                                           rejected a lower percentage of independent components [t (9)
of 0.05 (aggressive segment rejection). Data were then submitted
                                                                           = −4.79, p = 0.001, n = 10] and retained significantly more
to ICA and MARA component rejection (as in HAPPE).
                                                                           EEG data variance [t (9) = 3.07, p = 0.013, n = 10]. However,
    HAPPE retained more EEG data than the ASR approach
                                                                           FASTER also retained far higher mean [t (9) = 17.36, p =
across all measures. Although ASR was designed for brief “bursts”
                                                                           0.000000031, n = 10] and median [t (9) = 16.14, p = 0.00000006,
of artifact in otherwise clean data, due to the high degree
                                                                           n = 10] artifact levels in the data, with mean artifact levels
of artifact contamination in the developmental data, the ASR
                                                                           almost 6 times higher and median artifact levels more than
approach interpolated an average of 35.7% of the EEG data per

## 8 times higher than those found in HAPPE -processed data.

file, which may constitute a prohibitively high interpolation rate.
                                                                           Every one of the example files met artifact retention criteria for
Even with the high rate of artifact interpolation, MARA rejected
                                                                           removal from further analyses post-FASTER processing. This
far higher percentages of independent components [t (9) = 4.86,
                                                                           pattern of high levels of retained data together with high levels
p = 0.001, n = 10] and retained far less EEG data variance [t (9)
                                                                           of retained artifact through FASTER processing is consistent
= 4.02, p = 0.003, n = 10] on the ASR-treated data than in
                                                                           with incomplete artifact segregation and rejection. Thus, in
HAPPE. The ASR approach also retained higher mean [t (9) =
                                                                           the context of developmental EEG files, HAPPE outperforms
3.04, p = 0.014, n = 10] and median [t (9) = 2.55, p = 0.031,
                                                                           FASTER in rejecting EEG artifact.
n = 10] artifact levels in the data post-component rejection
compared to HAPPE. Consequently, the ASR approach resulted
in half of the example files meeting either the retained variance          FASTER with MARA Component Rejection
or retained artifact criteria for removal from further analyses,
Thus, by rejecting more EEG data but also retaining higher
                                                                           (FASTER-MARA)
                                                                           Next, we tested whether combining the FASTER approach
levels of artifact, the ASR approach performed less successfully
                                                                           with MARA independent component rejection would lead
than HAPPE across all measures in the context of developmental
                                                                           to improved artifact rejection for developmental EEG files
resting-state EEG files.
                                                                           compared to the combination of W-ICA with MARA rejection
                                                                           in HAPPE. Data were processed as above in FASTER [see
Fully Automated Statistical Thresholding                                   section Fully Automated Statistical Thresholding for EEG
for EEG Artifact (FASTER)                                                  Artifact (FASTER)] and all retained independent components
FASTER is a fully-automated pipeline that transforms EEG                   were then subjected to MARA classification and rejection. The
data from raw files to processed data inputs for analyses,                 combined FASTER-MARA approach rejected significantly more

Frontiers in Neuroscience | www.frontiersin.org                       20                                        February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                          Automated Processing Pipeline for Electroencephalography

components [t (9) = 4.4, p = 0.002, n = 10] and retained far                information is present, which is typically not present or
less EEG data variance than HAPPE [t (9) = −5.23, p = 0.001,                reliably calculated for developmental data. Thus, the observed
n = 10]. Moreover, the FASTER-MARA approach resulted in                     SASICA performance with developmental EEG may not reflect
higher mean [t (9) = 7.41, p = 0.00018, n = 10] and median                  its entire capability with the lower-artifact, adult EEG data
[t (9) = 7.41, p = 0.000040, n = 10] artifact levels in the                 on which it was tested. Here, filtering, channel selection,
preserved components compared to HAPPE. Indeed, 6 of the                    electrical noise removal, bad channel rejection, W-ICA, and

## 10 example files met either the retained variance or retained               ICA steps were all performed as in HAPPE to optimize

artifact criteria for removal from further analyses using the               the ICA decomposition classified by SASICA. Data were
FASTER-MARA approach. Therefore, HAPPE retained EEG data                    then segmented into regular 2-s epochs and subjected to
variance while rejecting EEG artifact more successfully than                SASICA component classification, with manual rejection of
the FASTER-MARA approach for these developmental EEG                        all recommended components. All features that could be
files.                                                                      calculated with the developmental example files were employed
                                                                            to classify components, including the autocorrelation feature
W-ICA with Automatic EEG Artifact                                           (with automatic correlation threshold with 20 ms lag selected),
Detection Based on the Joint Use of                                         focal component feature (automatic Z threshold selected), focal
Spatial and Temporal Features (W-ICA with                                   trial activity (automatic Z threshold selected), signal to noise
                                                                            ratio feature (with default settings and threshold ratio of 1), and
ADJUST)                                                                     correlation with other channels feature (automatic comparison
ADJUST is a fully-automated algorithm for classifying and                   to other channels and threshold of 4). Retained artifact metrics
rejecting independent components using a combination of spatial             for comparison across approaches were then generated as
and temporal data features optimized for detecting blinks, eye              before through artifact feature classification in MARA without
movements, and generic discontinuities. Importantly, ADJUST                 rejection.
was not designed to robustly detect other kinds of artifact,                    SASICA did not significantly differ from HAPPE in the
including EMG artifact that frequently occurs in developmental              amount of EEG signal retained post-component rejection by
and patient populations. Here, filtering, channel selection,                any metric. That is, SASICA did not statistically differ from
electrical noise removal, bad channel rejection, W-ICA, and                 HAPPE in either the percent of components rejected [t (9) =
ICA steps were all performed as in HAPPE to optimize the                    −1.530, p = 0.160, n = 10] or the amount of EEG variance
ICA decomposition classified by ADJUST. Data were then                      retained after rejection [t (9) = 1.61, p = 0.143, n = 10]. However,
subjected to ADJUST component rejection instead of MARA-                    SASICA retained significantly higher mean [t (9) = 3.302, p =
based rejection. As with the FASTER approach, retained artifact             0.009, n = 10] artifact levels after component rejection compared
metrics for comparison across approaches were then generated                with HAPPE. Indeed, half of the data files met the artifact
through the artifact feature classification in MARA (without                retention criteria for removal from further analysis with the
component rejection).                                                       SASICA approach. There was also a trend-level difference with
    The ADJUST approach retained somewhat more EEG data                     higher median artifact levels in retained data through SASICA
variance than HAPPE [t (9) = 2.33, p = 0.044, n = 10], although             compared with HAPPE [t (9) = 1.96, p = 0.082, n = 10]. Thus,
it did not reject significantly fewer components than HAPPE [t (9)          while SASICA retains comparable amounts of EEG variance,
= −1.64, p = 0.14, n = 10]. However, ADJUST retained higher                 the higher level of retained artifact makes it less successful than
mean [t (9) = 3.48, p = 0.007, n = 10] and median [t (9) = 2.27, p =        HAPPE processing developmental data.
0.050, n = 10] artifact levels compared to HAPPE, and half of the
example files met the artifact retention criteria for removal from
further analysis with the ADJUST approach. Taken together, this
pattern of increased data variance retention along with increased

## DISCUSSION

artifact levels suggests more incomplete artifact segregation and           EEG recordings like those collected with developmental
rejection during ADJUST compared with HAPPE, most likely                    populations present particular challenges from a data processing
due to the EMG artifacts that ADJUST was not designed to                    perspective, as they typically contain a high degree of artifact
robustly eliminate.                                                         contamination, can by necessity be shorter than recordings
                                                                            collected in adults, and are often recorded in the absence
W-ICA with Semiautomatic Selection of                                       of polygraphic signals for localizing physiological artifact.
Independent Components for Artifact                                         Multiple toolboxes and pipelines exist for various steps of EEG
Correction in EEG (W-ICA with SASICA)                                       processing (e.g., FASTER, SASICA, ADJUST, ASR, TAPEEG),
The last approach compared to HAPPE was SASICA, a semi-                     but these softwares are often optimized for conditions that
automated software for classifying and rejecting independent                are not met for these EEG classes due to data’s constraints. To
components using a combination of data features and statistical             date, there is a paucity of resources tested with or targeting
thresholds to guide manual component rejection. SASICA was                  EEG data with high-artifact levels, short recording lengths, or
not designed to be fully-automated, a drawback in processing                absent physiological signal co-recordings. As demonstrated
large datasets. Unfortunately, as in FASTER, SASICA performs                above, direct application of contemporary processing strategies
optimally when EOG channel information and dipole fit                       used with typically-functioning adults, like ICA, without

Frontiers in Neuroscience | www.frontiersin.org                        21                                        February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                       Automated Processing Pipeline for Electroencephalography

additional pre-processing considerations are not effective               the amplitude of the EEG signal (and thus any EEG power
under these short-length, high-noise conditions. However, as             estimates) is often decreased through both W-ICA and ICA
fields move toward larger sample sizes with higher-density               approaches. Prior research has also found power spectrum and
EEG channel layouts, the traditional manual data rejection               coherence measure distortions after using ICA. However, these
approach used in many labs is becoming unsustainable.                    disruptions are improved using the W-ICA approach (although
Moreover, despite the heightened importance of EEG data                  formal statistical comparisons were not reported; Castellanos and
quality monitoring and reporting in fields with the highest rates        Makarov, 2006). To the extent that W-ICA reduces the number
of artifact contamination, no standardized metrics are currently         of components rejected through subsequent ICA in HAPPE,
systematically referenced in the literature (Cuevas et al., 2014;        this potential distortion may be reduced relative to alternative
Keil et al., 2014).                                                      ICA approaches in HAPPE as well. In the present example
    HAPPE addresses each of these challenges as an automated             files, the EEG signal morphology and shape of the EEG power
EEG pipeline optimized for short recordings and/or high levels           spectrum appear preserved (see also Levin et al., under review, for
of artifact. HAPPE also encourages standardized reporting of             illustrations of this effect). Still, he magnitude of absolute (raw)
processing performance through its report of data quality metrics        power values generated on HAPPE-processed EEG data should
and the sample distributions for these metrics from a large              not be directly compared to those from data processed without
developmental dataset for reference. Evaluation with these data          either W-ICA or ICA due to the established differences in signal
quality metrics revealed that HAPPE’s combination of W-ICA               magnitude.
and ICA with MARA-based component rejection outperformed                     HAPPE is freely available, covered under the terms of
seven alternative artifact rejection approaches under conditions         the GNU General Public License (version 3) (Free Software
of high artifact, short EEGs. That is, relative to these other           Foundation, 2007). HAPPE can be used as stand-alone software
approaches, HAPPE both rejected a greater proportion of                  as presented here, and through the Batch EEG Automated
artifacts and in almost all cases, simultaneously preserved a            Processing Platform (BEAPP) software (see accompanying
greater proportion of the underlying signal. HAPPE also retained         manuscript submission to this issue). HAPPE and associated files
more files per dataset with sufficient data for analyses than            may be accessed at: https://github.com/lcnhappe/happe.
any of the alternative approaches. This robust performance
achieved with the small example dataset is supported by                  AUTHOR CONTRIBUTIONS
the post-HAPPE data quality metric distributions across a
much larger developmental dataset of 867 files. HAPPE thus               LG-D conceived of HAPPE and drafted the manuscript. LG-D,
constitutes a robust approach and pipeline to meet the growing           AM contributed and tested code. LG-D, AM, CW, and AL
need for automated, accessible pipelines for EEG processing,             contributed to the design of HAPPE, analysis, and interpretation
especially for developmental neuroscience and psychology                 of data, critically revised the manuscript for intellectual content,
fields.                                                                  and approved the final version for submission.
    There are several limitations to HAPPE that should also be
considered. Foremost is that in most cases users must select             FUNDING
a subset of channels for processing in HAPPE ashigh-density
EEG recordings in developmental samples most likely will not             Support for this work was provided by the American Brain
meet the data-length requirements for robust ICA decomposition           Foundation (to AL), Autism Science Foundation (to AL),
without a dimension reduction step. An alternative reduction             Nancy Lurie Marks Family Foundation (to AL), the Brain
approach to channel subset selection is to perform principal             and Behavior Research Foundation (to AL), and the National
component analysis (PCA) on the entire channel set and                   Institutes of Health (R01-DC010290, to Helen Tager-Flusberg
then pass a subset of the resulting PCA components to ICA                and Charles Alexander Nelson, for the EEG dataset used in this
(instead of channel-level data). It should be noted, though,             manuscript). Support for this work was provided by NIH grant
that the PCA approach introduces nonlinearities into the data            1T32MH112510 to CW.
(a slight corruption of the signal), and through selecting a
PCA component subset, some amount of brain-origin signal is              ACKNOWLEDGMENTS
discarded with the rejected components (Onton and Makeig,
2006). For these reasons, the current version of HAPPE                   The authors wish to acknowledge Dr. Charles A. Nelson and Dr.
implements the channel subset approach, ensuring the entirety            Helen Tager-Flusberg for providing the EEG dataset on which
of the selected channels’ data is processed and preserved as             HAPPE was initially developed and tested.
native EEG signal. A second limitation is that HAPPE is not
currently suitable for preprocessing data intended for Event-            SUPPLEMENTARY MATERIAL
related potential (ERP) analyses, due to its utilization of a

## 1 Hz high-pass filter (Acunzo et al., 2012). A complimentary             The Supplementary Material for this article can be found

HAPPE pipeline appropriate for ERP pre-processing is currently           online at: https://www.frontiersin.org/articles/10.3389/fnins.
being developed and will be made publically available. Lastly,           2018.00097/full#supplementary-material

Frontiers in Neuroscience | www.frontiersin.org                     22                                        February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                             Automated Processing Pipeline for Electroencephalography

REFERENCES                                                                                   oi=fnd&pg=PR12&dq=wavelet$+$thresholding&ots=DYAonUEX0h&sig=
                                                                                             OovD0XjG4Aac5OZYpwo9S-E3sRk#v=onepage&q=waveletthresholding&f$=
Acunzo, D., MacKenzie, G., and Van Rossum, M. (2012). Systematic biases                      $false
   in early ERP and ERF components as a result of high-pass filtering.                    Jung, T.-P., Humphries, C., Lee, T.-W., Makeig, S., Mckeown, M. J., Iragup, V.,
   J. Neurosci. Methods 209, 212–218. doi: 10.1016/j.jneumeth.2012.                          et al. (1998). Extended ICA Removes Artifacts from Electroencephalographic

## 06.011                                                                                    Recordings. Available online at: http://papers.nips.cc/paper/1343-extended-

Albera, L., Kachenoura, A., Comon, P., Karfoul, A., Wendling, F., Senhadji,                  ica-removes-artifacts-from-electroencephalographic-recordings.pdf
   L., et al. (2012). ICA-based EEG denoising: a comparative analysis                     Kabdebon, C., Leroy, F., Simmonet, H., Perrot, M., Dubois, J., and Dehaene-
   of fifteen methods. Bull. Polish Acad. Sci. Tech. Sci. 60, 407-418.                       Lambertz, G. (2014). Anatomical correlations of the international
   doi: 10.2478/v10175-012-0052-3                                                            10–20 sensor placement system in infants. Neuroimage 99, 342–356.
Al-Qazzaz, N., Hamid Bin Mohd Ali, S., Ahmad, S., Islam, M., and Escudero,                   doi: 10.1016/j.neuroimage.2014.05.046
   J. (2017). Automatic artifact removal in EEG of normal and demented                    Keil, A., Debener, S., Gratton, G., Junghöfer, M., Kappenman, E. S., Luck, S. J.,
   individuals using ICA–WT during working memory tasks. Sensors 17:1326.                    et al. (2014). Committee report: publication guidelines and recommendations
   doi: 10.3390/s17061326                                                                    for studies using electroencephalography and magnetoencephalography.
Bigdely-Shamlo, N., Mullen, T., Kothe, C., Su, K.-M., and Robbins, K. A. (2015).             Psychophysiology 51, 1–21. doi: 10.1111/psyp.12147
   The PREP pipeline: standardized preprocessing for large-scale EEG analysis.            Kothe, C., and Makeig, S. (2013). BCILAB: a platform for brain-
   Front. Neuroinform. 9:16. doi: 10.3389/fninf.2015.00016                                   computer interface development. J. Neural Engineer. 10:056014.
Castellanos, N. P., and Makarov, V. A. (2006). Recovering EEG brain signals:                 doi: 10.1088/1741-2560/10/5/056014
   artifact suppression with wavelet enhanced independent component analysis.             Lansbergen, M., Arns, M., van Dongen-Boomsma, M., Spronk, D., and
   J. Neurosci. Methods 158, 300–312. doi: 10.1016/j.jneumeth.2006.05.033                    Buitelaar, J. (2011). The increase in theta/beta ratio on EEG in boys
Chaumon, M., Bishop, D. V., and Busch, N. A. (2015). A practical                             with attention deficit/hyperactivity disorder is mediated by slow alpha
   guide to the selection of independent components of the                                   peak frequency. Prog. Neuro-Psychopharmacol. Biol. Psychiatry 35, 47–52.
   electroencephalogram for artifact correction. J. Neurosci. Methods. 205,                  doi: 10.1016/j.pnpbp.2010.08.004
   47–63. doi: 10.1016/j.jneumeth.2015.02.025                                             Makeig, S., Jung, T.-P., Bell, A. J., and Sejnowski, T. J. (1996). Independent
Cuevas, K., Cannon, E. N., Yoo, K., and Fox, N. A. (2014). The Infant EEG Mu                 Component Analysis of Electroencephalographic Data. Available online at:
   Rhythm: methodological considerations and best practices. Dev. Rev. 34, 26–43.            http://papers.nips.cc/paper/1091-independent-component-analysis-of-
   doi: 10.1016/j.dr.2013.12.001                                                             electroencephalographic-data.pdf
Delorme, A., and Makeig, S. (2004). EEGLAB: an open source toolbox for analysis           Mitra, P. P., and Pesaran, B. (1999). Analysis of dynamic brain imaging data.
   of single-trial EEG dynamics including independent component analysis. J.                 Biophys. J. 76, 691–708. doi: 10.1016/S0006-3495(99)77236-X
   Neurosci. Methods 134, 9–21. doi: 10.1016/j.jneumeth.2003.10.009                       Mognon, A., Jovicich, J., Bruzzone, L., and Buiatti, M. (2011). ADJUST: An
Delorme, A., Makeig, S., and Sejnowski, T. (2001). Automatic artifact rejection              automatic EEG artifact detector based on the joint use of spatial and temporal
   for EEG data using high-order statistics and independent component analysis.              features. Psychophysiology 48, 229–240. doi: 10.1111/j.1469-8986.2010.
   Proceedings of the Third International ICA Conference (San Diego, CA).                    01061.x
   Available online at: http://www.sccn.ucsd.edu/arno/indexpubli.html                     Mullen, T. (2012). CleanLine EEGLAB Plugin. San Diego, CA: Neuroimaging
Delorme, A., Sejnowski, T., and Makeig, S. (2007). Enhanced detection of artifacts           Informatics Toolsand Resources Clearinghouse (NITRC).
   in EEG data using higher-order statistics and independent component analysis.          Mullen, T., Kothe, C., Chi, Y. M., Ojeda, A., Kerth, T., Makeig, S., et al. (2013).
   Neuroimage 34, 1443–1449. doi: 10.1016/j.neuroimage.2006.11.004                           Real-time modeling and 3D visualization of source dynamics and connectivity
Donoho, D. L. (1995). De-noising by soft-thresholding. IEEE Trans. Inf. Theory 41,           using wearable EEG. Conf. Proc. IEEE Eng. Med. Biol. Soc. 2013, 2184–2187.
   613–627. doi: 10.1109/18.382009                                                           doi: 10.1109/EMBC.2013.6609968
Donoho, D. L., and Johnstone, I. M. (1994). Ideal spatial adaptation by wavelet           Mullen, T., Kothe, C., Chi, Y., Ojeda, A., Kerth, T., Makeig, S., et al. (2015). Real-
   shrinkage. Biometrika 81, 425–455. doi: 10.1093/biomet/81.3.425                           time neuroimaging and cognitive monitoring using wearable dry EEG. IEEE
Free Software Foundation (2007). GNU General Public License. Available online at:            Trans. Biomed. Eng. 62, 2553-2567. doi: 10.1109/TBME.2015.2481482
   http://www.gnu.org/licenses/gpl.html                                                   Nolan, H., Whelan, R., and Reilly, R. B. (2010). FASTER: fully automated statistical
Gabard-Durnam, L., Tierney, A. L., Vogel-Farley, V., Tager-Flusberg, H., and                 thresholding for EEG artifact rejection. J. Neurosci. Methods 192, 152–162.
   Nelson, C. A. (2015). Alpha asymmetry in infants at risk for autism spectrum              doi: 10.1016/j.jneumeth.2010.07.015
   disorders. J. Autism Dev. Disord. 45, 473-480. doi: 10.1007/s10803-013-1926-4          Onton, J., and Makeig, S. (2006). “Information based modeling of event-related
Gandhi, T., Panigrahi, B., and Anand, S. (2011). A comparative study of                      brain dynamics,” in Progress in Brain Research, eds C. Neuper and W. Klimesch
   wavelet families for EEG signal classification. Neurocomputing 74, 3051–3057.             (Amsterdam: Elsevier), 99-120.
   doi: 10.1016/j.neucom.2011.04.029                                                      Piazza, C., Cantiani, C., Akalin-Acar, Z., Miyakoshi, M., Benasich, A. A.,
Grandchamp, R., Braboszcz, C., Makeig, S., and Delorme, A. (2012). “Stability                Reni, G., et al. (2016). ICA-derived cortical responses indexing rapid multi-
   of ICA decomposition across within-subject EEG datasets,” in 2012 Annual                  feature auditory processing in six-month-old infants. Neuroimage 133, 75-87.
   International Conference of the IEEE Engineering in Medicine and Biology                  doi: 10.1016/j.neuroimage.2016.02.060
   Society (IEEE), 6735–6739. Available online at: http://ieeexplore.ieee.org/            Rong-Yi, Y., and Zhong, C. (2005). Blind source separation of multichannel
   document/6347540/                                                                         electroencephalogram based on wavelet transform and ICA. Chinese. Phys. 14,
Grin-Yatsenko, V., Baas, I., Ponomarev, V., and Kropotov, J. (2010).                         2176–2180. doi: 10.1088/1009-1963/14/11/006
   Independent component approach to the analysis of EEG recordings at                    Särelä, J., Fi, J. S., Vigário, R., and Fi, R. V. (2003). Overlearning in marginal
   early stages of depressive disorders. Clin. Neurophysiol. 121, 281–289.                   distribution-based ICA: analysis and solutions. J. Mach. Learn. Res. 4,
   doi: 10.1016/j.clinph.2009.11.015                                                         1447–1469.
Grummett, T., Fitzgibbon, S. P., Lewis, T., DeLosAngeles, D., Whitham, E.,                Stroganova, T., Orekhova, E., and Posikera, I. (1999). EEG alpha rhythm in infants.
   Pope, K., et al. (2014). Constitutive spectral EEG peaks in the gamma range:              Clin. Neurophysiol. 110, 997–1012. doi: 10.1016/S1388-2457(98)00009-1
   suppressed by sleep, reduced by mental activity and resistant to sensory               Tierney, A. L., Gabard-Durnam, L., Vogel-Farley, V., Tager-Flusberg, H., and
   stimulation. Front. Hum. Neurosci. 8:927. doi: 10.3389/fnhum.2014.00927                   Nelson, C. A. (2012). Developmental trajectories of resting eeg power:
Hatz, F., Hardmeier, M., Bousleiman, H., Rüegg, S., Schindler, C., and Fuhr,                 An endophenotype of autism spectrum disorder. PLoS ONE 7:e39127.
   P. (2015). Reliability of fully automated versus visually controlled pre-                 doi: 10.1371/journal.pone.0039127
   and post-processing of resting-state EEG. Clin Neurophysiol. 126, 268–274.             Tran, Y., Craig, A., Boord, P., and Craig, D. (2004). Using independent
   doi: 10.1016/j.clinph.2014.05.014                                                         component analysis to remove artifact from electroencephalographic measured
Jansen, M. (2012). Noise Reduction by Wavelet Thresholding. Available online                 during stuttered speech. Med. Biol. Eng. Comput. 42, 627–633. doi: 10.1007/
   at:       https://books.google.com/books?hl=en&lr=&id=WKTSBwAAQBAJ&                       BF02347544

Frontiers in Neuroscience | www.frontiersin.org                                      23                                                February 2018 | Volume 12 | Article 97

---

Gabard-Durnam et al.                                                                                             Automated Processing Pipeline for Electroencephalography

Winkler, I., Brandl, S., Horn, F., Waldburger, E., Allefeld, C., and Tangermann,             ICA and adaptive combining of tentative reconstructions. Physiol. Meas. 33,
   M. (2014). Robust artifactual independent component classification for                    N39–N49. doi: 10.1088/0967-3334/33/8/N39
   BCI practitioners. J. Neural. Eng. 11:035013. doi: 10.1088/1741-2560/11/3/

## 035013                                                                                 Conflict of Interest Statement: The authors declare that the research was

Winkler, I., Debener, S., Muller, K.-R., and Tangermann, M.                               conducted in the absence of any commercial or financial relationships that could
   (2015). On the influence of high-pass filtering on ICA-                                be construed as a potential conflict of interest.
   based artifact reduction in EEG-ERP. Conf. Proc. IEEE Eng.
   Med.      Biol.    Soc.   2015,    4101–4105.      doi:   10.1109/EMBC.2015.           Copyright © 2018 Gabard-Durnam, Mendez Leal, Wilkinson and Levin. This is an

## 7319296                                                                                open-access article distributed under the terms of the Creative Commons Attribution

Winkler, I., Haufe, S., and Tangermann, M. (2011). Automatic classification of            License (CC BY). The use, distribution or reproduction in other forums is permitted,
   artifactual ICA-components for artifact removal in EEG signals. Behav. Brain           provided the original author(s) and the copyright owner are credited and that the
   Funct. 7:30. doi: 10.1186/1744-9081-7-30                                               original publication in this journal is cited, in accordance with accepted academic
Zima, M., Tichavsky, P., Paul, K., and Krajca, V. (2012). Robust removal of short-        practice. No use, distribution or reproduction is permitted which does not comply
   duration artifacts in long neonatal EEG recordings using wavelet-enhanced              with these terms.

Frontiers in Neuroscience | www.frontiersin.org                                      24                                               February 2018 | Volume 12 | Article 97

---