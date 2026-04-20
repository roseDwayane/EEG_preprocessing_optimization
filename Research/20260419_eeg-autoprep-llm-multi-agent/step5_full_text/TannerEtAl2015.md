---
citation_key: "TannerEtAl2015"
title: "How Inappropriate High-Pass Filters Can Produce Artifactual Effects and Incorrect Conclusions in ERP Studies"
authors: "D. Tanner; K. Morgan-Short; S. Luck"
year: 2015
doi: "10.1111/psyp.12437"
arxiv_id: ""
journal: "Psychophysiology"
source: "publisher PDF [user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 5.0
cluster: "eeg_preprocessing_expert"
pdf_file: "full_pdf/Tanner2015.pdf"
---

# How Inappropriate High-Pass Filters Can Produce Artifactual Effects and Incorrect Conclusions in ERP Studies

**Authors**: D. Tanner, K. Morgan-Short, S. Luck
**Year**: 2015
**Journal/Venue**: Psychophysiology
**DOI**: [10.1111/psyp.12437](https://doi.org/10.1111/psyp.12437)

> **Screening**: Tier 1 · composite 5.0 · cluster `eeg_preprocessing_expert` · Tanner high-pass filter artifacts — canonical filter-selection caveat.

---

## Full Text (extracted from PDF)

Psychophysiology, 52 (2015), 997–1009. Wiley Periodicals, Inc. Printed in the USA.
          V 2015 Society for Psychophysiological Research
Copyright C
DOI: 10.1111/psyp.12437

How inappropriate high-pass filters can produce artifactual
effects and incorrect conclusions in ERP studies
of language and cognition

DARREN TANNER,a KARA MORGAN-SHORT,b AND STEVEN J. LUCKc
a
 Department of Linguistics, Beckman Institute for Advanced Science and Technology, Neuroscience Program,
University of Illinois at Urbana-Champaign, Urbana, Illinois, USA
b
  Department of Hispanic and Italian Studies, Department of Psychology, University of Illinois at Chicago, Chicago, Illinois, USA
c
 Department of Psychology, Center for Mind and Brain, University of California Davis, Davis, California, USA


## Abstract

Although it is widely known that high-pass filters can reduce the amplitude of slow ERP components, these filters can
also introduce artifactual peaks that lead to incorrect conclusions. To demonstrate this and provide evidence about
optimal filter settings, we recorded ERPs in a typical language processing paradigm involving syntactic and semantic
violations. Unfiltered results showed standard N400 and P600 effects in the semantic and syntactic violation
conditions, respectively. However, high-pass filters with cutoffs at 0.3 Hz and above produced artifactual effects of
opposite polarity before the true effect. That is, excessive high-pass filtering introduced a significant N400 effect
preceding the P600 in the syntactic condition, and a significant P2 effect preceding the N400 in the semantic
condition. Thus, inappropriate use of high-pass filters can lead to false conclusions about which components are
influenced by a given manipulation. The present results also lead to practical recommendations for high-pass filter
settings that maximize statistical power while minimizing filtering artifacts.
Descriptors: ERP, High-pass filter, Filtering artifacts, N400, P600

The progress of science requires that experimental results are valid,            to apply filters to their data.1 Although all filters distort time-
replicable, and generalizable. In any domain of experimental                     domain data to some extent, filtering can be beneficial by removing
inquiry, however, decisions must be made about data cleaning and                 frequency components unlikely to be of cortical origin (e.g., muscle
processing procedures, and the choices made in any given study                   activity, skin potentials, or electrical line noise) thereby improving
could potentially impact whether these goals are realized. In the                signal-to-noise in the data and statistical power (Kappenman &
domain of human electrophysiology, researchers using EEG and                     Luck, 2010). Additionally, some filtering of high frequencies is
ERPs to study cognition must make numerous choices about                         necessary during digitization in order to avoid aliasing artifacts
recording and postprocessing parameters, including when and how                  (see Luck, 2014). In other words, the benefits of filtering outweigh
                                                                                 the costs when appropriate filter parameters are used.
                                                                                     However, to meet the goals of producing valid findings that
                                                                                 accurately reflect the brain processes being recorded, it is important
                                                                                 for researchers to understand how some filter settings may lead to
                                                                                 significant distortion of the ERP waveforms and thereby result in
We would like to thank Camill Burden and members of the Cognition                misleading conclusions. Whereas some recent discussion has
of Second Language Acquisition Lab at the University of Illinois-                focused on low-pass filters (i.e., filters that attenuate high frequen-
Chicago for assistance in data collection. We would additionally like to         cies) and how they may impact conclusions about the time course
thank members of the Beckman Institute EEG group and Illinois Elec-
trophysiology and Language Processing Lab at the University of Illinois
                                                                                 of ERP effects (e.g., Rousselet, 2012; VanRullen, 2011; Widmann
at Urbana-Champaign for comments and discussion. We also thank
Cyma Van Petten and three anonymous reviewers for helpful comments
on this manuscript. This study was made possible by grant
R25MH080794 to SJL.                                                                  1. The term filter can be applied to many types of signal processing
    Address correspondence to: Darren Tanner, Department of Linguis-             procedures. We use the term in this paper to refer to the most common
tics, 4080 Foreign Languages Building, MC-168, University of Illinois            class of filters used in EEG/ERP processing, which can be described in
at Urbana-Champaign, 707 S. Mathews Ave., Urbana, IL 61810, USA.                 terms of a frequency response function that specifies the amount of
E-mail: dstanner@gmail.com                                                       attenuation for each frequency band.
                                                                           997

---

                                                                                                                                                            14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
998                                                                                                        D. Tanner, K. Morgan-Short, and S.J. Luck

                               +5µV                                                                 +5µV
                    A                                                                   C
              Low-pass filter                                                  Low-pass filter
       Half-amplitude cut-off = 2 Hz                                    Half-amplitude cut-off = 30 Hz

                                      0ms                                1500ms                            0ms                              1500ms
                                                  Filter Distortions

                                                                                  Unfiltered
                                                                                  Filtered

                               +5µV                                                                 +5µV
                    B                                                                   D
             High-pass filter                                                 High-pass filter
       Half-amplitude cut-off = 2 Hz                                   Half-amplitude cut-off = 0.01 Hz

                                      0ms                                1500ms                            0ms                              1500ms

                                                  Filter Distortions

Figure 1. Effects of filtering on a simulated P600-like ERP component. The simulated component is a single-cycle cosine wave with an amplitude of
5mV, onset of 500 ms poststimulus, and duration of 800 ms. The simulated component was embedded in 20 s of zero values to avoid filtering edge
effects. A and B: Distortions caused by 2 Hz low-pass (A) and high-pass (B) filters. C and D: No visible distortion to the original waveform with 30
Hz low-pass (C) and 0.01 Hz high-pass (D) filters. Filter frequencies correspond to the half-amplitude (-6 dB) cutoff (12 dB/octave roll-off).

& Schr€oger, 2012), our goal here is to assess the impact of high-                may lead to the presence of a statistically significant but artifactual
pass filters (i.e., filters that attenuate low frequencies) on slower             effect. More specifically, high-pass filters can produce artifactual
cortical potentials such as the N2, the P300, the N400, the late posi-            deflections of opposite polarity and/or artifactual oscillatory activ-
tive potential, etc. (cf. Acunzo, MacKenzie, & van Rossum, 2012;                  ity before and after an elicited experimental effect of interest.
Widmann, Schr€oger, & Maess, 2015). For the sake of concreteness,                     Figure 1 shows examples of these filter distortions with an arti-
we will focus our analyses on ERP components that are commonly                    ficial ERP waveform consisting of a single cycle of a cosine wave,
studied in language comprehension (the N400 and P600), demon-                     which resembles a P600 waveform (see below).2 When this wave-
strating that misapplication of high-pass filters can distort the ERP             form is low-pass filtered with a half-amplitude cutoff of 2 Hz (to
waveform in ways that lead to spurious conclusions about the                      remove high frequencies), this effectively “spreads out” the voltage
engagement of the cognitive processes under investigation. How-                   in time, causing the onset to start earlier and the offset to end later
ever, our conclusions apply broadly to all slow components.                       (Figure 1A). Panel B depicts the result of applying a high-pass fil-
     Since the seminal paper of Duncan-Johnson and Donchin                        ter with the same half-amplitude cutoff at 2 Hz. The filters depicted
(1979), it has been widely known that excessive use of high-pass fil-             in Panels A and B are exactly opposite; one passes low frequencies
ters can reduce the amplitude of late, slow endogenous components.                and the other attenuates low frequencies. Consequently, the distor-
They showed that, as the high-pass filter cutoff frequency became                 tion produced by the high-pass filter has the opposite polarity of
progressively higher, the amplitude of the P300 elicited by deviant               the distortion produced by the low-pass filter (see Luck, 2014, for a
tone bursts became correspondingly smaller. This amplitude reduc-                 detailed discussion of these filtering artifacts; see also Widmann
tion was apparent already with time constants as long as 1 s (0.16               et al., 2015, for a more technical overview of digital filter imple-
Hz high-pass cutoff). More recently, Hajcak and colleagues (Hajcak,               mentation). In other words, whereas the spreading of the waveform
Weinberg, MacNamara, & Foti, 2012) provided a similar caution                     produced by the low-pass filter in Panel A is positive in polarity
about amplitude reductions caused by high-pass filters in the context             (because the waveform being filtered consists of a single positive
of the late positive potential (LPP) elicited by emotionally arousing             peak), the spreading of the waveform produced by the high-pass
stimuli. In their study, LPP amplitude was markedly attenuated with               filter in Panel B is negative.
a .5 Hz high-pass filter and virtually eliminated with a 1 Hz filter.                 The “inverted spreading” produced by high-pass filters is partic-
While these effects on ERP amplitudes are of clear methodological                 ularly problematic, because it introduces new peaks into the wave-
significance, they also have larger implications for theory building,             form, and this may lead researchers to conclude that a given
in that cross-study comparisons and meta-analysis of ERP effect                   experimental manipulation is impacting multiple components rather
magnitudes become difficult when filter cutoffs vary across reported              than a single component. Thus, high-pass filtering does not merely
experiments. Although filtering requirements will necessarily differ              reduce the amplitude of a slow component, it can create artifactual
depending on factors such as the ERP component under investiga-                   peaks that lead to completely invalid conclusions. Note that filters
tion, the recording environment, and the participant population, it is            with steeper roll-offs may produce oscillating artifacts and not just
important for researchers to have a clear understanding of how their              single peaks (Benar, Chauvière, Bartolomei, & Wendling, 2010;
filter settings might distort their waveforms and lead to incorrect or            Yeung, Bogacz, Holroyd, Nieuwenhuis, & Cohen, 2007).
misleading conclusions.                                                               It is important to note that the magnitude of these filter distor-
     Although it is widely known that high-pass filters may attenuate             tions depends on the cutoff frequencies of the filters, with greater
ERP effects, it is less widely known that these filters may induce
artifactual effects into the ERP waveform. In other words, high-

## 2. Note that this waveform is similar in properties to other slower

pass filters may not merely lead to the absence of an effect, they                cortical potentials, such as the P300, LPP, etc.

---

                                                                                                                                                  14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
High-pass filtering and artifactual ERP effects                                                                                            999

 +5µV                                                     .01 Hz         mendations are made in a widely used introductory text on ERPs
                                                          .1 Hz          (Luck, 2005, 2014). Some recent studies and methodological
                                                          .3 Hz
                                                          .5 Hz          reviews in the clinical and cognitive EEG literature have also cau-
                                                          .7 Hz          tioned against the use of excessive high-pass filters precisely

## 1 Hz           because of the possibility for introducing artifacts (Acunzo et al.,

                                                                         2012; Benar et al., 2010; Yeung et al., 2007; see also Widmann
                                                                         et al., 2015). Whereas the vast majority of studies report filter cut-
                                                                         offs within the recommended range of 0.01–0.1 Hz, even a brief
                                                                         survey of papers published in highly regarded journals, including
                                                                         respected neuroscience and electrophysiology journals, will turn up
                                                                         numerous ERP papers with filters exceeding these values, includ-
                                                                         ing cutoff values as high as 2 Hz despite these cautions (e.g., Neno-
                                                                         nen, Shestakova, Huotilainen, & N€aa€t€anen, 2005). Part of the
 −5µV                                                                    problem may be that artifactual effects induced by filtering may
                                                                         not readily be recognized as artifactual, as they could resemble the-
        0ms              500ms            1000ms             1500ms      oretically relevant and/or expected ERP effects. Empirical data are
                                                                         needed to demonstrate that these artifacts have a practical impact.
