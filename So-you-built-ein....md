Congratulations on making it through the readme.

You can now begin using ein to interact with objects using the robot.

The program is has a main executable, ein, with a gui for monitoring behavior, and a client for sending it commands, ein_client.py, which sends commands to ein over a ROS topic. Any program can send commands on the same topic and control ein. It is thus possible to use ein as a standalone apparatus for experiments or to hand control of the robot back and forth between ein and another program.

