# Welcome
Welcome to the Spyker Lapland Robotics wiki! On this wiki, you can follow a step-by-step guide to reproduce this project by yourself. The guide is divided into separate topics to keep it structured.

## Requirements:
Basic knowledge of ROS and Linux.  
A tracked vehicle called Spyker.  
Jetson TX2 with the [Ubuntu 18.04 jetpack](https://developer.nvidia.com/embedded/jetpack) installed.  
ESP32 or another microcontroller with at least 3 hardware UART. (Serial connection included)  
Stereolabs ZED2 stereo cam.  
Slamtech RPLiDAR A3.  
Flipsky BLDC motors 140KV.  
Flipsky FSESC 6.6.
Batterypack between 12 and 42 V   

## Preparing ROS
Follow [this tutorial](http://wiki.ros.org/melodic/Installation/Ubuntu) to install ROS Melodic onto the Jetson TX2.  
Next, clone this repository into the home folder and go to the catkin_ws directory.  
`git clone <repolink!>`   
`cd ~/catkin_ws`  
Run `catkin_make` to install all the nodes.

## Wiring
the wiring is pretty straightforward. First, hook the motors up to the ESC. The order of the coil wires does not matter since the controller will handle this. The sensor cables have connectors that only fit in the desired sockets. But, be sure to put the connector onto the socket with its corresponding motor. In the figure below, you can see how to hook up the ESP32 to the motor controller. The RX to TX and TX to RX.    

![schematic](https://github.com/SamKnoors/Spyker-Lapland-Robotics/blob/main/Schematic%20fsesc6.6.png)
  
In the next picture, you can see how to wire three ultrasound sensors to ESP32. The left sensor goes to pin 12, the right sensor to pin 14, and the centre sensor goes to pin 27.  

![wiring ultrasound](https://github.com/SamKnoors/Spyker-Lapland-Robotics/blob/main/Schematic_BP_ultrasound_schematic_2021-05-15.png)

## ESP32
The ESP32 is responsible for controlling the motors over UART and gets commands from the ROS master. Load the code from the folder ESP_Code into the controller.







