# Welcome to the How to Spyker workshop!
## In case your password wasn't the username or jetson.
`rosdep install --from-paths src --ignore-src -r -y`  
`cd catkin_ws`  
`catkin_make`  
`sudo apt-get install ros-melodic-navigation`  

## Let’s create your own package!  
Packages belong in the src folder so, move to that folder.  
`cd ~/catkin_ws/src`  
Create a package by using:  
`catkin_create_pkg spyker_tutorial std_msgs roscpp`  
Go back one folder.  
`cd ..`  
Build catkin workspace.  
`catkin_make`  

Go to the package folder.  
`roscd spyker_tutorial`  
Make a new directory called src.  
`mkdir -p src`  
`cd src`  
Open a new cpp file.  
`gedit publisher.cpp`  
Now, an empty text file should open. copy paste the following code into it and replace the text hello world with your name.  
```
#include "ros/ros.h"
#include "std_msgs/String.h"
#include <sstream>

/**
 * This tutorial demonstrates simple sending of messages over the ROS system.
 */
int main(int argc, char **argv)
{
  /**
   * The ros::init() function needs to see argc and argv so that it can perform
   * any ROS arguments and name remapping that were provided at the command line.
   * For programmatic remappings you can use a different version of init() which takes
   * remappings directly, but for most command-line programs, passing argc and argv is
   * the easiest way to do it.  The third argument to init() is the name of the node.
   *
   * You must call one of the versions of ros::init() before using any other
   * part of the ROS system.
   */
  ros::init(argc, argv, "talker");

  /**
   * NodeHandle is the main access point to communications with the ROS system.
   * The first NodeHandle constructed will fully initialize this node, and the last
   * NodeHandle destructed will close down the node.
   */
  ros::NodeHandle n;

  /**
   * The advertise() function is how you tell ROS that you want to
   * publish on a given topic name. This invokes a call to the ROS
   * master node, which keeps a registry of who is publishing and who
   * is subscribing. After this advertise() call is made, the master
   * node will notify anyone who is trying to subscribe to this topic name,
   * and they will in turn negotiate a peer-to-peer connection with this
   * node.  advertise() returns a Publisher object which allows you to
   * publish messages on that topic through a call to publish().  Once
   * all copies of the returned Publisher object are destroyed, the topic
   * will be automatically unadvertised.
   *
   * The second parameter to advertise() is the size of the message queue
   * used for publishing messages.  If messages are published more quickly
   * than we can send them, the number here specifies how many messages to
   * buffer up before throwing some away.
   */
  ros::Publisher chatter_pub = n.advertise<std_msgs::String>("chatter", 1000);

  ros::Rate loop_rate(0.5);

  /**
   * A count of how many messages we have sent. This is used to create
   * a unique string for each message.
   */
  int count = 0;
  while (ros::ok())
  {
    /**
     * This is a message object. You stuff it with data, and then publish it.
     */
    std_msgs::String msg;

    std::stringstream ss;
    ss << "hello world " << count;
    msg.data = ss.str();

    ROS_INFO("%s", msg.data.c_str());

    /**
     * The publish() function is how you send messages. The parameter
     * is the message object. The type of this object must agree with the type
     * given as a template parameter to the advertise<>() call, as was done
     * in the constructor above.
     */
    chatter_pub.publish(msg);

    ros::spinOnce();

    loop_rate.sleep();
    ++count;
  }


  return 0;
}
```
The next step is to make it a node. Save this file and close. Go back one folder.  
`cd ..`  
Now run:  
`gedit CMakeLists.txt`  
Copy paste the following code somewhere around line 121.
<pre><code>add_executable(publisher src/publisher.cpp)
add_dependencies(publisher ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})
target_link_libraries(publisher ${catkin_LIBRARIES})
</code></pre>
Safe and close the file.
Go back to `cd ~/catkin_ws/` and build with:  
`catkin_make`  
`source ./devel/setup.bash`  
When the build is successful, open a new terminal and Change ROS master IP.  
`export ROS_MASTER_URI=http://172.16.200.38:11311` 
`export ROS_IP=<your own IP>`    
`export ROS_HOSTNAME=your own IP`  
now run your node.  
`rosrun spyker_tutorial publisher`  
If everything went good, your name should show up on the screen.

## Take control over Spyker!
Install the teleop twist package with following command.  
`sudo apt-get install ros-melodic-teleop-twist-keyboard`  
Change ROS master IP.  
`export ROS_MASTER_URI=http://172.16.200.15:11311`  
`rosrun teleop_twist_keyboard teleop_twist_keyboard.py`  
Use the 'i','u','o' keys for driving forward. The'k' key stops the robot and 'm','<','>' are for driving backwards. (US keyboard).  

## Make your own map.
```
<?xml version="1.0"?>
<launch>
  
 <!-- Run move_base -->
    <node pkg="move_base" type="move_base" respawn="false" name="move_base" output="screen">
    <rosparam file="$(find spyker_navigation)/params/costmap_common_params.yaml" command="load" ns="global_costmap" /> 
    <rosparam file="$(find spyker_navigation)/params/costmap_common_params.yaml" command="load" ns="local_costmap" />
    <rosparam file="$(find spyker_navigation)/params/local_costmap_params.yaml" command="load" />
    <rosparam file="$(find spyker_navigation)/params/global_costmap_params.yaml" command="load" /> 
    <!-- <rosparam file="$(find spyker_navigation)/params/base_local_planner_params.yaml" command="load" /> -->
    <rosparam file="$(find spyker_navigation)/params/move_base_params.yaml" command="load" />
    <rosparam file="$(find spyker_navigation)/params/dwa_local_planner_params.yaml" command="load" />

 </node>

</launch> 
```