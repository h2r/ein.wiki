Most of these sequences can be repeated or modified to have special behavior when looped, like advancing while sweeping.

## Sweeping
First returns, second advances.
```
zDown 10 replicateWord waitUntilAtCurrentPosition oXDown 30 replicateWord localYUp 20 replicateWord oXDown 30 replicateWord waitUntilAtCurrentPosition zUp 10 replicateWord waitUntilAtCurrentPosition oXUp 30 replicateWord localYDown 20 replicateWord oXUp 30 replicateWord waitUntilAtCurrentPosition ;

zDown 10 replicateWord waitUntilAtCurrentPosition oXDown 30 replicateWord localYUp 20 replicateWord oXDown 30 replicateWord waitUntilAtCurrentPosition zUp 10 replicateWord waitUntilAtCurrentPosition oXUp 30 replicateWord localYDown 25 replicateWord oXUp 30 replicateWord waitUntilAtCurrentPosition ;
```

## Blinking Lights
```
0.5 waitForSeconds 0 setSonarLed 0.5 waitForSeconds 4095 setSonarLed ;
```

```
0.5 waitForSeconds 0 "left_itb_light_outer" digitalIOCommand 0.5 waitForSeconds 0 "left_itb_light_inner" digitalIOCommand 0.5 waitForSeconds 1 "left_itb_light_outer" digitalIOCommand 0.5 waitForSeconds 1 "left_itb_light_inner" digitalIOCommand ;
```
