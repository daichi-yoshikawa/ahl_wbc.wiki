# ahl_wbc wiki
When you control a robot with many joints, it's hard to compute a desired angle/torque set of joints.<br>
Traditional approach is inverse kinematics(IK), which is a geometric solution.<br>
IK-based control is still good, but here is a different approach, whole body control.<br>
ahl_wbc computes a desired angle/torque set, given a desired position/orientation of a robot's fingertip.

## What is Whole Body Control ?
Here, hole body control means a control framework proposed by Prof. Oussama Khatib.
The framework is also known as "task space control", "operational space control", or "operational space formulation".

If you use this framework,
* you can easily control robots with many joints (See video clips below!)
* you can add force control with the same framework
* you don't need inverse kinematics

Reference : [The operational space framework](http://cs.stanford.edu/group/manips/publications/pdfs/Khatib_1993_JSME.pdf)

## Contents
### Packages
* wbc/ahl_robot :
  Implement kinematics including transformation, computation of Jacobian and mass matrix.
* wbc/ahl_robot_controller : Provide joint space control and task space control
* samples/ahl_youbot_description : Contain urdf description of YouBot
* samples/ahl_pr2_description : Contain urdf description of PR2
* samples/ahl_red_arm : Contain sdf description of original red arm
* samples/ahl_robot_samples : Provide Gazebo simulation using the above models and ahl_wbc

## How does it work ?
As mentioned above, ahl_wbc's main feature is to compute a set of desired joint angle/torque, give desired position/orientation of fingertip.

Cool thing is that an arbitrary open-chain manipulator/mobile-manipulator is supported.<br>
Also, multiple arm can be controlled simultaneously.<br>
Furthermore, you don't have to implement inverse kinematics(IK) yourself, because this control framework doesn't require it.

You might think it's impossible to control the robot without IK, but believe me, we can.<br>
Here are demo videos.
* Task space control of PR2.                   
[![](http://img.youtube.com/vi/7pHPHKFTwZs/0.jpg)](https://www.youtube.com/watch?v=7pHPHKFTwZs)

* Task space control of mobile manipulator(Kuka YouBot).   
[![](http://img.youtube.com/vi/RHdLje50RXQ/0.jpg)](https://www.youtube.com/watch?v=RHdLje50RXQ)

* Task space control of 7 DOF manipulator.   
[![](http://img.youtube.com/vi/v_i-LgaJ5WM/0.jpg)](https://www.youtube.com/watch?v=v_i-LgaJ5WM)

* Task space control of 11 DOF manipulator.   
[![](http://img.youtube.com/vi/oKqCsFAzx4k/0.jpg)](https://www.youtube.com/watch?v=oKqCsFAzx4k)

## Prerequisites
* [Ubuntu 14.04 LTS](http://www.ubuntu.com/download)
* [ROS](http://wiki.ros.org/) [Indigo](http://wiki.ros.org/indigo/Installation), [Jade](http://wiki.ros.org/jade/Installation) (Jade is preferable)
* [Gazebo 5.0](http://gazebosim.org/) or later
* [ros-control](http://wiki.ros.org/ros_control) and [ros-controllers](http://wiki.ros.org/ros_controllers) (for gazebo simulation)