Figure 2. Effects of different high-pass filter settings (24 dB/octave   The goal of the present study is therefore to make the problems
roll-off) on the simulated P600 component.                               associated with excessive high-pass filtering more concrete by
                                                                         showing how they may lead to inappropriate conclusions about
                                                                         cognitive processing in real data from a typical language ERP para-
distortion as more of the signal is attenuated by the filter. For        digm. We will also provide evidence about filter settings that opti-
example, Figure 1C,D shows that almost no visible distortion is          mize statistical power without producing significant distortion.
produced in this P600-like waveform by a 30 Hz low-pass filter or            Although the conclusions of the present study are not specific to
a 0.01 Hz high-pass filter. Thus, high-pass filtering with reasonably    language research, it is necessary to provide some background about
low filter cutoffs may be a useful procedure that attenuates low-        language-related ERP components so that the implications of the
frequency noise without introducing meaningful distortion of the         present results are clear. Much language-related ERP research has
waveforms.                                                               focused on characterizing two ERP components: N400 and P600.
    To show how the distortion depends on the specific cutoff fre-       This dichotomy is important, because the N400 and P600 effects
quency, Figure 2 overlays the effects of six different filter settings   have traditionally been associated with different levels of linguistic
(0.01 Hz, 0.1 Hz, 0.3 Hz, 0.5 Hz., 0.7 Hz, and 1 Hz; 24 dB/octave        processing. Modulations of the N400 are traditionally associated
roll-off) on the same simulated P600 effect. There were virtually        with processing at the semantic level, where amplitude is typically
no differences between the 0.01 and 0.1 Hz filters (and these wave-      inversely related to the ease of accessing or integrating words and
forms were nearly identical to the unfiltered waveform; see Figure       their semantic features in a given context (e.g., Holcomb, 1993;
1). However, beginning with the 0.3 Hz filters and above, the peak       Kutas & Federmeier, 2011; Kutas & Hillyard, 1980, 1984). The
amplitude decreased approximately linearly as the cutoff increased,      N400 is often contrasted with the P600, which has most frequently
and this was accompanied by artifactual negative peaks on either         been associated with difficulty in processing grammar or morpho-
side of the positive peak.                                               syntax (e.g., Hagoort, Brown, & Osterhout, 1999; Osterhout & Hol-
    The negative peak preceding the simulated P600 wave has a            comb, 1992), and more recently, syntactically well-formed but
latency that is very similar to the latency of the N400 component        propositionally impossible sentences (e.g., Hoeks, Stowe, & Doe-
(see below). Consequently, the use of a high-pass filter cutoff of       dens, 2004; Kim & Osterhout, 2005; Kuperberg, 2007; Paczynski &

## 0.3 Hz or higher may create an artifactual peak that is interpreted      Kuperberg, 2012; van de Meerendonk, Kolk, Vissers, & Chwilla,

as being an N400. Moreover, the artifactual N400-like peak causes        2010; van Herten, Chwilla, & Kolk, 2006). In some reports, lexical/
the apparent onset of the true P600 peak to increase in latency, and     semantic and grammatical manipulations have had independent and
this latency shift increases as the high-pass filter cutoff increases,   additive effects on the N400 and P600, respectively, indicating that
with a 1 Hz filter delaying the onset of the positivity by approxi-      these two components reflect—at least to a first approximation—
mately 200 ms. Similarly, the application of such a filter to a P300     separable and independent neurocognitive processes (Allen,
wave could lead to an artifactual peak at 200 ms that is interpreted     Badecker, & Osterhout, 2003; Osterhout & Nicol, 1999).
as an N2 wave, and this would also increase the apparent onset               Because of this property, many studies have used the N400/
latency of the P300. Thus, even a relatively “mild” 0.3 Hz filter        P600 dichotomy as a criterion for establishing whether a given lin-
can produce artifactual peaks and alter the time course of a real        guistic manipulation engages processing mechanisms that are pri-
effect onset.                                                            marily semantic in nature (producing an N400 effect) or primarily
    Not all variation in high-pass filters necessarily leads to exces-   syntactic in nature (producing a P600 effect) (e.g., Hagoort, Wasse-
sive distortions. High-pass cutoff frequencies of 0.1 Hz and lower       naar, & Brown, 2003; Kim & Osterhout, 2005; Osterhout & Mob-
have relatively little effect on ERP components, including slower        ley, 1995). Other studies have used these two effects as indices of
endogenous components like the P300 and LPP (Acunzo et al.,              stages of neurocognitive development for language processing in
2012; Hajcak et al., 2012; Kappenman & Luck, 2010; Widmann               language learners (e.g., Morgan-Short, Steinhauer, Sanz, & Ull-
et al., 2015). Indeed, a widely cited methodological review for the      man, 2012; Osterhout, McLaughlin, Pitk€anen, Frenck-Mestre, &
elicitation of commonly studied slower ERP components—includ-            Molinaro, 2006; Tanner, McLaughlin, Herschensohn, & Osterhout,
ing the mismatch negativity (MMN), P300, and N400—recom-                 2013). Thus, theoretical inferences often crucially rely on determin-
mends data recording parameters with high-pass filter settings           ing whether a given manipulation impacts primarily the N400, pri-
between 0.01 and 0.1 Hz (Duncan et al., 2009), and similar recom-        marily the P600, or both components.

---

                                                                                                                                                     14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
1000                                                                                             D. Tanner, K. Morgan-Short, and S.J. Luck

    The artifactual, opposite-polarity peaks that can be produced by      of each pair was well formed, and the other contained a violation
