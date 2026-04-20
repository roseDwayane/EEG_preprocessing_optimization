---
citation_key: "SongEtAl2022"
title: "EEG Conformer: Convolutional Transformer for EEG Decoding and Visualization"
authors: "Yonghao Song; Qingqing Zheng; Bingchuan Liu; Xiaorong Gao"
year: 2022
doi: "10.1109/tnsre.2022.3230250"
arxiv_id: ""
journal: "IEEE Transactions on Neural Systems and Rehabilitation Engineering"
source: "publisher PDF [user-provided full_pdf/]"
access_level: "full-text-pdf"
extraction_quality: "complete"
retrieved_date: "2026-04-19"
tier: 1
composite_score: 4.5
cluster: "eeg_dl_decoding"
pdf_file: "full_pdf/Song2022.pdf"
---

# EEG Conformer: Convolutional Transformer for EEG Decoding and Visualization

**Authors**: Yonghao Song, Qingqing Zheng, Bingchuan Liu, Xiaorong Gao
**Year**: 2022
**Journal/Venue**: IEEE Transactions on Neural Systems and Rehabilitation Engineering
**DOI**: [10.1109/tnsre.2022.3230250](https://doi.org/10.1109/tnsre.2022.3230250)

> **Screening**: Tier 1 · composite 4.5 · cluster `eeg_dl_decoding` · EEG Conformer — widely cited downstream BCI decoder; defines evaluation target.

---

## Full Text (extracted from PDF)


## 710                                    IEEE TRANSACTIONS ON NEURAL SYSTEMS AND REHABILITATION ENGINEERING, VOL. 31, 2023


       EEG Conformer: Convolutional Transformer
         for EEG Decoding and Visualization
             Yonghao Song , Graduate Student Member, IEEE, Qingqing Zheng , Member, IEEE,
                 Bingchuan Liu , Student Member, IEEE, and Xiaorong Gao , Member, IEEE

   Abstract — Due to the limited perceptual field, convolu-             using a cap with multiple electrodes to capture changes in
tional neural networks (CNN) only extract local temporal                potential on the scalp. With collected EEG signals, people
features and may fail to capture long-term dependencies for             can decode them into movement, vision, and other intentions,
EEG decoding. In this paper, we propose a compact Convo-
lutional Transformer, named EEG Conformer, to encapsulate               then use the results to control external devices such as
local and global features in a unified EEG classification               computers, wheelchairs, and robots [4], [5], [6]. Although
framework. Specifically, the convolution module learns the              EEG is convenient and low-cost, EEG decoding is still very
low-level local features throughout the one-dimensional                 challenging due to many artifacts caused by impedance and
temporal and spatial convolution layers. The self-attention             other physiological signals [7].
module is straightforwardly connected to extract the
global correlation within the local temporal features.                     Various pattern recognition methods have been developed
Subsequently, the simple classifier module based on fully-              to decode useful information from noisy EEG signals.
connected layers is followed to predict the categories for              These methods extract features and perform classification for
EEG signals. To enhance interpretability, we also devise                different tasks. For example, common spatial pattern (CSP)
a visualization strategy to project the class activation                is used to enhance spatial features for motor imagery (MI)
mapping onto the brain topography. Finally, we have
conducted extensive experiments to evaluate our method                  tasks [8]. The filter bank is further embedded for frequency
on three public datasets in EEG-based motor imagery                     rhythms in MI and steady-state visually evoked potential
and emotion recognition paradigms. The experimental                     (SSVEP) classification [9]. Continuous wavelet transform
results show that our method achieves state-of-the-art                  (CWT) is utilized to extract time-frequency features from
performance and has great potential to be a new baseline                EEG signals for detecting dementia [10]. Empirical wavelet
for general EEG decoding. The code has been released in
https://github.com/eeyhsong/EEG-Conformer.                              transform (EWT) is applied to obtain improved time-frequency
                                                                        features from EEG with good performance for seizure
  Index Terms — EEG classification, self-attention, trans-              detection [11], [12]. With these representative features, we can
former, brain-computer interface (BCI), motor imagery.
                                                                        effectively achieve EEG decoding just by following a classifier,
                                                                        such as support vector machine (SVM) and multi-layer
                       I. I NTRODUCTION
                                                                        perceptron (MLP) [13], [14]. However, most traditional feature

B     RAIN-COMPUTER interface (BCI) is an emerging
      technology in recent decades, which establishes a direct
pathway between external devices and the brain. BCI has
                                                                        extraction methods are task-dependent, meaning that features
                                                                        are obtained with specific prior knowledge for different BCI
                                                                        paradigms and of limited generalization. Moreover, optimizing
brought many new applications in motor rehabilitation,                  feature extraction and classifier separately may also lead to
emotion recognition, human-machine interaction, etc [1], [2],           imperfect global optimization.
[3]. Among various non-invasive techniques, electroencephalo-              Researchers further attempt to decode EEG with end-to-
graph (EEG) is widely employed to detect neural activities,             end convolutional neural network (CNN), which has shown
  Manuscript received 20 September 2022; revised 21 November 2022;      excellent representation capability in computer vision tasks
accepted 11 December 2022. Date of publication 16 December 2022;        [15]. As expected, the modified CNN model, ConvNet [16],
date of current version 2 February 2023. This work was supported        achieves comparable performance to traditional algorithms
in part by the National Natural Science Foundation of China under
Grant U2241208, Grant 62206270, and Grant 62171473; in part by          on EEG classification tasks, learning discriminative features
the Key Research and Development Program of Ningxia under Grant         in convolutional layers. Similarly, the compact EEGNet [17]
2022CMG02026; in part by the GuangDong Basic and Applied Basic          demonstrates remarkable temporal feature perception and
Research Foundation under Grant 2021A1515110598; and in part by
the Doctoral Brain+X Seed Grant Program of Tsinghua University.         shows good generalization across multiple BCI paradigms.
(Corresponding author: Xiaorong Gao.)                                   Nevertheless, due to the limited kernel size, CNNs learn
  Yonghao Song, Bingchuan Liu, and Xiaorong Gao are with the            features with local receptive fields, but fail to acquire long-
Department of Biomedical Engineering, School of Medicine, Tsinghua
University, Beijing 100084, China (e-mail: gxr-dea@tsinghua.edu.cn).    term dependencies that are crucial for time series. Recurrent
  Qingqing Zheng is with the Guangdong Provincial Key Laboratory        neural networks (RNN) and long short-term memory (LSTM)
of Computer Vision and Virtual Reality Technology, Shenzhen Institute   are further proposed to capture temporal features for EEG
of Advanced Technology, Chinese Academy of Sciences, Shenzhen
518055, China.                                                          classification [18], [19]. However, such models cannot be
  Digital Object Identifier 10.1109/TNSRE.2022.3230250                  trained in parallel, and the dependency influence computed

This work is licensed under a Creative Commons Attribution 4.0 License. For more information, see https://creativecommons.org/licenses/by/4.0/

---

SONG et al.: EEG CONFORMER: CONVOLUTIONAL TRANSFORMER FOR EEG DECODING AND VISUALIZATION                                         711

by the hidden states is quickly lost after a few time               years, end-to-end deep learning methods have been widely
steps.                                                              adopted to process EEG signals and show good generalization.
   Lately, attention-based Transformer models have made             Schirrmeister et al. [16] proposed a shallow ConvNet
waves in natural language and image processing due to the           with temporal and spatial convolutional layers to decode
inherent perception of global dependencies [20]. Transformers       task-related information from raw EEG signals. Similarly,
also emerge in EEG decoding and achieve good performance,           Lawhern et al. [17] developed a compact EEGNet with
by leveraging long-term temporal relationships [21], [22].          convolution along the temporal dimension and depthwise
However, such models ignore learning local features, which          convolution along the spatial dimension, respectively. These
are also necessary for EEG decoding. In that case, extra feature    two robust EEG-based CNN backbones soon inspired many
extraction processing, such as activity map and spatial filter,     excellent studies. Sakhavi et al. [28] used CNN to learn
has to be added for compensation [23], [24]. And there is no        temporal information from the filter bank CSP features and
detailed analysis and visualization to clarify how Transformer      select architecture parameters for each subject. Shan et al. [29]
works for EEG decoding. Therefore, Transformer models               leveraged the cross-channel topological connectivity by
remain explored in the EEG domain and not yet capable of            introducing graphs to spatial-temporal CNN. Hong et al. [30]
serving as end-to-end backbones for raw EEG classification.         extracted subject-invariant features via CNN in an adversarial
   To tackle the above issues, we propose a Convolu-                learning-driven domain adaptation framework. There are also
tional Transformer framework, named EEG Conformer,                  works that proposed some tricks to enhance the performance
to comprehensively exploit the advantages of both CNN               of CNN for EEG-based motor imagery tasks [31], [32].
and Transformer. The overall framework consists of three
components in series, namely, the convolution module, the
                                                                    B. Attention-Based Transformer Network
self-attention module and the classifier. In the convolution
module, we first employ temporal and spatial convolutions              Attention-based Transformers derived from machine trans-
to capture local temporal and spatial features, respectively.       lation have attracted much attention. The attention mechanism
An average pooling layer is followed to slice temporal feature      has the intrinsic ability to evaluate global dependencies on
segments, which not only reduces the model complexity               very long sequences [20]. Dosovitskiy et al. [33] applied
but also removes redundant information. Then, we treat all          pure Transformer on image patches and achieved good results
convolutional channels at each point in the time dimension          compared with CNN-based methods. Transformers are brought
as a token and feed them into the self-attention module,            into EEG processing because the global interaction is non-
which further learns the global temporal dependencies with          negligible in task-related EEG trials. Kostas et al. [34]
self-attention layers. Finally, simple fully-connected layers are   designed a pre-training and fine-tuning approach using
used to obtain the decoding results. Detailed comparative           Transformer for EEG classification tasks. Song et al.
experiments are performed on several EEG datasets of                performed feature learning from the spatial and temporal
different paradigms to reveal the remarkable performance of         domains, where the EEG signal was sliced along the time
EEG Conformer.                                                      dimension [22]. A similar framework was given by Liu et al.
   The contributions are summarized as follows:                     [35] to deal with differential entropy features of EEG.
   • We propose a concise network named Convolutional               Bagchi et al. [23] converted EEG to multi-frame activity maps,
     Transformer (EEG Conformer) to couple local features           then used a CNN-based module as well as combined CNN and
     and global features of EEG signals. It achieves state-of-      Transformer modules to capture useful information. However,
     the-art results on three public datasets, with the potential   feature extraction reduces the information in raw data and
     to be a new backbone for EEG decoding.                         often tends to depend on specific tasks. And previous studies
   • We conduct extensive experiments to investigate the effect     usually focused on how to improve EEG decoding accuracy,
     of the Transformer module and attention parameters.            while neglecting to interpret the role of global features with
     The results show that our model is insensitive to the          long-term dependencies visually. Therefore, inspired by the
     depth and head number of the self-attention module while       works above, we propose the EEG Conformer as an efficient
     processing EEG data.                                           backbone with novel visualization.
   • We design a novel visualization based on class activation
     mapping and topography to illustrate how the model                                     III. M ETHODS
     learns essential features from a global perspective.
   The rest of this paper is organized as follows. See Section II   A. Overview
for the related works. A detailed description of the method            As an emerging neural network, Transformer is good at
is given in Section III. We present experiments and results         capturing global dependencies, but how to effectively apply
in Section IV. After then, there is a careful discussion in         it in EEG decoding remains to be explored. In this paper,
Section V. Finally, we draw a conclusion in Section VI.             we propose a novel framework, called EEG Conformer,
                                                                    to combine CNN and Transformer straightforwardly for end-
                    II. R ELATED W ORKS
                                                                    to-end EEG classification. Borrowing ideas from CNN and
A. EEG Decoding With Machine Learning                               Transformer, the Conformer uses convolution to learn local
  Advances in machine learning have facilitated the devel-          temporal and spatial features and then adopts self-attention to
opment of EEG classification [25], [26], [27]. In recent            encapsulate global temporal features.

---


## 712                                                  IEEE TRANSACTIONS ON NEURAL SYSTEMS AND REHABILITATION ENGINEERING, VOL. 31, 2023


Fig. 1. The framework of Convolutional Transformer (Conformer), including a convolution module, a self-attention module, and a classifier module.

   The overall framework is depicted in Fig. 1. The archi-                                          TABLE I
tecture comprises three components: a convolution module,                      N ETWORK A RCHITECTURE OF THE C ONVOLUTION M ODULE
a self-attention module, and a fully-connected classifier. In the
convolution module, taking the raw two-dimensional EEG
trials as the input, temporal and spatial convolutional layers
are applied along the time dimension and electrode channel
dimensions, respectively. Then, an average pooling layer
is utilized to suppress noise interference while improving
generalization. Secondly, the spatial-temporal representation
obtained by the convolution module is fed into the self-                     1) Convolution Module: Inspired by [16] and [17], we design
attention module. The self-attention module further extracts              the convolution module by separating the two-dimensional
the long-term temporal features by measuring the global                   convolution operator into two one-dimensional temporal and
correlations between different time positions in the feature              spatial convolution layers. The first layer has k kernels of size
maps. Finally, a compact classifier consisting of several fully-          (1, 25) with a stride of (1, 1), which means the convolution is
connected layers is adopted to output the decoding results.               performed over the time dimension. The second layer keeps k
                                                                          kernels of size (ch, 1) with a stride of (1, 1), where ch equals
                                                                          the number of electrode channels of EEG data. This layer acts
