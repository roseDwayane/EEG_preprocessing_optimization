---
citation_key: "WidmannEtAl2015"
title: "Digital Filter Design for Electrophysiological Data – a Practical Approach"
authors: "A. Widmann; E. Schröger; B. Maess"
year: 2015
doi: "10.1016/j.jneumeth.2014.08.002"
arxiv_id: ""
journal: "Journal of Neuroscience Methods"
source: "publisher PDF [user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 5.0
cluster: "eeg_preprocessing_expert"
pdf_file: "full_pdf/Widmann2015.pdf"
---

# Digital Filter Design for Electrophysiological Data – a Practical Approach

**Authors**: A. Widmann, E. Schröger, B. Maess
**Year**: 2015
**Journal/Venue**: Journal of Neuroscience Methods
**DOI**: [10.1016/j.jneumeth.2014.08.002](https://doi.org/10.1016/j.jneumeth.2014.08.002)

> **Screening**: Tier 1 · composite 5.0 · cluster `eeg_preprocessing_expert` · Widmann digital filter design — foundational methodology.

---

## Full Text (extracted from PDF)

Journal of Neuroscience Methods 250 (2015) 34–46

                                                                 Contents lists available at ScienceDirect

                                                     Journal of Neuroscience Methods
                                                journal homepage: www.elsevier.com/locate/jneumeth

Basic Neuroscience

Digital ﬁlter design for electrophysiological data – a practical
approach
Andreas Widmann a,∗ , Erich Schröger a , Burkhard Maess b
a
    Cognitive and Biological Psychology, University of Leipzig, Germany
b
    Max Planck Institute for Human Cognitive and Brain Sciences, Leipzig, Germany

h i g h l i g h t s

• Filtering may introduce signiﬁcant distortions and bias results.
• Filter responses, types, and parameters are introduced and explained.
• Implementations in ﬁve common analysis packages are evaluated.
• Strategies to recognize ﬁlter distortions are suggested.
• Best practices for digital ﬁlter design and use are provided.

a r t i c l e           i n f o                           a b s t r a c t

Article history:                                          Background: Filtering is a ubiquitous step in the preprocessing of electroencephalographic (EEG) and mag-
Received 30 May 2014                                      netoencephalographic (MEG) data. Besides the intended effect of the attenuation of signal components
Received in revised form 30 July 2014                     considered as noise, ﬁltering can also result in various unintended adverse ﬁlter effects (distortions such
Accepted 1 August 2014
                                                          as smoothing) and ﬁlter artifacts.
Available online 13 August 2014
                                                          Method: We give some practical guidelines for the evaluation of ﬁlter responses (impulse and frequency
                                                          response) and the selection of ﬁlter types (high-pass/low-pass/band-pass/band-stop; ﬁnite/inﬁnite
Keywords:
                                                          impulse response, FIR/IIR) and ﬁlter parameters (cutoff frequencies, ﬁlter order and roll-off, ripple,
Filtering
Filter distortions
                                                          delay and causality) to optimize signal-to-noise ratio and avoid or reduce signal distortions for selected
Filter parameters                                         electrophysiological applications.
Preprocessing                                             Results: Various ﬁlter implementations in common electrophysiology software packages are introduced
Electrophysiology                                         and discussed. Resulting ﬁlter responses are compared and evaluated.
                                                          Conclusion: We present strategies for recognizing common adverse ﬁlter effects and ﬁlter artifacts and
                                                          demonstrate them in practical examples. Best practices and recommendations for the selection and
                                                          reporting of ﬁlter parameters, limitations, and alternatives to ﬁltering are discussed.
                                                                                                                              © 2014 Elsevier B.V. All rights reserved.


## 1. Introduction                                                                          discussion in the literature (Acunzo et al., 2012; Rousselet, 2012;

                                                                                         Widmann and Schröger, 2012; Zoefel and Heil, 2013) on how to
   Filtering is an almost ubiquitous step in the preprocessing of                        avoid suboptimal practices resulting in systematically distorted or
EEG and MEG data. It lies in the nature of this process itself that                      even spurious results.
ﬁltering might seriously change the appearance of the signals and                            In this paper, we would like to argue in favor of using ﬁlters while
thereby affect the results obtained. Consequently, one may prefer                        taking care of unwanted adverse side effects (distortions). Filtering
not to ﬁlter at all (e.g., VanRullen, 2011) or to only ﬁlter very cau-                   is a very useful and necessary tool for improving the signal-to-
tiously (e.g., Acunzo et al., 2012; Luck, 2005). There is an ongoing                     noise ratio in electrophysiological data, making many applications
                                                                                         and analyses possible in the ﬁrst place. A poor signal-to-noise
                                                                                         ratio results in large conﬁdence intervals associated with the esti-
                                                                                         mated parameters, for example, peak amplitudes or onset latencies
 ∗ Corresponding author at: University of Leipzig, Institute of Psychology, Cognitive
                                                                                         (see Widmann and Schröger, 2012 for simulations and discus-
and Biological Psychology, Neumarkt 9-19, D-04109 Leipzig, Germany.
Tel.: +49 341 97 39568.                                                                  sion). Filters improve the signal-to-noise ratio, but also introduce
     E-mail address: widmann@uni-leipzig.de (A. Widmann).                                signal distortions, which may lead, for instance, to a systematic

http://dx.doi.org/10.1016/j.jneumeth.2014.08.002
0165-0270/© 2014 Elsevier B.V. All rights reserved.

---

                                            A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46                                    35

underestimation of onset latency (VanRullen, 2011), artiﬁcial com-              a black box having two inputs and two outputs (also named four-
ponents (Acunzo et al., 2012), or spurious dependencies of stimulus             terminal network or quadripole). We do not go into the details here
detectability on pre-stimulus phase (Zoefel and Heil, 2013). Impor-             but simply state that this is a powerful concept for the analysis of
tantly, in many cases these signal distortions are not necessarily a            complex situations in analog electronics or signal processing. One
consequence of ﬁltering per se but rather a consequence of poor                 electrode is fed to one input and the reference to the other. The out-
ﬁlter design. We have identiﬁed two reasons for the persistence                 put represents the ﬁltered signal of this electrode against the same
of suboptimal practices: (a) lack of understanding of implications              reference. This box representation provides us with a standardized
of ﬁlter parameters; (b) lack of investigation of the consequences              way of analyzing ﬁlter properties: feeding test signals to the input
of data ﬁltering. In summary, researchers are often not aware of                and evaluating the output. All temporal ﬁlters can be investigated
the signal changes introduced by the application of a ﬁlter. As a               this way. A further interesting point of the two-port network model
consequence, ﬁltering is not devoted the effort it would deserve                is that more complicated ﬁlters such as band-pass ﬁlters can be eas-
(considering the possible distortions) as it is “just a minor part”             ily constructed as a chain of a low-pass and a high-pass ﬁlters or
of data preprocessing. We strongly recommend selecting the ﬁl-                  vice versa.
ters and adjusting their parameters speciﬁcally to the needs of
each application to achieve the required attenuation of noise with-             2.1. Filter responses
out biasing the estimated parameters and to avoid the frequent
practice of reusing a previously applied ﬁlter without careful con-                 By convention, ﬁlters are tested with a single very sharp pulse as
sideration. Researchers in electrophysiology should investigate the             a test signal. The ﬁlter response to this input is then the so-called
ﬁlter’s impact on the estimates they would like to report. We would             impulse response. The frequency response is the Fourier transform
encourage everybody to use ﬁlters, but to realize that they are like            of the impulse response and consists of two parts, namely the
sharp knives – a very useful tool but to be handled with care.                  magnitude and the phase response. All these responses are used to
    Here, we aim to formalize the ﬁlter parameters relevant for elec-           characterize properties of the ﬁlter. The impulse and the frequency
trophysiological data and to evaluate the ﬁlter responses. In order             response describe the transfer function of a ﬁlter in the time or fre-
to keep this introduction widely accessible, we narrowed down                   quency domain. That is, they describe the effect of a ﬁlter on the
and simpliﬁed the complex general concepts of frequency ﬁlter-                  signal input resulting in a ﬁltered output. Therefore, it is essential
ing to the relevant parts for common applications in ﬁlter design               to understand the ﬁlter responses for good ﬁlter design.
in electrophysiology, and we avoided formulas where possible. We                    In the time domain, the ﬁlter is described by the ﬁlter’s impulse
assume a coarse understanding of the frequency domain represen-                 response (see Fig. 1A). Sample number (or time in seconds) is usually
tation of signals and the Fourier transform (see, e.g., Smith, 1999             plotted along the abscissa relative to the input signal and amplitude
for introduction and Ifeachor and Jervis, 2002 for further reading).            is plotted along the ordinate in linear scale. The impulse response
In the second part, we demonstrate how to adjust ﬁlter param-                   reﬂects the ﬁlter output when ﬁltering an impulse (black dashed
eters in selected implementations in electrophysiology software                 lines in Fig. 1A). Similar to the impulse response, the step response
and highlight possible caveats. Finally, we examine common signal               reﬂects the ﬁlter output when ﬁltering a step signal (e.g., a series
distortions (resulting in the above recommendations) and intro-                 of zeros followed by a series of ones). Note that DC offset step-like
duce heuristics how to recognize and deal with ﬁlter distortions.               signals occur in electrophysiology at signal discontinuities result-
In general, we focus on the practical aspects of ﬁlter design and ﬁl-           ing in DC ﬁlter artifacts (often observable at the beginning or end
ter implementations. See, for example, Luck (2005) or Edgar and                 of epochs or at pauses in the recording). As both impulse and step
colleagues (2005) for a more general and theoretically focused                  signals have energy across the whole spectrum, they are excellent
introduction on the ﬁltering of electrophysiological data.                      tools to evaluate possible ﬁlter distortions when ﬁltering broad-
                                                                                band complex signals.
                                                                                    In the frequency domain, the ﬁlter’s characteristic is described

