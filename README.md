# Mobile Robot with Robotic Arm Simulation

A ROS 2 project implementing a simulated mobile robot
equipped with a 2-joints robotic arm and a camera using Gazebo.

## Overview

This is a little proyect I made to learn gazebo. It consists of a small Differential-Drive robot using two wheels and a caster. It has an extendable tower where the Camera module is house and a 2-joint robotic arc in the back. 

This simulation can be launched as either the full robot or the arm by itself.

## Features

- Differential-drive mobile base.
- 2-DOF robotic arm.
- URDF/Xacro robot description.
- Gazebo simulation.
- Camera

## Pictures
- Full Robot in RVIZ

![Full Robot RVIZ](images/Full_Robot_RVIZ.png)

- Full Robot in Gazebo

![Robot In Gazebo](images/Robot_In_Gazebo.png)

- Just the arm in RVIZ

![Arm Only RVIZ](images/Arm_only.png)

- Camera feed from the robot

![Camera Feed](images/Camera_Feed.png)

- Topic list for control

![Topic List](images/Topic_List.png)

## Repository Structure

TODO

## Requirements

- ROS 2 [Lyrical]
- Gazebo 
- ros_gz
- xacro


## Usage

### Launch simulation

To launch the whole robot:
[ros2 launch mobile_base_bringup mobile_base_gazebo.launch.xml]

To launch the arm:
[ros2 launch mobile_base_bringup arm_gazebo.launch.xml]

## TODO

- Inverse kinematics.
- Autonomous navigation.
- Object manipulation.
- Computer vision integration.

## License

[Apache 2.0]