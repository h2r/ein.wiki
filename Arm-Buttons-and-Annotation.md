# Arm Buttons

Pressing the arrow button on the arm clears the call stack.

Pressing the dial button toggles in and out of zero g mode.

Pressing the Rethink button pushes an EePoseWord of the current end effector location onto the stack. To push the current pose from the command line, use
```
pushCurrentPose
```

These three buttons can be used together to gather a series of poses which can be used as grasp annotations, scan points, or movements waypoints.


# 3d Grasp and Placement Points
Place the arm above the object to be annotated so that it is near the vanishing point. To register the pose of the object, issue
```
start3dGraspAnnotation
```

After registration has finished, you an move the end effector to a point in space and issue any of
```
add3dGrasp
addPlaceOverPoint
addPlaceUnderPoint
```
to add the arm's eePose as one of the corresponding annotations. Alternatively, you can issue
```
<EePoseWord> add3dGraspPoseWord
```
if you don't want to move the arm to that pose (grasps only for now).

To save annotations, issue one of
```
save3dGrasps
writeFocusedClass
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
<EePoseWord> ... <EePoseWord> scanObjectStreamWaypointsIR
<EePoseWord> ... <EePoseWord> scanObjectStreamWaypoints3d
```

## Scan Mode

# Mapping

```
<EePoseWord> ... <EePoseWord> mapWaypoints
```

## Patrol Mode