## 2. Part 1: ﬁlter design                                                         by the Fourier transform of the impulse response, which gives the

                                                                                magnitude (or amplitude) and the phase responses (see Fig. 1C–E).
    Temporal ﬁltering or frequency ﬁltering (in contrast to spatial             Frequency is usually plotted along the abscissa in Hertz (from
and other types of ﬁltering) refers to the attenuation of signal com-           0 Hz/DC to half the sampling rate/Nyquist frequency) or normal-
ponents of a particular frequency (band). The common rationale                  ized units (by convention in MATLAB, frequency is normalized to
behind ﬁltering in general is to attenuate noise in the recor-                   radians/sample; i.e., one is half the sampling rate). In the mag-
dings, while preserving the signal (of interest). In electrophysiology          nitude response, amplitude is usually plotted along the ordinate in
neither noise nor signal are clearly deﬁned as, e.g., sine-shaped               linear or logarithmic scale (dB). The magnitude response reﬂects
oscillations of isolated frequencies. Typically, there is even an               the (complex) modulus of the frequency response and can only
overlap of signal components and noise components in the same                   have zero or positive values (see Fig. 1C). The magnitude response
frequency band. The temporal ﬁlters discussed here cannot sepa-                 is the frequency domain envelope, which is effectively multiplied
rate signal from noise in the same band; they will simply attenuate             with the spectrum of the signal during ﬁltering. Frequency bands in
everything in the targeted band. It is important to realize that                the passband ideally have magnitude values of one, which lets these
changes in the frequency spectrum (the attenuation or delay of                  spectral components pass without changing their amplitudes. Fre-
spectral components) must cause changes in the temporal signal,                 quency bands in the stopband ideally have zero magnitude values,
as both representations are coupled by the Fourier transform. Care              thereby removing these spectral components in the output. Dig-
must be therefore taken when selecting and designing the ﬁlter,                 ital ﬁlters usually deviate from these ideal (zero/one) responses
that is, the ﬁlter parameters have to be adjusted in order to achieve           depending on other design criteria (e.g., steepness, ﬁnite impulse
an improved signal-to-noise ratio to estimate the parameters. How-              response), i.e., the stopband actually never removes the spectral
ever, it is impossible to design ﬁlters that do not alter the signal at         components completely – it attenuates them by a certain (hope-
all. Instead, by selecting the appropriate ﬁlter, the signal is altered         fully large) factor. In the phase response, phase is usually plotted
according to the researcher’s goals and thereby increased in its                along the ordinate in radians or degree. The slope of the unwrapped
signal-to-noise ratio.                                                          phase response reﬂects the delay of the ﬁlter output relative to the
    The systematic method to design and investigate ﬁlters con-                 ﬁlter input. Negative phase values reﬂect delayed spectral compo-
siders each ﬁlter as an element in a two-port network, which is                 nents. A ﬁlter with a linear phase response in the passband has

---

36                                                  A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46

Fig. 1. Time domain (impulse and step; panels A and B) and frequency domain (magnitude and phase; panels C–E) responses of an example ﬁlter (order 18 linear-phase
low-pass ﬁnite impulse response [FIR]). The impulse and step response reﬂect the ﬁlter output of a ﬁltered impulse or step signal (black dashed lines in panels A and B). The
cutoff frequency (1) in the center of the transition band (2) separates passband (3) and stopband (4). The deviation from designed passband (one) and stopband magnitude
(zero) is described by passband ripple (5) and stopband attenuation (6). Note that the transition bandwidth is deﬁned by passband and stopband ripple. The ﬁlter delays (7)
the output relative to the input. Signal distortions like smoothing (usually desired) or artifacts like ringing (8; usually undesired) can be evaluated with both time domain
responses, the impulse and step responses.

the same delay for all spectral components, which means that the                         fast the ﬁltered signal converges to zero following signal deﬂec-
time domain shape of a signal with spectral components within                            tions: the higher the cutoff frequency, the faster the ﬁltered signal
the ﬁlter’s passband is not changed by ﬁltering. A non-linear phase                      converges to zero due to the attenuation of low frequencies. Note
introduces frequency-dependent delays, which will cause changes                          that zero-phase ﬁlters (see Section 2.6) introduce a symmetric
in the shape of a signal even for spectral components within the                         change in the signal around a step, i.e., before and after the step
ﬁlter’s passband.                                                                        (see, e.g., the green line in Fig. 2G). These types of ﬁlter distort-
    Fig. 1 shows a set of response functions for a linear phase low-                     ions can easily be observed in the step response. The evaluation
pass ﬁlter as an example. The time domain responses give a direct                        of the step response intuitively helps one to understand that both
impression of how the ﬁlter alters the signal (widening or smooth-                       low-pass and high-pass ﬁlters smear the signal in the time domain.
ing of sharp transients, ripples around larger signal changes) and                       Band-pass and band-stop ﬁlters combine a low-pass and a high-
they clearly show the delay introduced by the ﬁlter. The frequency                       pass ﬁlter. In most electrophysiology software implementations,
domain responses show details of the ﬁlter’s attenuation resolved                        the roll-off characteristics (or transition bandwidth) of the high-
spectrally and aid the evaluation and appropriate adjusting of the                       pass and low-pass parts have to be identical (with the exception of,
ﬁlter parameters, such as ﬁlter type, cutoff frequencies, roll-off                       e.g., the MATLAB ﬁlter design tool). However, steep high-pass ﬁlters
(steepness of the change of attenuation in the transition band),                         are frequently needed in applications such as event-related poten-
amplitude of ripples in pass- and stopband, and even the delay as                        tials/ﬁelds (ERP/Fs) to achieve the intended low cutoff frequencies
the slope of the phase response.                                                         (Acunzo et al., 2012; Luck, 2005), while on the other hand the low-
                                                                                         pass transition could be designed signiﬁcantly shallower. Shallower

## 2.2. Filter type                                                                         ﬁlters are widely recommended as they produce less signal distort-

                                                                                         ions and spread them less in the time domain (due to their shorter
   Low-pass (attenuating high-frequency bands), high-pass (atten-                        impulse response; see Section 2.4 below). Thus, a separate suc-
uating low-frequency bands), band-pass (attenuating high- and                            cessive application of a steep high-pass and a shallow low-pass
low-frequency bands), and band-stop ﬁlters (attenuating speciﬁc                          ﬁlter is often preferred over a band-pass ﬁlter with steep high-pass
frequency bands) are implemented in the common electrophysi-                             and low-pass transition. The use of band-stop ﬁlters is not rec-
ology software packages. Attenuating high-frequency components                           ommended in ERP research as they likely produce strong artifacts
with a low-pass ﬁlter smoothens the ﬁlter output (see Fig. 2A and B).                    (see, e.g., Luck, 2005 for examples). In electrophysiology, band-
Attenuating DC (“direct current”) offset and low-frequency com-                          stop ﬁlters are almost exclusively used to suppress line (50/60 Hz)
ponents with a high-pass ﬁlter forces the ﬁlter signal to return to
zero amplitude.1 The choice of the cutoff frequency deﬁnes how

                                                                                         experimental paradigms, systematic pre-stimulus neuro-electric activity (e.g., due
                                                                                         to preparation or ongoing speech) cannot be excluded and, thus, no “clean” baseline
 1
    This property of high-pass ﬁlters allows one to replace baseline correction by       can be deﬁned. Baseline correction implicitly subtracts the mean distribution in a
high-pass ﬁltering, thereby solving the problem of baseline deﬁnition. In many           speciﬁed time interval (the “baseline”) from the ERP (see Urbach and Kutas, 2006).

---

                                                   A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46                                                37

