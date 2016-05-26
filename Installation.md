Rosnode for true-north seeking gyrocompass. Tested on Ubuntu 14.04

Installation:

- Install ROS. Instructions [here](http://wiki.ros.org/indigo/Installation).
- Setup ROS workspace. Instructions [here](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment).
- Install eigen3
```
sudo apt-get install libeigen3-dev
```
- Clone node into src folder of ROS workspace.
```
git clone https://github.com/andrewspielvogel/kvh_1775.git
```
- Make you workspace. `cd` into the top level of your ROS workspace and run:
```
catkin_make
```
- Create a location for the log file storage or to use default make a KVH log directory in `/var/log/` and give proper permissions
```
sudo mkdir /var/log/KVH
```
```
sudo chmod a+rwx /var/log/KVH
```


Using the node:
- Start ROS core
```
roscore
```
- Start node
```
roslaunch kvh_1775 kvh_1775.launch
```