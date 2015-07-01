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

When you issue a command through the repl you must end with a " ;", space followed by a semi-colon. If you do not leave a space, the semicolon will be parsed as part of the final word. All ein words begin with lower case and proceed with camel case as a general rule. Tab complete can reveal related words in the repl, and all words are listed with the repl starts. When you add a word, you must recompile and run ein once to generate the word list before starting the repl or tab complete will not recognize your new word.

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
oXUp ;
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

These quantities need to be set for each arm separately.

## Setting the fence.

Ein assumes you will be working on flat table parallel to Baxter's xy plane and that you will restrict the working area so that distracting objects are not visible from the crane grasp pose within the workspace, or "fenced region". This can be observed in the Object Map View which can be viewed in its own window and is replicated in the ein main window. It is the red box. The large oriented circle in the center of the map is Baxter and the small oriented circle is the end effector projected into the plane of the workspace.

Right now you need to change the values of 
```
ms->config.mapSearchFenceXMin = -0.75;
ms->config.mapSearchFenceXMax = 1.00;
ms->config.mapSearchFenceYMin = -1.25;
ms->config.mapSearchFenceYMax = 1.25;
```
within pilotInit() in ein.cpp and recompile to change the fence. Note that these are set twice, once for each hand, so make sure you are changing the values you think you are.

If the fence is not set sufficiently within the working area, ein will become distracted during mapping, causing the workflow to slow and introducing spurious detections. Although spurious detections can be ignored by creating a background image class, it is best to set the fence carefully. If ein gets distracted by the table edge, floor, or another out of workspace object, you should adjust your fence to prevent it.

## Table height.

Ein assumes that there is a table inside the workspace, parallel to Baxter's xy plane and thus at a constant z-coordinate. You must set this height manually, and it must be set carefully if you require flush grasps. This is important to stay on top of because Baxter's sensor value can drift over a short period, so if flush grasps work one day they may miss a couple of days later.

To set the table height, drive the end effector so that the gripper is 1-3 cm above the table and issue
```
setTable ;
```
which should yield something like
```
Looks like the table reading hasn't steadied for the wait of 2 .
  current, last, delta: 0.192946 0.1931 0.000154744
```
repeated in ein's stdout. If you see zeros or spurious values, something is wrong. The values of 0.19 are the OPPOSITE of the z-coordinate of the table in Baxter's base frame. One is the current reading and the other is an average. The third number is the difference. If the difference is small, the average did not "catch up", so run it again, but if the end effector is stationary when you issue the command, it should run for enough iterations to stablize during one call. Note that the end effector position as reported by ein in the main window is NOT the coordinate of the tip of the gripper, but is about 10 cm behind the stock parallel gripper tip.

Issue 
```
saveCalibration ;
```
and you should see something like
```
Writing calibration information to /home/oberlin/dev/catkin_ws/src/ein/streamTest/config/leftCalibration.yml ...done.
```
The table height is now set for this arm and will be reloaded to this value if you restart.
## Gripper mask.
## IR sensor offset.
## Camera intrinsics.
 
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


