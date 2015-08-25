# Arm Buttons

Pressing the arrow button on the arm clears the call stack.

Pressing the dial button toggles in and out of zero g mode.

Pressing the Rethink button pushes an EePoseWord of the current end effector location onto the stack. To push the current pose from the command line, use
```
pushCurrentPose ;
```

These three buttons can be used together to gather a series of poses which can be used as grasp annotations, scan points, or movements waypoints.


# 3d Grasp and Placement Points
```
start3dGraspAnnotation ;
```

```
add3dGrasp ;
<EePoseWord> add3dGraspPoseWord ;
```

```
addPlaceOverPoint ;
addPlaceUnderPoint ;
```

```
save3dGrasps ; 
writeFocusedClass ;
```

# Pick Commands

```
"brownMug" deliverObject ;
-17 "table3" "brownMug" moveObjectToObjectByAmount ;
```

## Pick Mode

## Place Mode

## Grasp Mode

# Scanning

```
<EePoseWord> <EePoseWord> scanObjectStreamWaypointsIR ;
<EePoseWord> <EePoseWord> scanObjectStreamWaypoints3d ;
```

## Scan Mode

# Mapping

```
<EePoseWord> <EePoseWord> mapWaypoints ;
```

## Patrol Mode