Fig. 2. Example low-pass (panels A–E) and high-pass (panels F–J) ﬁlter responses (Hamming windowed sinc FIR). The step responses best demonstrate the prototypical
signal distortions, smoothing for the low-pass ﬁlter (stronger for lower cutoff frequencies) and the apparent roughing for the high-pass ﬁlter (also stronger for lower
cutoff frequencies). Filters with longer impulse responses have a steeper roll-off (and a narrower transition band; 0.37 and 0.12  radians/sample for the order 18 and
order 54 ﬁlters, respectively), but smear ﬁlter distortions and ringing artifacts wider in the time domain. The ﬁlter length only has a minor inﬂuence on the amplitude of
ﬁlter ringing artifacts. The -phase jumps in the phase response of the zero-phase ﬁlter reﬂect stopband ripple (“negative amplitudes” or 180◦ phase changes) and only
occur in the stopband. The low-pass minimum-phase ﬁlter introduces a large delay despite “minimum-phase” property. Both minimum-phase ﬁlters considerably distort
the signal.

or cathode ray tube (CRT) noise and should be replaced by time                         and −6 dB (half amplitude) cutoff (common for FIR and two-pass
domain regression-based approaches (Mitra and Bokil, 2007) as,                         IIR ﬁlters). Therefore, cutoff frequencies should always be reported
e.g., implemented in the Cleanline EEGLAB plugin (Mullen, 2012).                       together with the deﬁnition used. Optimally, the cutoff frequency
These approaches are superior due to the very high phase stability                     should separate signal from noise components in the frequency
of line noise.                                                                         domain. To avoid unwanted signal distortions, it is essential to
                                                                                       select the cutoff frequency so that no spectral component of the sig-

## 2.3. Cutoff frequency                                                                  nal is attenuated but as much noise as possible is removed. This may

                                                                                       render the use of particular ﬁlters impossible for certain sections
   The cutoff frequency separates passband and stopband of the                         of ERP/F research. Some authors argue against high-pass ﬁltering
ﬁlter and always lies in the transition band (see Fig. 1C). This is                    (or restrict the applicable high-pass cutoff to frequencies as low as
the value that is most likely to be reported when a ﬁlter is applied                   <0.1 Hz; in particular if estimating window mean or peak ampli-
during the signal processing, but it is not sufﬁcient to characterize                  tudes; Acunzo et al., 2012; Luck, 2005) or low-pass ﬁltering (in
the ﬁlter. Different deﬁnitions of cutoff frequency are used: −3 dB                    particular if estimating onset latencies; VanRullen, 2011). We cer-
(half-energy) cutoff (common for IIR ﬁlters; see Section 2.7 below)                    tainly want to stress their point – care is needed – but, on the other

---

38                                          A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46

hand, if the ﬁlter applied really increases the signal-to-noise ratio           deviation of, for example, 0.01, the ﬁlter output does not amplify
(as it should to motivate its usage) and does not systematically bias           or attenuate the signal by more than 1% in the passband
the to-be-estimated parameter, these values can be determined                   (0.086 dB; in MATLAB passband ripple is deﬁned as peak-to-
with greater precision with than without ﬁltering.                              peak ratio: rp = 20 log10 ((1 + 0.01)/(1 − 0.01)) = 0.174 dB). Stopband
                                                                                attenuation is reported most commonly in logarithmic units. With

## 2.4. Roll-off, transition bandwidth, and ﬁlter order                            a stopband attenuation of −60 dB (or 0.001), the signal is attenuated

                                                                                by a factor of 1000 in the stopband. Passband ripple and stopband
    The transition region between passband and stopband enclos-                 attenuation can be well controlled in most ﬁlter implementations.
ing the cutoff frequency is deﬁned as the transition band. For most             However, less passband ripple and stronger stopband attenuation
FIR ﬁlters the −6 dB cutoff frequency is at the center of the transi-           again require longer (effective) impulse responses, thus, values
tion band. The transition band edges are deﬁned by the magnitude                should not be chosen too small. For instance, passband ripple of
response exceeding the passband and stopband ripple, respectively               0.002–0.001 (0.2–0.1%) and −54 to −60 dB stopband attenuation
(see Section 2.5 below and Fig. 1C). The slope of the magnitude                 are reasonable values for many ERP/F applications. For high ampli-
response in the transition band is termed roll-off. Narrow tran-                tude low-frequency noise (near DC), a stopband attenuation of
sition bands lead to a steep ﬁlter roll-off, wide transition bands              −100 dB or stronger might be required. Due to the very small values,
allow a shallow roll-off. Filters with a steep roll-off can better sep-         stopband ripple/attenuation is best evaluated in the logarithmically
arate signal and noise components in adjacent frequency bands                   scaled magnitude response (Fig. 1D) while passband ripple is better
than ﬁlters with a shallow roll-off. The ﬁlter roll-off is a function           evaluated in the linearly scaled magnitude response (Fig. 1C).
of the ﬁlter order (number of ﬁlter coefﬁcients/ﬁlter length minus
one), more speciﬁcally the (effective) impulse response duration.               2.6. Delay
“Sharp” ﬁlters with narrow transition bands or steep roll-off have
longer impulse responses than ﬁlters with wide transition bands                     Every (non-trivial) ﬁlter necessarily delays the ﬁlter output rel-
or shallow roll-off. Sharper and longer ﬁlters produce stronger sig-            ative to the ﬁlter input (see Fig. 1A, B, and E). The most relevant
nal distortions and they also produce a wider temporal smearing                 parameter for electrophysiological applications is the group delay,
of distortions and ringing artifacts. Convolution implies that cur-             deﬁned as the delay of the envelope of the signal at a particular
rent ﬁlter output depends not only on current input but also on                 frequency (computed as the derivative of the phase with respect to
past input (causal ﬁlters; or past and future input for non-causal              frequency). Two classes of ﬁlters have to be distinguished. So-called
ﬁlters; see Section 2.6 below) weighted by the impulse response                 linear-phase ﬁlters introduce an equal (group) delay at all frequency
function. That is, the longer the impulse response, the wider the               bands – the slope of the phase response is constant within the pass-
range of input data from which current output is computed. This                 band. Consequently, a signal with all its spectral components in the
is commonly interpreted in the sense that precision (spread) in                 passband will not change its temporal shape. Linear-phase ﬁlters
the frequency domain (sharper ﬁlter) is inversely related to pre-               have a perfectly symmetric impulse response (or antisymmetric
cision in the time domain (spread; longer impulse responses; Luck,              only changing sign between left and right half). The group delay of
2005). The ﬁltered signal shows stronger autocorrelation at higher              linear-phase ﬁlters can be easily computed based on the length of
lags up to the length of the impulse response. Thus, shorter ﬁl-                the ﬁlter’s impulse response as (N-1)/2 (in samples). So-called non-
ters with wider transition bands are preferable where possible. This            linear-phase ﬁlters with an asymmetric impulse response introduce
is an important argument against the use of band-stop ﬁlters and                different delays in different frequency bands (see Fig. 2 for exam-
for the careful use of high-pass ﬁlters often requiring a very steep            ples). Thus, non-linear-phase ﬁlters distort the temporal shape of
roll-off. On the other hand, as the low-frequency noise is typically            spectrally complex or broadband signals (such as ERP components)
the strongest source of noise in electrophysiological data, apply-              even if all spectral components are in the passband (and they dis-
ing high-pass ﬁlters very likely results in signiﬁcant improvements             turb cross-frequency phase relationships if analyzing phase-phase
in the signal-to-noise ratio. However, it also results in prominent             or phase-amplitude coupling in time-frequency analysis).
signal distortions, which have to be accounted for during further                   The delay of linear-phase ﬁlters can be corrected by shifting the
analysis (see below).                                                           ﬁlter output back in time, resulting in a zero-phase ﬁlter having
    Ringing ﬁlter artifacts, as shown in Fig. 1B (8), occur at sharp            no delay (see Fig. 2). Due to the shift, each sample in the ﬁltered
step-like signal transients. To avoid DC and ringing artifacts, one             output signal is computed from preceding (past) and following
should never ﬁlter across signal discontinuities and DC offset cor-             (future) samples of the unﬁltered input signal; the ﬁlter is there-
rections. Furthermore, the signal must be properly padded at the                fore classiﬁed as non-causal. In practice this means that the signal
signal edges for ﬁltering, e.g., by a time and amplitude inverted mir-          in the smoothed zero-phase ﬁlter output might already deviate
ror image (as in MATLAB ﬁltﬁlt; Gustafsson, 1996) or a DC constant.             from baseline before signal onset in the input, possibly system-
The required amount of data padding depends on the ﬁlter order,                 atically underestimating onset latencies after low-pass ﬁltering
which implies that ﬁltering should be preferably done on contin-                (cf. the step responses in Fig. 2B; see Rousselet, 2012; VanRullen,
uous rather than epoched data, in particular for high ﬁlter orders              2011; Widmann and Schröger, 2012 for discussion), introducing
(relative to epoch length) as required for high-pass ﬁlters. If critical        non-causally smeared artiﬁcial or artiﬁcially enhanced components
for a particular purpose, Gaussian or Bessel ﬁlters can be used to              after high-pass ﬁltering (Fig. 7D; see Acunzo et al., 2012 for discus-
avoid or reduce ringing artifacts (Luck, 2005; Smith, 1999).                    sion), or smearing post-stimulus oscillations into the pre-stimulus
                                                                                interval leading to spurious interpretations of pre-stimulus phase

