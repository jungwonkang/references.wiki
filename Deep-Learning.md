## General
* **Deep learning**, Ian Goodfellow et al., 2016
  - Original (provides no PDF): http://www.deeplearningbook.org/
  - PDF version: https://github.com/janishar/mit-deep-learning-book-pdf

* **Deep learning for visual understanding** (in IEEE Signal Processing Magazine, 34(6) 2017, 35(1) 2018)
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
* **Deep MANTA**: **[Deep MANTA: A coarse-to-fine many-task network for joint 2d and 3d vehicle analysis from monocular image](https://arxiv.org/abs/1703.07570)**, F. Chabot et al., CVPR 2017
* **Deep3DBox**: **[3d bounding box estimation using deep learning and geometry](https://arxiv.org/abs/1612.00496)**, A. Mousavian et al., CVPR 2017
  - https://github.com/smallcorgi/3D-Deepbox
* **3DVP**: **[Data-driven 3d voxel patterns for object category recognition](http://cvgl.stanford.edu/papers/xiang_cvpr15_3dvp.pdf)**, Y. Xiang et al., CVPR 2015

### Vision + Lidar 3D object detection
* **[Multi-View 3D Object Detection Network for Autonomous Driving](https://arxiv.org/abs/1611.07759)**, X. Chen et al., CVPR 2017
* **AVOD**: **[Joint 3D Proposal Generation and Object Detection from View Aggregation](https://arxiv.org/abs/1712.02294)**, J. Ku et al., 2018.
  - https://github.com/kujason/avod
* **[Fusing Bird View LIDAR Point Cloud and Front View Camera Image for Deep Object Detection](https://arxiv.org/abs/1711.06703)**, Z. Wang et al., 2018.

### Etc
* **[Traffic-sign detection and classification in the wild](http://cg.cs.tsinghua.edu.cn/traffic-sign/)**, Z. Zhu et al, CVPR 2016
<br/>


## Segmentation
* **[A Review on Deep Learning Techniques Applied to Semantic Segmentation](https://arxiv.org/pdf/1704.06857.pdf)**, A. Garcia-Garcia et al., 2017
<br/>


## Point Cloud Classification
* **[Semantic3D.net: A new large-scale point cloud classification benchmark](https://arxiv.org/abs/1704.03847)**, T. Hackel, 2017
  - **[Large-Scale Point Cloud Classification Benchmark](http://www.semantic3d.net/)**
  - https://github.com/nsavinov/semantic3dnet

* **[Large-scale Point cloud segmentation with superpoint graphs](https://arxiv.org/abs/1711.09869)**, L. Landrieu et al., CVPR 2018
  - https://github.com/loicland/superpoint_graph
  - https://youtu.be/Ijr3kGSU_tU

* **[SnapNet: Unstructured point cloud semantic labeling using deep segmentation networks](https://blesaux.github.io/files/2017-11-10-aboulch-snapnet-CAG17.pdf)**, A. Boulch et al., Computer and Graphics 2017
  - https://github.com/aboulch/snapnet

* **[PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation](https://arxiv.org/abs/1612.00593)**, C. R. Qi et al., CVPR 2017
  - https://github.com/charlesq34/pointnet
  - http://stanford.edu/~rqi/pointnet/

* **[PointNet++: Deep Hierarchical Feature Learning on Point Sets in a Metric Space](https://arxiv.org/abs/1706.02413)**, C. R. Qi et al., NIPS 2017
  - https://github.com/charlesq34/pointnet2
  - http://stanford.edu/~rqi/pointnet2/

* **[Dynamic Graph CNN for Learning on Point Clouds](https://arxiv.org/abs/1801.07829)**, Y. Wang et al., 2018

* **[A Graph-CNN for 3D point cloud classification](http://mirlab.org/conference_papers/International_Conference/ICASSP%202018/pdfs/0006279.pdf)**, Y. Zhang et al., ICASSP, 2018
  - https://github.com/maggie0106/Graph-CNN-in-3D-Point-Cloud-Classification
<br/>


## Domain Adaptation
* **[Unsupervised domain adaptation by backpropagation](https://arxiv.org/pdf/1409.7495.pdf)**, Y. Ganin et al., 2015
  - **H-divergence theory**: [A theory of learning from different domains](http://www.alexkulesza.com/pubs/adapt_mlj10.pdf)

* **[Domain-Adversarial Training of Neural Network](http://jmlr.org/papers/volume17/15-239/15-239.pdf)**, Y. Ganin et al., 2016
    - **[Domain-Adversarial Neural Network in Tensorflow](https://github.com/pumpikano/tf-dann)**

* **[Domain Adaptive Faster R-CNN for Object Detection in the Wild](https://arxiv.org/abs/1803.03243)**, Y. Chen et al., CVPR 2018
<br/>


## Utility
* **[IMGAUG: python-based data augmentation library](https://github.com/aleju/imgaug)**
<br/>


## RNN


## GAN


## Reinforcement Learning


## Etc