B. Preprocessing                                                          as a spatial filter to learn the representation of the interactions
   The raw EEG trials are of size ch × sp, where                          between different electrode channels. Subsequently, batch
ch represents electrode channels and sp denotes time                      normalization is adopted to boost the training process and
samples. Without introducing additional task-dependent prior              alleviate overfitting. We use exponential linear units (ELUs)
knowledge, we only use a few steps to pre-process the raw                 as the activation function for nonlinearity following [17]. The
EEG data. First, band-pass filtering is employed to filter out            third layer is an average pooling along time dimension with
extraneous high and low-frequency noise. Here, we use a                   the kernel size of (1, 75) and a stride of (1, 15). This pooling
6-order Chebyshev filter to preserve task-relevant rhythms.               layer smooths the temporal features, which not only avoids
Then, a Z-score standardization is performed to reduce the                overfitting, but also reduces the computational complexity.
fluctuation and nonstationarity as                                        As shown in Table I, the hyper-parameter k is set to 40. In the
                                                                          end, we rearrange the feature maps of the convolution module,
                               xi − μ
                          xo = √      ,                            (1)    squeeze the electrode channel dimension, and transpose the
                                  σ2                                      convolution channel dimension with the time dimension.
where x i and x o denote band-pass filtered data and the output           In this way, we feed all feature channels of each temporal
of standardization, respectively. μ and σ 2 represent the mean            point as a token into the next module.
and variance, calculated with the training data and used                     2) Self-Attention Module: We assume that the context-
directly for the test data.                                               dependent representation within the low-level temporal-spatial
                                                                          features would benefit the EEG decoding, because the neural
                                                                          activities are coherent. In this module, we use self-attention