## 2.5. Passband ripple/stopband attenuation                                       (Zoefel and Heil, 2013). A causal ﬁlter, in contrast, computes the

                                                                                output only on the basis of preceding (past) input samples. The step
   The practically achieved magnitude response usually devi-                    response of a causal ﬁlter does not exhibit signal changes due to the
ates from the requested magnitude response, which is one (no                    step (for example smoothing or ringing) before the onset of the step
attenuation or ampliﬁcation) in the passband and zero (complete                 in the ﬁlter input (blue line in Fig. 2B and G). Importantly, zero-
attenuation) in the stopband. This deviation is commonly termed                 phase (non-causal) ﬁlters preserve peak latencies, while causal
passband ripple in the passband and stopband attenuation in the                 ﬁlters necessarily shift the signal in time. If a causal ﬁlter is needed,
stopband (see Fig. 1C and D). Passband ripple is reported as maximal            a non-linear minimum-phase ﬁlter should be considered as it intro-
passband deviation in linear or logarithmic units. With a passband              duces only the minimum possible delay at each frequency for a

---

                                              A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46                                    39

given magnitude response but distorting broadband or complex                      length, symmetric (type I) FIR ﬁlters are applied (only odd-length
signals due to non-linearity (see Fig. 2). Causal high-pass minimum-              FIR ﬁlters can be corrected to zero-phase delay by left-shifting as
phase (and other non-linear) ﬁlters introduce rather small delays                 the group delay is an integer number of samples). Windowed sinc
(Fig. 2F and G) while causal low-pass (and band-pass and band-                    FIR ﬁlters are based on the sinc-function approximating a rectan-
stop) ﬁlters introduce larger delays even with minimum-phase                      gular magnitude response, thus, sometimes termed “ideal” ﬁlters.
property (Fig. 2A and B), which is why they are not recommended                   For ﬁnite ﬁlter orders, the impulse response has to be windowed
in electrophysiology (Rousselet, 2012).                                           by a window function to reduce passband and stopband ripple
    Zero-phase delay can also be achieved with non-linear ﬁlters                  (equal for windowed sinc ﬁlters). The transition bandwidth is a
by ﬁltering the ﬁlter output a second time in the reverse direc-                  function of ﬁlter order (ﬁlter length minus one) and window type.
tion (“two-pass ﬁltering”) to compensate for the ﬁlter delay (Smith,              The necessary ﬁlter order can be estimated based on the normalized
1999, p. 331; ﬁltﬁlt function in MATLAB/Octave). Two-pass forward                 transition width per window type (see Table 1). Equiripple FIR ﬁlters
and reverse ﬁltering results in a non-causal ﬁlter with a symmetric               derived from the Parks-McClellan (or McClellan-Parks; McClellan
impulse response. Two-pass ﬁltering (equivalent to concatenating                  et al., 1973) algorithm have equal ripples within the respective
the same ﬁlter twice in the two-port model) doubles the ﬁlter order               bands. However, passband and stopband ripples can be adjusted
and doubles the length of the (effective) impulse response. Thus,                 separately. The requested transition bandwidth as well as passband
the two-pass ﬁlter smears the output wider in the time domain.                    and stopband ripple determine the ﬁlter order. Equiripple ﬁlters
Two-pass ﬁltering squares the magnitude response, which shifts                    are also termed “optimal” ﬁlters as they have the smallest order for
the −3 dB half-energy and the −6 dB half-amplitude cutoff frequen-                given parameters.
cies, and needs to be reported properly (attenuation at the one-pass                  Filter orders of IIR and FIR ﬁlters cannot be compared due to
−3 dB cutoff is enhanced to −6 dB for IIR and at the one-pass −6 dB               the recursive implementation of IIR ﬁlters. Instead, the resulting
cutoff to −12 dB for FIR ﬁlters; see Section 2.7 below; Edgar et al.,             impulse response lengths have to be compared. Despite IIR ﬁlters
2005). Two-pass ﬁltering enhances (squares) passband ripple and                   often being considered as computationally more efﬁcient, they are
stopband attenuation. Different software implementations use dif-                 recommended only when high throughput and sharp cutoffs are
ferent strategies to compensate for the doubled ﬁlter order and                   required (Ifeachor and Jervis, 2002, p. 321). In electrophysiology,
shifted cutoff frequencies. For replicability it is thus important to             throughput is only relevant during recording. For ofﬂine data anal-
report cutoff frequencies together with not only their deﬁnition but              ysis, however, throughput and computational time do not matter
also whether they apply to one-pass or two-pass ﬁltering including                on modern computer hardware. So, crucially, for sharp cutoffs and
possible adjustments of order and cutoff frequency. Importantly,                  when a causal ﬁlter is needed an IIR ﬁlter should be considered. A
the shapes of the (squared) magnitude response of a two-pass ﬁlter                causal ﬁlter can be preferable in some speciﬁc cases. A causal ﬁl-
and the equivalent one-pass ﬁlter of double the ﬁlter order (hav-                 ter only smears effects from earlier toward later latencies. On the
ing the same effective impulse response length) can be signiﬁcantly               other hand, the effective impulse response is also ﬁnite for IIR ﬁlters
different in particular in frequency bands near the cutoff frequency.             due to numerical precision, thus, all relevant properties can also be
One-pass linear-phase ﬁlters (corrected by shifting) can achieve a                implemented with FIR ﬁlters. Taken together, FIR ﬁlters are eas-
similar magnitude response shape (in particular steepness at the                  ier to control, are always stable, have a well-deﬁned passband, can
cutoff frequency but not stopband attenuation) at lower orders than               be corrected to zero-phase without additional computations, and
a corresponding two-pass ﬁlter. This makes linear-phase one-pass                  can be converted to minimum-phase. We therefore recommend FIR
ﬁltering preferable in many applications (see Fig. 4B).                           ﬁlters for most purposes in electrophysiological data analysis.


## 2.7. IIR vs. FIR


## 3. Part 2: Filter implementations in selected

    Digital ﬁlters can be implemented as Inﬁnite Impulse Response                 electrophysiology software
(IIR) or Finite Impulse Response ﬁlters (FIR). IIR ﬁlters have
asymmetric impulse responses and non-linear phase. The cutoff                     3.1. EEGLAB 13 (MATLAB toolbox)
frequency usually has to be speciﬁed and reported as −3 dB cutoff.
The impulse response of IIR ﬁlters is implemented implicitly in a                     The EEGLAB 13 (SVN rev. 10348; Delorme and Makeig, 2004;
functional form deﬁned by the ﬁlter coefﬁcients and state variables.              Delorme et al., 2011) default ﬁlter is the “Basic FIR ﬁlter (new)”
IIR ﬁlters can be instable, that is, accumulated rounding errors in               implementing zero-phase Hamming-windowed sinc FIR ﬁlters on
the state variables result in deviating ﬁlter responses. IIR ﬁltering             the basis of the ﬁrﬁlt EEGLAB plugin (version 1.6.1 as of writing
should be performed with double precision, and stability of IIR ﬁl-               this manuscript; Widmann, 2006). Importantly, in the Basic FIR
ters should always be checked, in particular when the ﬁlter has an                ﬁlter the passband edges are to be speciﬁed rather than the cut-
extreme cutoff frequency as used, for example, in high-pass ﬁlter-                off frequencies. If ﬁlter order is not speciﬁed, a default for ﬁlter
ing of ERP/F data analysis (see Section 2.3). In electrophysiology                order is implemented, providing a transition bandwidth of 25% of
commonly Butterworth and elliptic IIR ﬁlters are applied. Butter-                 the lower passband edge but, where possible, not lower than 2 Hz
worth ﬁlters have no passband and stopband ripple and have the                    and otherwise the distance from the passband edge to the critical
shallowest roll-off near the cutoff frequency (the most relevant roll-            frequency (DC, Nyquist). The −6 dB cutoff frequency, ﬁlter order,
off region) compared to the other commonly used Chebyshev and                     and transition bandwidth are reported. We recommend directly
elliptic IIR ﬁlters (in general IIR ﬁlters have a roll-off of −6 dB/octave        using the “Windowed sinc FIR ﬁlter” implementing additional win-
or −20 dB/decade per order). Elliptic ﬁlters have passband and stop-              dow types, in particular the efﬁcient Kaiser window family allowing
band ripple and the steepest roll-off near the cutoff frequency.                  the free adjustment of passband ripple/stopband attenuation. Cut-
    FIR ﬁlters can have either (anti-)symmetric (linear-phase) or                 off frequencies (deﬁned as half amplitude, i.e., −6 dB) and ﬁlter
