Rosnode for true-north seeking gyrocompass. Tested on Ubuntu 14.04

Installation:

1. Install ROS. Instructions [here](http://wiki.ros.org/indigo/Installation).
2. Setup ROS workspace. Instructions [here](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment).
3. Install eigen3
```
sudo apt-get install libeigen3-dev
```
4. Clone node into src folder of ROS workspace.
```
git clone https://github.com/andrewspielvogel/kvh_1775.git
```
5. Make you workspace. `cd` into the top level of your ROS workspace and run:
```
catkin_make
```
6. Create a location for the log file storage or to use default make a KVH log directory in `/var/log/` and give proper permissions
```
sudo mkdir /var/log/KVH
```
```
sudo chmod a+rwx /var/log/KVH
```


Using the node:
1. Start ROS core
```
roscore
```
2. Start node
```
roslaunch kvh_1775 kvh_1775.launch
```