C. Network Architecture                                                   to learn global temporal dependencies of EEG features,
   As shown in Fig. 1, EEG Conformer consists of three steps              complementing the limited receptive field in the convolution
in the end-to-end process: convolution module, self-attention             module. The arranged tokens from the previous module are
module, and fully-connected classifier. The input is a batch of           linearly transformed into equal-shaped triplicates, called query
pre-processed EEG trials with channel and sample dimensions,              (Q), key (K), and value (V). Dot product is employed over Q
expanded by one dimension as the convolution channel. The                 and K to evaluate the correlation between different tokens.
output is the probability of different EEG categories.                    A scaling factor is designed to avoid vanishing gradients,

---

SONG et al.: EEG CONFORMER: CONVOLUTIONAL TRANSFORMER FOR EEG DECODING AND VISUALIZATION                                       713

thus ensuring stable training. The result is passed through a     competition IV dataset 2b,2 SEED3 [36] These EEG datasets
So f tmax function to obtain the weighting matrix, namely the     were collected with different acquisition devices, paradigms,
attention score. Then the attention score is weighted on V with   number of subjects, and sample size, thus fairly validating the
a dot product [20]. This process can be formulated as             generalization of our method.
                                                                     1) Dataset I: BCI Competition IV Dataset 2a provided by
                                           QK T
         Attention(Q, K , V ) = So f tmax( √ )V,            (2)   Graz University of Technology consists of EEG data from
                                              k                   9 subjects. There were four motor imagery tasks, covering
where k denotes the length of a token. Besides, two               the imagination of moving left hand, right hand, both feet,
fully-connected feed-forward layers are connected behind to       and tongue. Two sessions on different days were collected
enhance the fitting ability. The input and output sizes of this   with twenty-two Ag/AgCl electrodes at a sampling rate of
process remain the same. The entire attention computation is      250 Hz. One session contained 288 EEG trials, i.e., 72 trials
repeated N times in the self-attention module.                    per task. We used [2, 6] seconds of each trial and filtered the
   We also employ the multi-head strategy to further improve      EEG data to [4, 40] Hz with a band-passed filter as [8] in our
representation diversity. The tokens are equally divided into     experiments. The first session was used for training and the
h segments and fed into the self-attention module separately,     second session for test.
and the results are concatenated as the module output [20].          2) Dataset II: BCI Competition IV Dataset 2b provided by
The process can be expressed as                                   Graz University of Technology consists of EEG data from

## 9 subjects. There were two motor imagery tasks, covering the

          MHA(Q, K , V ) = [head0; · · · ; headh−1],
                                                                  imagination of moving left and right hand. Five sessions were
                       headl = Attention(Q l , K l , Vl )   (3)   collected with three bipolar electrodes (C3, Cz, and C4) at a
where MHA stands for multi-head attention, Q l , K l , Vl ∈       sampling rate of 250 Hz and each session contained 120 trials.
Rm×k/ h denote the query, key, and value obtained by linear       We used the [3, 7] seconds of each trial in the experiments.
transformation of divided token in the l-th head, respectively.   We also performed band-pass filtering between [4, 40] Hz to
   3) Classifier Module: Finally, we adopt two fully-             reduce high and low-frequency noise. The first three sessions
connected layers as the classifier module, which outputs an       were training set, and the last two sessions were test set.
M-dimensional vector after So f tmax function. Cross-entropy         3) Dataset III: SEED dataset provided by Shanghai Jiao
is used as the loss function of the whole framework as            Tong University consists of emotion-based EEG signals from

