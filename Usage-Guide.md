Introduction
============

This    report   describes    our    set-up   for    running   and    comparing
Simultaneous   Localization    and   Mapping   (SLAM)   techniques    for   the
Unmanned   Aerial  Devices   (UAV),   namely  we   used   a  [Parrot   AR-Drone
2.0   Elite    quadcopter](http://www.parrot.com/usa/products/ardrone-2/)   and
tried   two   recently   proposed   SLAM  methods:   [Parallel   Tracking   and
Mapping](http://wiki.ros.org/tum_ardrone)  and  [Large-scale  Direct  Monocular
SLAM](https://github.com/tum-vision/lsd_slam).  In  addition, for  the  quality
comparison   part,  we   set  up   an   [Optitrack  Flex   13  motion   capture
rig](https://www.optitrack.com/products/flex-13/) system.

The  following  sections  describe  our   experience  moving  Ardrone  and  our
experience capturing the camera stream and running  SLAM over it. At the end we
collected tips and tricks for all technical issues that we faced up.


Flying the drone
================

### Ardrone's command line interface ###

The  presented  command  line  interface  provides  access  for  basic  drone's
functionality: taking off,  landing and controlling drone's  linear and angular
velocities. Additionally,  as a proof  of the ability  to use them  together we
provide an  interface for moving drone  to the given position  in the Optitrack
coordinate system.

Unfortunately because of the drone's drift  the precision of the final position
is not high. Additionally, the function is restricted by the requirement of the
original drone  orientation to  be aligned with  the Optitrack  axes. Optitrack
provides marker data but vrpn streaming  interface that we use does not support
its  streaming, so  we  give up  with automatic  alignment.  The drone's  right
direction is  its positive y  direction, and  must be aligned  with Optitrack's
positive  z  direction.  The  drone's  forward  direction  is  its  positive  x
direction,  and must  be aligned  with  Optitrack's negative  x direction.  The
drone's  upward is  its  positive  z direction  which  aligns with  Optitrack's
positive y direction.

### Adding new commands to the CLI ###

To     separate     algorithmic     logic    from     the     [command     line
interface](http://tinyurl.com/ardronecli)    we    use    intermidiate    class
[ardronecommands.py](http://tinyurl.com/ardronecommands).      Command     line
interface automatically parses functions from the intermidiate class and create
tab completion and help entries.


Capturing camera stream and SLAM
================================

The  goal of  the  whole project  was  getting  SLAM work  with  the drone.  We
tried  two state-of-the-art  approaches [PTAM](http://wiki.ros.org/tum_ardrone)
and [LSD-SLAM](https://github.com/tum-vision/lsd_slam)  and compare  them using
ground truth position data from the Optitrack tracking system.

In our experiments both algorithms  showed visually-low quality even for manual
slow circle  motion. Additionally,  both approaches  frequently lose  track and
stop working.

... Numbers ...

Setup
=====

Packages Required
-----------------

1. [Robot Operating System](http://wiki.ros.org/indigo/Installation/Ubuntu)
2. [Ardrone Autonomy](http://tinyurl.com/ardrone-autonomy) ROS driver for Parrot AR-Drone 1.0 & 2.0 quadrocopter.
3. [Drone Teleop](https://github.com/odestcj/tutorial_rosbridge_ardrone) CLI to control drone.
4. [vrpn_client_ros](http://wiki.ros.org/vrpn_client_ros) ROS client nodes for the
   VRPN library, compatible with VICON, OptiTrack, and other hardware interfaces.
6. [PTAM](http://wiki.ros.org/tum_ardrone)
7. [LSD-SLAM](https://github.com/tum-vision/lsd_slam)


Tips and Tricks
---------------

### Where to Run ROS ###

Binary  ROS packages  are  only  available for  the  last  Ubuntu LTS  release.
One  could run  it  using  native installation,  virtual  box  or [change  root
environment](http://tinyurl.com/ros-change-root). However,  virtual box  do not
work  well  with OpenGL  required  for  LSD-SLAM visualization.  Therefore,  we
recommend using either a machine running native Ubuntu OS or a change root.


### Stabilization Issues ###

The Parrot  Drone uses  the video  captured by its  ground pointing  camera for
stabilization. If  the ground  surface is  reflective or  do not  contain sharp
multi-frequency  texture, the  drone is  unable to  detect itself  drifting and
hence is  not stable.  Additionally, flying  the drone next  to walls  or other
large objects causes turbulence and instability.


### Wifi ###

The benefit  of connecting the  Ar-Drone to an alien  wifi is security  and and
ability to  connect multiple drones  to the same  wifi and same  equipment over
that wifi.  Additionally, the  computers communicating with  the drone  over an
alien wifi  can access the  internet. Below is the  extensive guide how  to get
your drone connected to an alien wifi,

1.  Change the lines around 801 in ardrone_autonomy/src/ardrone_driver.cpp.

    ```c++
    ardroneVersion.majorVersion = 2;
    ardroneVersion.minorVersion = 1;
    ardroneVersion.revision = 163;

    /* while (-1 == getDroneVersion(".", wifi_ardrone_ip, &ardroneVersion)) */
    /* { */
    /*   printf("Getting AR.Drone version ...\n"); */
    /*   vp_os_delay(250); */
    /* } */
    ```

2. Install the compiler matching the drone's system libraries from [here](http://tinyurl.com/sourcery-archive). We used 2012 one.
3. Run the script ardrone_wpa_supplicant_make.sh from the empty directory.
4. Copy the results to /usr/sbin onto the drone. If you have the same drone you can try our [binaries](http://tinyurl.com/wpa-ardrone).
5. Use ardroneconnect.sh for switching the drone to the alien wifi.


### Streaming Optitrack Data ###

Motive is  the software (windows only)  that works with the  Optitrack tracking
equipment. For publishing  data, we used a vrpn streaming  engine subsection on
the streaming pane. Note  that this subsection can go out  of the Motive window
boundary because the interface is not rubber.

### Connection Issues with vrpn_client_ros ###

On the client side we used vrpn_client_ros ROS package. If for some reasons you
do not  receive data try to  run vrpn_print_devices <track_name>@<vrpn_server>.
In addition, double check the protecting software on the windows machine.

### Camera Calibration ###

Most  cameras initially  produce distorted  images because  of the  non perfect
lenses. Thus  calibration is important  to get high-quality results  with SLAM.
Follow the instructions  [here](http://tinyurl.com/opencv-calibration) to get a
yaml file  with calibration coefficient. Place  the resulting yaml file  to the
~/.ros/camera_info/ardrone_front.yaml in order  to force ardrone_autonomy to
use  it  (note  this  do  not  rectify images,  so  you  still  need  to  apply
rectification, e.g. the one from image_proc ros package).

Specifically, in the case of LSD SLAM you will need to pass additional calibration
file with _calib:=<filename> option. The file should have the following structure:

  fx/width fy/height cx/width cy/height 0
  width height
  crop
  width_multiple_16 height_multiple_16

Take fx,  fy, cx, and cy  from the projection  matrix section of the  yaml file
(1st, 6th, 4th, and 7th elements correspondingly).

### Use of Aliases ###

All  used packages  are  pretty picky  about running  them  wrong. We  included
several aliases to use all of them  with the drone. We strongly recommend using
them  or their  modifications  to for  preventing errors  or  at least  getting
reasonable error messages.
