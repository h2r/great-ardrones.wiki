Setup
=====

Introduction
------------

We got a Parrot AR-Drone 2.0 Elite quadcopter to fly in a motion capture rig while being controlled by autonomously through a command line interface. We ran LSD-SLAM on the video captured by the drone to simultaneously locate it and map its environment. Below are the tools we used, descriptions of the issues we faced, and the solutions we found.

Packages Required
-----------------

1. [Robot Operating System](http://wiki.ros.org/indigo/Installation/Ubuntu)
2. [Ardrone Autonomy](http://ardrone-autonomy.readthedocs.io/en/latest/installation.html) ROS driver for Parrot AR-Drone 1.0 & 2.0 quadrocopter.
3. [Drone Teleop](https://github.com/odestcj/tutorial_rosbridge_ardrone) CLI to control drone.
4. [vrpn_client_ros](http://wiki.ros.org/vrpn_client_ros) ROS client nodes for the VRPN library, compatible with VICON, OptiTrack, and other hardware interfaces.
5. [ardronecli](https://github.com/h2r/great-ardrones/blob/master/scripts/ardronecli.py) Our own CLI controller


Tips and Tricks
---------------

### Wifi ###


The benefit of connecting the Ar-Drone to wifi is that its own wifi is unprotected whereas it can connect to a protect wifi. We can connect multiple drones to the same wifi, and the computers communicating with the drone can also access the internet. Here is how to have your drone connect to wifi,

1. In ardrone_driver.cpp, comment out the while loop (around line 801) starting with,

*while (-1 == getDroneVersion(".", wifi_ardrone_ip, &ardroneVersion))* 

Add the following lines in its place,

*ardroneVersion.majorVersion = 2;*
*ardroneVersion.minorVersion = 1;*
*ardroneVersion.revision = 163*

2. Install the compiler from [here](http://sourcery.mentor.com/public/gnu_toolchain/arm-none-linux-gnueabi/) that matches the drone's system libraries. 
3. Run the script great-ardrones/scripts/ardrone_wpa_supplicant_make.sh in its own directory. 
4. Copy the results to usr/bin onto the drone. We have stored the results for you [here](
https://www.dropbox.com/sh/56qhxxrf7un0p2o/AACS40XGv4jxsDUIoyPajKqOa?dl=0). You can connect to the drone over telnet. 

### Stabilization Issues with the Parrot Drone ###

The Parrot Drone uses the video captured by its ground pointing camera. If the ground surface is reflective or untextured, the drone is not able to detect itself drifting and hence is unable to stabilize itself as well.
Additionally, flying the drone next to walls cause turbulence and instability.

### Where to Run ROS ###

Precompiled packages for ROS only exist for the last Ubuntu LTS release. One could run it through virtual box; however, some of the other packages such as LSD-SLAM will not run trouble free through virtualbox. Therefore, we recommend using either a machine running native Ubuntu OS or [change root environment](http://wiki.ros.org/ROS/Tutorials/InstallingIndigoInChroot).

### Streaming Optitrack Data ###
Motive is the software that works with the Optitrack system. It only runs on Windows. Motive has a streaming pane with a vrpn streaming engine subsection. This subsection can go out of the Motive window boundary because it is not rubber. This is used to stream position data.

### Connection Issues with vrpn_client_ros ###
vrpn_client_ros is used to receive this position data stream on the machine running ROS.
To debug connection issues, try to use vrpn's CLI tools, such as vrpn_print_devices <track_name>@<vrpn_server>, to verify that a connection to the Tracker object of interest can be established. If you still have connections issues you can try disabling any antivirus software on the machine streaming the vrpn data.


### Use of Aliases ###
We have included several aliases in the scripts folder of the repository. Using these to startup all the tools used helps to both prevent and catch all the various problems that could be caused by not running them appropriately. 