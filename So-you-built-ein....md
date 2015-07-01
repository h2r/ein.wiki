Congratulations on making it through the readme.

You can now begin using ein to interact with objects using the robot. This tutorial is organized as follows:

* Calibration
* Scanning objects
* Process raw data of each collected class. (Minutes per class).
* Cache detector data for each class (minutes per class).
* Load detectors for a specified subset of objects (fast, can be changed online according to context if you want).
* Define table workspace with the "fence".
* Map objects in workspace yielding detections (may need to tweak this for you if yours is smaller but we have a good routine to start with).
* Get workspace detections to your external program.



The program is has a main executable, ein, with a gui for monitoring behavior, and a client for sending it commands, ein_client.py, which sends commands to ein over a ROS topic. Any program can send commands on the same topic and control ein. It is thus possible to use ein as a standalone apparatus for experiments or to hand control of the robot back and forth between ein and another program.

When ein starts, the arm it controls will move to a ready position in front of the robot in a crane pose with the end effector pointed in the negative z direction.

When you issue a command through the repl you must end with a " ;", space followed by a semi-colon. If you do not leave a space, the semicolon will be parsed as part of the final word.

# Basic Movement

You can move the end effector in Cartesian coordinates using "wasdqe" when focused on a gui window (the main window requires focus on an interior element so if you encounter difficulty try another window like the Gradient Viewer or Object Viewer) or commands issues via the repl: 
```
xUp ;
zDown ;
```
These commands move the end effector by an increment which you can set. The default is 1cm or 0.01. You can reset to the default by issuing
```
setMovementSpeedMoveFast ;
```
Use tab complete to explore related setMovementSpeedMove* commands, and you can find these words in ein_movement.cpp. Next, you can change the orientation of the end effector by issuing 
```
OXUp ;
```
and related commands, which rotates the end effector about the X axis in the positive direction. Shift + "wasdqe" in a gui window will do the same.

Moving one increment at a time is tiresome, so try issuing
```
xUp 5 replicateWord ;
```
This pushes 5 copies of xUp onto the stack and executes, resulting in a movement of 5 cm by default.

# Calibration

# Scanning objects

## Crane Grasp Annotated Quick Scans

## Un-Annotated Full Scan

# Process raw data of each collected class. (Minutes per class).

# Cache detector data for each class (minutes per class).

# Load detectors for a specified subset of objects (fast, can be changed online according to context if you want).

# Define table workspace with the "fence".

# Map objects in workspace yielding detections (may need to tweak this for you if yours is smaller but we have a good routine to start with).

# Get workspace detections to your external program, send commands to ein over a topic.


setTable ;

saveCalibration ;