## 15 subjects. There were three emotions, including positive,

                            1 b 
                                 N     M
                   L=−             y log( ŷ).              (4)   neutral, and negative, stimulated by fifteen film clips. The data
                            Nb                                    collection process was repeated three times on each subject
                                 i=1 c=1
                                                                  at approximately weekly intervals. The EEG signals were
where M represents the number of EEG categories, y and            captured with 62 electrodes at a sample rate of 1000 Hz
ŷ are the ground truth and predicted label, respectively. Nb     and subsequently downsampled to 200 Hz. Each sample was
denotes the number of trials in a batch.                          segmented with a non-overlapped one-second time window,
   To sum up, the band-pass filtered and standardized EEG data    resulting in a total of 3394 trials from one session. We also
are fed into the model firstly. Then the data are sequentially    performed band-pass filtering of [4, 47] Hz on the data. Five-
passed through the temporal and spatial convolution layers and    fold cross-validation was used in the SEED dataset.
arranged into tokens by the pooling layer. After that, N self-
attention layers are used, followed by fully-connected layers     B. Data Augmentation
to output the classification results.
                                                                     EEG acquisition is time-consuming, which results in
               IV. E XPERIMENTS AND R ESULTS                      small datasets that are prone to overfitting. Some methods
                                                                  employ data augmentation to feed enough samples into the
  In this section, we conduct experiments to verify the           models [16]. However, the conventional strategies of adding
proposed network on three public EEG datasets, including          Gaussian noise or cropping may further lower the signal-
popular motor imagery and emotion recognition paradigms.          to-noise ratio or destroy the original coherence. Therefore,
We not only compare our method with different state-of-           we employ segmentation and reconstruction (S&R) in the time
the-art approaches, but also demonstrate the improvements         domain to generate new data. Follow [37], the training samples
by introducing the attention-based Transformer through            of the same category are equally divided into Ns segments,
ablation studies. We also present detailed comparative            then randomly concatenated while maintaining the original
experiments to show the influence of attention parameters on      time order. We generate the augmented data of the same size
overall performance. Finally, we design different visualization   as the batch in each iteration.
methods for interpretability.
                                                                  C. Experiment Details
A. Datasets
                                                                    Our method is implemented with PyTorch library in Python
  We evaluate our method on three widely used EEG                 3.10 with a Geforce 3090 GPU. We train the model using
datasets, including BCI competition IV dataset 2a,1 BCI

## 2 https://www.bbci.de/competition/iv/desc_2b.pdf


## 1 https://www.bbci.de/competition/iv/desc_2a.pdf                  3 https://bcmi.sjtu.edu.cn/home/seed/seed.html


---


## 714                                              IEEE TRANSACTIONS ON NEURAL SYSTEMS AND REHABILITATION ENGINEERING, VOL. 31, 2023


Adam optimizer with the learning rate, β1 and β2 of 0.0002,
0.5, and 0.999, respectively. We set the execution times N of
self-attention to 6, the number of heads h to 10, and the Ns
in S&R to 8. The classification accuracy and kappa are used
as evaluation metrics for the overall performance. Kappa can
be calculated with
                               po − pe
                      kappa =          ,                  (5)
                               1 − pe
where po represents the average accuracy of all the trials and
pe denotes the accuracy of random guesses. Wilcoxon Signed-
Rank Test is employed to analyze the statistical significance.

D. Baseline Comparison
   We conduct extensive subject-dependent experiments and            Fig. 2. Loss and accuracy during training of EEG Conformer.
compare our method with some state-of-the-art approaches on
three public datasets.
   Datasets I is currently the most widely used multi-class          Conformer promotes the overall performance significantly
motor imagery dataset. We compare many representative                compared with FBCSP (p < 0.05), with even an increasing
methods, which have achieved impressive performance on               accuracy of 12.5% on subject 1. There is an obvious boost
this dataset. For example, FBCSP [8], the winner of BCI              by contrast with other end-to-end methods using just CNN
Competition IV using hand-crafted spatial features; Con-             architecture, with improvements of 5.25% and 4.15% for
vNet [16] and EEGNet [17], which have shown remarkable               ConvNet (p < 0.05) and EEGNet (p < 0.01). The average
results on many EEG datasets with CNN-based end-to-end               accuracy and kappa of our method still precede DRDA on
frameworks; C2CM [28], which inputs the FBCSP features               almost all the subjects, which further validates the efficacy of
to the CNN model, combining the advantages of traditional            our method.
feature extraction and deep learning methods; FBCNet [38],              We also comprehensively evaluate our method on Dataset III
extracting spectro-spatial features by spatial filtering multi-      of multi-category EEG emotion data. We compare with
view data. We even compare with deep representation-based            machine learning methods like SVM [36], which first achieved
domain adaptation (DRDA) [39] that utilizes data from other          notable results on this dataset; graph regularized extreme
subjects for enhancement with adversarial learning.                  learning machine (GELM) [40] with a single feed-forward
   The classification performance of each subject and the            layer to learn discriminative features, and regions to global
average results on Dataset I are presented in Table II.              spatial-temporal neural network (R2G-STNN) [42] that adopts
We can observe that our Conformer significantly improves the         the bidirectional long short term memory to learn spatial
accuracy by 10.91% over FBCSP (p < 0.01), which depends              and temporal features of emotion EEG signals. Besides,
on traditional feature extraction. The results also show that        graph-based neural networks learning the intrinsic relationship
other deep learning methods, such as ConvNet and EEGNet,             among different EEG channels such as dynamical graph
outperform FBCSP, indicating that the CNN-based methods              convolutional neural network (DGCNN) [41] and regularized
have strong feature representation capability. However, these        graph neural network (RGNN) [43] are also included for
CNN-based methods only focus on local features due to the            comparison. The results are presented in Table IV. It can
limited perceptual field, and ignore the global correlation,         be seen that Conformer is still competitive on Dataset III
which may compromise the decoding accuracy for coherent              compared with other state-of-the-art methods. In this way,
EEG series. Differently, our method encapsulates both the            our method achieves impressive performance on both motor
local and global dependencies by integrating Transformer             imagery and emotion recognition paradigms, illustrating that
architecture on the basis of the original CNN. Thus, Conformer       our method has good generalization.
obtains better results on most subjects and achieves significant
upgrades on average accuracy (p < 0.05) and kappa. C2CM
                                                                     E. Training Process
