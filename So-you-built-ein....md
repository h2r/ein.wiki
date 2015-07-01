Congratulations on making it through the readme.

You can now begin using ein to interact with objects using the robot. This tutorial is organized as follows:

* Calibration
* Scanning objects
* Process raw data of each collected class.
* Cache detector data for each class.
* Load detectors for a specified subset of objects online.
* Map objects in workspace yielding detections.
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

There are some quantities pertaining to the workspace and end effector that need to be collected so that ein can make simplifying assumptions about your workspace and calibrate the sensors to your Baxter and gripper of choice.

* Setting the fence.
* Table height.
* Gripper mask.
* IR sensor offset.
* Camera intrinsics.

## Setting the fence.

Ein assumes you will be working on flat table parallel to Baxter's xy plane and that you will restrict the working area so that distracting objects are not visible from the crane grasp pose within the workspace, or "fenced region". 

Right now you need to change the values of 
```
ms->config.mapSearchFenceXMin = -0.75;
ms->config.mapSearchFenceXMax = 1.00;
ms->config.mapSearchFenceYMin = -1.25;
ms->config.mapSearchFenceYMax = 1.25;
```
within pilotInit() in ein.cpp and recompile to change the fence. Note that these are set twice, once for each hand, so make sure you are changing the values you think you are.

If the fence is not set sufficiently within the working area, ein will become distracted during mapping, causing the workflow to slow and introducing spurious detections. Although spurious detections can be ignored by creating a background image class, it is best to set the fence well. 
 
# Scanning objects

## Crane Grasp Annotated Quick Scans

## Un-Annotated Full Scan

# Process raw data of each collected class.

# Cache detector data for each class.

# Load detectors for a specified subset of objects.

# Define table workspace with the "fence".

# Map objects in workspace yielding detections.

# Get workspace detections to your external program, send commands to ein over a topic.


setTable ;

saveCalibration ;


