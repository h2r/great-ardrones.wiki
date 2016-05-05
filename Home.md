# Project proposal
...

# Related Papers
## SLAM (Simultaneous Localization and Mapping)
### KinectFusion: Real-Time Dense Surface Mapping and Tracking
* ***required sensors:*** depth camera
* ***project:*** http://research.microsoft.com/en-us/projects/surfacerecon/
* ***demo:*** http://msrvideo.vo.msecnd.net/rmcvideos/152815/152815.mp4
* ***paper:*** http://research.microsoft.com/pubs/155378/ismar2011.pdf
* ***additional paper:*** http://research.microsoft.com/pubs/155416/kinectfusion-uist-comp.pdf
* ***code:*** ?

***Description:*** ... 

***Known problems:*** 
* slow asymptotic


### 3-D mapping with an RGB-D camera
* ***required sensons:*** rgbd camera
* ***conference/journal:*** IEEE Transactions on Robotics, 2014 
* ***paper:*** http://vision.cs.tum.edu/_media/spezial/bib/endres2013tro.pdf
* ***code:*** http://wiki.ros.org/rgbdslam


***Description:*** ... 

***Known problems:*** ...


### A fully autonomous indoor quadrotor
* ***paper:*** https://db.tt/USWS9h3q
* ***required sensons:*** ?
* ***conference/journal:*** IEEE Transactions on Robotics, 2012 

***Description:*** ... 

***Known problems:*** ...

### Scale-Aware Navigation of a Low-Cost Quadrocopter with a Monocular Camera
* ***conference/journal:*** Robotics and Autonomous Systems, 2014
* ***paper:*** http://vision.in.tum.de/_media/spezial/bib/engel14ras.pdf
* ***additional paper:*** http://vision.in.tum.de/_media/spezial/bib/engel14ras.pdf
* ***additional paper:*** http://vision.in.tum.de/_media/spezial/bib/engel12iros.pdf
* ***project page:*** http://vision.in.tum.de/data/software/tum_ardrone
* ***code:*** https://github.com/tum-vision/tum_ardrone
* ***code description:*** http://wiki.ros.org/tum_ardrone

Description: ... 

Known problems: ...

### Camera-Based Navigation of a Low-Cost Quadrocopter
* ***paper:*** https://vision.in.tum.de/_media/spezial/bib/engel12iros.pdf
* ***required sensons:*** monocular camera, IMU
* ***conference/journal:*** Intelligent Robots and Systems (IROS), 2012 
* ***videos:*** [[1](https://www.youtube.com/watch?v=eznMokFQmpc&feature=youtu.be)] 
                [[2](https://www.youtube.com/watch?v=tZxlDly7lno&feature=youtu.be)]

***Description:*** ... 

***Known problems:*** ...


### MAV navigation through indoor corridors using optical flow
* ***paper:*** http://tinyurl.com/z5v7du5
* ***required sensons:*** monochrome monocular camera, IMU
* ***conference/journal:*** International Conference on Robotics and Automation (ICRA), 2010

***Description:*** 
First, it is not a complete SLAM paper. Here authors only focus on depth estimation.
Authors use monochrome 190 degrees camera to compute Pyramidal Lucas-Kanade Optical Flow. 
Having IMU data they compensate rotational part of the optical flow transformation
and use the rest to compute “depth from motion”.

***Known problems:***
* The approach relies on optical flow (Pyramidal Lucas-Kanade)
* Since it is “depth from motion” paper, it requires textured environment.
* The approach assumes still environment


### Parallel tracking and mapping for small AR workspaces
* ***paper:*** http://tinyurl.com/kgyaclz
* ***required sensons:*** ?
* ***conference/journal:*** International Symposium on Mixed and Augmented Reality (ISMAR), 2007

***Description:*** ...
***Known problems:*** ...


## SLAM (Simultaneous Localization and Mapping) Benchmarking
### A Benchmark for the Evaluation of RGB-D SLAM Systems
* ***paper:*** http://jsturm.de/publications/data/sturm12iros.pdf


# What is done so far


# How to Install all the packages required

1) ROS
2) Ardrone autonomy
3) VRPN
4) CLI tools
5) LSD-SLAM


# Errors
Script to calculate errors. What are the errors? 


Use of Aliases (to check for various errors)

# Drone Stabilization
Use of textured floor
Turbulence from walls

# CLI for Drone Control

# Drone Co-ordinate System
  Need independence from original position. Getting rotation data from VRPN.

# Camera and SLAM
Calibrating the camera
Where to place calibration file for ardrone autonomy to capture it
Other calibration file for LSD-SLAM

# Wifi
Connecting the Drone to Wifi
Change Ardrone Autonomy code to be able to use other wifi

# VRPN 
interface for streaming
ros package for accessing this stream

...