and FBCNet effectively combine the idea of hand-crafted
features and deep models, but still cannot beat ours except for         In image processing, Transformer models often need a
subject 5 (p < 0.05), although C2CM fine-tuned the model             large amount of data for pre-training to achieve good results
parameters for each subject. DRDA brings in data from other          in downstream tasks. However, pre-training is not used in
subjects with the distribution aligned to the target subject,        EEG Conformer, due to the limited data for calibration.
which is still inferior to ours just using the data of target        We demonstrate the trend of loss and accuracy during training
subject (p < 0.05), once again demonstrating the effectiveness       in Fig. 2. The process is stable under the lightweight use of
of leveraging both local and global features.                        the self-attention module. It can be noticed that the model
   Then we present the comparison with several state-of-the-         converges quickly around the 250t h epoch. Moreover, our
art methods on Dataset II in Table III. We can see that the          method is also efficient. We train the Conformer model
binary classification results show similar trends as in Dataset I.   continuously with the first subject in Dataset I for 2000 epochs

---

SONG et al.: EEG CONFORMER: CONVOLUTIONAL TRANSFORMER FOR EEG DECODING AND VISUALIZATION                                             715

                                                                  TABLE II
                                     C OMPARISONS W ITH S TATE - OF - THE -A RT M ETHODS ON D ATASETS I

                                                                 TABLE III
                                    C OMPARISONS W ITH S TATE - OF - THE -A RT M ETHODS ON D ATASETS II

                             TABLE IV
C OMPARISONS W ITH S TATE - OF - THE -A RT M ETHODS ON D ATASETS III

on a single GPU, obtaining an average time of 0.27 seconds
per epoch.

F. Ablation Study
                                                                       Fig. 3.    Ablation study on the self-attention module and data
   The key improvement of EEG Conformer over the                       augmentation.
CNN-based approach is the addition of the attention-based
Transformer module for learning global representations.
As well, data augmentation may have contributed to the final
                                                                       G. Parameter Sensitivity
results. Therefore, We conduct an ablation study on Dataset I,
as shown in Fig. 3, where the self-attention module and the               In this section, we evaluate in detail the impact of
S&R data augmentation is removed separately. It can be                 several important parameters in the self-attention module on
seen that when the Transformer part is removed, there is a             performance. These include the depth N of self-attention
substantial decrease in the result on each subject. Subject 6          layers, the number h of attention heads, and the design of the
reduces the most by 8.68%, and subject 3 reduces the                   pooling kernel, which constructs the input for learning global
least by 3.12%. The average accuracy drops significantly by            features.
6.02% (p < 0.01). Similar to ConvNet [16], the experimental               Depth is usually a crucial factor affecting the fitting ability
results in Fig. 3 also show the data augmentation strategy             of end-to-end models, such as CNN and Transformer. As in
can help improve the performance of our model. The overall             Fig. 4, we explore the effect of depth on EEG Conformer
performance improves by an average accuracy of 3.75%                   by gradually increasing the layers of self-attention module
(p < 0.01) compared with the one without data augmentation.            from 0 to 15. It can be seen that for Dataset I, there is
Interestingly, the improvement is only 1.04% for subject               a significant improvement in accuracy when the depth goes

## 1 with better discrimination, while for subject 5 and 6, who           from 0 to 1 (p < 0.01). It illustrates the introduction of

perform originally poor, the improvements are more significant         Transformer does help EEG decoding once again. For the
and reach 4.86% and 5.56%, respectively. Therefore, the                other depths, the highest accuracy is only 1.24% higher than
introduction of data augmentation in the training process              the lowest. And the difference is not significant (p > 0.05).
enhances the robustness of Conformer.                                  However, as shown in the parameter curves, the number

---


## 716                                                  IEEE TRANSACTIONS ON NEURAL SYSTEMS AND REHABILITATION ENGINEERING, VOL. 31, 2023


Fig. 4.    The influence of the depth of the self-attention module
(from 0 to 15) on the accuracy and the amounts of parameters for
Dataset I and II.

                                                                         Fig. 6. The influence of different kernel sizes in the pooling layer, namely,
                                                                         the token size of the self-attention module.

Fig. 5. The influence of the number of attention heads on the accuracy
for different datasets.

of parameters increases proportionally with depth, which                 Fig. 7. t-SNE visualization illustrates the significance of introducing
makes the model less cost-effective. The same evaluation on              Transformer for feature learning. Different colors represent different
                                                                         categories.
Dataset II also shows the insensitivity of Conformer to self-
attention depth.
   Head is an important parameter of common Transformer                     The token determined by the pooling kernel, is also a critical
models based on the multi-head attention. It is reported that            factor for the self-attention module. If the kernel size is too
it can help to learn different aspects of features. We also              large, the temporal features would be too smoothed and lose
compare the impact of different head selections on the model,            useful details. Thus, it is difficult for the model to perceive
as shown in Fig. 5, choosing eight head numbers between                  the global relationship between details. In contrast, if the

## 1 and 40. From the box, there is no clear pattern for the                kernel is too small, the performance may be easily affected

effect of different head numbers on the results. The distribution        by local noise. We compare the effect of different pooling
of different subjects has no obvious difference. The average             kernel choices on model performance as in Fig. 6. The kernel
accuracy maintains a mild fluctuation, where the range is just           size is taken from 15 to 135 with an interval of 10. It is clear
1.43% on Dataset I and 1.02% on Dataset II. The performance              to see a substantial upgrade in the average accuracy when the
has a slight upward trend as the head number increases                   kernel size starts to grow. A gain of 13.08% (p < 0.01) is
but then declines. The average accuracy is 0.82% higher in               obtained on Dataset I by increasing the kernel from 15 to 45.
Dataset I and 0.50% higher in Dataset II (p > 0.05), when                After that, the results flatten out and do not rise observably
the number of heads is taken as 10 than when it is taken as 1.           with increasing kernel size. The experiments demonstrate that
Overall, changes in the number of heads have not yet shown               applying self-attention to sufficiently large slices does make
a significant effect in prompting feature learning.                      sense for EEG with a low signal-to-noise ratio.

---

SONG et al.: EEG CONFORMER: CONVOLUTIONAL TRANSFORMER FOR EEG DECODING AND VISUALIZATION                                                    717

