* We suggest you fork the main code repositories, to simplify maintaining and sharing your changes. This can be done on the GitHub site for each of the repositories:

    https://github.com/GummiArmCE/gummi_interface

    https://github.com/GummiArmCE/gummi_base_template

    https://github.com/GummiArmCE/gummi_ee_handshake

    https://github.com/GummiArmCE/gummi_moveit

* Clone your forks in the `src` folder in your ROS workspace, e.g.:

    `git clone https://github.com/YOUR_USERNAME_HERE/gummi_interface.git`

    `git clone https://github.com/YOUR_USERNAME_HERE/gummi_base_template.git`

    `git clone https://github.com/YOUR_USERNAME_HERE/gummi_ee_handshake.git`

     **NOTE:** For Popeye end-effector (EE) see: https://github.com/GummiFactory/gummi_ee_popeye

    `git clone https://github.com/YOUR_USERNAME_HERE/gummi_moveit.git`

* **Important:** If your clone already exisits get your clone-specific configuration for both your *base* and end-effector (*ee*) by checking out the respective branch, e.g. for 'Ilmarinen' clone:

    `git checkout --track origin/ilmarinen`

If your clone does not exist yet, create it by branching both your *base* and end-effector (*ee*), e.g. for 'Rocky' clone:

    `git branch rocky`

* Install ROS dependencies (assuming ROS Kinetic Kame installed):
    * dynamixel_motor: http://wiki.ros.org/dynamixel_motor, e.g.:

        `sudo apt-get install ros-kinetic-dynamixel-motor`

    * spacenav_node: http://wiki.ros.org/spacenav_node, e.g.:

        `sudo apt-get install ros-kinetic-spacenav-node`

    * ROS MoveIt!: http://moveit.ros.org/install/

* Install other dependencies: 

    * Install SciPy (needed for arm calibration): https://www.scipy.org/install.html

    * Install WxGTK (needed for HMI):

        `sudo  apt-get install python-wxgtk3.0`

    * Install ruamel.yaml: http://yaml.readthedocs.io/en/latest/install.html

* Build and source your workspace (see for bash shell below):

    `catkin_make`

    `source devel/setup.bash`

* Now checkout the [configuring and testing joints](https://github.com/GummiArmCE/docs/wiki/Configuring-and-testing-joints) page for further instructions