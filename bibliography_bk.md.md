# TOC

-   [First person body pose estimation](#first-person-body-pose-estimation)
-   [Hand detection](#hand-detection)
-   [Object affordances](#object-affordances)
-   [Object discovery](#object-discovery)
-   [Motion clustering](#motion-clustering)
-   [Action Recognition](#action-recognition)

## First person body pose estimation

##### You2Me: Inferring Body Pose in Egocentric Video via First and Second Person Interactions, ArXiv'19 [{notes}](1904.09882.md) [{paper}](https://arxiv.org/abs/1904.09882) [{project page}](http://vision.cs.utexas.edu/projects/you2me/) [{missing dataset?}]()

_Evonne Ng, Donglai Xiang, Hanbyul Joo, Kristen Grauman_

##### Seeing Invisible Poses: Estimating 3D Body Pose from Egocentric Video, CVPR'17 [{notes}](1603.07763.md) [{paper}](https://arxiv.org/abs/1603.07763) [{project page}](http://www.hao-jiang.net/egopose/index.html) [{code.gz}](http://www.hao-jiang.net/code/egopose/ego_pose_code.tar.gz) [{dataset.zip}](http://www.hao-jiang.net/data/egopose_data.zip)

_Hao Jiang, Kristen Grauman_

<details><summary> hand-crafted and neural-network feature based ego-pose estimation</summary>
 <ul>
   <li>Introduces task of estimating full ego-pose when joints are not necessarily visible </li>
   <li> Small synchronized 1st + 3d person dataset</li>
  </ul>
  </details>

##### 3D ego-pose estimation via imitation learning. ECCV'18 [{paper}](http://openaccess.thecvf.com/content_ECCV_2018/papers/Ye_Yuan_3D_Ego-Pose_Estimation_ECCV_2018_paper.pdf)

_Ye Yuan and Kris Kitani_

<details><summary>Relevant and looks worth the read !</summary>
<ul>
  <li>Also relevant related work for learning in simulation. </li>
  <li> Evaluates quantitatively on synthetic sequences </li>
  </ul>
</details>

##### Motion Capture from Body-Mounted Cameras, SIGGRAPH'11 [{paper}](https://s3-us-west-1.amazonaws.com/disneyresearch/wp-content/uploads/20140403202127/Project_MoCapBodyMountCams_SIGGRAPH2011_paper.pdf) [{project page}](https://la.disneyresearch.com/publication/motion-capture-from-body-mounted-cameras/)

_Takaaki Shiratori, Hyun Soo Park, Leonid Sigal, Yaser Sheikh, Jessica Hodgins_

<details><summary> SFM from joint-attached wearable cameras </summary>
"Uses structure from motion (SfM) to reconstruct the 3D location of 16 body mounted cameras placed on a person’s
joints."
</details>

## Hand detection

##### Analysis of the hands in egocentric vision: A survey, ArXiv'19 [paper](https://arxiv.org/pdf/1912.10867.pdf)

_Andrea Bandini, Jose Zariffa_

Extensive survey with **recent** list of datasets with hand annotations

##### Contextual Attention for Hand Detection in the Wild, ICCV'19 [{notes}](1904.04882.md) [{paper}](http://openaccess.thecvf.com/content_ICCV_2019/papers/Narasimhaswamy_Contextual_Attention_for_Hand_Detection_in_the_Wild_ICCV_2019_paper.pdf) [{project page}](https://www3.cs.stonybrook.edu/~cvl/projects/hand_det_attention/) [{code, Keras}](https://github.com/SupreethN/Hand-CNN)

_Supreeth Narasimhaswamy†, Zhengwei Wei†, Yang Wang, Justin Zhang, Minh Hoai_

<details><summary> Details </summary>

-   No left-right hands annotations, but general 2D orientation annotation
-   Most benefits seem to come from introduced datasets

</details>

##### Analysis of Hand Segmentation in the Wild, CVPR'19 [{paper}](https://arxiv.org/abs/1803.03317) [{code, Matlab}](https://github.com/aurooj/Hand-Segmentation-in-the-Wild)

_Aisha Urooj Khan, Ali Borji_

##### Pixel-level Hand Detection for Ego-centric Videos, CVPR'13 [{paper}](https://www.cv-foundation.org/openaccess/content_cvpr_2013/papers/Li_Pixel-Level_Hand_Detection_2013_CVPR_paper.pdf)

_Cheng Li, Kris Kitani_

## Object affordances

##### Grounded Human-Object Interaction Hotspots from Video, ICCV'19 [{notes}](1812.04558.md) [{paper}](https://arxiv.org/abs/1812.04558) [{project page}](http://vision.cs.utexas.edu/projects/interaction-hotspots/) [{code PyTorch}](https://github.com/Tushar-N/interaction-hotspots)

_Tushar Nagarajan, Christoph Feichtenhofer, Kristen Grauman_

##### Generating 3D People in Scenes without People, ArXiv'19 [{paper}](https://arxiv.org/abs/1912.02923) [{notes}](bibliography/1912.02923.md)

_Yan Zhang, Mohamed Hassan† Heiko Neumann, Michael J. Black, Siyu Tang_

##### Putting Humans in a Scene: Learning Affordance in 3D Indoor Environments, CVPR'19 [{paper}](https://arxiv.org/abs/1903.05690) [{notes}](1903.05690.md)

_Xueting Li, Sifei Liu, Kihwan Kim, Xiaolong Wang, Ming-Hsuan Yang, and Jan
Kautz_

##### EGO-TOPO: Environment Affordances from Egocentric Video, ArXiv'20 [{project page}](http://vision.cs.utexas.edu/projects/ego-topo/) [{paper}](https://arxiv.org/abs/2001.04583) [{notes}](bibliography/2001.04583.md)

_Tushar Nagarajan, Yanghao Li, Christoph Feichtenhofer, Kristen Grauman_

## Object manipulation

##### Learning a Generative Model for Multi-Step Human–Object Interactions from Videos, Eurographics'19, [{paper}](http://www.vovakim.com/papers/19_EG_FnInteract.pdf) [{video}](https://www.youtube.com/watch?v=WgpPalA2RzA)

_He Wang1, Sören Pirk1, Ersin Yumer, Vladimir G. Kim, Ozan Sener, Srinath
Sridhar, and Leonidas J. Guibas_

##### Video-based Hand Manipulation Capture Through Composite Motion Control, SIGGRAPH'13 [{paper}](http://faculty.cs.tamu.edu/jchai/projects/sig13-hand/hand-capture.pdf) [{video}](https://www.youtube.com/watch?v=oiU4JwUcQnU)

_Yangang Wang, Jianyuan Min. Jianjie Zhang† Yebin Liu, Feng Xu, Qionghai Dai,
Jinxiang Chai_

## Object discovery

##### Object Discovery in Videos as Foreground Motion Clustering, CVPR19 [{paper}](https://arxiv.org/pdf/1812.02772.pdf) [{poster}](http://chrisdxie.github.io/posters/Object_Discovery_Poster.pdf) [{notes}](1812.02772.md)

_Christopher Xie, Yu Xiang, Zaid Harchaoui, Dieter Fox_

##### Next-Active-Object prediction from Egocentric Videos, JVCI'17 [{paper}](https://arxiv.org/abs/1904.05250) [{project page}](https://iplab.dmi.unict.it/NextActiveObjectPrediction/)

_Antonino Furnari, Sebastiano Battiato, Kristen Grauman, Giovanni Maria
Farinella_

##### Figure-Ground Segmentation Improves Handled Object Recognition in Egocentric Video, CVPR'10 [{paper}](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.185.2967&rep=rep1&type=pdf)

_Xiaofeng Ren, Chunhui Gu_

## Manipulation generation

##### [paper](https://github.com/sebastianstarke/AI4Animation//blob/master/Media/SIGGRAPH_Asia_2019/Paper.pdf)

##### An Example-Based Motion Synthesis Technique for Locomotion and Object Manipulation, SIGGRAPH'12 [{paper}](http://www.arishapiro.com/reach_i3d.pdf) [{video}](https://www.youtube.com/watch?v=MQBRU2aZ2Rw)

_Andrew W. Feng, Yuyu Xu, Ari Shapiro_

##### Task-based Locomotion, TOG'16 [{project page}](https://www.cs.ubc.ca/~van/papers/2016-TOG-taskBasedLocomotion/index.html) [{paper}](https://www.cs.ubc.ca/~van/papers/2016-TOG-taskBasedLocomotion/2016-TOG-taskBasedLocomotion.pdf)

_Shailen Agrawal, Michiel van de Panne_

##### Data-Driven Animation of Hand-Object Interactions, Conference on Automatic Face and Gesture Recognition'11 [paper](http://files.is.tue.mpg.de/jgall/download/jgall_animhandobject_fg11.pdf) [video](http://files.is.tue.mpg.de/jgall/projects/handanimation/movies/virtual_tilt.avi)

_Henning Hamer, Jürgen Gall, Raquel Urtasun , Luc van Gool_

## Motion clustering

##### Convolutional Sequence Generation for Skeleton-Based Action Synthesis, ICCV'19 [{paper}](http://yjxiong.me/papers/iccv19csgn.pdf) [{code}](https://github.com/yysijie/CSGN)

_Sijie Yan, Zhizhong Li, Yuanjun Xiong, Dahua Lin_

##### Learning Trajectory Dependencies for Human Motion Prediction, ICCV'19 [{paper}](https://arxiv.org/pdf/1908.05436v2.pdf) [{code}](https://github.com/wei-mao-2019/LearnTrajDep)[{notes}](1908.05436.md)

_Wei Mao1, Miaomiao Liu, Mathieu Salzmann, Hongdong Li_

<details><summary> Details </summary>

-   graph convolutions on DCT (discrete cosine transform) coefficients
-   DCT equiv trajectory ? Why ? (speed of motion is not abstracted I think ?)

</details>

##### Graph Embedded Pose Clustering for Anomaly Detection, ArXiv'19 [{paper}](https://arxiv.org/pdf/1912.11850.pdf) [{code}](https://github.com/amirmk89/gepc)

_Amir Markovitz, Gilad Sharir, Itamar Friedman, Lihi Zelnik-Manor, and Shai
Avidan_

##### Efficient Unsupervised Temporal Segmentation of Motion Data, TPAMI'15 (?) [{paper}](https://arxiv.org/pdf/1510.06595.pdf)

_Bjorn Krüger, Anna Vögele, Tobias Willig, Angela Yao, Reinhard Klein_

##### Metric Learning from Poses for Temporal Clustering of Human Motion, BMVC'12 [{paper}](https://www.is.mpg.de/uploads_file/attachment/attachment/75/jgall_learnmetricpose_bmvc12.pdf)

_Adolfo López-Méndez, Juergen Gall, Josep R. Casas, Luc van Gool_

##### Human Motion Analysis with Deep Metric Learning, ECCV'18 [{paper}](http://openaccess.thecvf.com/content_ECCV_2018/html/HUSEYIN_COSKUN_Human_Motion_Analysis_ECCV_2018_paper.html) [{non official code}](https://github.com/xrenaa/Human-Motion-Analysis-with-Deep-Metric-Learning) [{ArXiv}](https://arxiv.org/abs/1807.11176) [{notes}](1807.11176.md)

_Huseyin Coskun, David Joseph Tan, Sailesh Conjeti, Nassir Navab, Federico
Tombari_

##### Human Motion Prediction via Spatio-Temporal Inpainting, ICCV'19 [{paper}](http://openaccess.thecvf.com/content_ICCV_2019/html/Hernandez_Human_Motion_Prediction_via_Spatio-Temporal_Inpainting_ICCV_2019_paper.html) [{ArXiv}](https://arxiv.org/abs/1812.05478) <!-- [{notes}](1812.05478.md) -->

_Alejandro Hernandez, Jurgen Gall, Francesc Moreno-Noguer_

##### Structured Prediction Helps 3D Human Motion Modelling, ICCV'19 [{project page}](https://ait.ethz.ch/projects/2019/spl/) [{paper}](https://ait.ethz.ch/projects/2019/spl/downloads/spl_iccv19.pdf) [{code}](https://github.com/eth-ait/spl) [{notes}](1910.09070.md)

_Emre Aksan, Manuel Kaufmann, Otmar Hilliges_

##### Human Motion Anticipation with Symbolic Label, ArXiv'19 [{paper}](https://arxiv.org/pdf/1912.06079.pdf)

_Julian Tanke, Andreas Weber, Jurgen Gall_,

##### Action Recognition Based on Joint Trajectory Maps Using Convolutional Neural Networks, ACM Multimedia'16 [{paper}](https://arxiv.org/abs/1611.02447)

_Pichao Wang, Zhaoyang Li, Yonghong Hou, Wanqing Li_

<details><summary> Details </summary>

-   temopral color-encoding of trajectories

</details>

##### Imitation Learning for Human Pose Prediction, ICCV'19 [{paper}]

(http://openaccess.thecvf.com/content_ICCV_2019/papers/Wang_Imitation_Learning_for_Human_Pose_Prediction_ICCV_2019_paper.pdf)
[{poster}](https://web.stanford.edu/~eadeli/publications/posters/ICCV%202019%20Poster_01.pdf)

_Borui Wang, Ehsan Adeli, Hsu-kuang Chiu, De-An Huang, Juan Carlos Niebles_

<details><summary> Details </summary>

-   Report mean angle errors over different time spans

</details>

##### DLow: Diversifying Latent Flows for Diverse Human Motion Prediction [{paper}](https://arxiv.org/pdf/2003.08386.pdf)

_Ye Yuan, Kris Kitani_

## Action recognition

### Skeleton-based

[awesome skeleton-based action recognition](https://niais.github.io/Awesome-Skeleton-based-Action-Recognition/)

##### Two-Stream Adaptive Graph Convolutional Networks for Skeleton-Based Action Recognition, CVPR'19, [{paper}](https://arxiv.org/pdf/1805.07694.pdf) [{code}](https://github.com/lshiwjx/2s-AGCN) [{notes}](1805.07694.md)

_Lei Shi, Yifan Zhang, Jian Cheng, Hanq Lu_

##### Bayesian Hierarchical Dynamic Model for Human Action Recognition, CVPR'19 [{paper}](http://openaccess.thecvf.com/content_CVPR_2019/papers/Zhao_Bayesian_Hierarchical_Dynamic_Model_for_Human_Action_Recognition_CVPR_2019_paper.pdf) [{matlab code}](https://github.com/rort1989/HDM) [{bib, supp}](http://openaccess.thecvf.com/content_CVPR_2019/html/Zhao_Bayesian_Hierarchical_Dynamic_Model_for_Human_Action_Recognition_CVPR_2019_paper.html

_Rui Zhao, Wanru Xu, Hui Su and Qiang Ji_

##### Graph Embedded Pose Clustering for Anomaly Detection, ArXiv'19, [{paper}](https://arxiv.org/abs/1912.11850) [{code}](https://github.com/amirmk89/gepc)

_Amir Markovitz, Gilad Sharir, Itamar Friedman, Lihi Zelnik-Manor, Shai Avidan_

##### Efficient Temporal Sequence Comparison and Classification using Gram Matrix Embeddings On a Riemannian Manifold, CVPR'16 [{paper}](http://openaccess.thecvf.com/content_cvpr_2016/papers/Zhang_Efficient_Temporal_Sequence_CVPR_2016_paper.pdf) [{matlab code}](https://github.com/fdsa1860/GramRiemannian) [{project page}](http://robustsystems.coe.neu.edu/sites/robustsystems.coe.neu.edu/files/systems/projectpages/cvpr16gram.html)

_Xikang Zhang, Yin Wang, Mengran Gou, Mario Sznaier, Octavia Camps_

<details><summary> Details </summary>

-   Use velocities
-   No DTW

</details>

### Ego-centric

##### Fine-Grained Action Retrieval through Multiple Parts-of-Speech Embeddings, ICCV'19 [{project page}](https://mwray.github.io/FGAR/) [{paper}](https://arxiv.org/abs/1908.03477) [{notes}](bibliography/1908.03477.md)

_Michael Wray, Diane Larlus, Gabriela Csurka, Dima Damen_

##### Learning Visual Actions Using Multiple Verb-Only Labels, BMVC'19 [{paper}](https://arxiv.org/abs/1907.11117) [{notes}](1907.11117.md)

_Michael Wray, Dima Damen_

<details><summary> Details </summary>

-   Special focus on open actions, which are differently visually encoded

</details>

#### Evaluates on Epic

split                   | s1 verb | s2 verb | s1 noun | s2 noun
----------------------- | ------- | ------- | ------- | -------
AVSlowFast              | 65.7    | 55.8    | 46.4    | 32.7
EPIC-Fusion             | 64.8    | 52.7    | 46.0    | 27.9
LeaderBoard GT-WISC-MPI | 68.51   | 60.05   | 49.96   | 38.14

##### EPIC-Fusion: Audio-Visual Temporal Binding for Egocentric Action Recognition ICCV'19 [{paper}](https://arxiv.org/abs/1908.08498) [{code (PyTorch)}](https://github.com/ekazakos/temporal-binding-network) [{project page}](https://ekazakos.github.io/TBN/)

_Evangelos Kazakos, Arsha Nagrani, Andrew Zisserman, Dima Damen_

##### Audiovisual SlowFast Networks for Video Recognition, ArXiv'20 [{paper}](https://arxiv.org/abs/2001.08740) [{code soon}](https://github.com/facebookresearch/SlowFast)

_Fanyi Xiao, Yong Jae Lee, Kristen Grauman, Jitendra Malik, Christoph
Feichtenhofer_

##### LSTA: Long Short-Term Attention for Egocentric Action Recognition, CVPR'19 [{paper}](http://openaccess.thecvf.com/content_CVPR_2019/papers/Sudhakaran_LSTA_Long_Short-Term_Attention_for_Egocentric_Action_Recognition_CVPR_2019_paper.pdf)

_Swathikiran Sudhakaran, Sergio Escalera, Oswald Lanz, Bruno Kessler_

### Action recognition

##### Video Action Transformer Network, CVPR'19 [{paper}](https://arxiv.org/pdf/1812.02707.pdf) [{project page}](https://rohitgirdhar.github.io/ActionTransformer/)

_Rohit Girdhar, Joao Carreira, Carl Doersch, Andrew Zisserman_