Fig. 8. Raw EEG topography averaged over all trials of each subject, Class Activation Mapping (CAM) of the Transformer module on the input
EEG, Class Activation Topography (CAT) we designed to show CAM-weighted EEG. Raw shows that many regions are activated throughout the
trial. CAM shows that our model pays different attention to different ranges in the time domain. CAT shows our model focus on areas of the motor
cortex in motor imagery data.

Fig. 9.    CAT shows the ERD/ERS phenomena on both the data of imagining left and right hand movements, compared to the irregular
patterns in raw EEG topography. Contralateral activation and ipsilateral inhibition can be clearly observed in the CAT of several subjects, such
as S1, S7, and S8.

H. Visualization                                                         There are no apparent clues of active brain regions among
   We visualize two perspectives to show the interpretability            different subjects. CAM is adopted to monitor the time period
of EEG Conformer, including deep features by t-SNE [44] and              that the self-attention module pays attention to on the EEG
spatial-temporal features reflected on topography.                       features, as shown in the second row of Fig. 8. EEG data is
   1) Feature Distribution: t-distributed stochastic neighbor            drawn as a circle, clockwise from the top during the motor
embedding (t-SNE) is a popular statistical dimension reduction           imagery process. Different activation is presented at different
and visualization method. The feature distribution of Subject 1          time. As expected, data of all subjects are attenuated at the
in Dataset I after adequate training with and without                    beginning of trials, which may indicate a latency for movement
Transformer is shown in Fig. 7. We can see that for training             intention.
data, the features of different categories are relatively close             We further propose a new visualization method applied
without the help of Transformer. After adding Transformer, the           to EEG named Class Activation Topography (CAT). EEG
inter-category distance becomes larger, and the intra-category           Topography is drawn on the normalized data multiplied by
distance becomes smaller, as in Fig. 7(b). On the other hand,            the normalized CAM. From the third row of Fig. 8, most of
the aliasing between categories is evident in the absence of             the EEG data weighted by CAM focus on the area of the motor
Transformer, which sharpens category boundaries in Fig. 7(d).            cortex, consistent with the paradigm of motor imagery [46].
   2) Global Representation: Transformer is introduced to                Furthermore, the raw EEG and CAT of imagining left-hand
learn global temporal dependencies in EEG data, which                    movement and right-hand movement are plotted in Fig. 9.
means locating more important information for decoding tasks             We are surprised to find event-related desynchronization
from time series. We use topography and Gradient-weighted                (ERD) and event-related synchronization (ERS) phenomenon.
Class Activation Mapping (CAM) [45] to show the global                   Obvious contralateral activation and ipsilateral inhibition are
representation learned by our model with motor imagery                   observed in the CAT of several subjects, such as the first
Dataset I in Fig. 8. The first row in the figure denotes that all        and eighth one, compared with the irregular raw EEG
training trials of each subject are averaged for the topography.         topography.

---


## 718                                                   IEEE TRANSACTIONS ON NEURAL SYSTEMS AND REHABILITATION ENGINEERING, VOL. 31, 2023


Fig. 10. CAM and CAT of the model with only 1 head in the self-attention module. The activation is close to that in Fig. 8 with 10 heads.

                          V. D ISCUSSION                                   the current model is not small. For Dataset I, the parameters
                                                                           of the Conformer increase by 17.6% compared to removing
    The practicality of BCI systems depends on the performance
                                                                           the self-attention module. These additional costs arise from the
of the decoding method. We propose a very concise but
                                                                           linear transformation and feed-forward layer used to calculate
effective method named Conformer to combine the advantages
                                                                           global dependencies. Although we have confirmed that the
of CNN and Transformer networks. Conformer is a lightweight
                                                                           time cost to train the model is acceptable for actual use,
solution for EEG decoding without pre-training. It only
                                                                           it is still an issue that can be improved. Besides, the fully-
employs a few steps for preprocessing, including band-pass
                                                                           connected classifier contributes a large number of parameters.
filtering and standardization, without depending heavily on
                                                                           Global average pooling may be used as an alternative with
specific tasks. The convolution module with both temporal
                                                                           little performance degradation. Third, the proposed method is
and spatial convolution layers pays attention to the low-level
                                                                           trained and validated on each individual, and cannot utilize
representation, considering the local temporal features, while
                                                                           useful information from other subjects. We will apply this
the self-attention module further focuses on the long-term
                                                                           model in ERP and subject-independent tasks in the future.
dependencies and captures the global temporal correlation.
Thus, the proposed method is capable of learning more                                                  VI. C ONCLUSION
discriminative representation compared with the existing                     This paper proposes a concise and efficient EEG decoding
CNN-based models.                                                          method called Conformer. Transformer is incorporated into
    In experiments, we can see that EEG Conformer achieves                 CNN to learn global dependencies in the temporal domain.
state-of-the-art results on three datasets with different                  Remarkable results are achieved on different EEG datasets
paradigms and data acquisitions. The ablation study presents               with detailed comparative experiments. The visualization also
that Transformer module contributes significantly to the                   shows that our model locates key information that conforms to
overall model, and data augmentation helps improve training                the principles of the paradigm on a global level. Overall, our
performance. We also explore the effect of several key                     model yields good performance in promoting EEG decoding.
parameters on the model. The results show that the model
is not sensitive to the depth and head number of the                                                        R EFERENCES
self-attention module. However, the kernel size of the                      [1] J. Jin et al., “A novel classification framework using the graph
pooling layer reveals a noticeable effect, which suggests                       representations of electroencephalogram for motor imagery based brain–
that a large unit to apply attention can help to avoid the                      computer interface,” IEEE Trans. Neural Syst. Rehabil. Eng., vol. 30,
                                                                                pp. 20–29, 2022.
interference of local noise. Detailed visualizations are used for           [2] B. Liu, X. Chen, N. Shi, Y. Wang, S. Gao, and X. Gao, “Improving the
interpretability illustrations. The Transformer module provides                 performance of individually calibrated SSVEP-BCI by task-discriminant
better discrimination capability as the feature distribution                    component analysis,” IEEE Trans. Neural Syst. Rehabil. Eng., vol. 29,
                                                                                pp. 1998–2007, 2021.
shown by t-SNE. We also design a new visualization approach                 [3] J. W. Li et al., “Single-channel selection for EEG-based emotion
name CAT to discover the function of a layer in a model                         recognition using brain rhythm sequencing,” IEEE J. Biomed. Health
by combining EEG topography and CAM. The results                                Informat., vol. 26, no. 6, pp. 2493–2503, Jun. 2022.
                                                                            [4] S. He et al., “EEG- and EOG-based asynchronous hybrid BCI: A system