asymmetric impulse responses (non-linear phase). The cutoff fre-                  order have to be speciﬁed. A tool to estimate the required ﬁl-
quency is usually speciﬁed as −6 dB cutoff. Filtering is implemented              ter order for a speciﬁed transition bandwidth and window type
as convolution (step-wise multiply-add) of the ﬁlter input with                   is provided. Basic and windowed sinc ﬁlter are implemented as
the impulse response; impulse response and ﬁlter coefﬁcients are                  one-pass non-causal zero-phase ﬁlters optionally convertible to
identical; hence, the ﬁlter length of a FIR ﬁlter is the length of                causal non-linear minimum-phase ﬁlters (non-zero delay). A zero-
the impulse response. In electrophysiology almost exclusively odd                 phase “Parks-McClellan (equiripple)” ﬁlter is also provided by the

---

40                                                 A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46

Table 1
Properties of selected window types for windowed sinc FIR ﬁlters (adapted from Ifeachor and Jervis, 2002, p. 357). Required ﬁlter order m for requested transition bandwidth
f can be computed as m = F/(f/fs ). Transition bandwidth f provided by a ﬁlter order m is computed as f = (F/m) fs (Smith, 1999).

 Window type                    Beta                 Stopband attenuation (dB)                  Max. passband deviation                  Normalized transition width F

 Rectangular                                        −21                                         0.0891 (8.91%)                           0.9/m
 Hann                                               −44                                         0.0063 (0.63%)                           3.1/m
 Hamming                                            −53                                         0.0022 (0.22%)                           3.3/m
 Blackman                                           −75                                         0.0002 (0.02%)                           5.5/m
 Kaiser                         5.65                −60                                         0.001 (0.1%)                             3.6/m
 Kaiser                         7.85                −80                                         0.0001 (0.01%)                           5.0/m

ﬁrﬁlt-plugin distributed with EEGLAB. For this ﬁlter, −6 dB cutoff                      The default ﬁlter is a Butterworth ﬁlter of 6th order (high-pass,
frequencies and transition bandwidth have to be speciﬁed. Fre-                          low-pass), or 4th order (band-pass, band-stop). The FIR ﬁlter’s
quency band weights and ﬁlter order can be speciﬁed or estimated                        default ﬁlter order is computed as 3 × ﬁx (fs /fc ) with fc being the
from the transition bandwidth and passband and stopband ripple                          lower cutoff frequency. All ﬁlters default to non-causal zero-phase
(MATLAB Signal Processing Toolbox required). Windowed sinc and                          forward and reverse ﬁltering doubling the ﬁlter order, squaring
Parks-McClellan equiripple ﬁlters include a tool to visualize the ﬁl-                   the magnitude response, and shifting the cutoff frequencies (see
ter responses. The “Basic FIR ﬁlter (legacy)” included in EEGLAB for                    Fig. 3B and D, and 4A). One-pass forward or one-pass reverse ﬁl-
backward compatibility is deprecated and should no longer be used                       ters are available but not corrected for the ﬁlter delay. The ﬁrls
(cf., Widmann and Schröger, 2012).                                                      ﬁlter is ﬁtted to a rectangular frequency domain function. As the
    An iirﬁlt plugin implementing an elliptic IIR ﬁlter is available for                default ﬁlter order is too low to approximate a rectangular fre-
download (version 1.0.1; Pozdin et al., 2004). Zero-phase (forward                      quency response, ﬁtting may result in various adverse effects like
and reverse ﬁltered) and causal non-linear-phase (forward ﬁltered)                      excessive ﬁlter ringing, excessive passband ripple, non-unity DC
ﬁlters can be applied. As in the default Basic FIR ﬁlter, passband                      gain, and others, as demonstrated in the example in Fig. 4A (see also
edges instead of cutoff frequencies have to be speciﬁed. The default                    Widmann and Schröger, 2012). We strongly recommend not using
transition bandwidth is 1 Hz. User deﬁned values for the transition                     the ﬁrls option. Filter order and −3 dB (IIR) or −6 dB (FIR) cutoff fre-
bandwidth can be speciﬁed in the user interface. Passband ripple                        quencies after two-pass ﬁltering are not reported; ﬁlter responses
defaults to 0.0025 dB and stopband attenuation to −40 dB (effec-                        are not visualized. Transition bandwidth cannot be speciﬁed and
tively 0.005 dB and −80 dB after two-pass ﬁltering, respectively).                      is not reported for the FIR ﬁlters, that is, ﬁlter order must be esti-
Ripple can only be adjusted to user deﬁned values on the com-                           mated manually (see Table 1). At the time of submission of a revised
mand line. Band-pass (and band-stop) ﬁlters are implemented as                          version of this manuscript, the ﬁrst author ported and integrated
separate high-pass and low-pass ﬁlters.                                                 the EEGLAB ﬁrﬁlt plugin windowed sinc FIR ﬁlters to Fieldtrip. An
                                                                                        upcoming version of Fieldtrip will allow control of passband ripple

## 3.2. ERPLAB (EEGLAB plugin)                                                             and stopband attenuation, estimation of ﬁlter order by transition

                                                                                        bandwidth, one-pass zero-phase ﬁltering, and the plotting of the
    ERPLAB is an EEGLAB plugin providing its own ﬁlter routines                         ﬁlter responses with the “ﬁrws” option.
(version 4.0.2.3; Lopez-Calderon and Luck, 2014). IIR Butterworth,
Hamming-windowed sinc FIR, and Parks-McClellan FIR (notch                               3.4. BrainVision Analyzer
only) ﬁlters are all implemented as two-pass forward and reverse
ﬁltered non-causal zero-phase ﬁlters. The −6 dB cutoff frequency                           The BrainVision Analyzer (version 2.0.4.368; ﬁlter component
and the ﬁlter order have to be speciﬁed for IIR and FIR ﬁlters. The                     version 2.0.4.1057; Brain Products GmbH, Gilching, Germany) pro-
minimum required ﬁlter order can be estimated. The graphical user                       vides zero-phase IIR Butterworth ﬁlters of order 2, 4, or 8 (−12,
interface visualizes magnitude and impulse responses and reports                        −24, or −48 dB/oct roll-off). The −3 dB cutoff frequencies have to
the −3 dB and −6 dB cutoff frequencies resulting after two-pass                         be speciﬁed. The magnitude response is visualized. Zero-phase is
ﬁltering. To compensate for two-pass ﬁltering, the ﬁlter order of                       presumably (judging from the ﬁlter output) achieved by applying
the applied ﬁlter is adjusted to half the reported order for IIR and                    a ﬁlter with half the ﬁlter order twice, i.e., in forward and reverse
FIR ﬁlters internally (see Fig. 3A and D). For FIR ﬁlters, addition-                    direction. The applied cutoff frequency is presumably adjusted to
ally the cutoff frequency is implicitly adjusted to achieve −6 dB                       compensate for two-pass ﬁltering and to maintain −3 dB attenua-
attenuation at the speciﬁed cutoff frequency after two-pass ﬁlter-                      tion at the speciﬁed cutoff frequency (see Fig. 3C and D). The use of
ing (see Fig. 4A). The ﬁlter order of the FIR ﬁlters is limited to a                    two-pass ﬁltering and the implicit adjustment of cutoff frequency
maximum of 4096 samples (independent of sampling rate) making                           and ﬁlter order are undocumented, making it difﬁcult to replicate
it impossible to design high-pass (and band-pass) ﬁlters with very                      the ﬁlter with other software.
low cutoff frequencies as often recommended for ERP/F analysis
(note that for the corresponding IIR ﬁlters, longer effective impulse                   3.5. EEProbe
responses are applied; e.g., 7880 points for a 0.1 Hz high-pass 1st
order Butterworth ﬁlter at sampling frequency fs = 500 Hz as esti-                          EEProbe (version 3.3.148; ANT Neuro, Enschede, Netherlands)
mated by MATLAB impz function, which is doubled in the case of                          provides non-causal zero-phase windowed sinc (Hamming, Hann,
two-pass ﬁltering). Transition bandwidth cannot be speciﬁed and                         Blackman, Bartlett, Tukey, and Rectangular windows) and Parks-
is not reported for the FIR ﬁlters.                                                     McClellan (“Remez-Exchange”) FIR ﬁlters. Both are designed with
                                                                                        the xﬁr-software. Zero-phase is achieved by correcting the delay

## 3.3. Fieldtrip (MATLAB toolbox)                                                         of the ﬁlter output. The −6 dB cutoff frequencies have to be spec-

                                                                                        iﬁed. The −3 dB cutoff frequencies are additionally reported. The
   The Fieldtrip MATLAB toolbox (SVN rev. 9473; Oostenveld et al.,                      linearly and the logarithmically scaled magnitude responses and
2011) provides IIR Butterworth, Hamming-windowed sinc FIR                               the step response can be displayed. For the windowed sinc FIR
and “ﬁrls” (MATLAB ﬁrls function least-square ﬁtted) FIR ﬁlters.                        ﬁlters, the transition bandwidth cannot be speciﬁed and is not

