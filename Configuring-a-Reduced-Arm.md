1. Make sure you have completed the installation steps: <br /> https://github.com/GummiArmCE/docs/wiki/Installing
2. Open the file `~/catkin_ws/src/gummi_base_template/config/gummi_base.yaml` and comment out the unavailable joints.
3. Open the file `~/catkin_ws/src/gummi_base_template/launch/controllers_base.launch` and comment out the nodes and params tags refering to the unavailable joints.
3. Open the file `~/catkin_ws/src/gummi_base_template/launch/load_config_base.launch` and comment out the params tags refering to the unavailable joints.
4. For checking purposes, run the following launch-file: <br />
`roslaunch gummi_interface configure.launch`

