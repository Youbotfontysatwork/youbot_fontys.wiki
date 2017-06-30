# Welcome to the Fontys@Work wiki!
This wiki contains all the instructions for installation and documentation for the Fontys@Work Youbot team. 

## Index
* Installation
* Manipulation
* Vision
* Referee box communication
* Interface
* Using the Youbot

### Installation
This process should be done on the PC which will be connected with the Youbot.
Installing the git is straight forward.
Navigate to your catkin_ws/src and run
> $ git clone https://github.com/Youbotfontysatwork/youbot_fontys

Cd back to the catkin_ws dir and run
> $ catkin_make

Now install MoveIt!
> $ sudo apt-get install ros-indigo-moveit

> $ source /opt/ros/indigo/setup.bash

And ORK
> $ sudo apt-get install ros-indigo-object-recognition-core

Make sure the following packages are installed as well:
* ros-indigo-object-recognition-ros
* ros-indigo-object-recognition-tabletop
* ros-indigo-object-recognition-msgs
* ros-indigo-object-recognition-reconstruction

If not, run:
> $ sudo apt-get install ros-indigo-object-recognition-ros

> $ sudo apt-get install ros-indigo-object-recognition-tabletop

> $ sudo apt-get install ros-indigo-object-recognition-msgs

> $ sudo apt-get install ros-indigo-object-recognition-reconstruction

For more information on ORK and MoveIt! you can go to:
http://wg-perception.github.io/object_recognition_core/

http://moveit.ros.org/

Make sure AMCL and Gmapping are installed, if not, run:
> $ sudo apt-get install ros-indigo-amcl

> $ sudo apt-get install ros-indigo-slam-gmapping

The Youbot uses a BlasterX Senz3D camera for vision. To make the camera work well with this system we need to install the realsense packages:
> $ sudo apt-get install ros-indigo-realsense-camera

> $ wget -O enable_kernel_sources.sh http://bit.ly/en_krnl_src

> $ bash ./enable_kernel_sources.sh

> $ sudo apt-get update

CD to /opt/ros/indigo/share/object_recognition_tabletop/conf and run
> $ sudo gedit detection.object.ros.ork

Now copy and paste the entire file with the following:
```
source1:
  type: RosKinect
  module: 'object_recognition_ros.io'
  #
  # Example parameters to set (the default settings are using the ros topics starting with /camera/....) 
  #  
  parameters:
    #crop_enabled: True
    #x_min: -0.4
    #x_max: 0.4
    #y_min: -1.0
    #y_max: 0.2
    #z_min: 0.3
    #z_max: 1.5
    rgb_image_topic: '/camera/color/image_raw'
    rgb_camera_info: '/camera/color/camera_info'
    depth_image_topic: '/camera/depth/image_raw'
    depth_camera_info: '/camera/depth/camera_info'

sink1:
  type: TablePublisher
  module: 'object_recognition_tabletop'
  inputs: [source1]

sink2:
  type: Publisher
  module: 'object_recognition_ros.io'
  inputs: [source1]


pipeline1:
  type: TabletopTableDetector
  module: 'object_recognition_tabletop'
  inputs: [source1]
  outputs: [sink1]
  parameters:
    table_detector:
        min_table_size: 4000
        plane_threshold: 0.01
    #clusterer:
    #    table_z_filter_max: 0.35
    #    table_z_filter_min: 0.025

pipeline2:
  type: TabletopObjectDetector
  module: 'object_recognition_tabletop'
  inputs: [source1, pipeline1]
  outputs: [sink2]
  parameters:
    object_ids: 'all'
    tabletop_object_ids: 'REDUCED_MODEL_SET'
    db:
      type: CouchDB
      root: http://localhost:5984
      collection: object_recognition
```

You can change the rgb and depth topics to whatever topic you need ORK to subscribe to.

## Manipulation
This project uses MoveIt! for controlling the arm. To test or use just the arm run:
> $ roslaunch youbot_launch youbot_arm_only.launch

More information about programming the move_group in python can be found at: http://docs.ros.org/hydro/api/pr2_moveit_tutorials/html/planning/scripts/doc/move_group_python_interface_tutorial.html
(Altough the arm_state.py can also be used as an example)

## Vision
Running the vision is a little bit more complicated. To add objects to the server and run the tabletop node you can go to: http://wg-perception.github.io/ork_tutorials/tutorial02/tutorial.html
Make sure the camera is running as well:
> $ roslaunch realsense_camera sr300_nodelet_default.launch

## Referee box communication

The referee box communication is made up of 2 components: the referee box giving the tasks, and the referee box client (application of the robot). Information about how to implement the referee box can be found on the following github: https://github.com/industrial-robotics/atwork_central_factory_hub.

For running the referee box client for the robot it is first important to clone the atwork_refbox_com in your source directory to unable the protobuff communication libraries and the at_work messages library for your system to be able to read all communication messages in relation with the referee box.

> $ cd <catkin_workspace>/src

> $ git clone https:://github.com/industrial-robotics/atwork_refbox_comm.git

> $ cd atwork_refbox_comm

> $ git submodule init

Feedback about the submodule being initiated should be given. 

> $ git submodule update

> $ cd ..

> $ catkin_make

Some errors could occur concerning the protocol buffers. Most of the Ubuntu versions already have it built in. What would then be recommended would be to follow the following actions in a terminal, downloading the libraries used by the referee box:

> $ sudo add-apt-repository ppa:timn/clips
 
> $ sudo apt-get update

> $ sudo apt-get install libmodbus-dev libclips-dev clips libclipsmm-dev \
>                      protobuf-compiler libprotobuf-dev libprotoc-dev \
>                      libmodbus-dev \
>                      libglibmm-2.4-dev libgtkmm-3.0-dev libncurses5-dev \
>                      libncursesw5-dev libyaml-cpp-dev libavahi-client-dev git \
>                      libssl-dev libelf-dev mongodb-clients \
>                      mongodb libzmq3-dev

