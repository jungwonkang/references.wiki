## General
* **Deep learning**, Ian Goodfellow et al., 2016
  - Original (provides no PDF): http://www.deeplearningbook.org/
  - PDF version: https://github.com/janishar/mit-deep-learning-book-pdf

* **Deep learning for visual understanding** (in IEEE SPM, 34(6) 2017, 35(1) 2018)
  - Advanced deep-learning techniques for salient and category-specific object detection: a survey
  - Conditional random fields meet deep neural networks for semantic segmentation
    - Combining probabilistic graphical models with deep learning for structured prediction
  - Deep learning for image-to-text generation
  - Deep reinforcement learning: a brief survey
  - Deep-learning systems for domain adaptation in computer vision
    - Learning transferable feature representations
  - Generative adversarial networks: an overview
  - Recent advances in zero-shot recognition
    - Toward data-efficient understanding of visual content
  - The deep regression bayesian network and its applications
    - Probabilistic deep learning for computer vision
  - Weakly supervised learning with deep convolutional neural networks for semantic segmentation
    - Understanding semantic layout of images with minimum human supervision
<br/>


## Object Detection

### 2D bounding boxes
* **Yolo-v1**: **[You Only Look Once: unified, real-time object detection](https://arxiv.org/abs/1506.02640)**, J. Redmon et al., CVPR 2016
  - **[Bounding box object detectors: understanding YOLO](http://christopher5106.github.io/object/detectors/2017/08/10/bounding-box-object-detectors-understanding-yolo.html)**, C. Bourez.
* **Yolo-v2**: **[YOLO9000: better, faster, stronger](https://arxiv.org/abs/1612.08242)**, J. Redmon et al., CVPR 2017
  - **[Darkflow - tensorflow version of darknet](https://github.com/thtrieu/darkflow)**
* **Yolo-v3**: **[YOLOv3: an incremental improvement](https://pjreddie.com/media/files/papers/YOLOv3.pdf)**, J. Redmon et al., Tech Report, 2018

### 2D object detection benchmark
* **[Speed/accuracy trade-offs for modern convolutional object detectors](https://arxiv.org/pdf/1611.10012.pdf)**, J. Huang, et al., CVPR 2017

### Monocular 3D object detection
* **Mono3D**: **[Monocular 3D object detection for autonomous driving](https://www.cs.toronto.edu/~urtasun/publications/chen_etal_cvpr16.pdf)**, X. Chen et al., CVPR 2016
* **[Deep MANTA: A coarse-to-fine many-task network for joint 2d and 3d vehicle analysis from monocular image](https://arxiv.org/abs/1703.07570)**, F. Chabot et al., CVPR 2017
* **Deep3DBox**: **[3d bounding box estimation using deep learning and geometry](https://arxiv.org/abs/1612.00496)**, A. Mousavian et al., CVPR 2017
  - https://github.com/smallcorgi/3D-Deepbox
* **3DVP**: **[Data-driven 3d voxel patterns for object category recognition](http://cvgl.stanford.edu/papers/xiang_cvpr15_3dvp.pdf)**, Y. Xiang et al., CVPR 2015

### LiDAR 3D object detection
* **[Multi-view 3D object detection network for autonomous driving](https://arxiv.org/abs/1611.07759)**, X. Chen et al., CVPR 2017
* **AVOD**: **[Joint 3D proposal generation and object detection from view aggregation](https://arxiv.org/abs/1712.02294)**, J. Ku et al., 2018
  - https://github.com/kujason/avod
* **[Fusing bird view LIDAR point cloud and front view camera image for deep object detection](https://arxiv.org/abs/1711.06703)**, Z. Wang et al., 2018
* **[Squeezeseg: convolutional neural nets with recurrent CRF for real-time road-object segmentation from 3d lidar point cloud](https://arxiv.org/pdf/1710.07368.pdf)**, B. Wu et al., 2017
  - https://github.com/BichenWuUCB/SqueezeSeg


### Object detectors (Thanks to Mr. Moon)
1st stage methods without anchors
  - OverFeat(2013, https://arxiv.org/abs/1312.6229)
  - MultiBox(2014, https://arxiv.org/abs/1312.2249)
  - DenseBox(2015, https://arxiv.org/abs/1509.04874)
  - YOLO(2015, https://arxiv.org/abs/1506.02640)
  - UnitBox(2016, https://arxiv.org/abs/1608.01471)
  - EAST(2017, https://arxiv.org/abs/1704.03155)
  - SFace(2018, https://arxiv.org/abs/1804.06559)

1st stage methods with anchors
  - SSD(2015, https://arxiv.org/abs/1512.02325)
  - YOLOv2(=YOLO9000, 2016, https://arxiv.org/abs/1612.08242)
  - DSSD(2017, https://arxiv.org/abs/1701.06659)
  - RON(2017, https://arxiv.org/abs/1707.01691)
  - RetinaNet(2017, https://arxiv.org/abs/1708.02002)
  - YOLOv3(2018, https://arxiv.org/abs/1804.02767)

2nd stage methods
  - RCNN(2014, https://arxiv.org/abs/1311.2524v5)
  - Fast RCNN(2015, https://arxiv.org/abs/1504.08083)
  - Faster RCNN(2015, https://arxiv.org/abs/1506.01497)
  - RFCN(2016, https://arxiv.org/abs/1605.06409)
  - Light-Head RCNN(2017, https://arxiv.org/abs/1711.07264)
  - FPN(2017, https://arxiv.org/abs/1612.03144)
  - Mask RCNN(2017, https://arxiv.org/abs/1703.06870)
  - RFCN++(2018, https://www.aaai.org/…/index.p…/AAAI/AAAI18/paper/view/16463)
  - MegDet(2018, https://arxiv.org/abs/1711.07240)
  - DetNet(2018, https://arxiv.org/abs/1804.06215)
<br/>


### Etc
* **[Traffic-sign detection and classification in the wild](http://cg.cs.tsinghua.edu.cn/traffic-sign/)**, Z. Zhu et al, CVPR 2016
* **[EAST: an efficient and accurate scene text detector](https://github.com/argman/EAST)**
<br/>


## Segmentation
* **[A review on deep learning techniques applied to semantic segmentation](https://arxiv.org/pdf/1704.06857.pdf)**, A. Garcia-Garcia et al., 2017
<br/>


## Point Cloud Classification
* **[Semantic3D.net: A new large-scale point cloud classification benchmark](https://arxiv.org/abs/1704.03847)**, T. Hackel et al., 2017
  - **[Large-scale point cloud classification benchmark](http://www.semantic3d.net/)**
  - https://github.com/nsavinov/semantic3dnet

* **[Large-scale point cloud segmentation with superpoint graphs](https://arxiv.org/abs/1711.09869)**, L. Landrieu et al., CVPR 2018
  - https://github.com/loicland/superpoint_graph
  - https://youtu.be/Ijr3kGSU_tU

* **[SnapNet: Unstructured point cloud semantic labeling using deep segmentation networks](https://blesaux.github.io/files/2017-11-10-aboulch-snapnet-CAG17.pdf)**, A. Boulch et al., Computer and Graphics 2017
  - https://github.com/aboulch/snapnet

* **[PointNet: Deep learning on point sets for 3D classification and segmentation](https://arxiv.org/abs/1612.00593)**, C. R. Qi et al., CVPR 2017
  - https://github.com/charlesq34/pointnet
  - http://stanford.edu/~rqi/pointnet/

* **[PointNet++: Deep hierarchical feature learning on point sets in a metric space](https://arxiv.org/abs/1706.02413)**, C. R. Qi et al., NIPS 2017
  - https://github.com/charlesq34/pointnet2
  - http://stanford.edu/~rqi/pointnet2/

* **[Dynamic graph CNN for learning on point clouds](https://arxiv.org/abs/1801.07829)**, Y. Wang et al., 2018

* **[A graph-CNN for 3D point cloud classification](http://mirlab.org/conference_papers/International_Conference/ICASSP%202018/pdfs/0006279.pdf)**, Y. Zhang et al., ICASSP, 2018
  - https://github.com/maggie0106/Graph-CNN-in-3D-Point-Cloud-Classification
<br/>


## Domain Adaptation
* **[Unsupervised domain adaptation by backpropagation](https://arxiv.org/pdf/1409.7495.pdf)**, Y. Ganin et al., 2015
  - **H-divergence theory**: **[A theory of learning from different domains](http://www.alexkulesza.com/pubs/adapt_mlj10.pdf)**

* **[Domain-adversarial training of neural network](http://jmlr.org/papers/volume17/15-239/15-239.pdf)**, Y. Ganin et al., 2016
    - **[Domain-adversarial neural network in tensorflow](https://github.com/pumpikano/tf-dann)**

* **[Domain adaptive faster R-CNN for object detection in the wild](https://arxiv.org/abs/1803.03243)**, Y. Chen et al., CVPR 2018
<br/>


## Utility
* **[Imgaug: python-based data augmentation library](https://github.com/aleju/imgaug)**
<br/>


## RNN
* **[Understanding LSTM networks (by Colah)](http://colah.github.io/posts/2015-08-Understanding-LSTMs/)**
* **[LSTM (in Korean)](https://youtu.be/bX6GLbpw-A4)**
<br/>


## GAN
* [BEGAN: Boundary Equilibrium Generative Adversarial Networks](https://github.com/YBIGTA/Deep_learning/blob/master/GAN/2017-09-23-BEGAN-review.markdown)
* [All about the GANs](https://hollobit.github.io/All-About-the-GAN/)
* [GAN Lab - Play with GANs in your browser!](https://poloclub.github.io/ganlab/)
* [GAN을 이용한 Image to Image Translation: Pix2Pix, CycleGAN, DiscoGAN](https://taeoh-kim.github.io/blog/gan%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-image-to-image-translation-pix2pix-cyclegan-discogan/)
<br/>


## Reinforcement Learning
* [Reinforcement Learning: a comprehensive introduction [Part 0]](https://www.lpalmieri.com/posts/rl-introduction-00/)
<br/>


## Personal
* [Hwalsuk Lee (in Naver)](https://github.com/hwalsuklee)
* [Taehoon Kim (in OpenAI)](https://carpedm20.github.io/)
* [Yunjey Choi](https://github.com/yunjey/StarGAN)
* [Sanja Fidler](https://www.cs.utoronto.ca/~fidler/)
* [Raquel Urtasun](http://www.cs.toronto.edu/~urtasun/)
* [Shenlong Wang](http://www.cs.toronto.edu/~slwang/)
<br/>


## Videos
* CVPR 2017 tutorial: deep learning for objects and scenes
  - [Part 1](https://youtu.be/jHv37mKAhV4)
  - [Part 2](https://youtu.be/pK6XAk95kUY)

* [Unsupervised Pixel-Level Domain Adaptation With Generative Adversarial Networks](https://youtu.be/VhsTrWPvjcA)

* [Tutorial on Generative adversarial networks - Domain Adversarial Learning](https://youtu.be/uUUvieVxCMs)

* [Tutorial on Generative adversarial networks - GANs as Learned Loss Functions](https://youtu.be/eHQglSbS1zM)

* [Lesson 12: Deep Learning Part 2 2018 - Generative Adversarial Networks (GANs)](https://youtu.be/ondivPiwQho)

* [CS231n: Convolutional Neural Networks for Visual Recognition](http://cs231n.stanford.edu/)
  - [2017 Lecture Videos](https://www.youtube.com/playlist?list=PL3FW7Lu3i5JvHM8ljYj-zLfQRF3EO8sYv)
  - [Schedule and Syllabus](http://cs231n.stanford.edu/2017/syllabus)
  - [Course Notes](http://cs231n.github.io/)
<br/>

## Etc
* [Graph-neural-networks](https://github.com/SeongokRyu/Graph-neural-networks)

* [Uber ATG](https://www.uber.com/info/atg/)
<br/>