high-pass filters are particularly problematic for experiments that       of subject-verb agreement (e.g., Many doctors claim/*claims that
require distinguishing between N400 and P600 effects. As shown            insurance rates are too high). All sentences had plural subjects,
in Figures 1 and 2, high-pass filters can take a late positive effect     such that ungrammatical verbs were in singular form, and there
such as the P600 and introduce an artifactual negative component          were no cues to sentence grammaticality prior to the onset of the
at an earlier latency that might be mistaken for an N400. In other        critical verb.3 Sentence pairs were counterbalanced across two lists
words, a purely syntactic P600 effect might be distorted to produce       in a Latin square design, such that each list had 35 well-formed and
an artifactual negative peak after filtering, which in turn might lead    35 ill-formed items, and no single participant saw both versions of
to an incorrect conclusion about the presence of an N400 effect in        each sentence.
the waveform. Similarly, a purely semantic N400 effect might be               For the semantic condition, 70 sentences were created with pas-
preceded by an artifactual positive peak that would be interpreted        sive structures (e.g., The rough part of the wood was sanded to per-
as an unusually early P2 effect, or it might be followed by an arti-      fection). Violation sentences were created by exchanging the verb
factual positive peak that would be interpreted as a P600. This           in one sentence with the verb in another (e.g., The unpleasant
potential for confusion is especially likely given that the N400 and      cough syrup was swallowed while the boy held his nose), such that
P600 exhibit a large degree of overlap in their scalp topographies.       the verb was no longer semantically coherent with the preceding
    As mentioned above, reported filter settings in ERP studies of        context (e.g., The rough part of the wood was #swallowed to per-
language comprehension (as well as in other cognitive domains)            fection/The unpleasant cough syrup was #sanded while the boy
vary widely. Although most filter cutoffs are at or below 0.1 Hz,         held his nose). Sentence pairs were counterbalanced across two
numerous reported studies from prominent labs in high profile jour-       lists, such that there were 35 semantically well-formed and 35 ill-
nals use filter settings ranging from .25 Hz to .5 Hz, with some          formed sentences per list. Each participant saw each critical verb
reports using cutoffs as high as 1 or 2 Hz, with no clear justification   twice, once in a well-formed and once in an ill-formed sentence.
provided for these relatively high cutoff values. One possible justi-     However, each sentence frame was only presented to each partici-
fication is that higher cutoffs might more effectively remove skin        pant once.
potentials and therefore increase statistical power (Kappenman &              Each list of sentences contained 140 total sentences. Both lists
Luck, 2010; see Loerts, Stowe, & Schmid, 2013, for an example of          were pseudorandomized such that no more than three well-formed
this sort of justification). However, it is necessary to balance the      or ill-formed sentences followed in immediate succession, and no
improvement in statistical power with the possibility of introducing      more than two sentences from the same condition followed in suc-
artifactual effects.                                                      cession. The two lists were presented either in forward or reverse
    For these reasons, it is therefore necessary to empirically deter-    order, to avoid list order effects across participants.
mine exactly how various high-pass filter settings can both lead to
spurious effects and improve statistical power for late, slow endog-      Procedure
enous ERP components, such as the N400 and P600. To accom-
plish this, we conducted an experiment using well-studied semantic        Participants were tested individually in a single session. Each par-
and syntactic violations to elicit N400 and P600 effects, respec-         ticipant was randomly assigned to one of the stimulus lists and
tively. We then applied a broad range of different high-pass filters      seated in a comfortable chair at a viewing distance of 120 cm from
to the resulting data to assess how these filters distorted the ERP       a CRT monitor. Participants were instructed to read each sentence
waveforms. We also used these data to perform Monte Carlo simu-           silently while remaining relaxed and minimizing movements. Each
lations of experiments with different numbers of participants,            trial began with “Ready?” displayed in the center of the monitor,
which allowed us to determine how statistical power varied across         and participants pressed a button on a mouse to begin the trial. The
different filter settings. Together, these two sets of analyses made it   trial sequence consisted of a fixation cross, followed by each word
possible to determine the optimal balance between statistical power       of the sentence presented one at a time in rapid serial visual presen-
and waveform distortion.                                                  tation format. The fixation cross and each word were presented in
                                                                          the center of the screen, and remained on the screen for 350 ms
                                                                          with a 150-ms blank screen between words. Words were presented
                               Method                                     in Arial font (approximately .5 of visual angle high and no more
Participants                                                              than 3 wide). Sentence-ending words were presented with a
                                                                          period, followed by a “Good/Bad” screen, instructing participants
Participants were 33 native English speakers. All were right-             to give an acceptability judgment for the sentence via mouse button
handed (Oldfield, 1971), had normal or corrected-to-normal vision,        press. Participants were instructed to respond “good” if they felt
and reported no history of neurological impairment. As described          the sentence was well formed in English or “bad” if they felt the
in detail below, data from nine participants were excluded from           sentence was in any way anomalous (e.g., grammatically or seman-
analysis because of artifacts, leaving 24 participants (mean              tically odd). After each response, the “Ready?” screen appeared
age 5 19 years, SD 5 1.17; 11 female) in the final analysis. All par-     again, allowing participants to begin the next trial at their own
ticipants provided informed consent and received course credit for        pace. Experimental trials were preceded by 10 practice trials.
taking part.

Materials

Experimental materials were English sentences that were well                 3. We use the * and # symbols to indicate stimuli that are ungram-
                                                                          matical and semantically/pragmatically anomalous, respectively. Critical
formed, or contained a subject-verb agreement or lexical-semantic         words for ERP averages are underlined here to make the critical ERP
violation (presented in an unpredictable order). For subject-verb         word apparent to the reader, but were presented without underlines or */
agreement sentences, 70 sentence pairs were created. One version          # symbols during the experiment.

---

                                                                                                                                                       14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
High-pass filtering and artifactual ERP effects                                                                                                1001

EEG recording and analysis. Continuous EEG was recorded                                      Syntactic Condition          Semantic Condition
from 30 Ag/AgCl electrodes embedded in an elastic cap (ANT                                        P600
Waveguard caps) from standard and extended 10-20 locations (Jas-
per, 1958: FP1, FPz, FP2, F7, F3, Fz, F4, F8, FC5, FC1, FC2, FC6,               DC
T7, C3, Cz, C4, T8, CP5, CP1, CP2, CP6, P7, P3, Pz, P4, P8, POz,
O1, Oz, O2), as well as from electrodes placed on the left (M1) and                                                           N400

right (M2) mastoids. EEG was recorded online to a common aver-
age reference, and rereferenced offline to the averaged activity          0.01 Hz
over M1 and M2. Vertical eye movements and blinks were
recorded from a bipolar montage consisting of electrodes placed
above and below the left eye, and horizontal eye movements were
recorded from a bipolar montage consisting of electrodes placed at          0.1 Hz
the outer canthus of each eye. Impedances at each electrode site
were held below 5 kX. The EEG was amplified with an ANT
Neuro bioamplifier system (AMP-TRF40AB Refa-8 amplifier),
                                                                            0.3 Hz
digitized with a 512 Hz sampling rate and filtered with a digital
finite impulse response low-pass filter with a 138.24 Hz cutoff
(sampling rate * .27), as implemented by ASA-lab recording soft-
ware (v4.7.9; ANT Neuro Systems). No high-pass filter was                   0.5 Hz
applied during data acquisition (i.e., recordings were direct
coupled).                                                                                     Reduced P600                     Induced P2
    All offline data processing was carried out using the EEGLAB
(Delorme & Makeig, 2004) and ERPLAB (Lopez-Calderon &                       0.7 Hz
Luck, 2014) MATLAB toolboxes. Filtering was accomplished via
                                                                                                               Induced N400
ERPLAB’s Butterworth filters, which are infinite impulse response                                                                       Reduced N400
filters that are applied bidirectionally to achieve zero phase shift.                 +3µV
Fourth-order filters were used to achieve an intermediate roll-off            1 Hz                                900ms
slope of 24 dB/octave (after the second pass of the filter). The fil-                 -3µV

ters were applied to the continuous EEG to avoid edge artifacts.                                 Well-formed              Anomalous
The data were low-pass filtered at 30 Hz in all cases, and with           Figure 3. Effects of high-pass filter settings on experimental data for
seven different high-pass cutoffs: DC (no filter), 0.01 Hz, 0.1 Hz,       participants’ brain responses to well-formed (solid line) and ill-formed

## 0.3 Hz, 0.5 Hz, 0.7 Hz, and 1 Hz. Note that the half-amplitude (-6        (dashed line) verbs in the syntactic (left) and semantic (right) violation

dB) point is used to describe all filter cutoffs in the present paper.    conditions. Waveforms reflect the average of activity over centroparietal
    ERPs were computed offline for each participant in each condi-        electrode sites (C3, Cz, C4, CP1, CP2, P3, Pz, P4). Onset of the verb is
tion, time-locked to the onset of the critical verb in each sentence      indicated by the vertical bar; 900 ms of activity is depicted. Positive
(underlined, above), relative to a 200-ms prestimulus baseline. Tri-      voltage is plotted up.
als characterized by excessive ocular, motor, or other artifact were
excluded from analysis. Artifact detection was carried out on             waveforms from these sites were averaged prior to mean amplitude
epochs in two stages beginning 200 ms prior to and ending 1,000           measurement. As syntactic and semantic manipulations have been
ms following the onset of the critical word. In stage one, a moving       shown to impact P2, N400, and P600 effects (see, e.g., Osterhout &
window peak-to-peak threshold criterion was applied to the two            Mobley, 1995; Tanner, Nicol, & Brehm, 2014), we computed
bipolar eye channels. The window was 200 ms wide and was                  mean amplitudes for each condition in three time windows: 150–
advanced in 100-ms increments. Epochs with peak-to-peak ampli-            300 ms, 300–500 ms, and 500–800 ms, corresponding to the three
tudes exceeding 50 mV were marked for exclusion. This screening           components, respectively. These windows were chosen a priori as
targeted large, rapid ocular artifacts, such as blinks and eye sac-       canonical time windows for the P2, N400, and P600 components.
cades. Second, scalp channels were screened for large drifts or           To simplify our analytical approach, our primary analyses focused
deviations (e.g., large skin potentials, excessive motor artifact,        on experimental effects by computing mean amplitudes from dif-
excessive alpha); specifically, epochs in which the voltage               ference waves in the ill-formed minus well-formed sentences, sepa-
exceeded an absolute threshold of 6 100 mV were excluded from             rately for the semantic and syntactic conditions. Difference wave
analysis. So that an identical set of trials was included for each        data were analyzed with one-sample t tests for each time window
high-pass filter setting, artifact rejection was carried out on the DC-   and each filter setting, investigating whether the mean difference

