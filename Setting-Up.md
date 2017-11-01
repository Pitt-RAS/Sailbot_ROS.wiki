Here's how to get set up with the ROS code on your computer:

**Initial Setup**
* Make sure you have Ubuntu (preferred) or Debian running on your computer. If you don't want to do a system partition, a good option is VirtualBox software.
* Install ROS: Kinetic Kame by following the directions for your OS at http://wiki.ros.org/kinetic/Installation/
* Make sure you have a GitHub account and can access the Pitt-RAS repositories, including this one.

**Making Project Directory**
* Clone the project repository:
`git clone https://github.com/Pitt-RAS/Sailbot_ROS` 
* This will create a new Sailbot_ROS folder in your current directory. 

* Source ROS variables:
`source /opt/ros/kinetic/setup.bash`
* Build for the first time:
`catkin_make`
* And finally, make your ROS environment be set up automatically in the future:
`source devel/setup.bash`
