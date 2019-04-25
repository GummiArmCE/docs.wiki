**Warning:** Do not launch the arm for the first time without following the below configuration steps, as each arm will be assembled slightly differently (e.g. different tendon lengths).

1. Configure and test each **direct-drive** joint (upper-arm roll, forearm-roll, and hand typically):

    * Ensure the servo horns are mounted according to specifications (notch on servo horn lining up with notch on servo axle for MX servos)
    * Manually move each servo to its zero position (notch on axel/horn pointing upwards to top of servo).
    * Now mount the respective next links according to drawing [here](https://github.com/GummiArmCE/docs/wiki/Building). These are the zero positions.
    * When following steps for configuring antagonist joints below, direct drive joints will startup at these positions.

2. Configure and test each **antagonist** joint:

    * For all MX-series servos used as actuators in antagonist joints (only), [configure for multi-turn](https://github.com/GummiArmCE/docs/wiki/Configuring-MX-multi-turn).
    * Then you should [check the encoders are mounted correctly](https://github.com/GummiArmCE/docs/wiki/Check-agonist-antagonist-encoder), with pulley-wheels unmounted.
    * Now follow [steps here](https://github.com/GummiArmCE/docs/wiki/Mount-agonist-antagonist-tendon-pulleys) to mount pulley-wheels correctly for uni-directional antagonist joints, or [steps here](https://github.com/GummiArmCE/docs/wiki/Mount-bi-directional-agonist-antagonist-tendon-pulleys) for bi-directional antagonist joints.
    * Finally, configure and test the closed-loop joint controller, by following [steps here](https://github.com/GummiArmCE/docs/wiki/Testing-closed-loop-control-of-antagonist-joints).

3. Now you should be ready to get the arm [running](https://github.com/GummiArmCE/docs/wiki/Running).