## 30 Hz filtered data for each participant, and then applied to each of     differed significantly from zero (i.e., whether an experimental

that participant’s subsequent filtered datasets. Data from any partic-    effect was present or not). No correction for sphericity violations
ipant with more than 25% rejected trials overall were excluded            was needed for these single-df analyses. We additionally conducted
from analysis (see Luck, 2014), resulting in the exclusion of nine        a set of Monte Carlo analyses to investigate the effects of high-pass
participants from the final analyses (see above). Approximately           filter settings on statistical power to detect effects. Monte Carlo
5.6% of trials were excluded in the 24 remaining participants.            simulations will be described with the results below.
    Because the N400 and P600 effects are most prominent over
centroparietal scalp sites, we focused our ERP analyses on a cen-                                            Results
troparietal region of interest (ROI) consisting of eight electrodes,
where the N400 and P600 effects are typically largest (e.g., Tanner       Figure 3 shows grand mean ERP waveforms for the well-formed
& Van Hell, 2014): C3, Cz, C4, CP1, CP2, P3, Pz, and P4. The              and ill-formed words in both the semantic and syntactic violation

---

                                                                                                                                                   14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
1002                                                                                              D. Tanner, K. Morgan-Short, and S.J. Luck

Table 1. ERP Effect Magnitudes and One-Sample T Statistics as a Function of Filter Setting in the Syntactic Condition

                                                                        Time window
                              150–300 ms                                 300–500 ms                                     500–800 ms
HPF                  Amplitude                                  Amplitude                                       Amplitude
setting           difference (mV)                t           difference (mV)                  t              difference (mV)               t
DC                20.372 (.392)              20.952          20.582 (.462)            21.259                  1.871 (.662)            2.826**

## 0.01 Hz           20.329 (.400)              20.823          20.513 (.473)            21.084                  1.977 (.660)            2.996**


## 0.1 Hz            20.200 (.364)              20.550          20.310 (.406)            20.764                  2.292 (.605)            3.793***


## 0.3 Hz            20.494 (.338)              21.465          20.798 (.339)            22.357*                 1.539 (.501)            3.072**


## 0.5 Hz            20.600 (.301)              21.9811         21.115 (.289)            23.863***               0.814 (.356)            2.285*


## 0.7 Hz            20.420 (.272)              21.543          21.052 (.245)            24.291***               0.458 (.268)            1.712


## 1 Hz              20.723 (.231)              20.316          20.696 (.179)            23.913***               0.327 (.193)            1.697


Note. SEM appears in parentheses. HPF 5 high-pass filter.
1
 p < .06. *p < .05. **p < .01. ***p < .001.

conditions in combination with each filter setting. Results from the    of the filters can be compared more easily in Figure 4 , in which
one-sample t-test analyses are presented in Tables 1 and 2. The DC      difference waves for the ill-formed minus well-formed comparison
waveforms show the data without any contamination from high-            are overlaid for the different filter cutoffs. The waveforms are very
pass filtering and provide a reference against which the other wave-    similar for DC, 0.01 Hz, and 0.1 Hz, but clear reductions in the
forms can be compared. In the DC waveforms, brain responses to          amplitude of the N400 and P600 effects in the semantic and syntac-
ill-formed sentences in the syntactic conditions showed a large         tic conditions, respectively, can be seen as the filter cutoff increases
positive-going effect beginning approximately 500 ms poststimulus       above 0.1 Hz. In addition, these amplitude reductions were accom-
(a P600 effect), and brain responses to ill-formed sentences in the     panied by effects of opposite polarity in the time window preceding
semantic condition showed a negative-going effect beginning at          the standard effect. That is, beginning with high-pass filters above
approximately 300 ms poststimulus (an N400 effect), which also          0.3 Hz, there was a significant N400-like negativity preceding the
continued throughout the recording epoch. Statistical analysis con-     P600 in the syntactic condition (see Table 1), and with filter set-
firmed these observations (Tables 1 and 2): syntactic violations led    tings at and above 0.7 Hz, there was a significant positivity in the
to a significant positivity in the 500–800 ms time window, and          P2 time window preceding the N400 in the semantic condition (see
semantic violations led to a significant negativity in the 300–500      Table 2). Neither of these effects (the N400 in the syntactic condi-
ms window. Note that the N400 effect extended beyond the canoni-        tion and the P2 in the semantic condition) was significant with the
cal measurement, leading to significant effects in the later time       more conservative high-pass filter settings (i.e., those settings that
window; extended N400 effects of this nature have been reported         attenuate only the very lowest frequencies).
in some previous studies in subsets of individuals (Kos, van den            Although it was not statistically significant, a small N400 effect
Brink, & Hagoort, 2012; Tanner & Van Hell, 2014). These results         was visible in the syntactic condition even with no high-pass filter-
confirm that our experimental paradigm elicited the same pattern        ing. This effect was due to individual differences in participants’
of syntactic (P600) and semantic (N400) violation effects that have     brain responses to syntactic violations, with a subset of participants
been observed in numerous previous ERP studies (see Swaab,              primarily showing an N400 effect to subject-verb agreement viola-
Ledoux, Camblin, & Boudewyn, 2012, for a recent review).                tions. These sorts of individual differences have been previously
     The effects shown in Figure 3 with no high-pass filtering were     documented (Tanner & Van Hell, 2014). This raises the possibility
very similar when a 0.01 or 0.1 Hz high-pass filter was applied,        that the significant N400 effect observed in this condition with cut-
and there was no qualitative change in statistical significance with    offs of 0.3 Hz and higher is not artifactual, but instead reflects a
these filters (Tables 1 and 2). However, the effects changed mark-      true effect that was “revealed” by the filter. Two findings argue
edly as the cutoff was increased to 0.3 Hz and above. The effects       against this possibility. First, Figure 2 shows that high-pass filters

Table 2. ERP Effect Magnitudes and One-Sample T Statistics as a Function of Filter Setting in the Semantic Condition

                                                                        Time window
                             150–300 ms                                 300–500 ms                                      500–800 ms
HPF                  Amplitude                                 Amplitude                                       Amplitude
setting           difference (mV)               t           difference (mV)               t                 difference (mV)               t
DC                20.106 (.341)              20.310         22.334 (.372)             26.282***             21.781 (.577)             23.088**

## 0.01 Hz           20.091 (.330)              20.276         22.313 (.365)             26.336***             21.740 (.559)             23.113**


## 0.1 Hz            20.012 (.358)              20.034         22.188 (.372)             25.881***             21.547 (.570)             22.714*


## 0.3 Hz             0.298 (.352)              0.843          21.717 (.310)             25.533***             20.894 (.373)             22.393*


## 0.5 Hz             0.491 (.345)              1.424          21.433 (.272)             25.265***             20.639 (.277)             22.305*


## 0.7 Hz             0.692 (.324)              2.133*         21.078 (.220)             24.890***             20.348 (.199)             21.754


## 1 Hz               0.809 (.281)              2.875**        20.659 (.158)             24.173***              0.006 (.139)               .040


Note. SEM appears in parentheses. HPF 5 high-pass filter.
1
 p < .06. *p < .05. **p < .01. ***p < .001.

---

                                                                                                                                                              14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
High-pass filtering and artifactual ERP effects                                                                                                        1003

                       +3µV

                                                                                      A
                                                                                       DC
 Syntactic Condition
                                                             900ms
                                                   Reduced
                                 Induced            P600             DC
                                   N400                              .01 Hz                                      +3µV
                       −3µV                                          .1 Hz
                       +3µV         Induced                          .3 Hz
                                       P2                            .5 Hz
                                                                                   0.5 Hz
                                               Reduced                                                                                             900ms
                                                                     .7 Hz
                                                N400
                                                                     1 Hz
                                                                                                                  -3µV              Well-formed
                                                                                                                                    Anomalous
Semantic Condition                                                                                                      1.5
                                                             900ms
                                                                                      B
                                                                                                                          1

                                                                                            Amplitude Difference (µV)
                       −3µV
                                                                                                                        0.5

Figure 4. Difference waves from the syntactic (upper) and semantic                                                                        0.5 Hz
                                                                                                                          0
(lower) conditions depicting the impact of different high-pass filter set-

                                                                                                   300-500ms
                                                                                                                               DC
tings on experimental effects. Waveforms reflect the average of activity
over centroparietal electrode sites (C3, Cz, C4, CP1, CP2, P3, Pz, P4).                                                 -0.5
Onset of the verb is indicated by the vertical bar; 900 ms of activity is
depicted. Positive voltage is plotted up.                                                                                -1

                                                                                                                        -1.5
