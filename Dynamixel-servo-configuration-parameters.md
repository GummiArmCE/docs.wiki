Here are the (typical) custom servo configuration parameters for the arm:

For IDs see below diagram:

![Layout and IDs of arm](https://github.com/GummiArmCE/docs/blob/master/last_gummi_layout.jpg)

Other custom parameters:

* AX servos:
  * Baud: 1000000 (should be matched in *manager.launch* file)

* MX servos:
  * Baud: 500000 (should be matched in *manager.launch* file)
  * Antagonist joint servos (e.g. *biceps* and *triceps*):
    * Multi-turn: Yes
    * Multi-turn offset: 12285
  * Direct drive joints (*upperarm_roll* and *forearm_roll*):
    * Multi-turn: No