---

                                                     A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46                                                       41

Fig. 3. Magnitude responses of a 30 Hz (sampling frequency fs = 500 Hz) low-pass 2nd order IIR Butterworth ﬁlter as implemented by ERPLAB, Fieldtrip, and BrainVision
Analyzer. ERPLAB compensates for two-pass forward and reverse ﬁltering by adjusting ﬁlter order, BrainVision Analyzer compensates by adjusting ﬁlter order and cutoff
frequency of the applied ﬁlter, Fieldtrip does not compensate for two-pass ﬁltering (which means cutoff frequencies and order refer to the one-pass ﬁlter although typically
a two-pass ﬁlter is applied instead). For comparison, the magnitude response of a 2nd order IIR Butterworth ﬁlter is shown as it would be found in text books (gray dashed
lines). Note that the 0–30 Hz frequency band would be considered as passband for a Butterworth ﬁlter (Ifeachor and Jervis, 2002, p. 482). The three different implementations
result in signiﬁcantly different magnitude responses (and ﬁlter output) despite identical ﬁlter parameters (see panel D for direct comparison).

reported, that is, the required ﬁlter order must be estimated man-                          3.6. Interim conclusion
ually (see Table 1; note that the EEGLAB ﬁrﬁlt plugin can export
EEProbe-compatible FIR ﬁlter settings). For the Parks-McClellan                                 The various ﬁlter implementations result in considerably differ-
ﬁlters, transition bandwidth, passband ripple, and stopband atten-                          ent frequency characteristics of the applied ﬁlters despite identical
uation can be speciﬁed and the necessary ﬁlter order can be                                 or similar ﬁlter parameters, i.e., cutoff and order. In particular, two-
automatically computed.                                                                     pass ﬁltering appears to introduce more problems than it solves.

Fig. 4. Magnitude responses of a 30 Hz (fs = 500 Hz) low-pass FIR ﬁlter with ﬁlter order 52 as implemented by the EEGLAB “Basic FIR ﬁlter (new)”, the Fieldtrip “ﬁr” ﬁlter, the
Fieldtrip “ﬁrls” ﬁlter, and the ERPLAB FIR ﬁlter (panel A). Fieldtrip performs two-pass ﬁltering resulting in shifted cutoff frequencies. The “ﬁrls” ﬁlter shows excessive passband
ripple (23%), and non-unity gain at DC. The ERPLAB ﬁlter adjusts ﬁlter order and cutoff frequency to compensate for two-pass ﬁltering. The resulting −6 dB cutoff frequency
of the ERPLAB ﬁlter is 29.25 Hz. The three different implementations result in signiﬁcantly different magnitude responses (and ﬁlter output) mainly due to adjustments (not)
to compensate for two-pass ﬁltering. Effects of two-pass ﬁltering are shown in panel B. The same roll-off slope (but not the same stopband attenuation) as achieved by the
order 52 two-pass FIR ﬁlter (an order 26 ﬁlter applied forward and reverse as the ERPLAB ﬁlter in panel A) can be achieved already by the order 32 one-pass FIR ﬁlter (30 Hz
Hamming-windowed sinc FIR, fs = 500 Hz). A one-pass ﬁlter of equal order (here 52) can achieve a signiﬁcantly steeper roll-off.

---

42                                                A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46

Fig. 5. Typical ﬁlter distortions resulting from low-pass (panels A–C; 20 Hz order 166 Hamming windowed sinc FIR) or high-pass ﬁltering (panels D–F; 5 Hz order 166
Hamming windowed sinc FIR) of a Gaussian-shaped test signal ( = 10 ms; zero mean). The differences between raw and ﬁltered signal (panels B and E) display the signal
components attenuated by ﬁltering; they indicate and characterize the typical low-pass and high-pass ﬁlter distortions. The spectrum (panels C and F) of the test signal
(scaled to arbitrary units) compared to the ﬁlters’ magnitude responses indicate that the signal is band-limited by ﬁltering.

For instance, a 30 Hz low-pass realized as 2nd order IIR Butter-                      are missing. Gaussian FIR ﬁlters as recommended by Luck (2005)
worth ﬁlter will have considerably different magnitude responses                      to avoid ﬁlter-ringing artifacts are not implemented in any of the
if designed and applied by either ERPLAB, Fieldtrip, or BrainVision                   tested software packages.
Analyzer (see Fig. 3A–D; −3 dB cutoff at 19, 23, and 30 Hz; −6 dB
cutoff at 30, 30, and 46 Hz, respectively; note that the −3 dB cutoff                 4. Part 3: Recognizing and avoiding ﬁlter distortions
frequency is frequently deﬁned as passband edge for Butterworth
ﬁlters if passband deviation is not explicitly deﬁned; this is the                        The most common signals in electrophysiology are spectrally
case in all implementations tested here; Ifeachor and Jervis, 2002).                  complex or broadband signals. Band-limiting these signals or atten-
These different magnitude responses are due to the necessary                          uating or delaying signal components necessarily results in signal
adjustments in cutoff frequency and ﬁlter order to compensate for                     distortions and possibly biased results. As a clariﬁcation, ﬁltering
two-pass ﬁltering, which differ between the different implemen-                       always changes the signal – otherwise, what would be the pur-
tations. Two-pass ﬁltering is not necessary and even detrimental                      pose of the ﬁlter? Yet often these desired changes in the signal
to linear-phase FIR ﬁlters in many use cases (see Fig. 4A and B).                     are accompanied by undesired distortions of the signal or ﬁlter
The use of two-pass ﬁltering, the applied adjustments in cutoff                       artifacts. Both types of change in the signal may bias results depend-
frequency, and the resulting ﬁlter parameters (−3 dB or −6 dB cut-                    ing on estimates taken from the ﬁltered signal. The signal-to-noise
off, order) after two-pass ﬁltering are not consistently documented                   ratio in unﬁltered electrophysiological recordings might, however,
and reported. This makes correct reporting of ﬁlter parameters and                    be too low for a speciﬁc data analysis. Filtering can be a recom-
frequency characteristics difﬁcult and seriously undermines the                       mendable option in this case – however, the authors should verify
replicability of electrophysiological data analysis. Signiﬁcantly dif-                that ﬁltering actually improved the signal-to-noise ratio in the
ferent results will be obtained by different software packages. We                    data analysis. Furthermore, the variety of signals and applications
strongly encourage users to examine the effective ﬁlter responses                     in electrophysiology is very diverse, hence giving strict and gen-
and parameters themselves by ﬁltering impulses with their soft-                       eral recommendations for ﬁltering is close to impossible. It is thus
ware package and analyzing the ﬁlter output. Note that we used this                   important to understand the underlying signal and the effects of
approach to generate Figs. 3 and 4; the MATLAB code is provided in                    ﬁltering to recognize and avoid ﬁlter distortions.
the supplementary materials. Most FIR ﬁlter implementations lack                          We recommend three main measures to recognize and avoid
support for users to adjust the ﬁlter order to reasonable values as                   ﬁlter distortions: (1) considering the frequency domain structure
tools to report and/or estimate the resulting transition bandwidth                    of signal (and noise) components; (2) using test signals to analyze

---

                                                   A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46                                                  43

Fig. 6. Low-pass ﬁlter distortions in ERP data. Panels A and D: ERPs elicited by standard (panel A) and deviant (panel D) tones with different low-pass ﬁlter settings (see
text for details; noise in the raw data is attenuated by averaging across trials and participants). Panels B and E: difference between raw and ﬁltered ERPs. Panels C and F:
spectrum of the raw ERP (scaled to arbitrary units) compared to the ﬁlters’ magnitude responses. Note that the 15 Hz low-pass ﬁlter (−6 dB cutoff, zero-phase order 330
Hamming-windowed sinc FIR) attenuates the standard’s P1 component. The 7.5 Hz low-pass ﬁlter (same parameters) smoothens the deviant’s N1/MMN and N2 components,
resulting in reduced peak amplitudes and earlier component onsets.

the effects of different ﬁlters and ﬁlter parameters; and (3), most                     and how they are estimated. Both low-pass and high-pass ﬁltered
importantly, systematically inspecting the difference between ﬁl-                       data show that estimation of peak latencies should not be biased
tered and unﬁltered signals, that is, the signal components removed                     using these ﬁlters. Peak amplitudes are biased, if estimated rela-
by ﬁltering, for obvious features.                                                      tive to a baseline, but likely unbiased (always check), if estimated
    Gaussian waveforms could be used as simpliﬁed test signals for                      as the difference between adjacent neighboring peaks and troughs,