with cutoffs of 0.3 Hz and higher produce an artifactual negativity
                                                                              Figure 5. Impact of high-pass filtering for only those participants show-
in the N400 latency range when the waveform is known to contain
                                                                              ing predominantly P600 effects in the syntactic condition (n 5 16). A:
only a P600-like positive wave. Second, we repeated our analyses              Waveforms with no high-pass filter (DC, upper) and a 0.5 Hz high-pass
of the syntactic condition of the experiment, using only those par-           filter (lower). B: Effect magnitudes (mean amplitude in the ungrammati-
ticipants who primarily showed a P600 effect (n 5 16; see Tanner              cal minus grammatical condition) for the N400 time window (300–500
& Van Hell, 2014), and filtering still produced an N400 in these              ms). Error bars show 95% CIs. ERPs showed a significant positive
participants. This is illustrated in Figure 5 , which shows the grand-        effect with no high-pass filter (p < .05) and a significant negative effect
average data from these 16 participants with no high-pass filtering           with a 0.5 Hz high-pass filter (p < .05) in the 300–500 ms time window.
(DC) and with a 0.5 Hz high-pass filter. The filter led to a more
negative potential in the N400 latency range for the ill-formed sen-          topographic factors, and whether there were further interactions
tences compared to the well-formed sentences even though no sign              between filter, topography, and condition. We report only the inter-
of this effect was present in the DC waveforms. Thus, high-pass fil-          actions involving filter and the topographic factors.
tering truly creates artifactual effects.                                         In the 500–800 ms time window (which corresponds to the
    Having shown that filtering can reduce true effects and induce            P600 effect), the following interactions were significant: Filter 3
artifactual components, we additionally investigated whether filter-          Anteriority, F(1,23) 5 22.492, MSE 5 1.195, p < .001; Filter 3
ing alters the scalp topographies of these effects. Topographic plots         Condition 3 Anteriority, F(1,23) 5 10.139, MSE 5 0.377,
are presented in Figure 6 for anomalous minus well-formed words               p 5 .004; Filter 3 Hemisphere, F(1,23) 5 5.593, MSE 5 0.411,
in the syntactic (Panel A) and semantic conditions (Panel B) for              p 5 .027; and Filter 3 Condition 3 Hemisphere, F(1,23) 5 15.715,
three filter settings: 0.1, 0.5, and 1 Hz. Visual inspection shows            MSE 5 0.089, p < .001. In the 300–500 ms time window (corre-
attenuation of the true effects, as well as the induced effects at            sponding to the N400 effect), the following interactions were
higher filter settings, which reflects our analysis above. Visual             found: Filter 3 Anteriority, F(1,23) 5 28.892, MSE 5 0.567,
inspection also shows that the topographies of the effects differed           p < .001; Filter 3 Condition 3 Anteriority, F(1,23) 5 5.118,
slightly across the different filter settings. For example, the voltage       MSE 5 0.198, p 5 .033; Filter 3 Hemisphere, F(1,23) 5 10.846,
from 400–500 ms in the semantic condition (Figure 6B) was                     MSE 5 0.197, p 5 .003; and Filter 3 Condition 3 Hemisphere,
broadly distributed when a 0.1 Hz cutoff was used but had a clear             F(1,23) 5 9.617, MSE 5 0.042, p 5 .005. Thus, there is clear evi-
posterior focus at higher filter settings.                                    dence that filtering altered the scalp distributions of the experimen-
    To assess the statistical significance of these changes in topog-         tal effects of interest, both real and artifactual.
raphy, we quantified mean amplitudes in the syntactic condition in                Guides to ERP methods typically recommend applying high-
the 300–500 ms and 500–800 ms time windows for data in the 0.1                pass filters to continuous EEG rather than to segmented EEG or
and 0.5 Hz filter conditions over four lateral ROIs: left frontal (F7,        averaged ERP waveforms, which avoids “edge” artifacts (Luck,
F3, FC5, FC1), right frontal (F8, F4, FC6, FC2), left posterior (P7,          2014). However, some studies nonetheless report applying high-
P3, CP5, CP1), right posterior (P8, P4, CP6, CP2). We submitted               pass filters to either epoched EEG or averaged ERP data. We there-
these data to a repeated measures analysis of variance (ANOVA)                fore further investigated whether applying high-pass filters to the
with two levels of condition (well-formed, anomalous), two levels             continuous EEG versus individuals’ averaged ERPs might differen-
of anteriority (anterior, posterior), two levels of hemisphere (left,         tially impact the present data. Figure 7 compares the effects of
right), and two levels of filter (0.1 Hz, 0.5 Hz). Of crucial interest        applying a 0.1 Hz high-pass filter to the continuous EEG and aver-
was whether the factor of filter setting interacted with any of the           aged ERPs in the syntactic condition. As can be seen, applying this

---

                                                                                                                                                       14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
1004                                                                                               D. Tanner, K. Morgan-Short, and S.J. Luck

                    A.        200-300ms       300-400ms      400-500ms      500-600ms       600-700ms      700-800ms
                                                                                                                            5

                    0.1 Hz


## 0.5 Hz                                                                                                  0


                    1.0 Hz

                                                                                                                            −5

                    B.        200-300ms       300-400ms      400-500ms      500-600ms       600-700ms      700-800ms
                                                                                                                            5

                    0.1 Hz


## 0.5 Hz                                                                                                  0


                    1.0 Hz

                                                                                                                            −5

Figure 6. Topographic distributions of experimental effects for mean amplitude in 100-ms bins for the well-formed minus ill-formed words for syntac-
tic (A) and semantic (B) conditions for three filter settings (0.1 Hz, 0.5 Hz, and 1 Hz).

high-pass filter to the averaged ERPs led both to a reduction of            10 of the 24 participants (with replacement) and conducted the sta-
P600 effect size and an increase in N400 effect size, relative to this      tistical analyses on these 10 participants. We then repeated this
same filter applied to continuous EEG. Note that the filter was             over and over with different random subsets of 10 participants.
exactly the same in both cases; the only difference was whether it          This allowed us to compute the probability of a significant effect in
was applied to the continuous EEG or the segmented and averaged             a “generic” experiment with 10 participants. The same process was
ERPs. This provides empirical support for the recommendation                then repeated with different sample sizes so that the function relat-
that high-pass filters be applied to continuous EEG, rather than seg-       ing statistical power (probability of detecting a significant effect) to
mented EEG or averaged ERP waveforms.                                       sample size could be computed (see Kappenman & Luck, 2010, for
                                                                            a similar approach). This provides a more general assessment of
Monte Carlo Simulations to Determine Statistical Power                      statistical power than examining the significance level with the full
                                                                            sample of 24 participants, because it takes into account the sam-
Although high-pass filters can create artifactual effects, they may         pling error that occurs in real experiments. In our analyses, 10,000
also increase the statistical power for detecting real effects. To pro-     experiments were simulated for each sample size between 5 and 20
vide evidence about the tradeoff between these costs and benefits           individuals (each selecting a random subset of the full sample of 24
of filtering, we conducted a series of Monte Carlo simulations on           participants). Separate simulations were carried out for the 300–
the ERP data that make it possible to quantify statistical power.           500 and 500–800 ms time windows in the syntactic condition, and
The general logic of this approach was to simulate experiments              for the 150–300 and 300–500 ms time windows in the semantic
with different numbers of participants by randomly selecting sub-           condition.
sets of the 24 participants from the actual data set and then con-               Simulation results for the syntactic condition are depicted in
ducting the statistical analyses on these subsets. For example, to          Figure 8 . The top panel shows the probability of a significantly
simulate an experiment with 10 participants, we randomly selected           greater positivity for the ill-formed sentences (e.g., a P600) in the

---

                                                                                                                                                                                                    14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
