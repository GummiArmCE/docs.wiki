### File Customization for you reduced GummiArm clone
1. Make sure you have completed the installation steps: <br /> https://github.com/GummiArmCE/docs/wiki/Installing
2. Open the file `~/catkin_ws/src/gummi_base_template/config/gummi_base.yaml` and comment out the unavailable joints.
3. Open the file `~/catkin_ws/src/gummi_base_template/launch/controllers_base.launch` and comment out the nodes and params tags refering to the unavailable joints.
3. Open the file `~/catkin_ws/src/gummi_base_template/launch/load_config_base.launch` and comment out the params tags refering to the unavailable joints.
4. For checking purposes, run the following launch-file: <br />
`roslaunch gummi_interface configure.launch` 
<br />

### Dynamixel Motors Configuration (Optional)
For simplicity you might want to physically connect the available motors in a series configuration. However, since the original motor manager is configured to use 3 serial buses, some changes are need to be done.
1. Open the file `~/catkin_ws/src/gummi_base_template/launch/manage.launch` and remove the serial ports that you will not use.
2. Open the file `~/catkin_ws/src/gummi_base_template/launch/controllers_base.launch` and change the args for each joint controller node. Specifically, make sure that the port line refers to the port available in the previous file.