> $ sudo apt-get install mongodb-dev boost1.54-all-dev

Afterwards to check whether the applied changes solved the issue.

> $ cd <catkin_workspace>/

> $ catkin_make

There are two ways to use the referee box, this application does not work inside the ROS system. The referee box communicates via the server with the referee client which is the link between the protobuff communication and the ROS communication, the link between the referee box and the rest of the robot applications. For the referee box communication to be operational in the atwork_refbox_ros_client/ros/launch directory, it is compulsory to adjust the parameters of the referee client launch file.  The referee box can or be used on the same machine as the robot or on a remote machine. For both situations an example is shown. This would be an example for configuring the parameters to make it run on the same machine:
```
  <param name="remote_refbox" type="bool" value="false"/>
        <param name="host_name" type="string" value="localhost"/>
```
Now an example of when it is running on a remote machine:
```
  <param name="remote_refbox" type="bool" value="true"/>
        <param name="host_name" type="string" value="10.42.0.255"/>
```

Make sure that the IP address you are using is set in aggregation with the configuration of the referee box in its yalm file (https://github.com/industrial-robotics/atwork_central_factory_hub).

Notice: The variable "host_name" is "localhost" when it is running on the same machine and your actual IP address when used in remotly in a server. The IP address ending with "255" has the peculiarity to allow communication in both ways, highly recommended for a fully functional system, using another ending could block sending data or receiving.
 
Afterwards, the ports need to be configured, also in aggregation with the configuration of the referee box in its yalm file (https://github.com/industrial-robotics/atwork_central_factory_hub) :
```
 <!-- refree box port when it is running on remote machine as client -->
        <param name="public_port" type="int" value="4444"/>

        <!-- refree box ports when it is running on same machine as client -->
        <param name="refbox_send_port" type="int" value="4444"/>
        <param name="refbox_recv_port" type="int" value="4445"/>

        <!-- client/team port when refbox is running on remote machine -->
        <param name="team_port" type="int" value="4446"/>

        <!-- client/team port when refbox is running on same machine -->
        <param name="team_recv_port" type="int" value="4446"/>
        <param name="team_send_port" type="int" value="4447"/>
```
Depending on the choice you made of using the referee box on the remote machine or not, only the relevant parameters are read. Therefore no need to remove the parameters of the internal ports when used on the same machine when referee box client is configured to work remotely and vise-versa.

Notice: During the competition the robot cannot have it's own server, the robot is obliged to be connected to the referee box server provided by the competition. In theory the referee box CLIENT should not be run on a remote machine but on the robot itself. Nevertheless for testing the referee box client can be running on a remote machine but only if the atwork_refbox_com package is installed in both the robot and the remote computer.  

To launch the referee box client here are the following commands:

> cd [workspace]/src/atwork_refbox_ros_client/ros/launch/

> roslaunch robot_example_ros.launch

## Interface
The interface should be used o e different PC that is connected to the master PC of the Youbot. The inter face can be cloned to the <catkin_workspace>/src:
> $ cd <catkin_workspace>/src

> $ git clone https://github.com/BasB1/youbot_interface

How the interface works is described on the github: https://github.com/BasB1/youbot_interface.
Using the interface is simple: first of you can use the interface while mapping or after mapping. Its important that there is a map transform (which will be published by gmapping or AMCL) and a base_link transform, else the interface will not start.

# Using the Youbot
Make sure that the Youbot PC and the remote PC are connected. To do this you can create a wireless network from the Youbot PC. Select the "youbot" profile and start the network. The remote PC should be connected to the "youbot" network as well. Is connection issues persist, check the bashrc if they export the right IP's (check: wiki.ros.org/ROS/Tutorials/MultipleMachines).  

## Mapping
Before using the Youbot it needs a map of its environment. Without a map global planning is not possible. Before mapping the Youbot should be placed on the starting position. This makes the interpretation of the coordinates easier. On the Youbot PC run:
> $ roslaunch youbot_launch youbot_slam.launch

And on the remote PC run:
> $ roslaunch youbot_interface nav_marker.launch

> $ rosrun teleop_twist_keyboard teleop_twist_keyboard.py

The second command starts the controll of the Youbot. Make shure the speed is set to ~0.2m/s!
After mapping you can run:
> $ rosrun map_server map_saver -f home/Youbot/catkin_ws/src/youbot_fontys/youbot_launch/map/[your_map]

## Navigating
To run the navigation we need to change the stndard map first. Open the youbot_slam.launch file in the youbot_launch/launch map and change the name of the map to the new map in line 11.
```XML
<node name="map_server" pkg="map_server" type="map_server" args="$(find youbot_launch)/map/[your_map].yaml" />
```
You can do this in the youbot_competition.launch file as well.
After editing the maps name you can launch the launch file and start navigating the Youbot (either through the interface or the ref box).

## Competition
Running:
> $ roslaunch youbot_launch youbot_competition.launch

will put the Youbot in competition mode. Make sure that the ref box is sending a test when you run this launch file. 

## Media

Here is a link to a video showing the run of the youbot going through a basic navigation test with a couple of waypoints: https://youtu.be/RBl9ETxKLMo.

## Problems and Issues
Sometimes things dont work as expected, or dont work at all. Unfortunaly a big part of this github uses existing packages we dont controll or maintain. MoveIt!, ORK, and the navigation stack are out of our controll. But we do know there can be connection issues over the network. There fore we highly recommend you to setup zeroconf: http://wiki.ros.org/zeroconf. This package lets you configure your network once.