High-pass filtering and artifactual ERP effects                                                                                                                                            1005

                                                                                                                         500–800 ms window (which presumably reflects a “true” P600
                                                                                                                         syntactic violation effect), and the bottom panel shows the proba-
                                                                                                                         bility of a significantly greater negativity for the ill-formed senten-
              A                                                                                                          ces in the 300–500 ms window (which presumably reflects a

## 0.1 Hz Filter applied                                                                                                    “bogus” N400 syntactic violation effect). The greatest statistical

 to continuous EEG
                                                                                                                         power to detect a true P600 effect in the 500–800 ms window
                                                                                                                         occurred with a high-pass filter of 0.1 Hz. Filter settings at 0.01
                                                                                                                         and 0.3 Hz performed somewhat poorer, followed by DC record-

## 0.1 Hz Filter applied                                                                                                    ings (no high-pass filter) and 0.5 Hz filters, with 0.7 and 1 Hz fil-

 to averaged ERP                                                                                                         ters not even reaching 50% power to detect an effect with 20
                                                                                                                         participants. In the 300–500 ms time window, the 0.1 Hz filter set-
                                                                     Well-formed                 Anomalous               ting showed the lowest likelihood of producing a significant (but
                                                                                                                         artifactual) N400 effect, followed closely by the 0.01 Hz filter and
              B                                                                                                          the DC recording. Beginning with the 0.3 Hz filter, there was a
                        +3µV
                                                                                                                         marked increase in likelihood to detect a significant (but artifac-
                                                                                                                         tual) N400 effect in the syntactic violation condition, with a high
                                                                                                                900 ms
                        -3µV                                                                                             likelihood of detecting this artifactual effect with filters of 0.5 Hz
                                                                            EEG Filter       ERP Filter
                                                                                                                         and above.
                                                                                                                             The Monte Carlo results from the semantic condition are
Figure 7. Differential effect of applying a 0.1 Hz high-pass filter to the con-                                          depicted in Figure 9. The top panel shows the probability of a sig-
tinuous EEG or averaged ERPs. A: Grand-averaged ERPs for the well-formed                                                 nificantly greater negativity for the ill-formed sentences in the
and anomalous verbs in the syntactic condition. The upper waveform shows                                                 300–500 ms window (which presumably reflects a “true” N400
the 0.1 Hz filter applied to continuous EEG; the lower waveform shows the                                                semantic violation effect), and the bottom panel shows the proba-

## 0.1 Hz filter applied to the averaged ERPs. B: Difference waves comparing

                                                                                                                         bility of a significantly greater positivity for ill-formed sentences in
effects of applying filters to the continuous EEG versus averaged ERPs.

                                                                                                          Syntactic Condition

                          Probability of Detecting a Significant Positive
                                                                             1.00

                                                                                                                                                            Filter Setting
                                                                             0.75
                                                                                                                                                                DC
                                                                                                                                                                .01 Hz
                                                                                                                                                                .1 Hz
                                                                             0.50                                                                               .3 Hz

                            Effect in the 500−800ms Time Window
                                                                                                                                                                .5 Hz
                                                                                                                                                                .7 Hz
                                                                             0.25                                                                               1 Hz

                                                                             0.00

                                                                                         5                 10                  15                    20

                          Probability of Detecting a Significant Negative
                                                                             1.00

                                                                                                                                                            Filter Setting
                                                                             0.75
                                                                                                                                                                DC
                                                                                                                                                                .01 Hz
                                                                                                                                                                .1 Hz
                                                                             0.50                                                                               .3 Hz

                             Effect in the 300−500ms Time Window
                                                                                                                                                                .5 Hz
                                                                                                                                                                .7 Hz
                                                                             0.25                                                                               1 Hz

                                                                             0.00

                                                                                         5                 10                  15                    20
                                                                                                    Sample Size in Simulated Experiment

Figure 8. Probability of detecting significant effects in the syntactic condition as a function of sample size and filter setting, as revealed by Monte
Carlo simulations across 10,000 simulated experiments between 5 and 20 participants. Upper: Power to detect a significant positivity in the 500–800
ms time window (a P600 effect). Lower: Power to detect a significant negativity in the 300–500 ms time window (an artifactual N400 effect). Smooth
lines are fit by local regression (LOESS).

---

                                                                                                                                                                                     14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
1006                                                                                                                              D. Tanner, K. Morgan-Short, and S.J. Luck

                                                                                        Semantic Condition

                        Probability of Detecting a Significant Negative
                                                                           1.00

                                                                                                                                              Filter Setting
                                                                           0.75
                                                                                                                                                  DC
                                                                                                                                                  .01 Hz
                                                                                                                                                  .1 Hz
                                                                           0.50                                                                   .3 Hz

                           Effect in the 300−500ms Time Window
                                                                                                                                                  .5 Hz
                                                                                                                                                  .7 Hz
                                                                           0.25                                                                   1 Hz

                                                                           0.00

                                                                                  5          10                   15                   20

                        Probability of Detecting a Significant Positive
                                                                           1.00

                                                                                                                                              Filter Setting
                                                                           0.75
                                                                                                                                                  DC
                                                                                                                                                  .01 Hz
                                                                                                                                                  .1 Hz
                                                                           0.50                                                                   .3 Hz

                          Effect in the 150−300ms Time Window
                                                                                                                                                  .5 Hz
                                                                                                                                                  .7 Hz
                                                                           0.25                                                                   1 Hz

                                                                           0.00

                                                                                  5          10                   15                   20
                                                                                       Sample Size in Simulated Experiment

Figure 9. Probability of detecting significant effects in the semantic condition as a function of sample size and filter setting, as revealed by Monte
Carlo simulations. Upper: Power to detect a significant negativity in the 300–500 ms time window (an N400 effect). Lower: Power to detect a signifi-
cant negativity in the 150–300 ms time window (an artifactual P2 effect). Smooth lines are fit by LOESS.

the 150–300 ms window (which presumably reflects a “bogus” P2                                               completely false conclusions about which components were influ-
semantic violation effect). Here, the probability of detecting a true                                       enced by the experimental manipulations.
effect (the N400 semantic violation effect) was greatest with the                                               More specifically, with no high-pass filtering (DC recordings)
lowest filter cutoffs (DC–0.01 Hz) and declined systematically as                                           and conservative high-pass filters ( 0.1 Hz), syntactic violations
the cutoff increased. This was particularly striking with the 0.7 and                                       elicited a classic P600 effect, and semantic violations elicited a

## 1 Hz filters, for which the power to detect a significant effect fell                                       classic N400 effect. However, as the high-pass filter cutoff was

below 50% in simulated experiments with small sample sizes. Note                                            increased to 0.3 Hz and above, the amplitude of the P600 to syntac-
that these less-conservative filters would also presumably lead to                                          tic violations decreased markedly, and the P600 was accompanied
poor statistical power with larger sample sizes in experiments with                                         by a significant (but artifactual) N400 effect. At filter settings
smaller effect sizes. At the same time, filters with higher cutoff fre-                                     above 0.7 Hz, the P600 ceased to be significant, leaving only a sig-
quencies led to an increase in the probability of detecting a signifi-                                      nificant but artifactual N400 effect in the data. Thus, these filters
cant (but artifactual) P2 effect prior to the N400, just as they led to                                     obscured the true effect and created a bogus effect. Similarly, in
significant but artifactual negative effects prior to the P600 in the                                       the semantic violation condition, typical and highly significant
syntactic violation analyses.                                                                               N400 effects were found with a filter cutoff of 0.1 Hz or less, and
                                                                                                            the amplitude of these effects decreased markedly with filter set-
                                                                                                            tings above 0.3 Hz. Beginning with filter settings of 0.7 Hz and
                                                                          Discussion                        above, the negativity in the later of our two N400 time windows
                                                                                                            ceased to be significant, and this was accompanied by a significant
This experiment provided concrete evidence about the impact of                                              (but artifactual) positivity in the P2 time window. These filtering
high-pass filter settings on slow ERP components, taking two com-                                           artifacts were similar to those seen in our simulated data, showing
ponents commonly studied in language comprehension (the N400                                                that misapplication of high-pass filters do indeed have real-life con-
and P600) as a case in point. Consistent with the filtering artifacts                                       sequences for ERP studies of cognition.
observed in the simulated data shown in Figures 1 and 2, high-pass                                              It is important to stress that these spurious filter-induced arti-
filters above 0.3 Hz induced artifactual components into the ERP                                            facts would substantially change the conclusions that would be
waveforms from this experiment, which would potentially lead to                                             drawn about the processes engaged during language

---

                                                                                                                                                   14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
High-pass filtering and artifactual ERP effects                                                                                           1007

comprehension. This follows from the fact that the N400 and P600         lish the generality of these findings and to determine the optimal
reflect separable cognitive processes that have been associated with     cutoffs for components with earlier latencies.
very different aspects of language comprehension (e.g., processing            Note that, although Widmann et al. (2015) generally concur
of lexical and semantic features is associated with the N400, and        with our recommendation to use high-pass filter settings  0.1 Hz,
processing of (morpho)syntactic and combinatorial information is         they also mention that higher filter settings can potentially be used
associated with the P600). As we have demonstrated here, inappro-        in lieu of baseline correction, and that in some cases, attenuation of
priate use of high-pass filters would cause enormous problems for        effect amplitudes from high-pass filters can be a reasonable com-
studies examining whether a given experimental manipulation              promise in situations where filtering can provide other methodolog-
impacts primarily the N400, P600, or both, or for studies requiring      ical benefits (e.g., improved source localization). The purpose of
differentiation between the N400 and P2 effect. In such cases,           baseline correction is to remove slow voltage offsets that might
researchers would come to false conclusions about which compo-           otherwise add uncontrolled variance to the data and reduce statisti-
nents are impacted by their experimental manipulations. Note that        cal power. Although high-pass filters will certainly remove these
these results have implications for studies of cognition beyond lan-     nonsystematic sources of variance, the present results demonstrate
guage, as the N400 and P600 have properties similar to several           that these filters produce systematic distortions of the data that can
other slower endogenous components commonly studied in cogni-            easily lead to statistically significant but bogus conclusions. A
tive ERP experiments (e.g., the N200, MMN, P300, LPP, etc.), and         major problem with baseline correction is that any systematic dif-
are equally applicable to analysis and interpretation of data from       ferences across conditions in the prestimulus voltage can lead to
other electromagnetic methods, such as event-related fields from         bogus effects in the poststimulus period after baseline correction is
magnetoencephalography. Moreover, with sufficiently high filter          performed (see Luck, 2014). However, high-pass filtering will not
cutoffs (e.g., 1 Hz or higher), even faster and earlier ERP compo-       actually eliminate these poststimulus effects. Instead, high-pass fil-
nents such as the N170 will be affected in this manner. Indeed,          tering will take the prestimulus differences and spread an inverted
Acunzo et al. (2012) recently provided empirical evidence from           version of them into the poststimulus period (just as they inverted
face processing that filter settings greater than 0.1 Hz can introduce   and spread the N400 and P600 effects in the present study). Thus,
artifactual short-latency ERP components. High-pass filters sys-         the best solution is typically to use well-controlled experimental
tematically reduced a late, slow positive component, and intro-          designs to prevent systematic differences in prestimulus voltage
duced an early-latency deflection in the 50–100 ms poststimulus          and then to use the prestimulus voltage for baseline correction.
time window, which could be interpreted as a C1 component.                    Having shown that appropriate use of high-pass filtering can
Moreover, as in our data, they showed that filters can alter the scalp   improve statistical power while not introducing spurious artifactual
topographies of the measured effects, and they concluded that even       effects, we are now in a position to provide practical advice regard-
relatively modest high-pass filter settings can lead to spurious con-    ing the use of high-pass filters in studies of language and other cog-
clusions about early sensory components.                                 nitive domains. First, mild attenuation of slow frequencies can
     Our Monte Carlo simulations additionally provide a detailed         improve statistical power to detect true effects, while providing lit-
estimate of the trade-off between the noise reduction provided by        tle or no distortion to these effects. Our Monte Carlo simulations
high-pass filtering and the possibility of introducing artifactual       showed that high-pass filter settings between 0.01 and 0.1 Hz were
components. In the syntactic condition, the optimal trade-off            optimal for statistical power in detecting true effects while not
occurred with a 0.1 Hz filter. In this case, power to detect a true      introducing distortions, with the 0.1 Hz filter providing the best sta-
P600 effect was maximized, whereas the likelihood of detecting a         tistical power for the longest latency ERP effect (the P600). Rais-
significant (but bogus) N400 effect was minimized. In the semantic       ing the high-pass cutoff above 0.1 Hz not only decreased statistical
condition, the picture is somewhat different. The optimal trade-off      power for detecting true effects, but also increased the likelihood
appeared to be best with minimal high-pass filtering (DC or 0.01         of creating artifactual effects, even when the filter was applied to
Hz); however, filters with 0.1 Hz cutoffs showed only minimal            the continuous EEG.
impacts to detect true N400 effects, and still a low likelihood to            However, note that there are some cases when slow potentials
detect artifactual P2 effects. Kappenman and Luck (2010) per-            are not necessarily artifactual, where even modest high-pass filter-
formed a similar Monte Carlo simulation examining the P300 com-          ing might obscure these potentially meaningful signals. Such slow
ponent in an oddball task, and they also found that 0.1 Hz provided      potentials that develop over several seconds include the contingent
the optimal tradeoff between waveform distortion and statistical         negative variation (Brunia, Van Boxtel, & B€ocker, 2012; Walter,
power.                                                                   Cooper, Aldridge, McCallum, & Winter, 1964) and the contralat-
     The nonmonotonic relationship between filter setting and sta-       eral delay activity (Drew & Vogel, 2008), among others. In the
tistical power in the syntactic condition (and in Kappenman &            domain of language comprehension, some studies have shown that
Luck, 2010) and the slight discrepancy in optimal filter settings        slow potentials developing over several words in a sentence can
across conditions likely stem from the fact that high-pass filters       index meaningful cognitive activity and covary with experimental
will have the most benefit the farther away from the baseline            manipulations (King & Kutas, 1995; Kutas & King, 1996; Phillips,
period you are. This is because baseline correction itself can           Kazanina, & Abada, 2005; Van Petten & Kutas, 1991). For any of
greatly attenuate low frequency noise, but this attenuation              these slow potentials, high-pass filtering could remove this impor-
declines as the waveform drifts away from the baseline voltage           tant signal from the data. Additionally, in some cases this slow drift
over time. Consequently, low frequency noise in the data is              can co-mingle with experimental effects of interest, making it diffi-
likely to have the greatest impact on the slowest potentials, like       cult to know if changes in component amplitude are due to the
the P600 or P300. In these cases, high-pass cutoffs of 0.1 Hz are        experimental manipulation or the slow drift. In such cases high-
most likely to attenuate low-frequency noise, which can contami-         pass filtering, followed by a comparison of filtered and unfiltered
nate these slow components, while providing minimal distortion           waveforms may help disentangle these separate sources of activity
to the underlying ERP effect. Thus, 0.1 Hz is likely to be opti-         in the EEG (see, e.g., Kutas & King, 1996; Van Petten & Kutas,
mal for very late components. More research is needed to estab-          1991, for examples). However, given that we have shown here that

---

                                                                                                                                                             14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
1008                                                                                                    D. Tanner, K. Morgan-Short, and S.J. Luck

extreme filters can introduce meaningful temporal distortions and                are missing from typical epoched EEG and averaged ERPs. For
spurious peaks in ERP waveforms, one must be cautious in the                     example, in the present data, high-pass filtering of the averaged
interpretation of the resulting filtered waveforms. In particular,               ERPs introduced artifacts of a similar nature to extreme high-pass
researchers should empirically demonstrate that any effects                      filter settings when compared to the same filter applied to continu-
detected after the filtering procedure were nonartifactual. More-                ous EEG (Figure 7), though these edge artifacts may manifest
over, if slow potentials are present in the data, researchers should             themselves differently in other datasets.
try to identify why they exist, rather than reflexively treating them                In conclusion, the present results make it clear that filtering is
as noise and removing them with filters. That is, researchers can                not a harmless procedure that can be applied without concern to the
use the slow potentials as a source of information about the under-              choice of parameters. With the wrong parameters, a true effect may
lying cognitive processes (i.e., treat them as signals).                         not be significant, and a bogus but statistically significant effect
    Second, high-pass filters should be applied to continuous EEG                may be introduced, leading to conclusions that are completely
data, not epoched EEG or averaged ERPs. Typical high-pass filters                false. However, by following some simple guidelines, filtering can
involve computations based on several seconds’ worth of data, and                improve statistical power without producing meaningful distortion
edge artifacts can occur when the time series is not sufficiently                of the data, leading to valid conclusions and the ability to compare
long. When the continuous EEG is used, the time series contains a                findings across studies. Thus, the use of appropriate high-pass fil-
large buffer both before and after a given event, providing a suffi-             ters is critical to the contribution that ERP research can make to
cient period of time for the filter to operate properly. These buffers           advancing scientific inquiry into cognition.


## References

Acunzo, D. J., MacKenzie, G., & van Rossum, M. C. W. (2012). Sys-                Jasper, H. H. (1958). The ten–twenty system of the International Federa-
    tematic biases in early ERP and ERF components as a result of                   tion. Electroencephalography and Clinical Neurophysiology, 10,
    high-pass filtering. Journal of Neuroscience Methods, 209, 212–218.             371–375.
    doi: 10.1016/j.jneumeth.2012.06.011                                          Kappenman, E. S., & Luck, S. J. (2010). The effects of electrode imped-
Allen, M., Badecker, W., & Osterhout, L. (2003). Morphological analy-               ance on data quality and statistical significance in ERP recordings.
    sis in sentence processing: An ERP study. Language and Cognitive                Psychophysiology,       47,     888–904.      doi:     10.1111/j.1469-
    Processes, 18, 405–430.                                                         8986.2010.01009.x
Benar, C. G., Chauvière, L., Bartolomei, F., & Wendling, F. (2010). Pit-       Kim, A., & Osterhout, L. (2005). The independence of combinatory
    falls of high-pass filtering for detecting epileptic oscillations: A tech-      semantic processing: Evidence from event-related potentials. Journal
    nical note on “false” ripples. Clinical Neurophysiology, 121, 301–              of Memory and Language, 52, 205–225. doi: 10.1016/

## 310. doi: 10.1016/j.clinph.2009.10.019                                          j.jml.2004.10.002

Brunia, C. H. M., Van Boxtel, G. J. M., & B€        ocker, K. B. E. (2012).      King, J. W., & Kutas, M. (1995). Who did what and when? Using
    Negative slow waves as indices of anticipation: The bereitschaftspo-            word- and clause-level ERPs to monitor working memory usage in
    tential, the contingent negative variation, and the stimulus-preceding          reading. Journal of Cognitive Neuroscience, 7, 376–395.
    negativity. In S. J. Luck & E. S. Kappenman (Eds.), The Oxford               Kos, M., van den Brink, D., & Hagoort, P. (2012). Individual variation
    handbook of event-related potential components (pp. 189–207).                   in the late positive complex to semantic anomalies. Frontiers in Psy-
    Oxford, UK: Oxford University Press.                                            chology, 3. doi: 10.3389/fpsyg.2012.00318
Delorme, A., & Makeig, S. (2004). EEGLAB: An open source toolbox                 Kuperberg, G. R. (2007). Neural mechanisms of language comprehen-
    for analysis of single-trial EEG dynamics including independent                 sion: Challenges to syntax. Brain Research, 1146, 23–49. doi:
    component analysis. Journal of Neuroscience Methods, 134, 9–21.                 10.1016/j.brainres.2006.12.063
    doi: 10.1016/j.jneumeth.2003.10.009                                          Kutas, M., & Federmeier, K. D. (2011). Thirty years and counting:
Drew, T., & Vogel, E. K. (2008). Neural measures of individual differ-              Finding meaning in the N400 component of the event-related brain
    ences in selecting and tracking multiple moving objects. Journal of             potential (ERP). Annual Review of Psychology, 62, 621–647. doi:
    Neuroscience, 28, 4183–4191. doi: 10.1523/JNEUROSCI.0556-                       10.1146/annurev.psych.093008.131123

## 08.2008                                                                      Kutas, M., & Hillyard, S. A. (1980). Reading senseless sentences: Brain

                                                                                    potentials reflect semantic incongruity. Science, 207, 203–205.
Duncan, C. C., Barry, R. J., Connolly, J. F., Fischer, C., Michie, P. T.,
                                                                                 Kutas, M., & Hillyard, S. A. (1984). Brain potentials during reading
    N€aa€t€anen, R., . . . Van Petten, C. (2009). Event-related potentials in
                                                                                    reflect word expectancy and semantic association. Nature, 307, 161–
    clinical research: Guidelines for eliciting, recording, and quantifying
                                                                                    163.
    mismatch negativity, P300, and N400. Clinical Neurophysiology,
    120, 1883–1908. doi: 10.1016/j.clinph.2009.07.045                            Kutas, M., & King, J. W. (1996). The potentials for basic sentence proc-
                                                                                    essing: Differentiating integrative processes. In T. Inui & J. L.
Duncan-Johnson, C. C., & Donchin, E. (1979). The time constant in                   McClelland (Eds.), Attention and performance XVI (pp. 501–546).
    P300 recording. Psychophysiology, 16, 53–56.                                    Cambridge, MA: MIT Press.
Hagoort, P., Brown, C. M., & Osterhout, L. (1999). The neurocognition            Loerts, H., Stowe, L. A., & Schmid, M. S. (2013). Predictability speeds
    of syntactic processing. In C. M. Brown & P. Hagoort (Eds.), The                up the re-analysis process: An ERP investigation of gender agree-
    neurocognition of language (pp. 273–316). Oxford, UK: Oxford Uni-               ment and cloze probability. Journal of Neurolinguistics, 26, 561–
    versity Press.                                                                  580. doi: 10.1016/j.jneuroling.2013.03.003
Hagoort, P., Wassenaar, M., & Brown, C. M. (2003). Syntax-related                Lopez-Calderon, J., & Luck, S. J. (2014). ERPLAB: An open-source
    ERP-effects in Dutch. Cognitive Brain Research, 16, 38–50.                      toolbox for the analysis of event-related potentials. Frontiers in
Hajcak, G., Weinberg, A., MacNamara, A., & Foti, D. (2012). ERPs                    Human Neuroscience, 8. doi: 10.3389/fnhum.2014.00213
    and the study of emotion. In S. J. Luck & E. S. Kappenman (Eds.),            Luck, S. J. (2005). An introduction to the event-related potential tech-
    The Oxford handbook of event-related potential components (pp.                  nique (1st ed.). Cambridge, MA: MIT Press.
    441–474). New York, NY: Oxford University Press.                             Luck, S. J. (2014). An introduction to the event-related potential tech-
Hoeks, J. C. J., Stowe, L. A., & Doedens, G. (2004). Seeing words in                nique (2nd ed.). Cambridge, MA: MIT Press.
    context: The interaction of lexical and sentence level information           Morgan-Short, K., Steinhauer, K., Sanz, C., & Ullman, M. T. (2012).
    during reading. Cognitive Brain Research, 19, 59–73. doi: 10.1016/              Explicit and implicit second language training differentially affect
    j.cogbrainres.2003.10.022                                                       the achievement of native-like brain activation patterns. Journal of
Holcomb, P. J. (1993). Semantic priming and stimulus degredation:                   Cognitive Neuroscience, 24, 933–947.
    Implications for the role of the N400 in language processing. Psy-           Nenonen, S., Shestakova, A., Huotilainen, M., & N€aa€t€anen, R. (2005).
    chophysiology, 30, 47–61.                                                       Speech-sound duration processing in a second language is specific to

---

                                                                                                                                                           14698986, 2015, 8, Downloaded from https://onlinelibrary.wiley.com/doi/10.1111/psyp.12437 by National Tsing Hua University, Wiley Online Library on [19/04/2026]. See the Terms and Conditions (https://onlinelibrary.wiley.com/terms-and-conditions) on Wiley Online Library for rules of use; OA articles are governed by the applicable Creative Commons License
High-pass filtering and artifactual ERP effects                                                                                                   1009

   phonetic categories. Brain and Language, 92, 26–32. doi: 10.1016/       Tanner, D., Nicol, J., & Brehm, L. (2014). The time-course of feature
   j.bandl.2004.05.005                                                        interference in agreement comprehension: Multiple mechanisms and
Oldfield, R. C. (1971). The assessment and analysis of handedness: The        asymmetrical attraction. Journal of Memory and Language, 76, 195–
   Edinburgh Inventory. Neuropsychologia, 9, 97–113.                          215. doi: 10.1016/j.jml.2014.07.003
Osterhout, L., & Holcomb, P. J. (1992). Event-related brain potentials     Tanner, D., & Van Hell, J. G. (2014). ERPs reveal individual differen-
   elicited by syntactic anomaly. Journal of Memory and Language, 31,         ces in morphosyntactic processing. Neuropsychologia, 56, 289–301.
   785–806.                                                                   doi: 10.1016/j.neuropsychologia.2014.02.002
Osterhout, L., McLaughlin, J., Pitk€anen, I., Frenck-Mestre, C., &         van de Meerendonk, N., Kolk, H. H. J., Vissers, C. T. W. M., &
   Molinaro, N. (2006). Novice learners, longitudinal designs, and            Chwilla, D. J. (2010). Monitoring in language perception: Mild and
   event-related potentials: A means for exploring the neurocognition of      strong conflicts elicit different ERP patterns. Journal of Cognitive
   second language processing [Supplement 1]. Language Learning, 56,          Neuroscience, 22, 67–82.
   199–230.                                                                van Herten, M., Chwilla, D. J., & Kolk, H. H. J. (2006). When heuris-
Osterhout, L., & Mobley, L. (1995). Event-related brain potentials eli-       tics clash with parsing routines: ERP evidence for conflict monitor-
   cited by failure to agree. Journal of Memory and Language, 34,             ing in sentence perception. Journal of Cognitive Neuroscience, 18,
   739–773.                                                                   1181–1197. doi: 10.1162/jocn.2006.18.7.1181
Osterhout, L., & Nicol, J. (1999). On the distinctiveness, independence,   Van Petten, C., & Kutas, M. (1991). Influences of semantic and syntac-
   and time course of the brain responses to syntactic and semantic           tic context on open- and closed-class words. Memory & Cognition,
   anomalies. Language and Cognitive Processes, 14, 283–317.                  19, 95–112.
Paczynski, M., & Kuperberg, G. R. (2012). Multiple influences of           VanRullen, R. (2011). Four common conceptual fallacies in mapping
   semantic memory on sentence processing: Distinct effects of seman-         the time course of recognition. Frontiers in Psychology, 2. doi:
   tic relatedness on violations of real-world event/state knowledge and      10.3389/fpsyg.2011.00365
   animacy selection restrictions. Journal of Memory and Language, 67,     Walter, W. G., Cooper, R., Aldridge, V. J., McCallum, W. C., &
   426–448. doi: 10.1016/j.jml.2012.07.003                                    Winter, A. L. (1964). Contingent negative variation: An electric sign
                                                                              of sensori-motor association and expectancy in the human brain.
Phillips, C., Kazanina, N., & Abada, S. H. (2005). ERP effects of the
                                                                              Nature, 203, 380–384.
   processing of syntactic long-distance dependencies. Cognitive Brain
                                                                           Widmann, A., & Schr€  oger, E. (2012). Filter effects and filter artifacts in
   Research, 22, 407–428. doi: 10.1016/j.cogbrainres.2004.09.012
                                                                              the analysis of electrophysiological data. Frontiers in Psychology, 3.
Rousselet, G. A. (2012). Does filtering preclude us from studying ERP
                                                                              doi: 10.3389/fpsyg.2012.00233
   time-courses? Frontiers in Psychology, 3. doi: 10.3389/
                                                                           Widmann, A., Schr€  oger, E., & Maess, B. (2015). Digital filter design
   fpsyg.2012.00131
                                                                              for electrophysiological data—A practical approach. Journal of Neu-
Swaab, T. Y., Ledoux, K., Camblin, C. C., & Boudewyn, M. A. (2012).           roscience Methods. Advance online publication. doi: 10.1016/
   Language-related ERP components. In S. J. Luck & E. S. Kappen-             j.jneumeth.2014.08.002
   man (Eds.), The Oxford handbook of event-related potential compo-       Yeung, N., Bogacz, R., Holroyd, C. B., Nieuwenhuis, S., & Cohen, J.
   nents (pp. 397–439). Oxford, UK: Oxford University Press.                  D. (2007). Theta phase resetting and the error-related negativity. Psy-
Tanner, D., McLaughlin, J., Herschensohn, J., & Osterhout, L. (2013).         chophysiology, 44, 39–49. doi: 10.1111/j.1469-8986.2006.00482.x
   Individual differences reveal stages of L2 grammatical acquisition:
   ERP evidence. Bilingualism: Language and Cognition, 16, 367–382.
   doi: 10.1017/S1366728912000302                                          (RECEIVED October 24, 2014; ACCEPTED March 10, 2015)

---