ﬁltering in ERP/F analysis suitable due to their broadband spectrum                     thereby accounting for the observable distortion. Onset latencies
resembling many ERP/F components in the time and frequency                              of low-pass ﬁltered signals are systematically biased toward ear-
domain. In Fig. 5, a Gaussian test signal is displayed in the time and                  lier onsets. Proper account for the onset latency bias is difﬁcult as
frequency domain unﬁltered as well as ﬁltered by a 20 Hz low-pass                       it is a matter of deﬁnition when a component starts to signiﬁcantly
(Fig. 5A–C) and a 5 Hz high-pass ﬁlter (Fig. 5D–E). The low-pass and                    differ from baseline. One may consider ﬁtting ERP model signals to
high-pass ﬁlter will selectively attenuate frequency components                         the real data and estimating the parameters from the model instead
of the broadband signal. Attenuating the high-frequency compo-                          of from the real data.
nents with the low-pass ﬁlter results in earlier signal onset and                            The characteristic low-pass and high-pass ﬁlter distortions
later offset, reduced peak amplitude, and artiﬁcial oscillations with                   derived from the analysis of the test signal aids the recognition
a frequency near the cutoff frequency (see e.g., Luck, 2005 for a                       of these distortions in real data. In Figs. 6 and 7, we demonstrate
more detailed discussion of these oscillations). Similarly, attenuat-                   this by the example of auditory ERPs with different low-pass and
ing the low-frequency components with the high-pass ﬁlter results                       high-pass ﬁlters (note that the ﬁlter parameters were optimized
in reduced peak amplitude and a low-frequency artiﬁcial oscilla-                        to demonstrate typical distortions and we would not use or rec-
tion forcing the signal to zero amplitude. The differences between                      ommend these ﬁlters for real-world data analysis). The example
unﬁltered and ﬁltered data display the signal components that were                      data originate from an unpublished dataset of an auditory oddball
attenuated by ﬁltering (Fig. 5B and E). The characteristic shape of                     paradigm including frequent standard (352 Hz, 1440 trials) and rare
the differences can be used to recognize signal distortions in more                     deviant sounds (422 Hz, 180 trials, 300 ms duration, 5 ms rise-and-
complex signals (see Figs. 6 and 7). Whether or not these distort-                      fall times, 300 ms inter-stimulus interval, 65 dB SPL intensity, task:
ions are considered relevant depends on the estimated parameters                        count deviants; 6 subjects, 500 Hz sampling rate, vertex electrode,

---

44                                                 A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46

Fig. 7. High-pass ﬁlter distortions in ERP data. Panels as in Fig. 6. Note that the 0.75 Hz high-pass ﬁlter (−6 dB cutoff, zero-phase order 1100 Hamming-windowed sinc
FIR) has only minor effects on the standard ERPs. In the deviant ERPs, it reduces P3 response amplitude and artiﬁcially enhances preceding N1/MMN and N2 response
amplitude measured relative to the pre-stimulus baseline (but only marginally measured relative to the neighboring peaks and troughs). The 1.5 Hz high-pass ﬁlter (same
parameters) drastically enhances the distortions. Panel G displays N2 (190–210 ms) scalp potentials, the raw minus ﬁltered scalp potential difference and current density
topographies. Note that the high-pass ﬁlters may distort not only the temporal dynamics but also component topographies (relative to the pre-stimulus baseline). The causal
minimum-phase ﬁlter preserves the topography and temporal dynamics of N1/MMN and N2 components but distorts P3 component morphology due to non-linear effects.

nose reference). The unﬁltered data show regular P1 and N1 vertex                       enhances the distortions. Note that not only peak amplitudes are
potentials for standards and deviants, and additionally mismatch                        artiﬁcially enhanced but also the topography of the components is
negativity (MMN; including an enhanced N1 response), N2 and P3                          distorted, as exemplarily demonstrated on the scalp potential and
potentials in response to deviants. Filtering the standards with a                      current density topographies of the N2 component (Fig. 7G). The

## 15 Hz low-pass ﬁlter appears to remove only noise from the data                         amplitude of the fronto-central current sink-source conﬁguration

at a ﬁrst glance. Roughly, it seems as if the ﬁltered signal preserves                  is attenuated by factor two. The raw minus ﬁltered difference in the
almost all temporal parameters including onset and peak latencies                       N2 time window (Fig. 7E and G, middle column) shows that the N2
as well as peak amplitudes. Exploring the difference between raw                        component is superimposed by a distinct parietal P3-like topogra-
and ﬁltered data, however, reveals that ﬁltering signiﬁcantly atten-                    phy due to the non-causal ﬁlter. Rousselet (2012) suggested causal
uated the high-frequency P1 peak (see Fig. 6B). Excessive ﬁltering                      ﬁltering to avoid the non-causal effects (the non-causal artiﬁcial
of the data with a 7.5 Hz low-pass ﬁlter clearly shows the charac-                      enhancement of the N1 and N2 components is due to attenuating
teristic distortions demonstrated with the test signal (cf. Fig. 5A), a                 the low-frequency components of the succeeding P3 component) of
smoothed signal with earlier signal onsets (cf., VanRullen, 2011),                      ﬁltering. Rousselet demonstrated that causal ﬁltering is not feasible
and reduced peak amplitudes. The oscillations in the difference                         for low-pass ﬁlters due to the introduced (non-linear phase) delay,
between raw and ﬁltered waveforms, in particular for the deviants,                      but might be an option for high-pass ﬁltering. Indeed, causally ﬁl-
reveal that relevant signal components were attenuated and ﬁlter-                       tering the example data with a 0.75 Hz minimum-phase converted
ing resulted in signiﬁcant distortions.                                                 ﬁlter reveals no indication of artiﬁcially enhanced N1/MMN and
    Filtering the data with a 0.75 Hz high-pass ﬁlter (Fig. 7) has only                 N2 components (rather, peak amplitudes are slightly reduced due
minor effects on the standard waveform because this carries only                        to the attenuation of low-frequency components). The raw minus
moderate energy at low frequencies. The deviant waveforms, how-                         ﬁltered difference shows no P3-like (but rather a P2-like) topog-
ever, show signiﬁcant distortion with a reduced P3 peak amplitude                       raphy demonstrating that the effects of ﬁltering on the N2 are
non-causally carrying over the distortion into preceding compo-                         indeed introduced non-causally and are not due to possibly over-
nents, resulting in artiﬁcially enhanced N1/MMN and N2 peak                             lapping P3 activity. Due to the non-linear phase characteristic, the
amplitudes (relative to pre-stimulus baseline but not relative to                       minimum phase ﬁlter, however, dramatically distorts the tempo-
neighboring peaks and troughs; see, Acunzo et al., 2012 for detailed                    ral dynamics of the P3 component. Thus, a causal non-linear ﬁlter
discussion). The difference between raw and ﬁltered waveforms                           can be employed to separate long- and short-latency components,
intuitively demonstrates this non-causal effect (Fig. 7E). Exces-                       avoiding non-causal effects, but should be used carefully because
sive ﬁltering of the data with a 1.5 Hz high-pass ﬁlter drastically                     it introduces a delay and signal shape distortions.

---

                                            A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46                                                  45


## 5. Recommendations and best practices                                           These ﬁlters always delay the signal; therefore, all latencies are

                                                                                systematically delayed in time. Usually, zero-phase (non-causal)
    The low signal-to-noise ratio of EEG and MEG recordings makes               ﬁlters are preferable for many applications in electrophysiology.
ﬁltering an indispensable tool for the analysis of electrophysiolog-            The side effects of two-pass forward and reverse ﬁltering must
ical data. However, ﬁltering is also prone to introducing severe                be considered. Filters should be applied to the continuous (rather
distortions into the data, biasing or even invalidating the results             than segmented) data. Filters must not be applied across signal
(see, e.g., VanRullen, 2011; Acunzo et al., 2012; Zoefel and Heil, 2013         discontinuities. The persistence of signal discontinuity informa-
for prominent examples and Luck, 2005 for discussion). Thus, ﬁlter-             tion must be provided throughout preprocessing. Segments have
ing should not be regarded as a default step in data preprocessing              to be processed separately if this information is not provided (as,
automatically and necessarily improving signal quality. Instead we              e.g., with the EEGLAB bdﬁmport plugin). All parameters set to
recommend putting signiﬁcant effort into carefully and appropri-                default values should be checked. Manual setting of all relevant
ately designing digital ﬁlters that really improve the signal quality           ﬁlter parameters is preferred. All ﬁlter parameters, including ﬁlter
for the speciﬁc purpose, and verifying whether this goal has been               type (high-pass, low-pass, band-pass, band-stop, FIR, IIR), cutoff
achieved. Filtering representative test signals and the exploration             frequency (including deﬁnition), ﬁlter order (or length), roll-off
of the difference between raw and ﬁltered signals are valuable                  or transition bandwidth, passband ripple and stopband attenua-
tools to recognize and control the impact of ﬁlter distortions on the           tion, ﬁlter delay (zero-phase, linear-phase, non-linear phase) and
observed results. Furthermore, complete reporting of the applied                causality, and direction of computation (one-pass forward/reverse,
ﬁlters and their parameters is mandatory to allow for the replica-              or two-pass forward and reverse) must be reported. In the case of
tion of data analysis.                                                          two-pass ﬁltering it must be speciﬁed whether reported cutoff fre-
    Selectively attenuating spectral components of complex or                   quencies and ﬁlter order apply to the one-pass or the ﬁnal two-pass