demonstrate that our model focuses on changes near the motor                    integrating a speller, a web browser, an E-mail client, and a file explorer,”
cortex with motor imagery data. Besides, ERD/ERS produced                       IEEE Trans. Neural Syst. Rehabil. Eng., vol. 28, no. 2, pp. 519–530,
by the imagery of left and right hands is also clearly perceived.               Feb. 2020.
                                                                            [5] K.-T. Kim, H.-I. Suk, and S.-W. Lee, “Commanding a brain-controlled
    The role of multi-heads in the self-attention module remains                wheelchair using steady-state somatosensory evoked potentials,” IEEE
unclear, so we train the model with only 1 head for Dataset I,                  Trans. Neural Syst. Rehabil. Eng., vol. 26, no. 3, pp. 654–665,
and plot CAM and CAT in Fig. 10. We can see that the                            Mar. 2018.
                                                                            [6] Y. Song, S. Cai, L. Yang, G. Li, W. Wu, and L. Xie, “A practical EEG-
activation of the self-attention module is close to that in Fig. 8              based human-machine interface to online control an upper-limb assist
with 10 heads. The comparison indicates that both cases learn                   robot,” Frontiers Neurorobot., vol. 14, p. 32, Jul. 2020.
similar global features, resulting in similar decoding accuracy.            [7] B.-Y. Tsai, S. V. S. Diddi, L.-W. Ko, S.-J. Wang, C.-Y. Chang, and
                                                                                T.-P. Jung, “Development of an adaptive artifact subspace reconstruction
The slight difference in activation still needs to be addressed.                based on Hebbian/anti-Hebbian learning networks for enhancing BCI
    There are several more limitations. Firstly, we mainly                      performance,” IEEE Trans. Neural Netw. Learn. Syst., early access,
validate oscillatory EEG data such as motor imagery and                         Jun. 17, 2022, doi: 10.1109/TNNLS.2022.3174528.
                                                                            [8] K. K. Ang, Z. Y. Chin, C. Wang, C. Guan, and H. Zhang, “Filter bank
emotion, which lack stationary patterns as event-related                        common spatial pattern algorithm on BCI competition IV datasets 2a
potential (ERP) EEG data. Secondly, the parameter scale of                      and 2b,” Frontiers Neurosci., vol. 6, no. 1, p. 39, 2012.

---

SONG et al.: EEG CONFORMER: CONVOLUTIONAL TRANSFORMER FOR EEG DECODING AND VISUALIZATION                                                                    719

 [9] X. Chen, Y. Wang, S. Gao, T.-P. Jung, and X. Gao, “Filter bank canonical    [28] S. Sakhavi, C. Guan, and S. Yan, “Learning temporal information for
     correlation analysis for implementing a high-speed SSVEP-based brain–            brain–computer interface using convolutional neural networks,” IEEE
     computer interface,” J. Neural Eng., vol. 12, no. 4, Aug. 2015,                  Trans. Neural Netw. Learn. Syst., vol. 29, no. 11, pp. 5619–5629,
     Art. no. 046008.                                                                 Nov. 2018.
[10] C. Ieracitano, N. Mammone, A. Hussain, and F. C. Morabito,                  [29] X. Shan, J. Cao, S. Huo, L. Chen, P. G. Sarrigiannis, and Y.
     “A novel multi-modal machine learning based approach for automatic               Zhao, “Spatial–temporal graph convolutional network for Alzheimer
     classification of EEG recordings in dementia,” Neural Netw., vol. 123,           classification based on brain functional connectivity imaging of
     pp. 176–190, Mar. 2020.                                                          electroencephalogram,” Hum. Brain Mapping, vol. 43, no. 17,
[11] A. Bhattacharyya, L. Singh, and R. B. Pachori, “Fourier–Bessel                   pp. 5194–5209, Jun. 2022.
     series expansion based empirical wavelet transform for analysis of          [30] X. Hong et al., “Dynamic joint domain adaptation network for motor
     non-stationary signals,” Digit. Signal Process., vol. 78, pp. 185–196,           imagery classification,” IEEE Trans. Neural Syst. Rehabil. Eng., vol. 29,
     Jul. 2018.                                                                       pp. 556–565, 2021.
[12] A. Bhattacharyya and R. B. Pachori, “A multivariate approach                [31] W. Huang, W. Chang, G. Yan, Z. Yang, H. Luo, and H. Pei, “EEG-based
     for patient-specific EEG seizure detection using empirical wavelet               motor imagery classification using convolutional neural networks with
     transform,” IEEE Trans. Biomed. Eng., vol. 64, no. 9, pp. 2003–2015,             local reparameterization trick,” Expert Syst. Appl., vol. 187, Jan. 2022,
     Sep. 2017.                                                                       Art. no. 115968.
[13] X. Wu, W.-L. Zheng, Z. Li, and B.-L. Lu, “Investigating EEG-based           [32] A. M. Roy, “An efficient multi-scale CNN model with intrinsic
     functional connectivity patterns for multimodal emotion recognition,”            feature integration for motor imagery EEG subject classification in
     J. Neural Eng., vol. 19, no. 1, Feb. 2022, Art. no. 016012.                      brain-machine interfaces,” Biomed. Signal Process. Control, vol. 74,
[14] H. Göksu, “BCI oriented EEG analysis using log energy entropy of                 Apr. 2022, Art. no. 103496.
     wavelet packets,” Biomed. Signal Process. Control, vol. 44, pp. 101–109,    [33] A. Dosovitskiy et al., “An image is worth 16×16 words: Transformers
     Jul. 2018.                                                                       for image recognition at scale,” in Proc. Int. Conf. Learn. Represent.,
[15] K. He, X. Zhang, S. Ren, and J. Sun, “Deep residual learning for                 Mar. 2022, pp. 1–21.
     image recognition,” in Proc. IEEE Conf. Comput. Vis. Pattern Recognit.      [34] D. Kostas, S. Aroca-Ouellette, and F. Rudzicz, “BENDR: Using
     (CVPR), Jun. 2016, pp. 770–778.                                                  transformers and a contrastive self-supervised learning task to learn
