# Program Data

## Internal Data

## ROS Topics

# Commands

## Movement
```
0.5 setSpeed 
0.01 setGridSize
0.6 -0.47 -0.017 0 1 0 0 moveToEEPose 
(right arm, x y z qx qy qz qw)
```

## Scanning

The stream images are subsampled with a probability which is expected to result in a fixed number of classification crops per class. That fixed number is specified by issuing:
```
400 setExpectedCropsToStream
```
but sampling is used, so the final number of crops will differ by some amount.

To keep the robot from trying to center the object at the beginning of a scan, issue:
```
setScanModeNotCentered 
(default is setScanModeCentered)
```

## Mapping
Blue boxes too large? Are there not enough blue boxes? Try adjusting the "Canny Thresholds":
```
30 35 setTrackbarLoHi
```

Advanced features for mapping
```
1 setMapAutoPick 
5 setMapServoMode 
```

## Pick and Place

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
```
<> <> <> <> <> <> setSisFlags
```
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

# Old

Ein

2: Shift to ready position on the front table.
capslock + @: assume wholeFoodsCounter1
c r c: clear call stack
capslock + shift d: queues scan program
y: execute what is in the queue
capslock + page up/page down: select target to pick
u:  display where the end effector is located
capslock + q: vision cycle
capslock + b: toggle publish objects
capslock + f: reinitialize and retrain everything
capslock + n: listen for pick requests from fetch command
capslock + v: thompson sampling test
capslock + I: count grasp

capslock + w: queues pick program

capslock + -: samples from Thompson
capslock + =: empty-a

numlock + X: Organize windows
capslock + z: load target class range map into register 1
numlock + 6: select best available grasp (not used)
numlock + ,: select best available grasp (used by capslock + w)
capslock + t: synchronic servo
capslock + Y: quick fetch taragetClass
numlock + a: drawMapRegisters
numlock + +: shift grasp gear

Grasp gear 2 on handle is a good grasp. 

Saving candidates:
capslock + A:
capslock + numlock + u:
capslock + numlock + A:  SAVE GRASP ME
capslock + Z
capslock + numlock + i: set grasp memories from classGraspMemories

numlock + s: select max target NOT cumulative
numlock + S: select max target cumulative
S
capslock + numlock + s, d, f: change current pick mode

capslock + numlock + ;: height learning


Command:                         
catkin_make && gdb --args ./devel/lib/node/ein  _data_directory:="$(rospack find node)/ein_data1" _vocab_file:="vocab.yml" _knn_file:="knn.yml" _label_file:="labels.yml" _left_or_right_arm:="left" _gray_box_left:=90 _gray_box_right:=90 _gray_box_bot:=60 _add_blinders:=0 left


General notes:

crc:  clears the stack
y:  Runs what is on the stack

Training new model:
capslock + shift d: queues scan program


Prior (grasping):
2: move to position 2
capslock + pageup: select target class
capslock + backspace: load prior 
capslock + numlock + s: prior
capslock + w:  queue pick command


Training (grasping):
2: move to position 2
capslock + pageup: select target class
capslock + backspace: load prior (if desired)
capslock + numlock + d: select learning sampling 
capslock + w:  queue pick command
capslock + numlock + A: save the learned numbers

Marginal (grasping):
restart the program
2: move to position 2
capslock + pageup: select target class
capslock + =: load marginals.  Verify they are in Grasp Memory Sample window.
capslock + numlock + d: select learning sampling 
capslock + w:  queue pick command


Training height:
capslock + pageup: select target class
capslock + numlock + backspace: load prior (if desired)
capslock + numlock + :: queue height learning




**********************************************************************
ein_data_height_done (height, no grasp, possibly bad contrast)
ein_data_contrast (no height, no grasp, good contrast)
ein_data (baseline scans, possibly bad contrast)
ein_data_combine1 (height, no grasp, fixes)
 * really good models








Ein MIT Visit

Pull.
Copy the folder node/default/objects to node/ein_dataDefault.
Copy the contents of node/default/config to node/ein_dataDefault.


From the root of your catkin workspace, run the following command:

catkin_make && gdb --args devel/lib/node/ein _data_directory:="$(rospack find node)/ein_dataDefault" _vocab_file:="vocab.yml" _knn_file:="knn.yml" _label_file:="labels.yml" _run_prefix:="ISRR" _left_or_right_arm:="left" left

And enter 'r' to start the program from within gdb. If the robot is enabled it should move to a ready position.

In a different window run:

rosrun node ein_client.py left

to start the repl. Enter:

fillClearanceMap loadIkMap ;

and the Object Map View should change to reflect a mapping of a cross section of the ik space. There should be
red, light red, yellow, and green dots. Note, a space between the last word and the semi-colon is necessary.

Make sure numlock and capslock are off. With the Object Map View focused, use 'a','d','q', and 'e' to move the arm
deep within green territory. Place an object directly under the arm. Run the following command in the repl:

scanObject ;

and follow the instructions in the ein terminal window to scan the object.

At any time, run

guiShowAll ;

from the repl to show all of the windows.

When scanning finishes, models will be trained with an object class corresponding to each subfolder
of ein_dataDefault. Since there are no RGB images for
background, blueBowl, brownCup, and brush, models will be trained for those classes but with no positive examples
for them, nothing will ever be classified as one of those objects. So those folders can be removed at this point
(they were necessary earlier for picking to work with those classes and the pretrained knn and vocab).

loop example:
```
 0 10 start waitUntilAtCurrentPosition xDown xDown xDown xDown waitUntilAtCurrentPosition xUp xUp xUp xUp next ;
```