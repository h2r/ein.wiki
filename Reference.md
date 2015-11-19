# Commands

## Movement
```
0.5 setSpeed 
0.01 setGridSize
0.6 -0.47 -0.017 0 1 0 0 moveToEEPose 
/* right arm, x y z qx qy qz qw */
```

This useful command snaps the arm to the green strip in the clearance map and points in the direction traveled to get there:
```
pointToClearanceMap 
```

This one turns the last joint by pi radians: 
```
aboutFace
```

```
quarterTurn
```

### Joint Control

Initially, the control mode is set to End Effector Position mode. You can switch to Joint Angle Control Mode by issuing

```
setControlModeAngles
```
and switch back to End Effector Position mode with 
```
setControlModeEePosition
```
You can print the current joint angles to the Ein stdout with
```
printJointAngles
```
When in Joint Angle mode you can set the joint angles with e.g.
```
-0.5 -0.57933 -0.643056 1.37098 0.648439 0.1 -0.1 moveJointsToAngles
```
and you can move one joint by 0.1 by issuing
```
0 0 0 0 0 0 0.1 moveJointsByAngles
```

BE CAREFUL

## Scanning

The stream images are subsampled with a probability which is expected to result in a fixed number of classification crops per class. That fixed number is specified by issuing:
```
400 setExpectedCropsToStream
```
but sampling is used, so the final number of crops will differ by some amount.

To keep the robot from trying to center the object at the beginning of a scan, issue:
```
setScanModeNotCentered 
/* default is setScanModeCentered */
```
## Servoing

```
2 setGradientServoSoftMaxIterations
4 setGradientServoHardMaxIterations
5 setMappingServoTimeout
```

## Mapping

If  work, reset the map blue boxes and the map time stamps by issuing
```
clearMapForPatrol clearBlueBoxMemories mappingPatrol
```

Object viewer blue boxes too large? Are there not enough blue boxes? Try adjusting the "Canny Thresholds":
```
30 35 setTrackbarLoHi
```

Blue boxes erasing eachother? Change their size.
```
fakeBBWidth
50 setFakeBBWidth
```

Empty space stomping the blue boxes? Adjust the buffer skirt within the gray box that doesn't get mapped.
```
mapGrayBoxPixelSkirtCols
110 setMapGrayBoxPixelSkirtCols
mapGrayBoxPixelSkirtRows
60 setMapGrayBoxPixelSkirtRows
```

Blue boxes dissolving?
```
mapFreeSpacePixelSkirt
25 setMapFreeSpacePixelSkirt
```

Advanced features for mapping
```
1 setMapAutoPick 
5 setMapServoMode 
```
Green dots in the map will be visited, and the arm will pursue objects into the yellow dots. The numbers are the distance from the red, so larger numbers mean less space.
```
searchProximity
23 setSearchProximity
pursuitProximity
5 setPursuitProximity
```

This useful command snaps you in

## Pick and Place

By default, when the robot picks an object, it may hand it to you. In order to have the robot stop and hold the object after picking, issue

```
setPlaceModeToHold
```
Other options are
```
setPlaceModeToHand setPlaceModeToHold setPlaceModeToRegister setPlaceModeToShake
```

You can adjust the force exerted by the parallel gripper to determine closure.
The argument is a number between 0 and 100, see Rethink docs for more info.
```
50 setGripperMovingForce
```

You can annotate a 2D grasp by issuing:
```
10 10 2 0 annotate2dGrasp drawMapRegisters
```

Pick up a medicine bottle on its side from crane position. Go to a safe Z coordinate and issue
```
turnAboutY
```
To rotate ninety degrees about the end effector's Y axis. 

Position the arm above a pedestal so that the bottle is positioned above the pedestal but the arm will miss the pedestal as Z decreases and the arm descends. Issue 
```
pressAndRelease
```
and the arm will slowly lower, sense when the path is blocked, set the position to the blocked position, rise to release spring tension, return to the flush position, release, and back away. 

Move to a safe distance and issue
```
unTurnAboutY
```
## Data Stream

To save images and results of picks, issue:
```
enableDiskStreaming 1 setStreamPicks
```
Labels and images will be saved to the stream. To turn pick streaming off, issue:
```
disableDiskStreaming 0 setStreamPicks
```

## Bandits

Bandit learning happens during picks when the learning mode is set appropriately. 
```
setPickModeToLearningAlgorithmC
```

You can choose how to do those picks, three ways being:
```
mapAndPickL
pickFocusedClass
focusedGraspLearning
```

Having just scanned some objects with scanObjectStreamWaypointsIR, issue
```
endArgs "ir_redLetter" "ir_blueBowl" setClassLabels assumeBeeHome 1 changeToHeight "ir_redLetter" setTargetClass setPickModeToLearningAlgorithmC
```

When the arm settles, position the object, in this case "ir_redLetter", under the end effector. Run
```
focusedGraspLearning
```

and the arm will pick that object in a loop, terminating when the algorithm indicates.
```
loadPriorGraspMemoryUniform setPickModeToStaticMarginals
```
changes the marginals to a uniform distribution over the top 10 grasps from the analytic prior and sets the pick mode to sample from this distribution, not modifying it in the process.
```
loadPriorGraspMemoryAnalytic setPickModeToLearningSampling
```
calculates the analytic prior and sets picks to perform Thompson sampling starting from from there.

## Gripper Buttons
Long button closes, circle button opens.

## Arm Buttons
Pressing the back arrow clears the stacks. Pressing the Rethink button pushes an eePose word for the current position onto the stack. Pushing the selector wheel toggles Ein's zero G mode so you can freely move the arm. If zero G mode is enabled, Ein will not move the arm, so make sure to disable it when you are done with it.

## Shoulder Button
Pressing the shoulder button will enable / disable the robot.

## ITB Lights
0 and 1 enable and disable, choose from 
left_itb_light_inner, right_itb_light_inner, torso_left_itb_light_inner, torso_right_itb_light_inner
Outer Lights: left_itb_light_outer, right_itb_light_outer, torso_left_itb_light_outer, torso_right_itb_light_outer and issue:
```
1 "left_itb_light_inner" digitalIOCommand
0 "left_itb_light_inner" digitalIOCommand
```
## Halo Lights
Issue
```
50.0 setRedHalo
50.0 setGreenHalo
```

with a value between 0.0 and 100.0 to control the red and green channels.

## Sonar Lights
Use the instructions from the Rethink API page to determine the UInt16 to send, and issue
```
4095 setSonarLed
0 setSonarLed
```
Setting to 0 reverts to automatic control. Or issue 
```
0 8 switchSonarLed
1 8 switchSonarLed
```
to turn the eighth led (numbered 0 through 11) on or off.
To force all lights off, issue
```
0 0 switchSonarLed 0 setSonarLed
```

If all systems are up, the message won't be published fast enough to make the lights stay on. But if you issue
```
shutdownToSensorsAndMovement
```
the main loop will turn over fast enough. Issue
```
bringUpAllNonessentialSystems
```
to undo.

# Program Data

## Internal Data

## ROS Topics
