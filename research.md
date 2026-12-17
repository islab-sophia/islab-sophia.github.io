Intelligent Sensing Laboratory, Sophia University

[Home](index.md) |
[Research](research.md) |
[Publications](publications.md) |
[People](people.md) |
[GitHub](https://github.com/islab-sophia)

# Research

## 畳み込みニューラルネットワークにおける周辺予測パディングによる位置不変性の向上

**Improving Translation Invariance in Convolutional Neural Networks with Peripheral Prediction Padding**

Zero padding is often used in convolutional neural networks to prevent the feature map size from decreasing with each layer. However, recent studies have shown that zero padding promotes encoding of absolute positional information, which may adversely affect the performance of some tasks. In this work, a novel padding method called Peripheral Prediction Padding (PP-Pad) method is proposed, which enables end-to-end training of padding values suitable for each task instead of zero padding. Moreover, novel metrics to quantitatively evaluate the translation invariance of the model are presented. By evaluating with these metrics, it was confirmed that the proposed method achieved higher accuracy and translation invariance than the previous methods in a semantic segmentation task.

<img height="150" alt="image" src="https://github.com/user-attachments/assets/74d18684-ff7c-4c98-998a-73e395eb6025" />
<img height="150" alt="image" src="https://github.com/user-attachments/assets/b5aa2c88-b8ad-4316-897e-ceb9f9383c17" />

*Implementation of PP-Pad with convolutional layers (h_p×w_p=2×3)*

**References**

1. Kensuke Mukai and Takao Yamanaka, "Improving Translation Invariance in Convolutional Neural Networks with Peripheral Prediction Padding," International Conference on Image Processing (ICIP), 2023, Kuala Lumpur, Malaysia. [arXiv](https://arxiv.org/abs/2307.07725)

---

## 高さ情報を利用したNeRFの精度向上

**Improving NeRF with Height Data for Utilization of GIS Data**

Neural Radiance Fields (NeRF) has been applied to various tasks related to representations of 3D scenes. Most studies based on NeRF have focused on a small object, while a few studies have tried to reconstruct large-scale scenes although these methods tend to require large computational cost. For the application of NeRF to large-scale scenes, a method based on NeRF is proposed in this paper to effectively use height data which can be obtained from GIS (Geographic Information System). For this purpose, the scene space was divided into multiple objects and a background using the height data to represent them with separate neural networks. In addition, an adaptive sampling method is also proposed by using the height data. As a result, the accuracy of image rendering was improved with faster training speed.

<img height="150" alt="image" src="https://github.com/user-attachments/assets/ca43628a-d4ce-47e4-a34e-e728acc295b3" />

*Schematic of proposed method consisting of two techniques: Multiple Models (MM) and Adaptive Interval Sampling (AIS).*

<img height="150" alt="image" src="https://github.com/user-attachments/assets/d5484d65-f9e1-4d4d-997e-3acdf1ac3751" />

*Qualitative comparison with other methods in Legos dataset.*

**References**

1. Hinata Aoki and Takao Yamanaka, "Improving NeRF with Height Data for Utilization of GIS Data," International Conference on Image Processing (ICIP), 2023, Kuala Lumpur, Malaysia. [arXiv](https://arxiv.org/abs/2307.07729)

---

## 単一スナップ写真から全天球画像の生成

**Omni-Directional Image Generation from Single Snapshot Image**

通常のカメラで撮影したスナップ写真から全天球画像を生成する課題を提案し，その研究に取り組んでいる。この課題では，実際と全く同じ風景を再現するのではなく，スナップ写真を含むできる限り自然な全天球画像を生成することを目的としている。スナップ写真から全天球画像を生成できれば，VRやARのシステムをより手軽に構築できる。

本研究では，「自然な全天球画像」を，実際の全天球画像と区別のつかない画像として定義し，深層学習の一手法であるGenerative Adversarial Networks (GAN)を利用して全天球画像を生成している。

特に入力画像と対応した画像を生成できるconditional GAN (cGAN)を利用しているが，それをそのまま利用するのではなく，様々なシーンに対応するために，条件付き畳み込み層という構造を考えて，撮影された画像のシーンに依存した畳み込みフィルタを学習する手法を提案した(1)。その結果，単一のネットワークで24種類のシーンの全天球画像を生成できた。

<img height="150" alt="image" src="https://github.com/user-attachments/assets/fb11a1a0-04fc-4e21-948e-c426a8c6c2bd" />

*Concept of ODI generation system. This system can be used to generate ODI and extract snapshot images at arbitrary locations.*

<img height="150" alt="image" src="https://github.com/user-attachments/assets/1508d191-ffc6-421b-8e29-d5bc8450fcd4" />
<img height="150" alt="image" src="https://github.com/user-attachments/assets/050db276-a944-42d8-b6c1-61d80b91f9d3" />

*Structure of 2S-ODIS.*

**References**

1. Keisuke Okubo and Takao Yamanaka, “Omni-Directional Image Generation from Single Snapshot Image,” SMC2020. [arXiv](https://arxiv.org/abs/2010.05600) | [GitHub](https://github.com/keisuke-okb/class-conditioned-ODI-generator-pytorch)

2. Keisuke Okubo and Takao Yamanaka, "Omni-Directional Image Representation in GAN-based Image Generator," 電子情報通信学会PRMU研究会，オンライン，Oct. 2021.

3. 宮崎龍斗，田畠誠大，山中高夫，階層型全天球画像生成モデル，電子情報通信学会PRMU研究会，東京，Oct. 2022.

4. 中田敦也, 山中高夫, MLPMixerを用いた全天球画像生成, 第25回画像の認識・理解シンポジウム, 姫路, July 26-28, 2022.

5. Atsuya Nakata, Ryuto Miyazaki, and Takao Yamanaka, "Increasing diversity of omni-directional images generated from single image using cGAN based on MLPMixer," Asian Conference on Pattern Recognition (ACPR), 2023, Kitakyusyu, Japan. [arXiv](http://arxiv.org/abs/2309.08129) | [GitHub](https://github.com/islab-sophia/odigen-mlpmixer)

6. Atsuya Nakata and Takao Yamanaka, "2S-ODIS: Two-Stage Omni-Directional Image Synthesis by Geometric Distortion Correction," European Conference on Computer Vision (ECCV), 2024, Milano, Italy. [arXiv](https://arxiv.org/abs/2409.09969) | [GitHub](https://github.com/islab-sophia/2S-ODIS)

---

## 平面画像に対する顕著性マップ推定

**Saliency-map Estimation for Plane Images**

人が画像を見たときに視線の向きやすい場所を画像特徴量から推定する顕著性マップ推定課題において，平面画像に対して畳み込みニューラルネットワーク(DCNN)を用いた手法を研究している。

従来，DCNNを利用していないもの・利用したものを含め，様々な手法が提案されており，[MIT Saliency Benchmark](http://saliency.mit.edu)というウェブサイトで，各手法の性能を比較することができる。

我々は，図に示すようなネットワーク構造を使い，MainNetの部分に画像認識課題で高い精度を示しているDenseNetとDPN (Dual Path Networks)を利用して平面画像から顕著性マップを推定する手法を提案した(1, 2)。

MIT Saliency Benchmarkでは，8種類の評価指標で比較することができるが，図に示すように提案手法がいくつかの指標でトップの成績を示している（2018/10/24: 85モデル中）。

<img height="150" alt="image" src="https://github.com/user-attachments/assets/88d136f4-2416-48d5-9e4f-739e7f4a2ff0" />

*平面画像に対する顕著性マップ推定*

<img height="200" alt="image" src="https://github.com/user-attachments/assets/973baced-bc75-4ac2-84c9-208dbd3f1e26" />

[MIT Saliency Benchmark](http://saliency.mit.edu)

**References**

1. T. Oyama and T. Yamanaka, "Influence of Image Classification Accuracy on Saliency Map Estimation," CAAI Transactions on Intelligence Technology, vol. 3, issue 3, 2018, pp. 140-152. [arXiv](https://arxiv.org/abs/1807.10657) | [MIT Saliency Benchmark](http://saliency.mit.edu/results_mit300.html)

2. T. Oyama and T. Yamanaka, "Fully Convolutional DenseNet for Saliency-Map Prediction," ACPR2017. (Best Student Paper Award)

---

## 全天球画像に対する顕著性マップ推定

**Saliency-map Estimation for Omni-Directional Images**

平面画像に加えて，全天球画像に対する顕著性マップ推定の課題にも取り組んでいる。

図に示すように，全天球画像から複数のカメラ方向で平面画像を抽出し，平面画像用の顕著性マップ推定手法により得られた顕著性マップを再び全天球画像に統合する方法を利用した。

ここで，平面画像では，画像の中心に視線が集まりやすいセンターバイアスという現象が見られるが，全天球画像では，画像の中心ではなく水平線方向に視線が集まりやすい水平線バイアスという現象が知られている。

図の手法では，このバイアスの違いを考慮して，平面画像用のセンターバイアスを除去し，水平線バイアスを付加する手法を提案した (1, 2)。

その結果，これらのバイアスの違いを考慮していない従来手法に比べて，高い精度を得ることができた。また，画像の抽出枚数や抽出時の方向により推定精度が大きく変化することが分かった。

<img height="150" alt="image" src="https://github.com/user-attachments/assets/c2559f36-fcf5-469c-a88a-d958f9d8daac" />
<img height="200" alt="image" src="https://github.com/user-attachments/assets/26ee41a9-4c8a-424c-91fe-2e3fa1cd5cf6" />

*全天球画像の顕著性マップ推定*

**References**

1. T. Suzuki and T. Yamanaka, "Saliency Map Estimation for Omni-Directional Image Considering Prior Distributions," SMC2018. [arXiv](http://arxiv.org/abs/1807.06329)

2. 鈴木達哉，山中高夫，事前分布を考慮した全天球画像の顕著性マップ推定，PRMU2018.

3. Takao Yamanaka, Tatsuya Suzuki, Taiki Nobutsune, and Chenjunlin Wu, "Multi-Scale Estimation for Omni-Directional Saliency Maps Using Learnable Equator Bias," IEICE Transactions on Information and Systems, Vol. E106-D, No. 10, 2023, pp. 1723-1731. [IEICE](https://doi.org/10.1587/transinf.2023EDP7055) | [arXiv](http://arxiv.org/abs/2309.08139) | [GitHub](https://github.com/islab-sophia/odisal)

---

## 効率的に圧縮した顔画像から視線方向の推定

**Gaze Estimation from Efficiently Compressed Face Images**

顔画像からDCNNを用いて視線方向を推定する課題にも取り組んでいる。

従来法として顔画像からDCNNを利用した視線推定手法が提案されており，目の画像だけ利用した場合より顔全体を利用した方が推定精度が高いことが知られていた。

しかし，顔の中でも視線推定に対する重要度は場所によって異なっていると考えられるので，図に示すように，本研究では顔の部分に重要度(Importance map)を設定し，その重要度に従って効率的に圧縮して視線を推定する手法を提案した(1)。

その結果，同じ解像度の画像を入力とした場合，顔画像をそのまま利用するより，重要度によって効率的に圧縮した画像を利用した方が精度が高いことが分かった。

さらに，この重要度マップをデータから学習するために，図に示すように，新しくLearnable Pooling Module (LPM)という構造を提案し(2)，重要度を利用して圧縮した場合と近い精度を得ることができた。

<img height="150" alt="image" src="https://github.com/user-attachments/assets/5a80fdd3-4218-490e-b8b7-1891655e67f5" />

*効率的な画像圧縮による視線推定*

<img height="150" alt="image" src="https://github.com/user-attachments/assets/8c6442c8-e14e-49cb-bd1c-c2c3c6e1e3b5" />

*Learnable Pooling Moduleによる画像圧縮*

**References**

1. Reo Ogusu, Takao Yamanaka, "Estimating 2D gaze coordinates from efficiently compressed face images," PRMU2018.

2. Reo Ogusu, Takao Yamanaka, "LPM: Learnable Pooling Module for Efficient Full-Face Gaze Estimation," FG2019. [arXiv](http://arxiv.org/abs/1903.05761)
