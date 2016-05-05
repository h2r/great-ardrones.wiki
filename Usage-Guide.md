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

> ![alt text][drone]

> [drone]: https://github.com/h2r/great-ardrones/blob/master/markdown/motionCaptureRig.jpg "Drone and Textured Floor Pattern"

> ![alt text][workspace]

> [workspace]: https://github.com/h2r/great-ardrones/blob/master/markdown/workspace.jpg "Workspace"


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

One of our goals was to try [PTAM](http://wiki.ros.org/tum_ardrone) and
[LSD-SLAM](https://github.com/tum-vision/lsd_slam)   and  compare   them  using
ground truth positions  from the Optitrack system. We found  that at least with
the drone's camera both systems frequently lost track of the drone's position.

Quantitative Comparison
?????         ??????


Setup
=====

Packages Required
-----------------

1. [Robot Operating System](http://wiki.ros.org/indigo/Installation/Ubuntu)
2. [Ardrone Autonomy](http://ardrone-autonomy.readthedocs.io/en/latest/installation.html)
   ROS driver for Parrot AR-Drone 1.0 & 2.0 quadrocopter.
3. [Drone Teleop](https://github.com/odestcj/tutorial_rosbridge_ardrone) CLI to control drone.
4. [vrpn_client_ros](http://wiki.ros.org/vrpn_client_ros) ROS client nodes for the
   VRPN library, compatible with VICON, OptiTrack, and other hardware interfaces.
5. [ardronecli](https://github.com/h2r/great-ardrones/blob/master/scripts/ardronecli.py) Our own CLI controller
6. [LSD-SLAM](https://github.com/tum-vision/lsd_slam)
7. [PTAM](http://wiki.ros.org/tum_ardrone)

Tips and Tricks
---------------



### Where to Run ROS ###

Precompiled packages  for ROS only exist  for the last Ubuntu  LTS release. One
could run  it through  virtual box;  however, some of  the other  packages such
as  LSD-SLAM  will not  run  trouble  free  through virtualbox.  Therefore,  we
recommend  using either  a machine  running native  Ubuntu OS  or [change  root
environment](http://wiki.ros.org/ROS/Tutorials/InstallingIndigoInChroot).


### Stabilization Issues with the Parrot Drone ###

The Parrot Drone uses the video captured  by its ground pointing camera. If the
ground surface  is reflective or  untextured, the drone  is not able  to detect
itself drifting and hence is unable  to stabilize itself as well. Additionally,
flying the drone next to walls cause turbulence and instability.


### Wifi ###

The  benefit of  connecting  the Ar-Drone  to  wifi  is that  its  own wifi  is
unprotected whereas it  can connect to a protect wifi.  We can connect multiple
drones to  the same wifi,  and the computers  communicating with the  drone can
also access the internet. Here is how to have your drone connect to wifi,

1. In ardrone_driver.cpp, comment out the while loop (around line 801) starting with,

    *while (-1 == getDroneVersion(".", wifi_ardrone_ip, &ardroneVersion))*

    Add the following lines in its place,

    *ardroneVersion.majorVersion = 2;*
    *ardroneVersion.minorVersion = 1;*
    *ardroneVersion.revision = 163*

2. Install the compiler from [here](http://sourcery.mentor.com/public/gnu_toolchain/arm-none-linux-gnueabi/)
   that matches the drone's system libraries.
3. Run the script great-ardrones/scripts/ardrone_wpa_supplicant_make.sh in its own directory.
4. Copy the results to usr/bin onto the drone. We have stored the results for you
    [here](https://github.com/h2r/great-ardrones/tree/master/wifiExecutables). You can connect to the drone over telnet.

### Where to Run ROS ###

Precompiled packages  for ROS only exist  for the last Ubuntu  LTS release. One
could run  it through  virtual box;  however, some of  the other  packages such
as  LSD-SLAM  will not  run  trouble  free  through virtualbox.  Therefore,  we
recommend  using either  a machine  running native  Ubuntu OS  or [change  root
environment](http://wiki.ros.org/ROS/Tutorials/InstallingIndigoInChroot).


### Stabilization Issues with the Parrot Drone ###

The Parrot Drone uses the video captured  by its ground pointing camera. If the
ground surface  is reflective or  untextured, the drone  is not able  to detect
itself drifting and hence is unable  to stabilize itself as well. Additionally,
flying the drone next to walls cause turbulence and instability.


### Wifi ###

The  benefit of  connecting  the Ar-Drone  to  wifi  is that  its  own wifi  is
unprotected whereas it  can connect to a protect wifi.  We can connect multiple
drones to  the same wifi,  and the computers  communicating with the  drone can
also access the internet. Here is how to have your drone connect to wifi,

1. In ardrone_driver.cpp, comment out the while loop (around line 801) starting with,

    *while (-1 == getDroneVersion(".", wifi_ardrone_ip, &ardroneVersion))*

    Add the following lines in its place,

    *ardroneVersion.majorVersion = 2;*
    *ardroneVersion.minorVersion = 1;*
    *ardroneVersion.revision = 163*

2. Install the compiler from [here](http://sourcery.mentor.com/public/gnu_toolchain/arm-none-linux-gnueabi/)
   that matches the drone's system libraries.
3. Run the script great-ardrones/scripts/ardrone_wpa_supplicant_make.sh in its own directory.
4. Copy the results to usr/bin onto the drone. We have stored the results for you
    [here](https://github.com/h2r/great-ardrones/tree/master/wifiExecutables). You can connect to the drone over telnet.


### Streaming Optitrack Data ###

Motive is the  software that works with  the Optitrack system. It  only runs on
Windows. Motive has  a streaming pane with a vrpn  streaming engine subsection.
This subsection  can go  out of the  Motive window boundary  because it  is not
rubber. This is used to stream position data.

### Connection Issues with vrpn_client_ros ###

vrpn_client_ros is used to receive this position data stream on the machine running ROS.
To debug connection issues, try to use vrpn's CLI tools, such as vrpn_print_devices
<track_name>@<vrpn_server>, to verify that a connection to the Tracker object of
interest can be established. If you still have connections issues you can try
disabling any antivirus software on the machine streaming the vrpn data.



### Camera Calibration for LSD-SLAM ###

To use LSD-SLAM you need to first calibrate your camera.
[Here](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration)
is how you do so using ROS. Follow the instructions in the tutorial to convert
 the result into a yaml file. Place the resulting yaml file in *~/.ros/camera_info/ardrone_front.yaml*.
 Then follow the instructions under *Calibration File for OpenCV camera model*
 in the LSD-SLAM [tutorial](https://github.com/tum-vision/lsd_slam). In following this,
 you may wonder what the *fx fy cx cy* are. These are just the coefficients in
 the projection matrix displayed [here](http://tinyurl.com/ocv-calibration), and
  can be gotten from the last line of the yaml file we created earlier.

### Use of Aliases ###

We have included several aliases in the scripts folder of the repository. Using
 these to startup  all the tools used  helps to both prevent and  catch all the
various problems that could be caused by not running them appropriately.
