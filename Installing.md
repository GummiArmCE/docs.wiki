* Clone GummiArm repository, e.g.:

    `git clone https://github.com/mstoelen/GummiArm.git`

* Install SciPy (needed for arm calibration): https://www.scipy.org/install.html

* Install WxGTK (needed for HMI):

    `sudo  apt-get install python-wxgtk3.0`

* Install ruamel.yaml: http://yaml.readthedocs.io/en/latest/install.html

* Install ROS dependencies (assuming ROS Kinetic Kame installed):
    * dynamixel_motor: http://wiki.ros.org/dynamixel_motor, e.g.:

    `sudo apt-get install ros-kinetic-dynamixel-motor`

    * spacenav_node: http://wiki.ros.org/spacenav_node, e.g.:

    `sudo apt-get install ros-kinetic-spacenav-node`

    * ROS MoveIt!: http://moveit.ros.org/install/

* Build and source your workspace (see for bash shell below):

    `catkin_make`

    `source devel/setup.bash`

* Now checkout the [configuring and testing joints](https://github.com/GummiArmCE/docs/wiki/Configuring-and-testing-joints) page for further instructions