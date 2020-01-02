## General
* [Past, present, and future of SLAM: towards the robust-perception age](https://arxiv.org/pdf/1606.05830.pdf)

* [Simultaneous localization and mapping: a survey of current trends in autonomous driving](https://hal.archives-ouvertes.fr/hal-01615897/file/2017-simultaneous_localization_and_mapping_a_survey_of_current_trends_in_autonomous_driving.pdf)

* [SLAMBench2: multi-objective head-to-head benchmarking for visual SLAM](https://arxiv.org/abs/1808.06820)
  - https://github.com/pamela-project/slambench2

* Survey on computer vision for UAVs: current developments and trends

* Visual simultaneous localization and mapping: a survey (2012)

* Visual SLAM algorithms: a survey from 2010 to 2016 (2017)

* A Benchmark for the Evaluation of RGB-D SLAM Systems

* [SLAM Toolbox for MATLAB](https://www.iri.upc.edu/people/jsola/JoanSola/eng/toolbox.html)
  - https://github.com/joansola/slamtb
  - [Course on SLAM (Joan Sola)](https://www.iri.upc.edu/people/jsola/JoanSola/objectes/toolbox/courseSLAM.pdf)
<br/>


## SLAM Backend
### Filtering and smoothing
* Real-time monocular SLAM: why filter?

* Incremental smoothing vs. filtering for sensor fusion on an indoor UAV

* [Dense visual odometry and sensor fusion for UAV navigation](https://nicolovaligi.com/pages/research/2014_nicolo_valigi_dense_visual_odometry_and_sensor_fusion.pdf), N. Valigi, Master Thesis 2014.
<br/>

### Smoothing
* [A tutorial on graph-based SLAM](http://www2.informatik.uni-freiburg.de/~stachnis/pdf/grisetti10titsmag.pdf)

* [iSAM in depth](https://people.csail.mit.edu/kaess/isam/doc/Tutorial.html)

* Factor graph based incremental smoothing in inertial navigation systems

* Information fusion in navigation systems via factor graph based incremental smoothing

* Comparison of optimization techniques for 3D graph-based SLAM

* Concurrent filtering and smoothing: a parallel architecture for real-time navigation and full smoothing

* [Factor graphs for robot perception](https://www.ri.cmu.edu/wp-content/uploads/2018/05/Dellaert17fnt.pdf)

* [A practical introduction to pose-graph SLAM with ROS](http://sauravag.com/2017/07/an-practical-introduction-to-pose-graph-slam/)
<br/>

## UWB-aided Localization
* A survey on indoor positioning technologies

* Indoor aerial vehicle navigation using ultra wideband active two-way ranging
  - Written by timedomain.

* Comparison of SLAM algorithms with range only sensors
  - EKF vs Smoothing

* Self-calibrating multi-sensor fusion with probabilistic measurement validation for seamless sensor switching on a UAV (ICRA 2016)

* Ultra-wideband-based localization for quadcopter navigation (2016)
  - EKF with UWB only (without IMU)

* Ultra-wideband aided fast localization and mapping system (IROS 2017)

* Multi-modal mapping and localization of unmanned aerial robots based on UWB and RGB-D sensing (IROS 2017)

* Graph optimization approach to localization with IMU and ultra-wideband measurements

* [Robust target-relative localization with ultra-wideband ranging and communication](https://arxiv.org/pdf/1802.08953.pdf)
<br/>

## VIO
### IMU Preintegration
* Visual-inertial-aided navigation for high-dynamic motion in built environments without initial conditions
  - IMU preintegration on manifold for efficient visual-inertial maximum-a-posteriori estimation
  - On-manifold preintegration for real-time visual-inertial odometry

### Visual-Inertial Odometry
* VINS-Mono: a robust and versatile monocular visual-inertial state estimator
  - https://github.com/HKUST-Aerial-Robotics/VINS-Mono

* Monocular visual-inertial SLAM: continuous preintegration and reliable initialization

* Adaptive monocular visual-inertial SLAM for real-time augmented reality applications in mobile devices

* Monocular visual-inertial SLAM for fixed-wing UAVs using sliding window based nonlinear optimization

* [Build your own visual-inertial odometry aided cost-effective and open-source autonomous drone (2017)](https://arxiv.org/pdf/1708.06652.pdf)
  - https://github.com/ethz-asl/mav_dji_ros_interface

* [A benchmark comparison of monocular visual-inertial odometry algorithms for flying robots (ICRA 2018)](http://rpg.ifi.uzh.ch/docs/ICRA18_Delmerico.pdf)

* [GOMSF: Graph-optimization based multi-sensor fusion for robust UAV pose estimation](https://www.research-collection.ethz.ch/bitstream/handle/20.500.11850/248934/ICRA18_0836_FI.pdf?sequence=1&isAllowed=y)
  - ROBIO: Robust visual inertial odometry using a direct EKF-based approach
  - OKVIS: Keyframe-based visual inertial odometry using nonlinear optimization
  - MSF: A robust and modular multi-sensor fusion approach applied to to MAV navigation

### Visual-inertial Using MSCKF
* [A multi-state constraint Kalman filter for vision-aided inertial navigation](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.437.1085&rep=rep1&type=pdf)

* Model-aided monocular visual-inertial state estimation and dense mapping

* [Robust stereo visual inertial odometry for fast autonomous flight](https://arxiv.org/abs/1712.00036)

* [The battle for filter supremacy: a comparative study of the multi-state constraint Kalman filter and the sliding window filter](http://www.starslab.ca/wp-content/papercite-data/pdf/2015_clement_battle.pdf)
  - https://github.com/utiasSTARS/msckf-swf-comparison
<br/>

## LiDAR SLAM
* Real-time loop closure in 2D LIDAR SLAM
  - Cartographer: https://github.com/googlecartographer
  - Improving google's cartographer 3D mapping by continuous-time SLAM
  - Continuous-time SLAM: improving Google’s cartographer 3D mapping

* LOAM: lidar odometry and mapping in real-time
  - http://www.frc.ri.cmu.edu/~jizhang03/
  - http://wiki.ros.org/loam_velodyne
  - https://github.com/daobilige-su/loam_velodyne
<br/>

## Visual SLAM

* [ORB-SLAM](http://webdiis.unizar.es/~raulmur/orbslam/)
  - ORB-SLAM: a versatile and accurate monocular SLAM system (2015)
  - ORB-SLAM2: an Open-Source SLAM System for Monocular, Stereo and RGB-D Cameras (2017)

* [LSD-SLAM](https://vision.in.tum.de/research/vslam/lsdslam)
  - https://jakobengel.github.io/
  - LSD-SLAM: large-scale direct monocular SLAM (ECCV 2014)
  - Large-Scale Direct SLAM with Stereo Cameras (IROS 2015)

* [Loosely-coupled semi-direct monocular SLAM](https://arxiv.org/pdf/1807.10073v2.pdf)
<br/>

## SLAM with Deep Learning
* [CVPR 2018 - International Workshop on Deep Learning for Visual SLAM](http://visualslam.ai/)

* [DynaSLAM: tracking, mapping and inpainting in dynamic scenes (RA-L 2018)](https://arxiv.org/abs/1806.05620)
  - https://youtu.be/EabI_goFmQs

* [Fusion++: volumetric object-level SLAM](https://arxiv.org/abs/1808.08378)

* [Learning monocular visual odometry with dense 3D mapping from dense 3D flow](https://arxiv.org/abs/1803.02286?fbclid=IwAR1yuBYYXESruGTgYAGGTK7M-qcwJAmmbHDdPmog4G1iOlyOxVYPHzYoj9I)

* [Recurrent-OctoMap: learning state-based map refinement for long-term semantic mapping with 3D-lidar data](https://arxiv.org/abs/1807.00925)

* [MaskFusion: real-time recognition, tracking and reconstruction of multiple moving objects](http://visual.cs.ucl.ac.uk/pubs/maskfusion/?fbclid=IwAR024c_fnI1nhCQCZ34WKYV7YECDYRSVlQrEelycrUj9TSFiLRdudxmyFbg)
<br/>

## Implementation
* [GSLAM: A general simultaneous localization and mapping framework](https://github.com/zdzhaoyong/GSLAM)
  - https://arxiv.org/pdf/1902.07995.pdf

* [Autonomous-driving - SLAM](https://github.com/KarthickPN/Autonomous-Driving-SLAM?fbclid=IwAR1AfwlcgvykYkFoca_ZXt6_O2LN2VWD7sPCSa1pkETzjbkA_SWffEH9KBY)

* [Ceres Solver - A Large Scale Non-linear Optimization Library](http://ceres-solver.org/)

* [RTAB-Map as an open-source lidar and visual SLAM library for large-scale and long-term online operation](
https://introlab.3it.usherbrooke.ca/mediawiki-introlab/images/7/7a/Labbe18JFR_preprint.pdf)
<br/>

## Not categorized yet
* [Ladybug & Velodyne dataset (Univ of Michigan)](http://robots.engin.umich.edu/Downloads/)

* CubeSLAM: Monocular 3D Object SLAM
  - https://arxiv.org/pdf/1806.00557.pdf
  - https://youtu.be/QnVlexXi9_c

* VITAMIN-E: VIsual Tracking And MappINg with Extremely Dense Feature Points (CVPR 2019)
  - https://youtu.be/yfKccCmmMsM
  - https://arxiv.org/pdf/1904.10324.pdf

* [A-LOAM](https://github.com/HKUST-Aerial-Robotics/A-LOAM)
