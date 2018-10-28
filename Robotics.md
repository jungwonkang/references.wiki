## Fundamental

* [**State estimation for robotics (by Tim Barfoot)**](http://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser17.pdf)

* [**Robotics vision and control:Fundamental algorithms in matlab second ed (by P. Corke)**](http://petercorke.com/wordpress/rvc/)
  - http://petercorke.com/wordpress/
  - http://petercorke.com/wordpress/toolboxes/robotics-toolbox#Downloading_the_Toolbox
  - https://github.com/petercorke/robotics-toolbox-matlab
  - [**Robotics toolbox for matlab  (release 9)**](http://www.petercorke.com/RTB/robot.pdf)
  - [**Machine vision toolbox for matlab (release 3)**](http://www.petercorke.com/MVTB/vision.pdf)

* [**Lie groups and lie algebras in robotics**](https://pdfs.semanticscholar.org/ec46/01c4bf6a8c4072bc16de38766c6d596e0e67.pdf)

* [**A tutorial on SE3 transformation parameterizations and on-manifold optimization**](http://ingmec.ual.es/~jlblanco/papers/jlblanco2010geometry3D_techrep.pdf)
<br/>

## UWB
* **A survey on indoor positioning technologies**

* **Indoor aerial vehicle navigation using ultra wideband active two-way ranging**
  - Written by timedomain.

* **Comparison of SLAM algorithms with range only sensors**
  - EKF vs Smoothing

* **Self-calibrating multi-sensor fusion with probabilistic measurement validation for seamless sensor switching on a UAV**, K. Hausman et al., ICRA 2016

* **Ultra-wideband-based localization for quadcopter navigation**, K. Guo et al., 2016
  - EKF with UWB only (without IMU)

* **Ultra-wideband aided fast localization and mapping system**, C. Wang et al., IROS 2017

* **Multi-modal mapping and localization of unmanned aerial robots based on UWB and RGB-D sensing**, F. J. Perez-Grau et al., IROS 2017

* **Graph optimization approach to localization with IMU and ultra-wideband measurements**
  - **[GOMSF: Graph-optimization based multi-sensor fusion for robust UAV pose estimation](https://www.research-collection.ethz.ch/bitstream/handle/20.500.11850/248934/ICRA18_0836_FI.pdf?sequence=1&isAllowed=y)**
<br/>


## SLAM-related

### General
* **[Past, present, and future of SLAM: towards the robust-perception age](https://arxiv.org/pdf/1606.05830.pdf)**

* **[Simultaneous localization and mapping: a survey of current trends in autonomous driving](https://hal.archives-ouvertes.fr/hal-01615897/file/2017-simultaneous_localization_and_mapping_a_survey_of_current_trends_in_autonomous_driving.pdf)**

* **[SLAMBench2: multi-objective head-to-head benchmarking for visual SLAM](https://arxiv.org/abs/1808.06820)**
  - https://github.com/pamela-project/slambench2


### Smoothing
* **[A tutorial on graph-based SLAM](http://www2.informatik.uni-freiburg.de/~stachnis/pdf/grisetti10titsmag.pdf)**

* **[iSAM in depth](https://people.csail.mit.edu/kaess/isam/doc/Tutorial.html)**

* **Factor graph based incremental smoothing in inertial navigation systems**

* **Information fusion in navigation systems via factor graph based incremental smoothing**

* **Comparison of optimization techniques for 3D graph-based SLAM**

* **Concurrent filtering and smoothing: a parallel architecture for real-time navigation and full smoothing**

* **[Factor graphs for robot perception](https://www.ri.cmu.edu/wp-content/uploads/2018/05/Dellaert17fnt.pdf)**

* **[A practical introduction to pose-graph SLAM with ROS](http://sauravag.com/2017/07/an-practical-introduction-to-pose-graph-slam/)**

### Filtering and smoothing
* **Real-time monocular SLAM: why filter?**

* **Incremental smoothing vs. filtering for sensor fusion on an indoor UAV**

* **[Dense visual odometry and sensor fusion for UAV navigation](https://nicolovaligi.com/pages/research/2014_nicolo_valigi_dense_visual_odometry_and_sensor_fusion.pdf)**, N. Valigi, Master Thesis 2014.

### IMU Preintegration
* **Visual-inertial-aided navigation for high-dynamic motion in built environments without initial conditions**
  - **IMU preintegration on manifold for efficient visual-inertial maximum-a-posteriori estimation**
  - **On-manifold preintegration for real-time visual-inertial odometry**

### Visual-inertial
* **VINS-Mono: a robust and versatile monocular visual-inertial state estimator**
  - https://github.com/HKUST-Aerial-Robotics/VINS-Mono

* **Monocular visual-inertial SLAM: continuous preintegration and reliable initialization**

* **Adaptive monocular visual-inertial SLAM for real-time augmented reality applications in mobile devices**

* **Monocular visual-inertial SLAM for fixed-wing UAVs using sliding window based nonlinear optimization**

* **[Build your own visual-inertial odometry aided cost-effective and open-source autonomous drone](https://arxiv.org/pdf/1708.06652.pdf)**, I. Sa et al., 2017
  - https://github.com/ethz-asl/mav_dji_ros_interface

* **[A benchmark comparison of monocular visual-inertial odometry algorithms for flying robots](http://rpg.ifi.uzh.ch/docs/ICRA18_Delmerico.pdf)**, J. Delmerico, ICRA 2018

### Visual-inertial Using MSCKF

* **[A multi-state constraint Kalman filter for vision-aided inertial navigation](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.437.1085&rep=rep1&type=pdf)**

* **Model-aided monocular visual-inertial state estimation and dense mapping**

* **[Robust stereo visual inertial odometry for fast autonomous flight](https://arxiv.org/abs/1712.00036)**

* **[The battle for filter supremacy: a comparative study of the multi-state constraint Kalman filter and the sliding window filter](http://www.starslab.ca/wp-content/papercite-data/pdf/2015_clement_battle.pdf)**
  - https://github.com/utiasSTARS/msckf-swf-comparison

### LiDAR SLAM
* **Real-time loop closure in 2D LIDAR SLAM**
  - Cartographer: https://github.com/googlecartographer
  - **Improving google's cartographer 3D mapping by continuous-time SLAM**
  - **Continuous-time SLAM: improving Google’s cartographer 3D mapping**

* **LOAM: lidar odometry and mapping in real-time**
  - http://www.frc.ri.cmu.edu/~jizhang03/
  - http://wiki.ros.org/loam_velodyne
  - https://github.com/daobilige-su/loam_velodyne

### Visual SLAM

* **ORB-SLAM**
  - http://webdiis.unizar.es/~raulmur/orbslam/
  - **ORB-SLAM: a versatile and accurate monocular SLAM system**, 2015
  - **ORB-SLAM2: an Open-Source SLAM System for Monocular, Stereo and RGB-D Cameras**, 2017

* **LSD-SLAM**
  - https://vision.in.tum.de/research/vslam/lsdslam
  - **LSD-SLAM: large-scale direct monocular SLAM**, ECCV 2014
  - **Large-Scale Direct SLAM with Stereo Cameras**, IROS 2015
<br/>

## Implementation
* [GSLAM: A General Simultaneous Localization and Mapping Framework](https://github.com/zdzhaoyong/GSLAM)
<br/>

## Path planning & navigation
* **Coverage path planning for UAVs photogrammetry with energy and resolution constraints**

* **Aerial coverage path planning applied to mapping**

* **Mapping, planning and exploration with pose SLAM**, R. Valencia, 2017

* **[Mapping, planning and detection strategies for autonomous exploration](https://pdfs.semanticscholar.org/554a/c3a942078ed8ea733828b7801d3c7e63fae6.pdf)**, JFR 2014

* **An architecture for robust UAV navigation in GPS-denied areas**

* **Autonomous, flying 3D scanner**
  - http://rpg.ifi.uzh.ch/
  - https://youtu.be/7-kPiWaFYAc
  - https://github.com/uzh-rpg/rpg_open_remode
  - **REMODE: probabilistic, monocular dense reconstruction in real time**, M. Pizzoli, ICRA 2014.
  - **Autonomous, vision-based flight and live dense 3D mapping with a quadrotor micro aerial vehicle**, M. Faessler, JFR 2015.

* **[Uncertainty-aware receding horizon exploration and mapping using aerial robots](https://youtu.be/iveNtQyUut4)**

* **[Autonomous quadrotor 3D mapping and exploration using exact occupancy probabilities](https://youtu.be/I_1rXV2XRqk)**
<br/>


## Building UAV
* **[Recent developments in aerial robotics: a survey and prototypes overview](https://arxiv.org/pdf/1711.10085.pdf)**, C. F. Liew et al., 2017

* **Build your own quadrotor**, H Lim et al., 2012

* **[DIY Drone: how to build a quadcopter](https://maker.pro/custom/projects/diy-quadcopter-tutorial)**

* https://www.robotshop.com/blog/en/make-uav-lesson-1-platform-rtf-arf-kit-custom-13989
<br/>


## Uncategorized yet
* **Quadrotors and accelerometers: state estimation with an improved dynamic model**

* **[3D LIDAR mapping (CSIRO)](https://research.csiro.au/robotics/tag/3d-lidar-mapping/)**

* **[Mapping on demand: local perception and 3D navigation (Univ of Bonn)](https://www.ais.uni-bonn.de/MoD/)**

* **[Short-term UAV path-planning with monocular-inertial SLAM in the loop](https://youtu.be/Izn_vVb_M-E)**, ICRA 2017

* **Survey on computer vision for UAVs: current developments and trends**

* **[Unmanned aerial vehicles: a survey on civil applications and key research challenges](https://arxiv.org/pdf/1805.00881.pdf)**

* [Autonomous-Driving - SLAM](https://github.com/KarthickPN/Autonomous-Driving-SLAM?fbclid=IwAR1AfwlcgvykYkFoca_ZXt6_O2LN2VWD7sPCSa1pkETzjbkA_SWffEH9KBY)
<br/>


## Article
* **[Open source visual SLAM evaluation](https://nicolovaligi.com/open-source-visual-slam-evaluation.html)**

* **[How can deep learning help robotics and SLAM](https://nicolovaligi.com/deep-learning-robotics-slam.html)**

* **[Adding an accelerometer](https://nicolovaligi.com/robotics-for-developers/adding-accelerometer.html)**

* **[A guide to using IMU (accelerometer and gyroscope devices) in embedded applications](http://www.starlino.com/imu_guide.html)**

* **[Accelerometer & gyro tutorial](https://www.instructables.com/id/Accelerometer-Gyro-Tutorial/)**
<br/>


## Keywords
* **IMU preintegration**
* **Lie groups, Lie algebra, Lie vector**
  - https://blog.naver.com/jkcha76/221297082940
  - https://www.slideshare.net/TerryTaewoongUm/lie-group-for-robot-mechanics
* **[SO(3), SE(3)](http://jinyongjeong.github.io/2016/06/07/se3_so3_transformation/)**
* **Quaternion**
  - **[Understanding quaternions](http://www.chrobotics.com/library/understanding-quaternions)**
  - **[Rotating objects using quaternions](https://www.gamasutra.com/view/feature/131686/rotating_objects_using_quaternions.php)**
  - **[Tutorial: rotations](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-17-quaternions/)**
  - **A tutorial on Euler angles and quaternions**
  - [Quaternions and 3d rotation, explained interactively](https://youtu.be/zjMuIxRvygQ)
* **Continuous-time SLAM**
* **NED (North-East Down), ENU (East-North Up)**
* **FRD (Front Right Down), FLU (Front Left Up)**
<br/>