[16] R. T. Schirrmeister et al., “Deep learning with convolutional neural             from massive amounts of EEG data,” Frontiers Hum. Neurosci., vol. 15,
     networks for EEG decoding and visualization: Convolutional neural                p. 253, Jun. 2021.
     networks in EEG analysis,” Hum. Brain Mapping, vol. 38, no. 11,             [35] J. Liu, L. Zhang, H. Wu, and H. Zhao, “Transformers for EEG emotion
     pp. 5391–5420, Nov. 2017.                                                        recognition,” Oct. 2021. [Online]. Available: https://arxiv.org/abs/
[17] V. J. Lawhern, A. J. Solon, N. R. Waytowich, S. M. Gordon, C. P. Hung,           2110.06553
     and B. J. Lance, “EEGNet: A compact convolutional neural network for        [36] W.-L. Zheng and B.-L. Lu, “Investigating critical frequency bands
     EEG-based brain–computer interfaces,” J. Neural Eng., vol. 15, no. 5,            and channels for EEG-based emotion recognition with deep neural
     Oct. 2018, Art. no. 056013.                                                      networks,” IEEE Trans. Auton. Mental Develop., vol. 7, no. 3,
                                                                                      pp. 162–175, Sep. 2015.
[18] S. Tortora, S. Ghidoni, C. Chisari, S. Micera, and F. Artoni,
                                                                                 [37] F. Lotte, “Signal processing approaches to minimize or suppress
     “Deep learning-based BCI for gait decoding from EEG with LSTM
                                                                                      calibration time in oscillatory activity-based brain–computer interfaces,”
     recurrent neural network,” J. Neural Eng., vol. 17, no. 4, Jul. 2020,
                                                                                      Proc. IEEE, vol. 103, no. 6, pp. 871–890, Jun. 2015.
     Art. no. 046011.
                                                                                 [38] R. Mane et al., “FBCNet: A multi-view convolutional neural
[19] A. Shoeibi et al., “Automatic diagnosis of schizophrenia in EEG signals          network for brain–computer interface,” Mar. 2021. [Online]. Available:
     using CNN-LSTM models,” Frontiers Neuroinform., vol. 15, Nov. 2021,              https://arxiv.org/abs/2104.01233
     Art. no. 777977.                                                            [39] H. Zhao, Q. Zheng, K. Ma, H. Li, and Y. Zheng, “Deep representation-
[20] A. Vaswani et al., “Attention is all you need,” in Proc. Adv. Neural Inf.        based domain adaptation for nonstationary EEG classification,” IEEE
     Process. Syst., vol. 30. Red Hook, NY, USA: Curran Associates, 2017,             Trans. Neural Netw. Learn. Syst., vol. 32, no. 2, pp. 535–545, Feb. 2021.
     pp. 1–11.                                                                   [40] W.-L. Zheng, J.-Y. Zhu, and B.-L. Lu, “Identifying stable patterns over
[21] J. Xie et al., “A transformer-based approach combining deep learning             time for emotion recognition from EEG,” IEEE Trans. Affect. Comput.,
     network and spatial–temporal information for raw EEG classification,”            vol. 10, no. 3, pp. 417–429, Jul. 2019.
     IEEE Trans. Neural Syst. Rehabil. Eng., vol. 30, pp. 2126–2136, 2022.       [41] T. Song, W. Zheng, P. Song, and Z. Cui, “EEG emotion recognition using
[22] Y. Song, X. Jia, L. Yang, and L. Xie, “Transformer-based spatial–                dynamical graph convolutional neural networks,” IEEE Trans. Affect.
     temporal feature learning for EEG decoding,” Jun. 2021. [Online].                Comput., vol. 11, no. 3, pp. 532–541, Jul. 2020.
     Available: https://arxiv.org/abs/2106.11170                                 [42] Y. Li, W. Zheng, L. Wang, Y. Zong, and Z. Cui, “From regional to global
[23] S. Bagchi and D. R. Bathula, “EEG-ConvTransformer for single-trial               brain: A novel hierarchical spatial–temporal neural network model for
     EEG-based visual stimulus classification,” Pattern Recognit., vol. 129,          EEG emotion recognition,” IEEE Trans. Affect. Comput., vol. 13, no. 2,
     Sep. 2022, Art. no. 108757.                                                      pp. 568–578, Apr. 2022.
[24] Y. Zheng, X. Zhao, and L. Yao, “Copula-based transformer in EEG to          [43] P. Zhong, D. Wang, and C. Miao, “EEG-based emotion recognition
     assess visual discomfort induced by stereoscopic 3D,” Biomed. Signal             using regularized graph neural networks,” IEEE Trans. Affect. Comput.,
     Process. Control, vol. 77, Aug. 2022, Art. no. 103803.                           vol. 13, no. 3, pp. 1290–1301, Jul. 2022.
[25] F. Lotte et al., “A review of classification algorithms for EEG-based       [44] L. van der Maaten and G. Hinton, “Visualizing data using t-SNE,”
     brain–computer interfaces: A 10 year update,” J. Neural Eng., vol. 15,           J. Mach. Learn. Res., vol. 9, pp. 2579–2605, Nov. 2008.
     no. 3, Jun. 2018, Art. no. 031005.                                          [45] R. R. Selvaraju, M. Cogswell, A. Das, R. Vedantam, D. Parikh, and
[26] P. V. and A. Bhattacharyya, “Human emotion recognition based on time–            D. Batra, “Grad-CAM: Visual explanations from deep networks via
     frequency analysis of multivariate EEG signal,” Knowl.-Based Syst.,              gradient-based localization,” in Proc. IEEE Int. Conf. Comput. Vis.
     vol. 238, Feb. 2022, Art. no. 107867.                                            (ICCV), Oct. 2017, pp. 618–626.
[27] A. Bhattacharyya, R. K. Tripathy, L. Garg, and R. B. Pachori,               [46] A. Schnitzler, S. Salenius, R. Salmelin, V. Jousmäki, and
     “A novel multivariate-multiscale approach for computing EEG spectral             R. Hari, “Involvement of primary motor cortex in motor imagery:
     and temporal complexity for human emotion recognition,” IEEE Sensors             A neuromagnetic study,” NeuroImage, vol. 6, no. 3, pp. 201–208,
     J., vol. 21, no. 3, pp. 3579–3591, Feb. 2021.                                    Oct. 1997.

---