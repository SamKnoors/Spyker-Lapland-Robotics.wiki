# Welcome to the How to Spyker workshop!
## in case your password wasn't the username or jetson.
`rosdep install --from-paths src --ignore-src -r -y`  
`cd catkin_ws`  
`catkin_make`  
`sudo apt-get install ros-melodic-navigation`  

## Let’s create your own package!  


## Take control over Spyker!
Install the teleop twist package with following command.  
`sudo apt-get install ros-melodic-teleop-twist-keyboard`  
Change ROS master IP.  
`export ROS_MASTER_URI=http://172.16.200.15:11311`  
`rosrun teleop_twist_keyboard teleop_twist_keyboard.py`  
Use the 'i','u','o' keys for driving forward. The'k' key stops the robot and 'm','<','>' are for driving backwards. (US keyboard).  

## 

