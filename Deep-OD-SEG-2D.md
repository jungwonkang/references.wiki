## 2D Object Detection

### Survey/Benchmark
* [Speed/accuracy trade-offs for modern convolutional object detectors (CVPR 2017)](https://arxiv.org/pdf/1611.10012.pdf)

* [Computer vision for autonomous vehicles: problems, datasets and state-of-the-art](https://arxiv.org/abs/1704.05519)

### [Articles from cv-tricks](https://cv-tricks.com/)
* [ResNet, AlexNet, VGGNet, Inception: Understanding various architectures of Convolutional Networks](https://cv-tricks.com/cnn/understand-resnet-alexnet-vgg-inception/)
* [Zero to Hero: Guide to Object Detection using Deep Learning: Faster R-CNN,YOLO,SSD](https://cv-tricks.com/object-detection/faster-r-cnn-yolo-ssd/)
* [Bias-Variance trade-off in Machine Learning](https://cv-tricks.com/machine-learning/bias-variance-trade-off/)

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

### Etc
* [An overview of object detection: one-stage methods](https://www.jeremyjordan.me/object-detection-one-stage/)

* [Object detection tutorial in tensorFlow: real-time object detection](https://www.edureka.co/blog/tensorflow-object-detection-tutorial/?fbclid=IwAR2TTDbn8GqQzAJi5DWMqcU5v6SsOOrbTYszrCGH64ZbxggrhkF7RaKIiVo)

* [Tutorials of object detection using deep learning](https://hoya012.github.io/?fbclid=IwAR195hKkUBDQMZroXy0vRrCGgoaC1d6xqSgpc4XxntFO9yuYvCibYUc8p-g)

* [A paper list of object detection using deep learning](https://github.com/hoya012/deep_learning_object_detection?fbclid=IwAR1FvV0namtaZkzTtTU_bVkqXgZqGy4zOcm9yNBSYAGmtYCPw6sfNKcK9hw)

* [Traffic-sign detection and classification in the wild](http://cg.cs.tsinghua.edu.cn/traffic-sign/), Z. Zhu et al, CVPR 2016

* [이미지 Detection 문제와 딥러닝: YOLOv2로 얼굴인식하기(in Korean)](http://research.sualab.com/machine-learning/computer-vision/2018/05/14/image-detection-deep-learning.html)

* [A Practical Guide to Object Detection using the Popular YOLO Framework - Part III (with Python codes)](https://www.analyticsvidhya.com/blog/2018/12/practical-guide-object-detection-yolo-framewor-python/)

* [A Practical Implementation of the Faster R-CNN Algorithm for Object Detection (Part 2 - with Python codes)](https://www.analyticsvidhya.com/blog/2018/11/implementation-faster-r-cnn-python-object-detection/)


### Slide
* https://zsc.github.io/megvii-pku-dl-course/slides/Lecture6(Object%20Detection).pdf

## 2D Segmentation (Image pixel-wise segmentation)

* **[A review on deep learning techniques applied to semantic segmentation](https://arxiv.org/pdf/1704.06857.pdf)**, A. Garcia-Garcia et al., 2017

* [Fast, modular reference implementation of Instance Segmentation and Object Detection algorithms in PyTorch](https://github.com/facebookresearch/maskrcnn-benchmark?fbclid=IwAR2dM6OPdNsbJBpXdZjMmI_bHf8nlg-KRJj5nti_poft3rGklM7Xb32V-rU)

* [Pytorch implementation of brain tumor segmentation using U-Net, Pspnet and deeplab (by Joohyun lee)](https://github.com/JooHyun-Lee/BraTs)

* [An overview of semantic image segmentation](https://www.jeremyjordan.me/semantic-segmentation/)

* [Investigating Focal and Dice Loss for the Kaggle 2018 Data Science Bowl](https://becominghuman.ai/investigating-focal-and-dice-loss-for-the-kaggle-2018-data-science-bowl-65fb9af4f36c)

### Monocular 3D object detection
* **Mono3D**: **[Monocular 3D object detection for autonomous driving](https://www.cs.toronto.edu/~urtasun/publications/chen_etal_cvpr16.pdf)**, X. Chen et al., CVPR 2016
* **[Deep MANTA: A coarse-to-fine many-task network for joint 2d and 3d vehicle analysis from monocular image](https://arxiv.org/abs/1703.07570)**, F. Chabot et al., CVPR 2017
* **Deep3DBox**: **[3d bounding box estimation using deep learning and geometry](https://arxiv.org/abs/1612.00496)**, A. Mousavian et al., CVPR 2017
  - https://github.com/smallcorgi/3D-Deepbox
* **3DVP**: **[Data-driven 3d voxel patterns for object category recognition](http://cvgl.stanford.edu/papers/xiang_cvpr15_3dvp.pdf)**, Y. Xiang et al., CVPR 2015
<br/>

