---
citation_key: "ChuangEtAl2024"
title: "ART: Artifact Removal Transformer for Reconstructing Noise-Free Multichannel EEG Signals"
authors: "Chun-Hsiang Chuang; Kong-Yi Chang; Chih-Sheng Huang; Anne-Mei Bessas"
year: 2024
doi: ""
arxiv_id: "2409.07326"
journal: "arXiv (eess.SP)"
source: "arXiv (2409.07326) [PDF via user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 4.7
cluster: "eeg_artifact_dl"
pdf_file: "full_pdf/Chuang2024.pdf"
---

# ART: Artifact Removal Transformer for Reconstructing Noise-Free Multichannel EEG Signals

**Authors**: Chun-Hsiang Chuang, Kong-Yi Chang, Chih-Sheng Huang, Anne-Mei Bessas
**Year**: 2024
**Journal/Venue**: arXiv (eess.SP)
**arXiv**: [2409.07326](https://arxiv.org/abs/2409.07326)

> **Screening**: Tier 1 · composite 4.7 · cluster `eeg_artifact_dl` · ART (Artifact Removal Transformer) — SOTA DL artifact removal, directly on the intervention axis.

---

## Full Text (extracted from PDF)

1
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

                  ART: Artifact Removal Transformer for
                  Reconstructing Noise-Free Multichannel
                     Electroencephalographic Signals
                         Chun-Hsiang Chuang*, Kong-Yi Chang, Chih-Sheng Huang, Anne-Mei Bessas

 Abstract—Artifact removal in electroencephalography (EEG) is                 science, and education studies. Additionally, EEG plays a key
a    longstanding      challenge     that    significantly impacts            role in the development of mobile brain and body imaging [2]
neuroscientific analysis and brain–computer interface (BCI)                   techniques, which investigate brain dynamics supporting
performance. Tackling this problem demands advanced                           natural cognition. The portability of EEG hardware enables
algorithms, extensive noisy-clean training data, and thorough
                                                                              research beyond traditional laboratories, facilitating the
evaluation strategies. This study presents the Artifact Removal
Transformer (ART), an innovative EEG denoising model
                                                                              exploration of brain dynamics in natural settings and
employing transformer architecture to adeptly capture the                     expanding research scope.
transient millisecond-scale dynamics characteristic of EEG                       However, EEG signals are highly susceptible to artifacts [3-
signals. Our approach offers a holistic, end-to-end denoising                 5] due to their weak amplitudes, typically in the microvolt
solution for diverse artifact types in multichannel EEG data. We              range. This vulnerability makes them prone to external
enhanced the generation of noisy-clean EEG data pairs using an                interferences and significantly affects the signal-to-noise ratio
independent component analysis, thus fortifying the training                  (SNR), challenging data integrity and reliability. Although
scenarios critical for effective supervised learning. We performed            appropriate shielding and filtering can mitigate such
comprehensive validations using a wide range of open datasets
                                                                              interferences, contamination by physiological artifacts remains
from various BCI applications, employing metrics like mean
squared error and signal-to-noise ratio, as well as sophisticated
                                                                              a common challenge, especially in naturalistic settings where
techniques such as source localization and EEG component                      real-world behaviors are monitored. Artifacts from eye
classification. Our evaluations confirm that ART surpasses other              movements or blinks, which manifest as sharp spikes or slow-
deep-learning-based artifact removal methods, setting a new                   wave patterns [6], frequently overshadow the EEG signals.
benchmark in EEG signal processing. This advancement not only                 Similarly, muscle contractions during physical or stressful
boosts the accuracy and reliability of artifact removal but also              activities often introduce high-frequency components [7] that
promises to catalyze further innovations in the field, facilitating           overlap with EEG signals. Improperly positioned electrodes
the study of brain dynamics in naturalistic environments.                     can also lead to problems. For instance, electrodes placed over
                                                                              superficial veins or arteries may inadvertently record
Index Terms— EEG, Transformer, Artifact Removal, Deep
Learning, Brain-Computer Interface
                                                                              heartbeat-related electrical activities, evident as QRS
                                                                              complexes [8] in EEG recordings. Additional problems
                         I. INTRODUCTION                                      include poor electrode contact, lead movement, and inherent

E
                                                                              noise within EEG systems, all of which contribute to channel
        LECTROENCEPHALOGRAPHY (EEG) is a non-                                 noise [9]. Given the prevalence of various artifacts and their
        invasive neurophysiological method that records                       combinations that overwhelm true neural signals, it is essential
        electrical activity in the brain through sensors on the               to develop advanced countermeasures to simultaneously
scalp. Known for its millisecond-scale temporal resolution and                remove these undesirable artifacts and effectively reconstruct
ability to capture transient brain dynamics, EEG is widely                    clean data.
used in neuroscience, cognitive neuroscience, clinical and                       In the rapidly evolving fields of EEG analysis and EEG-
medical fields, brain–computer interfaces (BCI) [1], sports                   based BCI technology, the integration of deep-learning
                                                                              algorithms has catalyzed transformative changes [10]. The
   This work was supported by the National Science and Technology             surge in advanced data analysis capabilities, coupled with
Council, Taiwan (NSTC 113-2636-E-007-005 & 113-2221-E-007-121-MY3).
   C.-H. Chuang and K.-Y. Chang are affiliated with the Research Center for   advancements in computational resources, has facilitated
Education and Mind Sciences and the Institute of Information Systems and      significant progress in various applications. These include the
Applications at National Tsing Hua University, Hsinchu, Taiwan.               classification of EEG signals [11, 12], enhancement of
Correspondence can be directed to C.-H. Chuang at ch.chuang@ieee.org.
   C.-S. Huang is associated with the Product Development Division at
                                                                              processing tools [13, 14], and data generation [15, 16]. One of
ELAN Microelectronics Corporation, Hsinchu, Taiwan; the College of            the core strengths of deep learning in EEG applications is its
Artificial Intelligence, National Yang Ming Chiao Tung University, Hsinchu,   ability to effectively extract deep feature representations from
Taiwan; and the College of Electrical Engineering and Computer Science,
National Taipei University of Technology, Taipei, Taiwan.
                                                                              complex time-series structures [17, 18]. In EEG signal
   A.-M. Bessasa is with the Research Center for Education and Mind           processing, the domain of artifact removal, inspired by
Sciences, National Tsing Hua University, Hsinchu, Taiwan.                     developments in computer vision, continues to be dominated

---

                                                                                                                                 2
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

by convolutional neural network (CNN) architectures [19, 20].      particularly in artifact removal. Many researchers have
Numerous studies have used CNNs to map noise-                      explored the integration of attention mechanisms and
contaminated EEG signals to clean signals in an end-to-end         transformer architectures for EEG data. Pu et al. [33] proposed
processing manner. While EEG data structurally differ from         EEGDet, a model that combines a 1-D denoising network with
typical pixel-based images, various efforts have been made to      a 2-D transformer to enhance feature integration by leveraging
adapt these signals for CNN processing. For example, Sun et        local and non-local information through self-attention blocks
al. [21] implemented a one-dimensional residual CNN (1D-           to capture self-similarities and feed-forward blocks for broader
ResCNN) with three multi-scale residual blocks to capture the      data assimilation. Yin et al. [34] introduced GCTNet, a GAN-
nonlinear characteristics of EEG signals, though this method       based architecture, whose generator uses parallel CNN and
faced overfitting issues, especially in removing                   transformer blocks to effectively capture both local and global
electromyogram (EMG) artifacts. In response, Zhang et al.          temporal dependencies, while discriminator reduces
[22] introduced a novel CNN architecture featuring multiple        discrepancies between clean and denoised EEG signals for
convolutional layers paired with a single fully connected layer    more precise artifact removal.
aimed specifically at improving EMG artifact removal.                 Despite recent advances, most existing methods treat EEG
   Recent studies have also explored the potential of              channels individually, potentially overlooking the intricate
generative adversarial networks (GANs) [23] to further             interconnections among them. This approach might not fully
enhance EEG signal processing. This approach has been              capture the unique spatial characteristics of each channel,
applied to various tasks, including augmenting data for BCIs,      which are crucial for understanding the comprehensive spatial
increasing EEG resolution through super-sampling, and              dynamics of EEG data. Given the extensive foundational
repairing damaged EEG data segments [24]. Luo et al. [25]          studies of brain networks [35] and the proven enhancement of
redesigned the loss function using the Wasserstein distance,       BCI performance through spatial-temporal features [36, 37],
enabling the GAN to effectively reconstruct EEG data across        leveraging a multichannel approach holds significant promise
varying sampling rates and sensitivities. This adjustment led to   for improving artifact removal techniques. By incorporating
a boost in the accuracy of classification tasks following signal   the intricate relationships among EEG channels, this approach
reconstruction. Additionally, Sawangjai et al. [26] introduced     can exploit the comprehensive spatial dynamics inherent to
EEGANet, a GAN-based model designed to restore                     multichannel EEG data, potentially optimizing the accuracy
multichannel EEG signals contaminated by ocular artifacts.         and efficacy of the artifact removal process. This concept was
This approach achieves SNR results comparable to those of          demonstrated in prior work by Chuang et al. [38], who
eye-blink detection algorithms, which typically rely on            developed IC-U-Net, based on the U-Net architecture [39], to
additional electrooculography (EOG) reference channels for         map the relationships between noisy input mixtures and their
enhanced accuracy.                                                 corresponding clean targets. This method effectively used
   To further enhance the ability of artifact removal techniques   multichannel EEG time-series to compute losses, showcasing
to capture the temporal dependencies in EEG signals,               the benefits of leveraging spatial dynamics across multiple
techniques originally developed for natural language               channels for artifact removal.
processing, such as recurrent neural networks (RNNs) and              To better harness spatial information from EEG time-series,
long short-term memory (LSTM) networks [27, 28], have              prior studies [40, 41] have explored the incorporation of
been adopted. These approaches allow for a detailed analysis       attention mechanisms to model inter-channel dynamics.
of dynamic wave patterns in EEG by using sequential                Integrating this approach into artifact removal models could
processing methods similar to those used in language               be a key strategy for enhancing the ability to discern relevant
modeling. This capability is essential, considering the rapid      patterns across multiple channels. Therefore, this study first
fluctuations in EEG data, which can vary on a millisecond-         introduces a self-attention mechanism into the original IC-U-
scale and involve thousands of samples per second. Zhang et        Net architecture to enhance signal reconstruction. Second, it
al. [29] demonstrated the feasibility of using RNNs for end-to-    presents ART, a novel multichannel EEG denoising technique
end EEG denoising. McIntosh et al. [30] applied RNNs to            inspired by advanced neural architectures such as Google’s
reduce ballistocardiogram (BCG) artifacts in EEG data              Vision Transformer (ViT) [42] and OpenAI’s Whisper [43].
collected during simultaneous functional magnetic resonance        ART leverages the transformer framework, known for its
imaging (fMRI) sessions. Extending these applications, Gao et      ability to model dependencies within data, aiming to improve
al. [31] introduced DuoCL, a hybrid model combining CNNs           EEG signal denoising. Additionally, ART adopts a non-
with LSTM networks to better capture the morphological             autoregressive decoding strategy to increase processing speed
features of EEG time-series, illustrating the advanced             and facilitate potential real-time EEG-based BCI applications.
integration of deep-learning techniques for enhanced EEG              In addressing the challenges of EEG artifact removal, it is
signal processing. These studies highlight the versatility of      crucial for models to effectively map from artifact-
RNNs in handling complex noise types in EEG recordings             contaminated data to clean data. However, perfectly clean
under diverse experimental conditions.                             EEG data are not publicly available. To overcome this, our
   The burgeoning success of transformer [32] architectures        study, building on previous work [38], has generated a
has been extended to EEG signal processing and BCIs,               significant dataset of synthetic noisy–clean EEG pairs using

---

                                                                                                                                                            3
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

independent component analysis (ICA) [44-46] to mix brain                               models, extensive testing is conducted across a broad
and non-brain components. This strategy enables the training                            spectrum of open datasets from diverse experiments
of sophisticated denoising models and enhances the accuracy                             and BCI applications, such as motor imagery, steady-
of EEG signal reconstruction. We expect this strategy to also                           state visually evoked potentials, and simulated
be suitable for ART.                                                                    driving tasks. The evaluation involves traditional
The contributions of this study can be summarized as follows:                           metrics such as mean squared error (MSE) and SNR,
    • Novel EEG Denoising Models: This study introduces                                 as well as innovative approaches like source
         two innovative models. First, we enhance the IC-U-                             localization and EEG component classification to
         Net by incorporating self-attention mechanisms into                            ascertain the brain signal integrity in reconstructed
         its U-Net architecture, significantly improving its                            data. Additionally, the performance of BCI systems
         ability to capture interactions among EEG channels                             using these reconstructed signals is assessed,
         during signal reconstruction. Second, the ART model                            comparing different deep-learning-based artifact
         uses the transformer architecture, effectively                                 removal techniques.
         managing multichannel EEG data. This model excels                        In comprehensive evaluations, ART consistently
         at capturing the millisecond-scale transient dynamics                 outperforms other deep-learning-based artifact removal
         of EEG, providing a comprehensive, end-to-end                         techniques selected for comparison.
         solution for denoising various types of artifacts in a
         single step, with deep-learning layers specifically                                                 II. METHODS
         adapted to EEG characteristics.                                          This study presents a novel deep-learning architecture for
    • Data Preparation: This study refines the approach to                     EEG signal reconstruction designed to significantly suppress
         generating noisy–clean EEG data pairs using ICA.                      artifacts and enhance the SNR, thereby boosting BCI
         By backprojecting selected independent components                     performance and improving data interpretation. In addition to
         from source to sensor levels, we construct unique                     using a blind source separation (BSS)-based method for
         noisy and clean EEG pairs. This process involves the                  generating noisy–clean training data (Figure 1A), we have
         spatial mixing matrix from ICA to blend brain and                     developed two series of models based on the deep denoising
         non-brain components, creating realistic training                     autoencoder (DDAE) framework, which clean noisy EEG
         scenarios. Each mixing matrix, tailored to its                        signals in an end-to-end manner, leveraging advanced encoder
         respective components, facilitates robust generation                  and decoder architectures. The first model series introduced is
         of training data, essential for training the ART model                the IC-U-Net series, as illustrated in Figure 1B. Extending the
         under supervised learning conditions. This approach                   previously proposed models, such as IC-U-Net [38] and IC-U-
         could also be applied to train other artifact removal                 Net++ [47], a new variant, IC-U-Net-Attn, integrates the self-
         techniques.                                                           attention mechanism into the U-Net framework, enhancing its
    • Comprehensive Validation: To validate the proposed                       feature extraction capabilities. The second model series,

 Fig. 1. Overview of signal reconstruction methods, IC-U-Net and ART series, designed to counteract artifacts. A. Training data preparation involves BSS
 and source mixing to create synthetic noisy inputs and pseudo-clean data, using ICA and ICLabel. B. IC-U-Net (blue boxes), and its variants: IC-U-Net++
 (blue and red boxes) and IC-U-Net-Attn (blue, red, and orange boxes). C. ART series, categorized into ARTclean, ARTnull, and ARTnoise, differentiated by
 their target sequences—pseudo-clean data, null matrix, and noisy input, respectively.

---

                                                                                                                                 4
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

named ART (Figure 1C), employs a transformer architecture.         containing four encoder blocks and three decoder blocks. Each
This method is highly regarded for its effectiveness in            encoder block {En𝑖,1 |𝑖 = 1,2,3,4} performs double
sequence-to-sequence feature extraction and is expected to         convolution to generate a set of feature maps followed by
excel at capturing the complex temporal structures inherent in     batch normalization and rectified linear unit (ReLU)
EEG signals.                                                       activation. Subsequently, 1D-maxpooling with a non-
    Given 𝑁 𝑐-channel datasets in the EEG databank, each raw       overlapping window and stride of 2 is applied, and the output
dataset has a dimensionality of ℝ𝑐×Tℓ , where Tℓ represents the    is downsampled by a factor of 2, resulting in
number of data points and ℓ ranges from 1 to 𝑁. Each dataset       {H𝑖,1 |𝑖 = 1,2,3,4}. The decoder blocks can be represented as
is processed using ICA [44, 45] and ICLabel [46] to                {De𝑖,𝑗 |(𝑖, 𝑗) = (1,4), (2,3), (3,2)} . These blocks first
decompose the samples into 𝑐ℓ brain sources and 𝑐 − 𝑐ℓ non-        upsample the encoded feature maps from the previous layer
brain sources, such as ocular and muscular artifacts.              and concatenate them with the encoder features of the same
Subsequently, the noisy training input is constructed by           level. These upsampled feature maps undergo convolution
mixing all 𝑐ℓ brain sources with a randomly selected number        with the corresponding decoder to produce dense feature
of non-brain sources, ranging from at least one to at most 𝑐 −     maps, followed by batch normalization. The outputs of the
𝑐ℓ . Pseudo-clean data are generated by combining all 𝑐ℓ brain     decoder blocks are feature maps denoted as H3,2 and H2,3 ,
sources. Both mixtures are achieved through back-projection,       with the final output being 𝐙𝑖 , and the reconstructed data
using their respective ICA weights. Next, these newly mixed        corresponding to the ℓth raw dataset.
data are epoched into 𝑛ℓ segments, each with a uniform length
of 𝑡. This process is applied to each dataset, resulting in the    IC-U-Net++
collection of noisy input and pseudo-clean data, denoted as           Expanding on IC-U-Net and building upon U-Net++[48],
                            ̃1, 𝐗̃2, … , 𝐗
                                         ̃ 𝑁 } , respectively.     the second model, IC-U-Net++, incorporates dense skip
{𝐗1 , 𝐗2 , … , 𝐗𝑁 } and {𝐗
                                                                   connections and introduces additional decoder blocks between
Each dataset maintains the dimensionality of ℝ𝑐×𝑡×𝑛ℓ .             existing layers (red boxes in Figure 1B) to enhance the
Additionally, the total number of segments across all datasets     model’s capability of resolving the EEG structure. This
is ∑𝑁    𝑛 = 𝑀.
     ℓ=1 ℓ                                                         addition helps optimize signal handling through multiple
   The proposed models, IC-U-Net or ART, are engineered to         layers of shortcuts that connect different parts of the network.
establish a mapping between noisy inputs and pseudo-clean          These shortcuts enhance the network’s ability to learn and
data, thereby generating the reconstructed data, denoted 𝐙.        retain details by allowing information to flow freely, thereby
These models are trained with loss functions designed to           facilitating a more detailed and refined reconstruction of data.
minimize the disparity between the reconstructed data and          Notably, this enhanced model generates three outputs through
corresponding pseudo-clean data.                                   De1,2 , De1,3 , and De1,4 , which are used to evaluate their
                                                                   discrepancies with the pseudo-clean data. The model is trained
A. Network Architecture of IC-U-Net Series                         using the average loss calculated across its three outputs.
IC-U-Net                                                           Finally, the output derived from De1,4 is selected as the
   The IC-U-Net series (Figure 1B) consists of three models        reconstructed data 𝐙.
that progressively increase in complexity by integrating
additional functionalities. These enhancements range from          IC-U-Net-Attn
adding multiple layers with shortcuts that connect different          While IC-U-Net and IC-U-Net++ are capable of end-to-end
parts of the network to incorporating an attention mechanism       multichannel signal reconstruction, they rely on one-
to dynamically emphasize the most critical features needed for     dimensional convolution that operates on individual channels.
signal reconstruction. This progression is visually represented    This approach focuses on intra-channel feature extraction and
by different colored boxes in Figure 1B.                           may neglect important inter-channel relationships, which are
   The first introduced model is the IC-U-Net [38], which          crucial for understanding complex signal dynamics. To
features encoder blocks (En𝑖,𝑗 ) and decoder blocks (De𝑖,𝑗 ).      address this limitation, this study expands on IC-U-Net++ by
These blocks are visually distinguished in Figure 1B: Encoder      developing the IC-U-Net-Attn model, which integrates
and decoder blocks are marked with blue boxes against light        positional encoding and a self-attention mechanism (Attn).
blue and orange backgrounds, respectively. The indices 𝑖 and 𝑗     This enhancement aims to capture and leverage inter-channel
represent the depth and width dimensions, respectively, within     relationships that are overlooked by the simpler one-
the network architecture. Given that the number of EEG             dimensional convolutions in previous models.
datapoints often follows a power of two, the outputs of En𝑖,𝑗         Specifically, before the first encoder block, En1,1 , the
and De𝑖,𝑗 in the model are represented as 𝐇𝑖,𝑗 ∈                   model processes noisy data 𝐗 by adding sine and cosine
      𝑖     𝑖
ℝ(𝜆×2 )×(𝑡/2 ) , where 𝜆 denotes the dimension of the initial      functions, PE(2𝑞, 𝑝) = sin(𝑝/100002𝑞/𝑐 ) and PE(2𝑞 +
feature map. In this study, the dimensionality of the input data   1, 𝑝) = cos(𝑝/100002𝑞/𝑐 ), respectively, where 𝑝 indexes the
is adjusted through an initial convolution: The channel
                                                                   position in the time-series, ranging from 0 to 𝑡 − 1 , and 𝑞
dimension ranges from 𝑐 to 𝜆, with 𝜆 set as 32.
                                                                   maps the dimension index, spanning from 0 to 𝑐/2 − 1. The
   We consider the example of a four-layer structure

---

                                                                                                                                 5
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

data are then resized from 𝑐 to 𝜆, represented as (𝐗 + PE)′ ,      expanding from 𝜏 to 𝜏 ′ , followed by activation through a
and further processed by the Attn module. This module              ReLU function. Subsequently, another linear projection
incorporates QKV-attention, which includes matrix                  compresses the features back to the original dimension 𝜏 ,
multiplication, scaling, and softmax operations on Q, K, and       completing the process. The output of the encoder then serves
V to capture the spatial dependencies among channels. This         as the key and value vectors for the MHA layer within the
process is expressed as softmax(QK
                                       T
                                     √ )V , where Q = K =          decoder.
                                      𝑐                               Compared with the encoder, each decoder block features an
V = (𝐗 + PE)′ . Similar PE and Attn processes are applied          additional MHA layer designed to process the output data.
prior to each subsequent encoder block, {En𝑖,1 |𝑖 = 2,3,4} ,       This layer generates the necessary query vector, which is then
with 𝑞 spanning from 0 to (𝜆 × 2𝑖 )/2 − 1. This upper limit        fused with the encoder’s output through QKV operations and a
varies according to the dimension of each processed feature        feed-forward layer. After sequential processing by 𝐿 identical
map.                                                               blocks, the output from the decoder is forwarded to the final
   Incorporating positional encoding and self-attention            layer, the reconstructor, preparing it for the ultimate phase of
mechanisms into the artifact removal model enhances the            signal reconstruction.
learning of complex interdependencies within and across EEG           Throughout the process, the temporal dimensionality, 𝑡 ,
signal channels, leveraging their inherent characteristics.        remains unchanged.
B. Network Architecture of IC-U-Net Series
                                                                   Decoding and signal reconstruction
   Figure 1C illustrates the overview of the ART model
                                                                      This study implements a non-autoregressive decoding
structure. This transformer-based model includes blocks for
                                                                   approach to reconstruct signals, focusing on capturing the
expanding convolution, positional encoding, encoding, target
                                                                   complete fluctuating structure of EEG time-series. This
sequence selection, decoding, and reconstruction.
                                                                   technique ensures a more accurate depiction of underlying
                                                                   brain activity by effectively managing signal variations.
Expanding convolution and transformer
                                                                   Additionally, the research explores three different target
   Each EEG input, featuring 𝑐 channels and 𝑡 data points,
                                                                   sequence configurations in the ART model to evaluate their
undergoes the ExpandConv operation to enhance the
                                                                   impact on performance, providing insights into the most
embedding dimension from 𝑐 to 𝜏. This is accomplished using        effective methods for artifact-free EEG reconstruction.
convolution operations with a kernel size of 1 × 1 , which            The three target sequences for the encoder include pseudo-
expands the dimensionality of the spatial structure and                         ̃ ), zero matrix (𝐎), and noisy input (𝐗). These
                                                                   clean data (𝐗
augments the feature representation of the EEG data. In this
                                                                   choices represent different scenarios in terms of data
study, 𝜏 is set as 128. The expanded EEG data are then
                                                                   information. Pseudo-clean data correspond to the encoder
processed using positional encoding to integrate positional
                                                                   being trained with data leakage, zero matrix reflects training
information. This operation allows the model to understand
                                                                   with no prior information, and noisy input simulates a
the relative positions of the EEG time-series, facilitating
                                                                   practical scenario for artifact removal where the input and
learning of patterns and trends that may be dependent on the
                                                                   target sequences are the same non-processed time-series.
temporal or spatial context. The operation uses parameter 𝜏        These variations provide valuable insights into the model
instead of 𝑐, altering the dimension index 𝑞 to range from 0 to    performance under different conditions and applications.
𝜏
2 − 1. The expanded EEG data, now integrated with sine and            In the ART model, two significant modifications are
cosine functions, is subsequently fed into the Encoder and         implemented in the encoder and the output block. First, the
Decoder blocks for further processing.                             masking mechanism used in the original transformer’s decoder
   The encoder consists of 𝐿 identical blocks, each equipped       is disabled, liberating the model from accessing future
with a multi-head attention (MHA) layer designed to process        information. This shift from autoregressive to non-
EEG data in parallel. Each MHA layer uses ℎ heads, each            autoregressive methodology enables the model to capture
focusing on distinct EEG signal segments sized ℎ𝜏 × 𝑡. This        temporal dependencies across the entire EEG data segment
allows for a comprehensive analysis of EEG segments from           and generate the complete time sequence in a single step,
multiple perspectives. Each head generates query, key, and         rather than sequentially producing each temporal point.
value vectors through linear projections, calculates scaled dot-      In the final block, a critical component termed the
product attention, and then concatenates the outputs from all      reconstructor is introduced. This component involves a series
heads to restore the original dimension 𝜏 × 𝑡. This process        of operations including linear projection, LogSoftmax
concludes with another linear projection to complete the MHA       activation, and z-score normalization. The linear projection
operation. The number of heads is set as ℎ = 8 in this work.       layer reduces the signal dimension from 𝜏 back to the original
   Residual addition surrounds the sublayers within each stack     number of channels, 𝑐. Following this dimension reduction,
of the encoder, followed by layer normalization, denoted as        LogSoftmax activation is applied to enhance numerical
Add&Norm in Figure 1C, to maintain signal integrity and            stability by moderating extreme values and suppressing burst
processing stability. The feed-forward layer completes the         and erratic patterns. Finally, z-score normalization is applied
encoding process. Input features undergo a linear projection,      to scale the data, ensuring that they oscillate around zero,

---

                                                                                                                                                                 6
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

                                                                            TABLE 1
                                                                      DATA USED IN THIS WORK
                                                                                                                               Performance Metric
                                                                                             Sample
                                                      # of EEG                      # of            Data Length                 ICLabel
        Dataset                   Experiment                        Device                    Rate                                            Source
                                                      Sessions                    Channels              (s)          MSE   SNR (# of non-                  BCI
                                                                                              (Hz)                                          localization
                                                                                                                                 brain)
                                                                   NuAmp,
                               Eyes-Closed/Eyes-
 Chuang et al. [38]                                     546      Compumedics         30       1000    289.3±32.9     ✓     ✗       ✓            ✗          ✗
                               Open Resting-State
                                                                  Neuroscan
                             EEGdenoiseNet (Semi- 4514
 Zhang et al. [29]                                                     −             1        256      2.0/epoch     ✓     ✗       ✗            ✗          ✗
                                synthetic data)  segments
                                                                  SynAmps2,
 Cao et al. [51]               Simulated Driving        76       Compumedics         32       500    4737.3±1266.9   ✗     ✓       ✓            ✗          ✗
                                                                  Neuroscan
                                 Motor Imagery
 Schalk et al. [49]                                     109            −             64       160     996.7±31.2     ✗     ✗       ✓            ✓          ✓
                                  (BCI2000)
                                                                  SynAmps2,
 Liu et al. [50]             Visual Speller (SSVEP)     70       Compumedics         64       250    1211.4±132.2    ✗     ✓       ✓            ✓          ✗
                                                                   Neuroscan
                                                                 BrainAmp MR
                              Simultaneous EEG-
 Gu et al. [54]                                         33        series, Brain      32       5000 6639.6±1828.2     ✗     ✗       ✓            ✗          ✗
                                    fMRI
                                                                    Products
                                                                    Neurofax
 Miltiadous       et   al. Eyes-Closed Resting-

## 88         EEG-2100,         19       500     802.1±141.1    ✗     ✗       ✓            ✗          ✗

 [60]                             State
                                                                 Nihon Kohden
 Chavarriaga           and                                        ActiveTwo,
                                Error Processing         6                           64       512     1824.3±29.1    ✗     ✗       ✓            ✗          ✗
 Millan [55]                                                        Biosemi
                                                                  ActiveTwo,
 Broderick et al. [56]          Speech-in-Noise         21                          128       512     675.0±75.4     ✗     ✗       ✓            ✗          ✗
                                                                    Biosemi
                                                                 BrainAmp MR
                                Motor Imagery
 Blankertz et al. [66]                                   7         plus, Brain       59       1000    1905.4 ±1.0    ✗     ✗       ✓            ✗          ✗
                             (BCI Competition IV)
                                                                    Products
 Delorme et al. [59]               Go/No-Go             28              −            31       1000   2597.0±734.1    ✗     ✗       ✓            ✗          ✗
                                                                  ActiveTwo,
 Li et al. [52]                     Oddball             13                           79       256     875.1±110.8    ✗     ✗       ✓            ✗          ✗
                                                                    Biosemi

mirroring the natural fluctuations in voltage observed in EEG                             The number of epochs was 60, and the initial learning rate was
signals.                                                                                  0.01. The batch size was set as 128 for the IC-U-Net models
                                                                                          and 32 for the ART models. The IC-U-Net used the stochastic
C. Model Training and Training Datasets
                                                                                          gradient descent optimizer, whereas ART employed the Adam
   The aforementioned models were trained on the same                                     optimizer. The MSE between the clean and reconstructed data,
dataset as in [38] (Table 1), consisting of 𝑁 = 546 EEG                                   i.e., loss, was calculated for training. The entire reconstruction
sessions. Each session pertains to recordings from 30 channels                            process was conducted on the Pytorch 2.2.1 platform using an
at a sampling rate of 1,000 Hz, spanning approximately 5 min.                             Nvidia GeForce RTX 3090 Ti GPU.
The noisy–clean EEG pairs were prepared using ICA [44, 45]
and ICLabel [46] (Figure 1A). In preparing clean training data,                           D. Model Testing and Performance Comparison
only those components identified as brain with a confidence                                  The performance of IC-U-Net and ART frameworks in
level exceeding 80% were deemed clean. These components                                   artifact removal was evaluated against several cutting-edge
were then backprojected to the channel domain, resulting in a                             deep-learning models, including 1D-ResCNN [31], DuoCL
mixture of brain components (mixB, ̃        𝐗 ) with the same                             [31], and GCTNet [34]. These three models were trained using
channel size as the original data, without interference from                              ~90% (i.e., 4,062 EEG samples) of EEGdenoiseNet [29]. The
any non-brain components. Conversely, the noisy training data                             comparison involved a variety of datasets and performance
were generated by backprojecting the previously identified                                metrics, as elaborated in the subsequent sections. The
brain components along with one of five predetermined non-                                remaining 10% of the EEGdenoiseNet data (452 samples) was
brain components, forming a mixture of brain and non-brain                                used as the test dataset.
components (mixBnB, 𝐗 ). The categories of non-brain
components included eye, muscle, heart, channel noise, and                                Datasets
other. These mixed time-series were segmented into non-                                      This study expanded its evaluation of artifact removal
overlapping 4-s subsegments and subjected to z-score                                      models by incorporating 11 publicly available EEG datasets
normalization, resulting in a total of 132,675 noisy–clean EEG                            from various classic experiments, as outlined in Table 1.
subsegment pairs. This dataset was subsequently divided into                              These datasets included recordings from motor imagery [49],
training, validation, and test sets, with allocations of 80%,                             steady-state visual evoked potentials (SSVEPs) [50], Go/No-
10%, and 10%, respectively.                                                               Go tasks [51], oddball sequences [52], and simulated driving
   The hyperparameters for model training were set as follows.                            and semi-synthetic data [29], collected using diverse EEG

---

                                                                                                                                7
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

devices like Brain Products, Biosemi, and Compumedics             presence of well-known EEG responses, namely, the event-
Neuroscan. These datasets, known for containing common            related desynchronization of the 𝜇 rhythm (8–12 Hz) in the
EEG artifacts such as eye movements and muscle activity,          contralateral motor cortex and stimulus-synchronized activity
were sourced from different EEG devices to ensure the broad       in the occipital cortex, in the processed signals.
applicability of the findings. This diversity in data sources        The fifth validation assessed whether denoising models
enabled an assessment of the models’ generalizability.            could enhance BCI performance using the motor imagery
Electrode mapping was applied to select electrodes positioned     dataset [49]. The common spatial patterns (CSP) technique
similarly to those specified in the training data configuration   was used with a support vector machine (SVM) [62] to build a
[38]. The number of EEG channels to be analyzed was               left/right-hand motor imagery classification system. This
reduced to 30 or fewer.                                           system used a 4:1 training-to-testing ratio through the holdout
                                                                  method, repeated 10 times to determine the average
Performance metrics                                               performance. The classification accuracy of signals processed
   This study used a range of performance metrics (Table 1) to    by various artifact removal techniques was then compared.
evaluate various aspects of model performance. The first
metric, MSE, measured discrepancies between reconstructed                                   II. RESULTS
signals and pseudo-clean data from the training data,
                                                                  A. Evaluation of Proposed Artifact Removal Models
specifically the resting-state EEG [38]. This metric was
pivotal for verifying the models’ training convergence and        Ablation study on loss convergence
assessing their effectiveness in artifact suppression across         The first evaluation was to investigate the loss convergence
various spatial channels, with the lowest possible MSE            over 60 training epochs in the training, validation, and test
indicating optimal model performance.                             phases. The loss metric was the MSE between the
   The second performance metric was the SNR, which               reconstructed signal and pseudo-clean data. As shown in
assesses the quality of a signal relative to the level of         Figure 2A, as the number of epochs increases, a universal
background noise. SNR was used in two experiments. The            decrease in MSE is observed across all phases, indicating
first was a simulated driving task [51], where SNR measured       successful convergence of model training across all proposed
the power ratio between the P300 component signal (“S”) and       methods.
baseline noise (“N”). In the second experiment, involving            During training, the ART series consistently achieves lower
SSVEPs [50] with 40 flicker frequencies, “S” was defined as       MSE than the IC-U-Net series, indicating more efficient
the average power of the first three harmonics [53] of the        learning. However, the ART models show divergent
flicker frequency, while “N” represented the average power of     convergence patterns. ARTclean exhibits a rapid decrease in
the remaining frequencies. The SNR values were converted to       MSE to 0.024 early in training, while ARTnull starts with a
decibels (dB) to determine whether the stimulus-evoked            high MSE of 1.891 that reduces significantly, by nearly 50
waveform was altered or improved post artifact removal.           times, after a few training epochs, matching the performance
   The third performance metric [38] evaluated the efficacy of    of the other ART models. ARTnoise exhibits a steady and
artifact removal techniques by analyzing the number of non-       intermediate decline in MSE compared with ARTclean and
brain components in the reconstructed signals. This was           ARTnull. Conversely, the IC-U-Net series maintains MSE
achieved through blind source separation techniques, such as      values approximately 3–9 times higher than those of the ART
ICA combined with ICLabel [46]. ICA segregated the                models, with IC-U-Net-Attn achieving the best MSE of 0.133
reconstructed signals into distinct components, which ICLabel     within its series. This number is approximately half that of the
then classified into brain and non-brain categories. The change   MSE observed in the original IC-U-Net.
in the number of non-brain components provided a measure of          Similar loss convergence patterns are observed during the
the models’ effectiveness in artifact suppression. This           validation and testing phases. Generally, the IC-U-Net series
evaluation was performed across all EEG datasets [38, 49-52,      exhibits somewhat erratic and slightly higher MSE values
54-60] enumerated in Table 1, ensuring a thorough assessment      compared with the training phase, but they remain within a
of the artifact removal capabilities.                             comparable range. ARTclean’s loss remains stable with an MSE
   An additional validation method in this study was the          of approximately 0.025. Interestingly, ARTnoise exhibits the
precise localization of EEG sources after artifact removal        best performance, with its MSE during the validation and test
processing. The fourth validation method used source              phases surpassing those from the training phase. Overall, the
localization techniques to verify alignment with established      proposed artifact removal techniques, particularly ART,
neuroscience knowledge. This method leveraged the                 demonstrate efficacy in restoring pseudo-clean signals from
ROIconnect toolbox [61] to acquire voxel time-series,             noisy data. Detailed MSE values for each phase and model
employing linear constrained minimum variance beamforming         configuration can be found in the supplementary material
for precise source projection. Subsequently, region-wise          (Table S1).
powers were calculated by aggregating voxel powers within
specific brain regions. This study selected datasets from motor   MSEs across spatial locations
imagery [49] and SSVEP [50] experiments to examine the              Figure 2B provides the results of channel-based MSE
                                                                  analysis to explore whether the model’s learning is uniformly

---

                                                                                                                                                              8
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

  Fig. 2. Evaluation of models’ efficacy in restoring pseudo-clean EEG signals. A. Loss convergence during the training, validation, and test phases, using
  MSE to measure discrepancies between reconstructed and pseudo-clean signals. B. Analysis of MSE across EEG channels in the test phase, assessing each
  model’s ability to simultaneously capture spatial and temporal information in an end-to-end manner.

distributed across all channels, with values collected from the                 affected by muscle activities (Table 2).
60th training epoch of the test phase.                                             Figure 3A displays a 4-s EEG segment from the FP2
   Overall, IC-U-Net++, IC-U-Net-Attn, ARTnull, and ARTnoise                    channel, heavily contaminated by eye activity and its
effectively restore EEG signals from noisy inputs to pseudo-                    reconstructions by the IC-U-Net and ART series. The original
clean signals across all channels, revealing uniform                            noisy input and pseudo-clean data are shown in gray and black
performance regardless of spatial location. The averaged                        traces, respectively, with reconstructions highlighted in color.
MSEs are 0.10 for both IC-U-Net models, while they are                          All models demonstrate effective noise suppression,
significantly lower for the two ART series models                               efficiently removing low-frequency components (≤ 3 Hz)
(approximately 0.04). Notably, although the MSEs of the                         associated with eye artifacts as well as high-frequency
original IC-U-Net and ARTclean are low, both models exhibit                     components (≥ 20 Hz). The reconstructed signals closely
deteriorated performance at the CPz channel (MSE =                              resemble the pseudo-clean data, illustrating the models’ ability
0.216±0.628).                                                                   to recover EEG signals across different frequencies. The right
                                                                                panel of Figure 3A presents the MSEs between the
Noise suppression capability                                                    reconstructed signals and pseudo-clean signals, with the
   The analysis presented in Figure 2 demonstrates the                          reconstructions derived from EEG segments contaminated by
effectiveness of the proposed models in restoring clean EEG                     eye activities. The results indicate that ARTnoise (MSE =
signals from those contaminated by artifacts. Expanding on                      0.033±0.056) significantly outperforms IC-U-Net (MSE =
this, Figure 3 shows how the reconstructed EEG signals, once                    0.126±0.122), IC-U-Net++ (MSE = 0.113±0.118), IC-U-Net-
cleared of eye or muscle artifacts, closely resemble the                        Attn (MSE = 0.107±0.116), ARTclean (MSE = 0.067±0.037),
pseudo-clean signals. This EEG test dataset contains 3,337                      and ARTnull (MSE = 0.052±0.068) in handling eye artifacts (ps
segments contaminated by eye activities and 2,534 segments                      < 0.001).

                                                            TABLE 2
                                       MODEL PERFORMANCE IN RESTORING PSEUDO-CLEAN SIGNALS
                                                                                                           MSE

           Mixtures of       Training Validation       Test
                                                                 IC-U-Net       IC-U-Net ++     IC-U-Net-Attn       ARTclean       ARTnull       ARTnoise
           Components         (80%)    (10%)          (10%)
Pseudo
               Brain          39,605       3,592       3,693          −               −                −                −             −              −
Clean
               Eye            33,369       2,982       3,337    0.126±0.122     0.113±0.118       0.107±0.116     0.067±0.037    0.052±0.068 0.033±0.056
               Muscle         27,429       2,416       2,534    0.091±0.104     0.078±0.117       0.069±0.107     0.065±0.033    0.042±0.055 0.030±0.053
Noisy
         Brain +Heart          1,498        75          151     0.085±0.028     0.053±0.016       0.042±0.011     0.058±0.033    0.038±0.008 0.025±0.006
Input
               Channel
                              12,686       1,380       1,415    0.067±0.049     0.056±0.060       0.050±0.052     0.063±0.039    0.034±0.012 0.023±0.009
               Noise
               Other          36,234       3,515       3,636    0.212±0.216     0.200±0.220       0.204±0.229     0.069±0.037    0.088±0.138 0.061±0.134
                                                      Average 0.116±0.058       0.100±0.061       0.094±0.066     0.065±0.004    0.051±0.022 0.034±0.016

---

                                                                                                                                                            9
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

                                                                              Fig. 4. Cross-validation of five deep-learning-based artifact removal
                                                                              techniques. (A) MSEs for 1D-ResCNN, DuoCL, GCTNet, IC-U-Net, and
                                                                              ART are derived from the resting-state data. (B) MSEs for the same
                                                                              models on the EEGdenoiseNet dataset. All MSE values are derived from
                                                                              test data disjoint from training data. For clarity in subfigure B, MSEs for
                                                                              1D-ResCNN, DuoCL, and GCTNet are shown as single averaged values
                                                                              across channels.

                                                                                Figure 4A displays the average MSE results for five
                                                                             different artifact removal methods tested on the proposed
 Fig. 3. Efficacy of IC-U-Net and ART models in mitigating (A) eye and
 (B) muscle artifacts. The upper and lower left panels display two 4-s       models’ datasets containing 30 EEG channels. The results
 EEG segments of Fp2 and F4 channels affected by artifacts, alongside        indicate that the 1D-ResCNN, DuoCL, and GCTNet achieve
 reconstructions in both time and frequency domains, respectively. The       MSE ranges of approximately [0.182, 0.704], [0.344, 1.204],
 right panel shows a comparative analysis of MSEs, illustrating the model
 performance in reconstructing signals from noisy inputs. The MSEs from      and [0.319, 1.097], respectively. Conversely, the IC-U-Net

## 100 and 200 samples are visualized in a violin plot accompanied by a        and ART models demonstrate significantly lower MSE,

 box plot, where asterisks denote the average, and vertical lines mark the   achieving ranges of [0.077, 0.148] and [0.015, 0.071],
 median of MSEs.
                                                                             respectively.
                                                                                Figure 4B presents the average MSE results using a semi-
   Figure 3B illustrates the models’ effectiveness in mitigating
                                                                             simulated single EEG channel test dataset (~10%, i.e., 452
the impact of high-frequency noise components. The 4-s EEG
                                                                             EEG samples) from EEGdenoiseNet [29], used to train 1D-
segment (displayed in gray) contaminated by muscle artifacts
                                                                             ResCNN, DuoCL, and GCTNet. These methods, developed
is reconstructed, closely matching the pseudo-clean signal in
                                                                             for single-channel artifact removal, yield MSE values
both time and frequency domains. The accompanying MSE
                                                                             represented on a topographic map for clarity, despite using a
values demonstrate ARTnoise’s superior performance (MSE =
                                                                             dataset devoid of spatial information. Conversely, IC-U-Net
0.030±0.053) compared with IC-U-Net (MSE = 0.091±0.104),
                                                                             and ART, which are multichannel artifact removal techniques,
IC-U-Net++ (MSE = 0.078±0.117), IC-U-Net-Attn (MSE =
                                                                             map single-channel noisy EEG data to multichannel
0.069±0.107), ARTclean (MSE = 0.065±0.033), and ARTnull
                                                                             reconstructed signals. This approach results in varied MSE
(MSE = 0.042±0.055) (ps<0.001). Detailed MSE values for
                                                                             values across channels, even though the inputs are identical.
reconstructing pseudo-clean data from noisy inputs
                                                                             Compared with the performance depicted in Figure 4A, the
contaminated with muscle, heart, channel noise, and other
                                                                             results from Figure 4B show that 1D-ResCNN, DuoCL, and
artifacts are provided in Table 2. ARTnoise exhibits superior
                                                                             GCTNet       exhibit    enhanced      performance    on     the
performance compared with other models in artifact removal
                                                                             EEGdenoiseNet dataset, achieving reduced MSEs of 0.256,
(ps < 0.001).
                                                                             0.183, and 0.115, respectively. Conversely, the IC-U-Net’s
   Notably, in both cases, the IC-U-Net struggles with signal
                                                                             MSE values rise to [0.550, 0.750]. The ART model,
reconstruction within the frequency range of 25–35 Hz.
                                                                             demonstrates its robustness in signal restoration across
B. Comparison with Other Deep-Learning-based Methods                         different testing datasets, yielding the lowest MSEs ranging
Cross-validation                                                             from [0.020, 0.129], thus underscoring its superior efficacy in
   Figure 4 presents a comparative analysis of the MSEs for                  artifact removal.
five deep-learning-based techniques, including 1D-ResCNN
[21], DuoCL [31], GCTNet [34], IC-U-Net, and ARTnoise. This                  Motor imagery task
comparison evaluates the ability of various models to restore                   This study further examines how these artifact removal
clean signals from synthetic noisy input, leveraging datasets                techniques contribute to EEG-based BCI applications. The
used to train both the proposed models and competing                         first selected BCI paradigm is motor imagery, with the dataset
methods. To ensure a fair assessment, each model’s                           corresponding to the well-known BCI2000 [49]. This dataset
effectiveness in recovering pseudo-clean or pure signals is                  contains 109 EEG recording sessions, each with 64 channels
verified using the test sets from these datasets. Notably, both              and sampled at 160 Hz (Table 1). To match the number of
the training and testing datasets used for these EEG data                    channels and sampling rate required in the proposed model,
sources are completely disjoint.                                             the data are reduced to 30 channels that best match the channel

---

                                                                                                                                           10
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

                                                                             ResCNN, DuoCL, and GCTNet, fail to retain such spatial
                                                                             patterns. Applying the source localization technique
                                                                             ROIconnect [61] to ART-corrected data from 2,480 right-hand
                                                                             motor imagery samples reveals a decrease in 𝜇 band power
                                                                             within the contralateral hemisphere. Notably, this reduction is
                                                                             observed in the superior frontal, paracentral, and superior
                                                                             parietal regions, as illustrated in Figure 5B. This result
                                                                             indicates that the ART model effectively preserves the
                                                                             integrity of EEG data without introducing distortions.
                                                                                Next, this study investigates whether the performance of a
                                                                             motor imagery-based BCI system improves with data
 Fig. 5. Efficacy of different artifact removal techniques in terms of BCI
                                                                             processed for artifact removal, specifically in classifying left-
 performance for left-hand and right-hand motor imagery tasks. (A)           hand versus right-hand motor imagery. The BCI system
 Topographic maps illustrating 𝜇 band power distributions across 30          follows the approach outlined in [64], using CSP for feature
 channels of EEG signals corrected by artifact removal methods during
                                                                             extraction and dimensionality reduction, retaining four CSP
 left-hand motor imagery. (B) Cortical surface topographic maps of 𝜇 band
 power obtained from ART-corrected EEG data, where the left- and right       variance features, followed by linear discriminant analysis for
 panels are maps in superior and inferior views, respectively. (C)           classification. The average classification accuracy is computed
 Comparative classification accuracies of a two-class motor-imagery-based    from 10 holdout validation runs, each with an 80% training
 BCI using various artifact removal methods. These findings are derived
 from 2,480 and 2,438 EEG samples for left- and right-hand motor             and 20% test sample split. As shown in Figure 5C, the
 imagery tasks, respectively, across 109 recording sessions.                 accuracy for the BCI system without artifact removal
                                                                             processing is 0.55±0.05. With the incorporation of IC-U-Net
locations of the ART’s training data. The data are then                      and ART models, the BCI system’s performance significantly
upsampled to 256 Hz and processed using a 1–50 Hz band-                      increases to 0.69±0.04 (IC-U-Net) and 0.76±0.02 (ART), both
pass filter. The numbers of EEG samples are 2,480 and 2,438                  with p-values < 0.001. However, 1D-ResCNN (0.56±0.03),
for left- and right-hand motor imagery, respectively.                        DuoCL (0.54±0.02), and GCTNet (0.54±0.02) do not exhibit
   Figure 5A depicts the 𝜇 band (8–12 Hz) power distribution                 any significant improvement in BCI performance.
over a 30-channel EEG during right-hand motor imagery,
presented in topographic maps generated using a 256-point                    SSVEP task
fast Fourier transform for time–frequency transformation.                       The second selected popular BCI paradigm is the SSVEP
Without artifact removal, the EEG displays expected power                    task [50]. The dataset utilized (Table 1) contains stimulus
decreases in the 𝜇 band around the motor area over the                       frequencies ranging from 8.0 Hz to 15.8 Hz, encompassing 40
contralateral side (left hemisphere), aligning with findings                 frequencies in intervals of 0.2 Hz. During SSVEP
from prior studies [63]. The results processed with IC-U-Net                 experiments, participants usually maintain a stable position,
and ART demonstrate their effectiveness not only in                          which helps minimize the introduction of artifacts. This
correcting potential artifacts but also in retaining key brain               stability often leads to a satisfactory SNR, reducing the need
signatures indicative of neural activity during right-hand                   for extensive preprocessing, including artifact removal.
motor imagery. However, the three single-channel methods,                    Therefore, this analysis is aimed at investigating the
                                                                             effectiveness of each artifact removal technique in maintaining
                                                                             the original signal characteristics associated with SSVEP.
                                                                                Figure 6A illustrates the spectral power of SSVEP derived
                                                                             from the Oz channel, associated with visual processing, after
                                                                             being corrected by various artifact removal techniques. Figure
                                                                             6B shows the corresponding SNR values, comparing the
                                                                             results before and after applying various artifact removal
                                                                             techniques. In the absence of artifact removal, the EEG signals
                                                                             exhibit oscillatory activity with increased power at the
                                                                             frequency of the stimulus and its harmonics. The overall SNR
                                                                             for this condition is 2.587±0.623. Following artifact removal,
 Fig. 6. Efficacy of artifact removal techniques on SSVEP responses. (A)
                                                                             the data processed by ART and IC-U-Net techniques yield
 Spectral powers of SSVEP at the Oz channel, corrected using various         SNRs of 1.551±0.585 and 1.373±0.817, respectively.
 techniques. (B) SNR for SSVEP responses at Oz, averaged across 40           Although these techniques result in some loss of signal clarity,
 stimulus frequencies, with statistical analysis focusing on differences
 between ART and other methods. (C) Cortical surface topographic maps
                                                                             they still retain the critical information present in the SSVEP
 revealing EEG power distributions from SSVEP data processed by the          harmonics. Figure 6C illustrates that SSVEP patterns,
 ART method, presented in superior (left panel) and inferior (right panel)   triggered by visual stimuli, remain detectable at the source
 views. Note that these results are averaged across over 70 EEG recording    level even after processing with the ART method. This
 sessions.
                                                                             preservation of EEG activity, synchronized with the stimulus

---

                                                                                                                                                               11
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

 Fig. 7. Event-related analysis on EEG signals with artifact removal techniques. Each EEG trial is segmented to be time-locked to the onset of the departure
 event, capturing 500 ms before and 2,000 ms after the event. The upper panels illustrate ERP images sorted by reaction time to a lane-departure event,
 arranged from fast to slow responses, with the dashed line indicating the onset of the departure event and solid line marking the participant’s response. The
 lower panels present the average ERP patterns across trials. The dashed and solid lines indicate the onsets of departure event and participant’s responses,
 respectively. These results are derived from the Cz channel in a sustained-attention driving task.

frequency, manifests as power increases predominantly in the                      these events.
cuneus and superiorparietal lobule, highlighting the                                 The leftmost panel of Figure 7A illustrates a clear positive
effectiveness of the ART in maintaining crucial signal                            deflection approximately 437 ms after the lane-departure
characteristics. Conversely, 1D-ResCNN, DuoCL, and                                event, with an SNR of 17.220±0.268. This phenomenon is also
GCTNet show a marked inability to preserve SSVEP                                  observed in signals processed by IC-U-Net and ART, with
responses, with SNRs of 0.393±0.905, 0.622±1.767, and                             comparable SNRs of 17.182±0.267 and 17.209±0.267,
0.978±1.481, respectively.                                                        respectively. However, post-processed signals by 1D-
                                                                                  ResCNN, DuoCL, and GCTNet show declined SNRs of
Sustained-attention driving task                                                  13.677±0.461, 14.440±0.428, and 12.208±0.660, respectively.
   The third selected EEG dataset used to validate the
effectiveness of the artifact removal techniques corresponds to                   Non-brain component suppression
the sustained-attention driving task [50]. The dataset pertains                      The final evaluation involves assessing the capability of
to an event-related lane-departure paradigm in a simulated                        these artifact removal techniques to suppress various artifacts
vehicle mounted on a six-degree-of-freedom motion platform.                       using 10 EEG datasets [49, 50, 52, 54-56, 59, 60, 66], as listed
The goal of this validation is to conduct a classical event-                      in Table 1, excluding the first two datasets that were used to
related potential (ERP) analysis to determine if stereotypical                    train the models. This comprehensive analysis includes
brain activity related to attention and decision-making,                          decomposing and examining the brain and non-brain
specifically the P300 component [65], remains present in the                      components of processed EEG signals through ICA and
EEG signals after artifact removal. The EEG signals are                           ICLabel. Tables S2 and S3 provide detailed numbers and
segmented to be time-locked to critical events, allowing for                      likelihoods of decomposable brain components across various
the examination of changes in neural activity in response to                      datasets. The range of identifiable brain components extends

                                                                      TABLE 3
                                                          NUMBERS OF NON-BRAIN COMPONENTS
                                                                                        Artifact Removal Methods
                                         #                                                                                         IC-U-Net-
                Dataset                             w/o      1D-ResCNN       DuoCL        GCTNet        IC-U-Net    IC-U-Net++                      ART
                                      Channels†                                                                                      Attn
     Simulated Driving [51]              30       17.1±3.3     7.3±2.9       1.7±2.4       3.2±1.7       3.0±1.8       2.1±0.9      2.6±1.3        3.2±1.9
     Motor Imagery (BCI2000) [49]        30       18.3±4.8    20.5±1.6       0.2±0.2       9.1±1.9       3.8±1.9       3.1±1.2       3.8±1.3       2.9±2.2
     Visual Speller (SSVEP) [50]         30       12.7±2.3    17.2±2.2       0.2±0.5       7.5±1.9       1.7±0.8       2.6±1.2       3.1±1.1       1.8±0.9
     Simultaneous EEG-fMRI [54]          28       25.8±2.6    22.2±2.3       9.6±2.4      17.6±2.9      12.8±2.0      13.5±2.5       6.8±2.1       17.8±3.0
     Eyes-Closed Resting-State [60]      19       5.9±1.3      2.8±1.3       1.1±0.5       1.6±0.9       3.9±1.1       0.4±0.6       1.6±0.8       3.5±1.6
     Error Processing [55]               30       13.0±1.7     5.9±1.0       1.2±0.5       2.1±1.0       4.1±1.3       2.2±1.8       4.3±2.2       1.5±0.8
     Speech-in-Noise [56]                30       25.1±3.4     4.9±1.5       4.5±1.9       1.6±0.9       4.3±2.2       3.1±1.3       5.1±1.6       2.9±1.8
     Motor Imagery (BCI
                                         30       13.0±7.8     8.7±5.4       1.9±1.3       1.6±1.0       6.9±4.5       3.0±2.2       3.3±1.7       7.1±5.8
     Competition IV) [66]
     Go/No-Go [59]                       21       11.6±2.2     4.7±1.2       1.8±0.4       2.4±0.9       1.8±0.9       1.3±0.9       1.0±0.5       1.1±0.7
     Oddball [52]                        30       15.5±4.6     4.5±2.0       1.4±0.4       1.4±0.7       3.3±2.3       2.7±2.7       5.8±2.3       6.9±4.1
 †
 For datasets containing more than 30 channels, electrodes were mapped to match those specified in the training data’s configuration as closely as possible.

---

                                                                                                                                                            12
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

 Fig. 8. Non-brain component counts in EEG data processed by different artifact removal techniques. This spider plot displays axes representing 11 selected
 datasets, as listed in Table 1. Each axis has a maximum scale of 30 components, illustrating the efficacy of each technique in reducing non-brain components
 across the datasets.

from 2.2±1.4 in the simultaneous EEG-fMRI dataset [54] to                        ERP.
17.0±8.6 in the motor imagery dataset from BCI Competition
IV [66]. As anticipated, artifacts predominantly from eye and                    Computational efficiency comparison
muscle activities are prominent, with up to 3.7±1.5                                 Table 4 compares seven algorithms based on model
components in the simulated driving dataset [51] and 10.9±5.9                    complexity and computational efficiency under standardized
components in the motor imagery (BCI2000) dataset [49].                          conditions—processing 4-s EEG segments across 30 channels
Additionally, indeterminate noises or components with                            at a sampling rate of 256 Hz. All models complete processing
multiple sources, categorized as “Other” [46], are significant                   within one second, suitable for near real-time EEG analysis.
in datasets like simultaneous EEG-fMRI [54] and speech-in-                       IC-U-Net and IC-U-Net++ feature low parameter counts and
noise [56], with 21.1±2.7 and 22.2±3.7 components,                               very short inference times, underscoring the advantages of
respectively.                                                                    pure CNN architectures in speed and efficiency. ART, despite
   Table 3 summarizes the number of detectable non-brain                         slightly higher parameter numbers than IC-U-Net, also
components in EEG signals processed by various artifact                          maintains quick inference times, albeit slightly longer. In
removal techniques. Figure 8 complements this with spider                        contrast, 1D-ResCNN, DuoCL, and GCTNet exhibit longer
charts summarizing the number of detectable non-brain                            inference times due to their channel-by-channel signal
components before and after processing with each technique                       processing approach.
across multiple datasets. Smaller polygon areas in these charts
indicate better artifact suppression. Results demonstrate                                                     V. DISCUSSION
significant artifact reduction, with the polygon area shrinking                     The proposed EEG denoising model, ART, demonstrates
from 682.1 (without processing) to 341.5 (1D-ResCNN), 10.0                       exceptional performance, surpassing IC-U-Net [38, 47], 1D-
(DuoCL), 82.5 (GCTNet), 50.3 (IC-U-Net), 35.6 (IC-U-                             ResCNN[21], DuoCL [31], and GCTNet [34] across several
Net++), 33.0 (IC-U-Net-Attn), and 37.2 (ART), calculated                         metrics. ART achieves lower MSE, indicating its capability
using the shoelace formula [67]. DuoCL emerges as the most                       not only to generate but also to accurately recover signals. Its
effective, closely followed by IC-U-Net++, IC-U-Net-Attn,                        high SNR and preservation of ERP waveforms and accurate
and ART. Although DuoCL demonstrates high efficiency, it                         source localization further underscore its ability to remove
might distort essential brain signatures, as indicated in                        artifacts while retaining essential brain activities. Additionally,
assessments based on MSE, SSVEP, motor imagery, BCI, and                         when signals corrected by ART are used to train BCI, the
                      TABLE 4                                                    classification accuracy is significantly improved, showcasing
          MODEL COMPLEXITY AND INFERENCE TIME                                    its practical effectiveness in enhancing BCI performance. The

## Method

                                     Parameter         Inference                 following sections analyze the behaviors and limitations of the
                                     (million)          time (s)                 ART model to elucidate areas where the model excels and
       1D-ResCNN                       8.46               0.46
                                                                                 identify potential challenges or shortcomings that could be
       DuoCL                           36.81              0.93
       GCTNet                          29.38              0.69                   addressed in future iterations or applications.
       IC-U-Net                        2.67               0.02
                                                                                 A. Model Behaviors
       IC-U-Net++                      1.75               0.02
       IC-U-Net-Attn                   46.37              0.93                      Multi-head attention mechanisms have demonstrated
       ART                             2.51               0.19                   significant utility [68-70] in various fields beyond EEG

---

                                                                                                                                                          13
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

               Head 1       Head 2         Head 3         Head 4        Head 5         Head 6         Head 7         Head 8

     Layer 1
                                                                                                                                             0.012
                                                                                                                                 Attention
                                                                                                                                             0.006
     Layer 2
                                                                                                                                 score
                                                                                                                                             0.000

                                                                                                                                         Noisy input
                                                                                                                                         Pseudo Clean

 Fig. 9. Heatmaps of attention scores from multiple heads in the first two layers, analyzing a signal segment from the Fp2 channel, known for contamination
 by eye artifacts.

studies. In sentiment analysis, they help models focus on                       suggesting promising directions for future research in EEG
salient features within the text that can contribute to the                     artifact removal and other applications involving high levels
overall sentiment of a sentence or document [71]. Similarly, in                 of data variability.
time-series forecasting, multi-head attention enhances the
                                                                                B. Limitations and Suggestions
ability of models to focus on crucial temporal features to
effectively predict future values [72]. Applying these insights                    While the ART model demonstrates superiority in
into the ART model, an in-depth exploration of its multi-head                   reconstructing EEG signals and mitigating various artifacts,
attention mechanisms becomes crucial to clarify how the                         several limitations must be addressed in future work. First,
model processes and reconstructs artifact-free EEG signals,                     ART is among the few EEG denoising techniques capable of
potentially illuminating the internal dynamics of feature                       removing artifacts from multichannel EEG time-series in a
extraction. The attention maps from multiple heads in the                       single step. However, to achieve optimal results, the number
initial two layers are depicted in Figure 9. Each map                           of channels and their locations must closely mirror the initial
represents a square matrix of attention scores, derived from                    settings used in the ART model. We recommend employing a
the dot products of the encoder keys and decoder queries. The                   channel mapping strategy before applying ART. If channel
varied patterns across these maps suggest that different heads                  locations differ from those in the ART training dataset, as in
focus on distinct representational subspaces and specific                       setups with more than 30 channels or different EEG montages,
positions within the EEG data. Notably, larger attention scores                 channel mapping can help align channels with those in the
are often observed in segments heavily affected by artifacts,                   training dataset based on proximity. In cases with fewer than
such as in the second head of the first layer, indicating the                   30 channels, spherical spline interpolation can be applied to
model’s strategic choices in data retention and reconstruction.                 estimate missing data using neighboring electrode
   The choice of target sequence critically influences the                      information. Second, while ART effectively suppresses
performance of the ART in artifact removal. This study                          artifacts from eyes, heart, and muscles, as well as line and
examines three distinct target sequence configurations within                   channel noise, it does not guarantee the removal of all noise
the ART model to determine their influence on EEG artifact                      types, such as gradient artifacts from EEG-fMRI studies,
removal effectiveness. The third configuration of the ART                       which remain a challenge. In this study, decomposed
model, using noisy input as the target sequence, remarkably                     component analysis often classifies unaddressed signals as
outperforms the configurations with pseudo-clean and zero                       “Other,” indicating the presence of indeterminate noise. For
matrix inputs. This outcome is aligned with insights from                       such specialized artifacts, preprocessing with targeted tools
deep-learning research suggesting that incorporating moderate                   before applying ART is advisable. The effects of repeated
noise during training can enhance the robustness and                            application of artifact removal methods, including ART, on
generalizability of neural networks [73, 74]. Injecting noise                   EEG signals, have not been extensively studied. Investigating
into training data has been shown to improve feature                            the impact of multiple corrections on signal integrity is
extraction capabilities by forcing the model to learn to                        essential. Moreover, ART’s compatibility with other artifact
distinguish relevant patterns from irrelevant noise [75].                       removal techniques remains to be assessed. Further studies are
Additionally, noise injection may act as a form of                              needed to explore the efficacy and validity of integrating ART
regularization, helping prevent overfitting to overly simplistic                with existing methods.
or noise-free training data [76]. This approach mimics more
realistic conditions that a model might encounter in real-world                                             V. CONCLUSIONS
applications, thereby preparing it to perform more effectively                     This study demonstrates the efficacy of the ART model, a
in noisy environments. These findings underscore the potential                  novel EEG denoising technique that leverages transformer
of noise training to create neural networks that more                           architecture to adeptly handle multichannel EEG data.
accurately mirror neural responses to complex, noisy stimuli,                   Integrating self-attention into the previously proposed IC-U-

---

                                                                                                                                                              14
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

Net model, with the inclusion of positional encoding, marks a                      [17] B. Yang, K. Duan, and T. Zhang, "Removal of EOG artifacts from EEG
                                                                                        using a cascade of sparse autoencoder and recursive least squares
pivotal first step in using both temporal and spatial                                   adaptive filter," Neurocomputing, vol. 214, pp. 1053-1060, 2016.
information within the EEG time-series. This foundational                          [18] B. Yang, K. Duan, C. Fan, C. Hu, and J. Wang, "Automatic ocular
enhancement is instrumental for the subsequent development                              artifacts removal in EEG using deep learning," Biomedical Signal
                                                                                        Processing and Control, vol. 43, pp. 148-158, 2018.
and success of the ART model. ART’s performance is
                                                                                   [19] K. He, X. Zhang, S. Ren, and J. Sun, "Deep residual learning for image
superior to the competing deep-learning-based methods,                                  recognition," in Proceedings of the IEEE Conference on Computer
evidenced by its substantial reductions in MSE, improvements                            Vision and Pattern Recognition, 2016, pp. 770-778.
in SNR, and enhanced BCI application performance.                                  [20] Y. LeCun, B. Boser, J. S. Denker, D. Henderson, R. E. Howard, W.
                                                                                        Hubbard, and L. D. Jackel, "Backpropagation applied to handwritten zip
Moreover, ART’s ability to preserve essential brain activity                            code recognition," Neural Computation, vol. 1, no. 4, pp. 541-551, 1989.
during artifact removal and its adaptability to various EEG                        [21] W. Sun, Y. Su, X. Wu, and X. Wu, "A novel end-to-end 1D-ResCNN
configurations underscore its potential as a formidable tool in                         model to remove artifact from EEG signals," Neurocomputing, vol. 404,
                                                                                        pp. 108-121, 2020.
neuroscientific research. The insights gained from this study                      [22] H. Zhang, C. Wei, M. Zhao, Q. Liu, and H. Wu, "A novel convolutional
will guide further innovations in EEG processing, aiming for                            neural network model to remove muscle artifacts from EEG," in ICASSP
more accurate and reliable artifact removal methods.                                    2021-2021 IEEE International Conference on Acoustics, Speech and
                                                                                        Signal Processing (ICASSP), 2021: IEEE, pp. 1265-1269.
                                                                                   [23] I. Goodfellow, J. Pouget-Abadie, M. Mirza, B. Xu, D. Warde-Farley, S.
                               REFERENCES                                               Ozair et al., "Generative adversarial nets," Advances in Neural
[1] R. Abiri, S. Borhani, E. W. Sellers, Y. Jiang, and X. Zhao, "A                      Information Processing Systems, vol. 27, 2014.
     comprehensive review of EEG-based brain–computer interface                    [24] K. G. Hartmann, R. T. Schirrmeister, and T. Ball, "EEG-GAN:
     paradigms," Journal of Neural Engineering, vol. 16, no. 011001, 2019.              Generative adversarial networks for electroencephalograhic (EEG) brain
[2] E. Jungnickel and K. Gramann, "Mobile brain/body imaging (MoBI) of                  signals," arXiv:1806.01875, 2018.
     physical interaction with dynamically moving objects," Frontiers in           [25] T.-j. Luo, Y. Fan, L. Chen, G. Guo, and C. Zhou, "EEG signal
     Human Neuroscience, vol. 10, no. 306, pp. 1-15, 2016.                              reconstruction using a generative adversarial network with wasserstein
[3] X. Jiang, G. B. Bian, and Z. Tian, "Removal of artifacts from EEG                   distance and temporal-spatial-frequency loss," Frontiers in
     signals: A review," Sensors, vol. 19, no. 5, 2019.                                 Neuroinformatics, vol. 14, 2020.
[4] W. Mumtaz, S. Rasheed, and A. Irfan, "Review of challenges associated          [26] P. Sawangjai, M. Trakulruangroj, C. Boonnag, M. Piriyajitakonkij, R. K.
     with the EEG artifact removal methods," Biomedical Signal Processing               Tripathy, T. Sudhawiyangkul, and T. Wilaiprasitporn, "EEGANet:
     and Control, vol. 68, no. 102741, 2021.                                            Removal of ocular artifacts from the EEG signal using generative
[5] J. Minguillon, M. A. Lopez-Gordo, and F. Pelayo, "Trends in EEG-BCI                 adversarial networks," IEEE Journal of Biomedical and Health
     for daily-life: Requirements for artifact removal," Biomedical Signal              Informatics, vol. 26, no. 10, pp. 4913-4924, 2021.
     Processing and Control, vol. 31, pp. 407-418, 2017.                           [27] A. Sherstinsky, "Fundamentals of recurrent neural network (RNN) and
[6] S. Puthusserypady and T. Ratnarajah, "Robust adaptive techniques for                long short-term memory (LSTM) network," Physica D: Nonlinear
     minimization of EOG artefacts from EEG signals," Signal Processing,                Phenomena, vol. 404, 2020.
     vol. 86, no. 9, pp. 2351-2363, 2006.                                          [28] S. Hochreiter and J. Schmidhuber, "Long short-term memory," Neural
[7] S. D. Muthukumaraswamy, "High-frequency brain activity and muscle                   Computation, vol. 9, no. 8, pp. 1735-1780, 1997.
     artifacts in MEG/EEG: A review and recommendations," Frontiers in             [29] H. Zhang, M. Zhao, C. Wei, D. Mantini, Z. Li, and Q. Liu,
     Human Neuroscience, vol. 7, 2013.                                                  "EEGdenoiseNet: A benchmark dataset for deep learning solutions of
[8] C. Dai, J. Wang, J. Xie, W. Li, Y. Gong, and Y. Li, "Removal of ECG                 EEG denoising," Journal of Neural Engineering, vol. 18, no. 5, 2021.
     artifacts from EEG using an effective recursive least square notch filter,"   [30] J. R. McIntosh, J. Yao, L. Hong, J. Faller, and P. Sajda,
     IEEE Access, vol. 7, pp. 158872-158880, 2019.                                      "Ballistocardiogram artifact reduction in simultaneous EEG-fMRI using
[9] E. H. T. Shad, M. Molinas, and T. Ytterdal, "Impedance and noise of                 deep learning," IEEE Transactions on Biomedical Engineering, vol. 68,
     passive and active dry EEG electrodes: A review," IEEE Sensors                     no. 1, pp. 78-89, 2021.
     Journal, vol. 20, no. 24, pp. 14565-14577, 2020.                              [31] T. Gao, D. Chen, Y. Tang, Z. Ming, and X. Li, "EEG reconstruction with
[10] Y. Roy, H. Banville, I. Albuquerque, A. Gramfort, T. H. Falk, and J.               a dual-scale CNN-LSTM model for deep artifact removal," IEEE
     Faubert, "Deep learning-based electroencephalography analysis: A                   Journal of Biomedical and Health Informatics, vol. 27, no. 3, pp. 1283-
     systematic review," Journal of Neural Engineering, vol. 16, no. 051001,            1294, 2022.
     2019.                                                                         [32] A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez
[11] V. J. Lawhern, A. J. Solon, N. R. Waytowich, S. M. Gordon, C. P. Hung,             et al., "Attention is all you need," Advances in Neural Information
     and B. J. Lance, "EEGNet: A compact convolutional neural network for               Processing Systems, vol. 30, 2017.
     EEG-based brain–computer interfaces," Journal of Neural Engineering,          [33] X. Pu, P. Yi, K. Chen, Z. Ma, D. Zhao, and Y. Ren, "EEGDnet: Fusing
     vol. 15, no. 056013, 2018.                                                         non-local and local self-similarity for EEG signal denoising with
[12] H. Altaheri, G. Muhammad, M. Alsulaiman, S. U. Amin, G. A.                         transformer," Computers in Biology and Medicine, vol. 151, Part A, no.
     Altuwaijri, W. Abdul et al., "Deep learning techniques for classification          106248, 2022.
     of electroencephalogram (EEG) motor imagery (MI) signals: A review,"          [34] J. Yin, A. Liu, C. Li, R. Qian, and X. Chen, "A GAN guided parallel
     Neural Computing and Applications, vol. 35, no. 20, pp. 14681-14722,               CNN and transformer network for EEG denoising," IEEE Journal of

## 2023.                                                                              Biomedical and Health Informatics, vol. (Early Access), pp. 1-12, 2023.

[13] J. Li, Z. Struzik, L. Zhang, and A. Cichocki, "Feature learning from          [35] J. Cao, Y. Zhao, X. Shan, H.-l. Wei, Y. Guo, L. Chen et al., "Brain
     incomplete EEG with denoising autoencoder," Neurocomputing, vol.                   functional and effective connectivity based on electroencephalography
     165, pp. 23-31, 2015.                                                              recordings: A review," Human Brain Mapping, vol. 43, no. 2, pp. 860-
[14] S. Stober, A. Sternin, A. M. Owen, and J. A. Grahn, "Deep feature                  879, 2022.
     learning for EEG recordings," arXiv:1511.04306, 2015.                         [36] X. Liu, Y. Shen, J. Liu, J. Yang, P. Xiong, and F. Lin, "Parallel spatial–
[15] J. T. Schwabedal, J. C. Snyder, A. Cakmak, S. Nemati, and G. D.                    temporal self-attention CNN-based motor imagery classification for
     Clifford, "Addressing class imbalance in classification problems of noisy          BCI," Frontiers in Neuroscience, vol. 14, 2020.
     signals by using Fourier transform surrogates," arXiv:1806.08675, 2018.       [37] F. Lotte, L. Bougrain, A. Cichocki, M. Clerc, M. Congedo, A.
[16] F. Wang, S.-h. Zhong, J. Peng, J. Jiang, and Y. Liu, "Data augmentation            Rakotomamonjy, and F. Yger, "A review of classification algorithms for
     for EEG-based emotion recognition with deep convolutional neural                   EEG-based brain–computer interfaces: A 10 year update," Journal of
     networks," in MultiMedia Modeling: 24th International Conference,                  Neural Engineering, vol. 15, no. 031005, 2018.
     MMM 2018, Bangkok, Thailand, February 5-7, 2018, Proceedings, Part            [38] C.-H. Chuang, K.-Y. Chang, C.-S. Huang, and T.-P. Jung, "IC-U-Net: A
     II 24, 2018: Springer, pp. 82-93.                                                  U-Net-based denoising autoencoder using mixtures of independent

---

                                                                                                                                                              15
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

     components for automatic EEG artifact removal," NeuroImage, vol. 263,             brain-computer interfaces," IEEE Transactions on Neural Systems and
     p. 119586, 2022.                                                                  Rehabilitation Engineering, vol. 11, no. 2, pp. 184-185, 2003.
[39] O. Ronneberger, P. Fischer, and T. Brox, "U-net: Convolutional               [59] A. Delorme, S. Makeig, M. Fabre-Thorpe, and T. Sejnowski, "From
     networks for biomedical image segmentation," in Medical Image                     single-trial EEG to brain area dynamics," Neurocomputing, vol. 44-46,
     Computing and Computer-assisted Intervention–MICCAI 2015, 2015,                   pp. 1057-1064, 2002.
     Munich, Germany: Springer, pp. 234-241.                                      [60] A. Miltiadous, K. D. Tzimourta, T. Afrantou, P. Ioannidis, N.
[40] L. Feng, C. Cheng, M. Zhao, H. Deng, and Y. Zhang, "EEG-based                     Grigoriadis, D. G. Tsalikakis et al., "A dataset of scalp EEG recordings
     emotion recognition using spatial-temporal graph convolutional LSTM               of Alzheimer’s disease, frontotemporal dementia and healthy subjects
     With attention mechanism," IEEE Journal of Biomedical and Health                  from routine EEG," Data, vol. 8, no. 6, 2023.
     Informatics, vol. 26, no. 11, pp. 5406-5417, 2022.                           [61] F. Pellegrini, A. Delorme, V. Nikulin, and S. Haufe, "Identifying good
[41] Y. Du, Y. Xu, X. Wang, L. Liu, and P. Ma, "EEG temporal–spatial                   practices for detecting inter-regional linear functional connectivity from
     transformer for person identification," Scientific Reports, vol. 12, no.          EEG," NeuroImage, vol. 277, no. 120218, 2023.
     14378, 2022.                                                                 [62] F. Lotte, "A Tutorial on EEG Signal-processing Techniques for Mental-
[42] A. Dosovitskiy, L. Beyer, A. Kolesnikov, D. Weissenborn, X. Zhai, T.              state Recognition in Brain–Computer Interfaces," in Guide to Brain-
     Unterthiner et al., "An image is worth 16x16 words: Transformers for              Computer Music Interfacing, E. R. Miranda and J. Castet Eds. London:
     image recognition at scale," arXiv:2010.11929, 2020.                              Springer London, 2014, pp. 133-161.
[43] A. Radford, J. W. Kim, T. Xu, G. Brockman, C. McLeavey, and I.               [63] G. Pfurtscheller and F. H. Lopes da Silva, "Event-related EEG/MEG
     Sutskever, "Robust speech recognition via large-scale weak                        synchronization and desynchronization: basic principles," Clinical
     supervision," in International Conference on Machine Learning, 2023:              Neurophysiology, vol. 110, no. 11, pp. 1842-57, 1999.
     PMLR, pp. 28492-28518.                                                       [64] M. Billinger. "Motor imagery decoding from EEG data using the
[44] S. Makeig, A. Bell, T.-P. Jung, and T. Sejnowski, "Independent                    common             spatial          pattern          (CSP)."           n.d.
     component analysis of electroencephalographic data," Advances in                  https://mne.tools/stable/auto_examples/decoding/decoding_csp_eeg.html
     Neural Information Processing Systems, vol. 8, no. 8, pp. 145-151, 1996.          (accessed 25 July, 2023).
[45] T. P. Jung, S. Makeig, C. Humphries, T. W. Lee, M. J. McKeown, V.            [65] T. W. Picton, "The P300 wave of the human event-related potential,"
     Iragui, and T. J. Sejnowski, "Removing electroencephalographic artifacts          Journal of Clinical Neurophysiology, vol. 9, no. 4, pp. 456-79, 1992.
     by blind source separation," Psychophysiology, vol. 37, no. 2, pp. 163-      [66] B. Blankertz, G. Dornhege, M. Krauledat, K.-R. Müller, and G. Curio,
     78, 2000.                                                                         "The non-invasive Berlin brain-computer interface: Fast acquisition of
[46] L. Pion-Tonachini, K. Kreutz-Delgado, and S. Makeig, "ICLabel: An                 effective performance in untrained subjects," NeuroImage, vol. 37, no. 2,
     automated electroencephalographic independent component classifier,               pp. 539-550, 2007.
     dataset, and website," NeuroImage, vol. 198, pp. 181-197, 2019.              [67] E.        W.       Weisstein.        "Shoelace        Formula."        n.d.
[47] K. Y. Chang, Y. C. Huang, and C. H. Chuang, "Enhancing EEG artifact               https://mathworld.wolfram.com/ShoelaceFormula.html (accessed 21 Jun,
     removal efficiency by introducing dense skip connections to IC-U-Net,"            2024).
     in 2023 45th Annual International Conference of the IEEE Engineering         [68] H. Gong, Y. Tang, J. M. Pino, and X. Li, "Pay better attention to
     in Medicine & Biology Society (EMBC), 24-27 July 2023 2023, pp. 1-4.              attention: head selection in multilingual and multi-domain sequence
[48] Z. Zhou, M. M. Rahman Siddiquee, N. Tajbakhsh, and J. Liang,                      modeling," presented at the Proceedings of the 35th International
     "Unet++: A nested u-net architecture for medical image segmentation,"             Conference on Neural Information Processing Systems, 2024.
     in Deep Learning in Medical Image Analysis, DLMIA 2018, Granada,             [69] E. Voita, D. Talbot, F. Moiseev, R. Sennrich, and I. Titov, "Analyzing
     Spain, 2018: Springer, pp. 3-11.                                                  multi-head self-attention: Specialized heads do the heavy lifting, the rest
[49] G. Schalk, D. J. McFarland, T. Hinterberger, N. Birbaumer, and J. R.              can be pruned," arXiv:1905.09418, 2019.
     Wolpaw, "BCI2000: A general-purpose brain-computer interface (BCI)           [70] J.-B. Cordonnier, A. Loukas, and M. Jaggi, "Multi-head attention:
     system," IEEE Transactions on Biomedical Engineering, vol. 51, no. 6,             Collaborate instead of concatenate," arXiv:2006.16362, 2020.
     pp. 1034-43, 2004.                                                           [71] F. Long, K. Zhou, and W. Ou, "Sentiment analysis of text based on
[50] B. Liu, X. Huang, Y. Wang, X. Chen, and X. Gao, "BETA: A large                    bidirectional LSTM with multi-head attention," IEEE Access, vol. 7, pp.
     benchmark database toward SSVEP-BCI application," Frontiers in                    141960-141969, 2019.
     Neuroscience, vol. 14, 2020.                                                 [72] H. Abbasimehr and R. Paki, "Improving time series forecasting using
[51] Z. Cao, C.-H. Chuang, J.-K. King, and C.-T. Lin, "Multi-channel EEG               LSTM and attention models," Journal of Ambient Intelligence and
     recordings during a sustained-attention driving task," Scientific Data,           Humanized Computing, vol. 13, no. 1, pp. 673-691, 2022.
     vol. 6, no. 19, pp. 1-8, 2019.                                               [73] S. L. Smith, E. Elsen, and S. De, "On the generalization benefit of noise
[52] Y. Li, B. Yang, Z. Wang, R. Huang, X. Lu, X. Bi, and S. Zhou, "EEG                in stochastic gradient descent," presented at the Proceedings of the 37th
     assessment of brain dysfunction for patients with chronic primary pain            International Conference on Machine Learning, 2020.
     and depression under auditory oddball task," Frontiers in Neuroscience,      [74] S. Zheng, Y. Song, T. Leung, and I. Goodfellow, "Improving the
     vol. 17, 2023.                                                                    robustness of deep neural networks via stability training," in Proceedings
[53] Y. J. Kim, M. Grabowecky, K. A. Paller, and S. Suzuki, "Differential              of the IEEE Conference on Computer Vision and Pattern Recognition,
     roles of frequency-following and frequency-doubling visual responses              2016, pp. 4480-4488.
     revealed by evoked neural harmonics," Journal of Cognitive                   [75] S. Yin, C. Liu, Z. Zhang, Y. Lin, D. Wang, J. Tejedor et al., "Noisy
     Neuroscience, vol. 23, no. 8, pp. 1875-86, 2011.                                  training for deep neural networks in speech recognition," EURASIP
[54] Y. Gu, L. E. Sainburg, F. Han, and X. Liu, "Simultaneous EEG and                  Journal on Audio, Speech, and Music Processing, vol. 2, 2015.
     functional MRI data during rest and sleep from humans," Data in Brief,       [76] H. Noh, T. You, J. Mun, and B. Han, "Regularizing deep neural
     vol. 48, no. 109059, 2023.                                                        networks by noise: its interpretation and optimization," presented at the
[55] R. Chavarriaga and J. d. R. Millan, "Learning from EEG error-related              Proceedings of the 31st International Conference on Neural Information
     potentials in noninvasive brain-computer interfaces," IEEE Transactions           Processing Systems, Long Beach, California, USA, 2017.
     on Neural Systems and Rehabilitation Engineering, vol. 18, no. 4, pp.
     381-388, 2010.
[56] M. P. Broderick, A. J. Anderson, G. M. Di Liberto, M. J. Crosse, and E.
     C. Lalor, "Electrophysiological correlates of semantic dissimilarity
     reflect the comprehension of natural, narrative speech," Current Biology,
     vol. 28, no. 5, pp. 803-809.e3, 2018.                                                                 Chun-Hsiang Chuang received his Ph.D.
[57] R. J. Kobler, A. I. Sburlea, C. Lopes-Dias, A. Schwarz, M. Hirata, and
                                                                                                           in Electrical Engineering from National
     G. R. Müller-Putz, "Corneo-retinal-dipole and eyelid-related eye artifacts
     can be corrected offline and online in electroencephalographic and                                    Chiao Tung University, Hsinchu, Taiwan,
     magnetoencephalographic signals," NeuroImage, vol. 218, no. 117000,                                   in 2014. He served as a Visiting Scholar at

## 2020.                                                                                                 the Swartz Center for Computational

[58] P. Sajda, A. Gerson, K. R. Muller, B. Blankertz, and L. Parra, "A data
                                                                                                           Neuroscience, University of California,
     analysis competition to evaluate machine learning algorithms for use in

---

                                                                                   16
> REPLACE THIS LINE WITH YOUR MANUSCRIPT ID NUMBER (DOUBLE-CLICK HERE TO EDIT) <

San Diego, from 2012 to 2013. He then held a Lecturer
position at the School of Software, University of Technology
Sydney, Australia, from 2016 to 2017. He was appointed as an
Assistant Professor in the Department of Computer Science
and Engineering at National Taiwan Ocean University from

## 2018 to 2020. Between 2021 and 2023, he served as the

Treasurer of the IEEE Computational Intelligence Society,
Taipei Section. Currently, he is the Deputy Director and an
Associate Professor at the Center for Education and Mind
Sciences, College of Education, and the Institute of
Information Systems and Applications, College of Electrical
Engineering and Computer Science, National Tsing Hua
University, Taiwan. Additionally, he is the Secretary of the
Taipei Chapter of the IEEE Systems, Man, and Cybernetics
Society. His research interests include artificial intelligence,
brain-computer     interfaces,   virtual/augmented       reality,
neuroeducation, and neuroergonomics.

                    Kong-Yi Chang received his Master’s
                    degree in Computer Science from
                    National Taiwan Ocean University,
                    Keelung, Taiwan, in 2022. He is currently
                    a Ph.D. candidate at the Institute of
                    Information Systems and Applications,
                    National Tsing Hua University. His
                    research focuses on artificial intelligence,
                    brain-computer interfaces, and signal
processing.

                     Chih-Sheng Huang received his Ph.D.
                     from the Institute of Electrical Control
                     Engineering at National Chiao Tung
                     University, Hsinchu, Taiwan, in 2015. He
                     is currently the Assistant Manager for
                     Artificial Intelligence Research and
                     Development in the Product Development
                     Division at ELAN Microelectronics
                     Corporation. Dr. Huang also holds joint
appointments as an Assistant Professor at the College of
Artificial Intelligence, National Yang Ming Chiao Tung
University, and at the College of Electrical Engineering and
Computer Science, National Taipei University of Technology.
His research primarily focuses on the development of deep
learning for edge computing and data mining for edge AI
models.

                    Anne-Mei Bessas is currently pursuing a
                    Bachelor's degree at the Research Center
                    for Education and Mind Sciences,
                    National Tsing Hua University. Her
                    research interests focus on EEG analysis
                    and brain–computer interfaces.

---