broadband signals necessarily results in distortions of the tem-                ﬁlter. Finally, ﬁltering should not replace measures to improve the
poral dynamics of the signal, systematically biasing signal (onset)             signal-to-noise ratio during the recording and analysis of electro-
latencies and signal (peak) amplitudes. Crucially, there exists no              physiological data such as proper electrode preparation (e.g., lower
generally valid deﬁnition as to which spectral components of the                impedances; Kappenman and Luck, 2010), care for participants’
unﬁltered data constitute wanted signal and which ones constitute               comfort and compliance (avoid muscle artifact, sweating, etc.), pre-
unwanted noise. Rather, the deﬁnition of signal and noise depends               vention of electromagnetic interference (shielding; remove fans,
on the estimated parameters and the analysis strategy. It may well              transformators, cable coils, etc.), a sufﬁcient number of recorded tri-
be appropriate to use different ﬁlters for different parameter esti-            als for average-based applications; time domain based approaches
mates or analyses of the same dataset. For many ERP/F applications,             (mean subtraction, removal of line noise). Unﬁltered and ﬁltered
in particular unguided, exploratory ERP/F analysis, it is recom-                data should always be compared and evaluated for the improve-
mended to refrain from high-pass ﬁltering or to apply very low                  ment in signal-to-noise ratio as well as distortions biasing the
(≤0.1 Hz) cutoff high-pass ﬁlters (Acunzo et al., 2012; Luck, 2005).            estimated parameters. With these recommendations in mind, we
However, high-pass ﬁltering replacing baseline and drift correc-                hope the reader is well prepared for ﬁltering electrophysiological
tion can be a valid means to remove strong low-frequency (near                  data without the pitfalls or myths commonly associated with this
DC) interferences, e.g., in ERP/F analysis of ongoing speech. Even              analysis step.
higher high-pass cutoff frequencies accepting a minor attenuation
of evoked components such as the N400 can be reasonable (see e.g.,

## Acknowledgements

Maess et al., 2006). In that study, the preprocessing including high-
pass ﬁltering made localization of the N400 response possible in the
                                                                                   We are grateful to Alexandra Bendixen and Nicole Wetzel for
ﬁrst place. Importantly, peak amplitudes and onset latencies were
                                                                                their helpful comments on the manuscript. The research was sup-
not reported, because these parameters would have been biased by
                                                                                ported by a grant from Deutsche Forschungsgemeinschaft (DFG)
the ﬁlter.
                                                                                Reinhart-Koselleck awarded to ES (SCHR 375/20-1).
    Various practices and recommendations exist for low-pass cut-
off frequencies in ERP/F analysis including the suggestion not to
apply low-pass ﬁlters at all (VanRullen, 2011). Indeed, low-pass                Appendix A. Supplementary data
ﬁlters frequently serve primarily cosmetic purposes as high-
frequency noise (except line noise) usually has low energy in                      Supplementary data associated with this article can be found,
electrophysiology recordings (cf. e.g., Widmann et al., 2012, who               in the online version, at http://dx.doi.org/10.1016/j.jneumeth.
recorded children’s EEG in electrically unshielded rooms at pri-                2014.08.002.
mary schools; 100 Hz low-pass cutoff ﬁltered ERPs only show very
moderate noise levels). Furthermore, later steps in data analysis,              References
such as computing mean amplitudes in given time windows, are
low-pass ﬁlter equivalents. As a rather unspeciﬁc recommenda-                   Acunzo DJ, Mackenzie G, van Rossum MC. Systematic biases in early ERP
tion, we suggest applying low-pass ﬁlters with cutoff frequencies                   and ERF components as a result of high-pass ﬁltering. J Neurosci Methods
                                                                                    2012;209:212–8.
higher than 40 Hz during ERP analysis, thereby preserving the visi-             Delorme A, Makeig S. EEGLAB: an open source toolbox for analysis of single-trial
ble high-frequency components in the ERPs such as the sharp peak                    EEG dynamics including independent component analysis. J Neurosci Methods
of the low latency (P1) component.                                                  2004;134:9–21.
                                                                                Delorme A, Mullen T, Kothe C, Akalin Acar Z, Bigdely-Shamlo N, Vankov A, et al.
    In summary, we encourage the careful design of appropriate ﬁl-
                                                                                    EEGLAB, SIFT, NFT, BCILAB, and ERICA: new tools for advanced EEG processing.
ters rather than avoiding ﬁltering completely. Short ﬁlters with soft               Comput Intell Neurosci 2011;2011:130714.
roll-off should be preferred. Attenuation must not be stronger than             Edgar JC, Stewart JL, Miller GA. Digital ﬁlters in ERP research. In: Handy TC, edi-
                                                                                    tor. Event-related potentials: a methods handbook. Cambridge, MA: MIT Press;
necessary. Separate high-pass and low-pass ﬁlters should replace
                                                                                    2005. p. 85–113.
band-pass ﬁlters if the roll-off cannot be adjusted separately. Band-           Gustafsson F. Determining the initial states in forward-backward ﬁltering. IEEE Trans
stop ﬁlters should be avoided where possible and replaced by                        Signal Process 1996;44:988–92.
time domain based measures in the case of line noise. Non-linear                Ifeachor EC, Jervis BW. Digital signal processing: a practical approach. Edinburgh,
                                                                                    UK: Pearson; 2002.
(causal) ﬁlters should be used when a transfer of information back              Kappenman ES, Luck SJ. The effects of electrode impedance on data quality and
in time, i.e., from later to earlier components, needs to be excluded.              statistical signiﬁcance in ERP recordings. Psychophysiology 2010;47:888–904.

---

46                                                  A. Widmann et al. / Journal of Neuroscience Methods 250 (2015) 34–46

Lopez-Calderon J, Luck SJ. ERPLAB: an open-source toolbox for the analysis of event-    Rousselet GA. Does ﬁltering preclude us from studying ERP time-courses? Front
   related potentials. Front Hum Neurosci 2014;8:213.                                      Psychol 2012;3:131.
Luck SJ. An introduction to the event-related potential technique. Cambridge, MA:       Smith SW. The scientist and engineer’s guide to digital signal processing. 2nd ed.
   MIT Press; 2005.                                                                        San Diego, CA: California Technical Publishing; 1999.
Maess B, Herrmann CS, Hahne A, Nakamura A, Friederici AD. Localizing the dis-           Urbach TP, Kutas M. Interpreting event-related brain potential (ERP) distributions:
   tributed language network responsible for the N400 measured by MEG during               implications of baseline potentials and variability with application to amplitude
   auditory sentence processing. Brain Res 2006;1096:163–72.                               normalization by vector scaling. Biol Psychol 2006;72:333–43.
McClellan JH, Parks TW, Rabiner LR. A computer program for designing optimum FIR        VanRullen R. Four common conceptual fallacies in mapping the time course of recog-
   linear phase digital ﬁlters. IEEE Trans Audio Electroacoust 1973;AU-21:509–26.          nition. Front Psychol 2011;2:365.
Mitra PP, Bokil H. Observed brain dynamics. Oxford University Press: Oxford; 2007.      Widmann A. Firﬁlt EEGLAB plugin. Leipzig, Germany: University of Leipzig; 2006.
Mullen T. CleanLine EEGLAB plugin. San Diego, CA: Neuroimaging Informatics Tools        Widmann A, Schröger E. Filter effects and ﬁlter artifacts in the analysis of electro-
   and Resources Clearinghouse (NITRC); 2012.                                              physiological data. Front Psychol 2012;3:233.
Oostenveld R, Fries P, Maris E, Schoffelen JM. FieldTrip: open source software for      Widmann A, Schröger E, Tervaniemi M, Pakarinen S, Kujala T. Mapping symbols
   advanced analysis of MEG, EEG, and invasive electrophysiological data. Comput           to sounds: electrophysiological correlates of the impaired reading process in
   Intell Neurosci 2011;2011:156869.                                                       dyslexia. Front Psychol 2012;3:60.
Pozdin M, Delorme A, Makeig S. iirﬁlt EEGLAB plugin. San Diego, CA: Swartz Center       Zoefel B, Heil P. Detection of near-threshold sounds is independent of EEG phase in
   for Computational Neuroscience (SCCN); 2004.                                            common frequency bands. Front Psychol 2013;4:262.

---