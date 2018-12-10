## 2D Object Detection

### Survey/Benchmark
* **[Speed/accuracy trade-offs for modern convolutional object detectors](https://arxiv.org/pdf/1611.10012.pdf)**, J. Huang, et al., CVPR 2017

* **[Computer Vision for Autonomous Vehicles_Problems, Datasets and State-of-the-Art](https://arxiv.org/abs/1704.05519)**

### Yolo
* **Yolo-v1**: **[You Only Look Once: unified, real-time object detection](https://arxiv.org/abs/1506.02640)**, J. Redmon et al., CVPR 2016
  - **[Bounding box object detectors: understanding YOLO](http://christopher5106.github.io/object/detectors/2017/08/10/bounding-box-object-detectors-understanding-yolo.html)**, C. Bourez.
* **Yolo-v2**: **[YOLO9000: better, faster, stronger](https://arxiv.org/abs/1612.08242)**, J. Redmon et al., CVPR 2017
  - **[Darkflow - tensorflow version of darknet](https://github.com/thtrieu/darkflow)**
* **Yolo-v3**: **[YOLOv3: an incremental improvement](https://pjreddie.com/media/files/papers/YOLOv3.pdf)**, J. Redmon et al., Tech Report, 2018


### 1st stage methods without anchors (Thanks to Mr. Moon)
  - OverFeat, 2013, https://arxiv.org/abs/1312.6229
  - MultiBox, 2014, https://arxiv.org/abs/1312.2249
  - DenseBox, 2015, https://arxiv.org/abs/1509.04874
  - YOLO, 2015, https://arxiv.org/abs/1506.02640
  - UnitBox, 2016, https://arxiv.org/abs/1608.01471
  - EAST, 2017, https://arxiv.org/abs/1704.03155, https://github.com/argman/EAST
  - SFace, 2018, https://arxiv.org/abs/1804.06559

### 1st stage methods with anchors
  - SSD, 2015, https://arxiv.org/abs/1512.02325
  - YOLOv2, 2016, https://arxiv.org/abs/1612.08242
  - DSSD, 2017, https://arxiv.org/abs/1701.06659
  - RON, 2017, https://arxiv.org/abs/1707.01691
  - RetinaNet, 2017, https://arxiv.org/abs/1708.02002
  - YOLOv3, 2018, https://arxiv.org/abs/1804.02767

### 2nd stage methods
  - RCNN, 2014, https://arxiv.org/abs/1311.2524v5
  - Fast RCNN, 2015, https://arxiv.org/abs/1504.08083
  - Faster RCNN, 2015, https://arxiv.org/abs/1506.01497
  - RFCN, 2016, https://arxiv.org/abs/1605.06409
  - Light-Head RCNN, 2017, https://arxiv.org/abs/1711.07264
  - FPN, 2017, https://arxiv.org/abs/1612.03144
  - Mask RCNN, 2017, https://arxiv.org/abs/1703.06870
  - RFCN++, 2018, http://www.skicyyu.org/Paper/RFCN_plus_plus.pdf
  - MegDet, 2018, https://arxiv.org/abs/1711.07240
  - DetNet, 2018, https://arxiv.org/abs/1804.06215

### Monocular 3D object detection
* **Mono3D**: **[Monocular 3D object detection for autonomous driving](https://www.cs.toronto.edu/~urtasun/publications/chen_etal_cvpr16.pdf)**, X. Chen et al., CVPR 2016
* **[Deep MANTA: A coarse-to-fine many-task network for joint 2d and 3d vehicle analysis from monocular image](https://arxiv.org/abs/1703.07570)**, F. Chabot et al., CVPR 2017
* **Deep3DBox**: **[3d bounding box estimation using deep learning and geometry](https://arxiv.org/abs/1612.00496)**, A. Mousavian et al., CVPR 2017
  - https://github.com/smallcorgi/3D-Deepbox
* **3DVP**: **[Data-driven 3d voxel patterns for object category recognition](http://cvgl.stanford.edu/papers/xiang_cvpr15_3dvp.pdf)**, Y. Xiang et al., CVPR 2015

### Etc
* [Tutorials of object detection using deep learning](https://hoya012.github.io/?fbclid=IwAR195hKkUBDQMZroXy0vRrCGgoaC1d6xqSgpc4XxntFO9yuYvCibYUc8p-g)

* [A paper list of object detection using deep learning](https://github.com/hoya012/deep_learning_object_detection?fbclid=IwAR1FvV0namtaZkzTtTU_bVkqXgZqGy4zOcm9yNBSYAGmtYCPw6sfNKcK9hw)

* **[Traffic-sign detection and classification in the wild](http://cg.cs.tsinghua.edu.cn/traffic-sign/)**, Z. Zhu et al, CVPR 2016
* **[이미지 Detection 문제와 딥러닝: YOLOv2로 얼굴인식하기(in Korean)](http://research.sualab.com/machine-learning/computer-vision/2018/05/14/image-detection-deep-learning.html)**

### Slide
* https://zsc.github.io/megvii-pku-dl-course/slides/Lecture6(Object%20Detection).pdf
<br/>
<br/>

## 3D Object Detection

### List
* **[Multi-view 3D object detection network for autonomous driving (MV3D)](https://arxiv.org/abs/1611.07759)**, X. Chen et al., CVPR 2017
* **AVOD**: **[Joint 3D proposal generation and object detection from view aggregation](https://arxiv.org/abs/1712.02294)**, J. Ku et al., 2018
  - https://github.com/kujason/avod
* **[Fusing bird view LIDAR point cloud and front view camera image for deep object detection](https://arxiv.org/abs/1711.06703)**, Z. Wang et al., 2018
* **[Squeezeseg: convolutional neural nets with recurrent CRF for real-time road-object segmentation from 3d lidar point cloud](https://arxiv.org/pdf/1710.07368.pdf)**, B. Wu et al., 2017
  - https://github.com/BichenWuUCB/SqueezeSeg
* **HDNET: Exploiting HD Maps for 3D Object Detection**
* **[PIXOR: Real-time 3D Object Detection from Point Clouds](http://openaccess.thecvf.com/content_cvpr_2018/papers/Yang_PIXOR_Real-Time_3D_CVPR_2018_paper.pdf)**
* **Vote3deep: fast object detection in 3d point clouds using efficient convolutional neural networks**
* **[Complex-YOLO: Real-time 3D Object Detection on Point Clouds](https://arxiv.org/pdf/1803.06199.pdf)**

* **[MaskFusion: Real-Time Recognition, Tracking and Reconstruction of Multiple Moving Objects](http://visual.cs.ucl.ac.uk/pubs/maskfusion/?fbclid=IwAR024c_fnI1nhCQCZ34WKYV7YECDYRSVlQrEelycrUj9TSFiLRdudxmyFbg)**

* **[PointSeg: Real-Time Semantic Segmentation Based on 3D LiDAR Point Cloud](https://arxiv.org/pdf/1807.06288.pdf)**
<br/>




## 2D Segmentation (Image pixel-wise segmentation)

* **[A review on deep learning techniques applied to semantic segmentation](https://arxiv.org/pdf/1704.06857.pdf)**, A. Garcia-Garcia et al., 2017

* [Fast, modular reference implementation of Instance Segmentation and Object Detection algorithms in PyTorch](https://github.com/facebookresearch/maskrcnn-benchmark?fbclid=IwAR2dM6OPdNsbJBpXdZjMmI_bHf8nlg-KRJj5nti_poft3rGklM7Xb32V-rU)

* [Pytorch implementation of brain tumor segmentation using U-Net, Pspnet and deeplab (by Joohyun lee)](https://github.com/JooHyun-Lee/BraTs)

* [An overview of semantic image segmentation](https://www.jeremyjordan.me/semantic-segmentation/)

* [Investigating Focal and Dice Loss for the Kaggle 2018 Data Science Bowl](https://becominghuman.ai/investigating-focal-and-dice-loss-for-the-kaggle-2018-data-science-bowl-65fb9af4f36c)
<br/>


## 3D Segmentation (Point cloud segmentation)

* [3D Machine Learning](https://github.com/timzhang642/3D-Machine-Learning)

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

* **[Deep Semantic Classification for 3D LiDAR Data](http://ais.informatik.uni-freiburg.de/publications/papers/dewan17iros.pdf)**

* **[Efficient Convolutions for Real-Time Semantic Segmentation of 3D Point Clouds](http://www.cs.toronto.edu/~wenjie/papers/3dv18.pdf)**
<br/>
