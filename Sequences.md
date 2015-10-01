These sequences are stored in ein/back/wiki.back and can be loaded by issuing

```
"wiki" import
```

## Sweeping
After importing, try
```
sweep_windup waitUntilAtCurrentPosition sweep_noadvance waitUntilAtCurrentPosition sweep_unwind
```
Here is some of wiki.back:
```
( 
  ( 
    oXDown 
  ) 30 replicateWord 
) "sweep_windup" store

( 
  ( 
    oXUp
  ) 30 replicateWord 
) "sweep_unwind" store

( 
  ( 
    oXUp 
  ) 30 replicateWord 
  
  ( 
    localYDown 
  ) 20 replicateWord 

  ( 
    oXUp 
  ) 30 replicateWord 
  waitUntilAtCurrentPosition 

  ( 
    zUp 
  ) 10 replicateWord 
  waitUntilAtCurrentPosition 
  
  ( 
    oXDown 
  ) 30 replicateWord 
  
  ( 
    localYUp 
  ) 20 replicateWord 
  
  ( 
    oXDown 
  ) 30 replicateWord 
  waitUntilAtCurrentPosition 
  
  ( 
    zDown 
  ) 10 replicateWord 
) "sweep_noadvance" store

( 
  ( 
    oXUp 
  ) 30 replicateWord 
  
  ( 
    localYDown 
  ) 25 replicateWord 

  ( 
    oXUp 
  ) 30 replicateWord 
  waitUntilAtCurrentPosition 

  ( 
    zUp 
  ) 10 replicateWord 
  waitUntilAtCurrentPosition 
  
  ( 
    oXDown 
  ) 30 replicateWord 
  
  ( 
    localYUp 
  ) 20 replicateWord 
  
  ( 
    oXDown 
  ) 30 replicateWord 
  waitUntilAtCurrentPosition 
  
  ( 
    zDown 
  ) 10 replicateWord 
) "sweep_advance" store
```

## Blinking Lights
After running import, try
```
blink_lightshow
```
or 
```
( blink_arms 4 "blink_times" store 0.05 "blink_deltaT" store blink_sonar_times ) 10 replicateWord
```

Here is some of wiki.back:

```
20 "blink_times" store
0.5 "blink_deltaT" store
(
  (
    blink_deltaT waitForSeconds 
    4095 setSonarLed
    blink_deltaT waitForSeconds 
    0 setSonarLed 
  ) blink_times replicateWord
) "blink_sonar_times" store

0.25 "blink_easeT" store
0.05 "blink_swoopT" store
(
  blink_easeT waitForSeconds 
  1 0 switchSonarLed 

  blink_easeT waitForSeconds 
  1 1 switchSonarLed 

  blink_easeT waitForSeconds
  1 2 switchSonarLed 

  0 "blink_x" store
  (
    blink_swoopT waitForSeconds 
    0 blink_x switchSonarLed
    1  blink_x 3 + castToInteger switchSonarLed
    blink_x 1 + castToInteger "blink_x" store 
  ) 9 replicateWord 

  blink_easeT waitForSeconds 
  0 9 switchSonarLed 

  blink_easeT waitForSeconds 
  0 10 switchSonarLed 

  blink_easeT waitForSeconds
  0 11 switchSonarLed 

) "blink_sonar_swoop" store

1.0 "blink_scale" store
(
  1 "left_itb_light_inner" digitalIOCommand
  1 "right_itb_light_inner" digitalIOCommand
  0.5 blink_scale * waitForSeconds 

  1 "left_itb_light_outer" digitalIOCommand 
  1 "right_itb_light_outer" digitalIOCommand 
  0.5 blink_scale * waitForSeconds 

  0 "left_itb_light_inner" digitalIOCommand 
  0 "right_itb_light_inner" digitalIOCommand 
  0.5 blink_scale * waitForSeconds 

  0 "left_itb_light_outer" digitalIOCommand 
  0 "right_itb_light_outer" digitalIOCommand 

  1.0 blink_scale * waitForSeconds 

) "blink_arms" store

(
  5 "blink_times" store
  0.05 "blink_deltaT" store
  blink_sonar_times

  0.25 "blink_easeT" store
  0.05 "blink_swoopT" store
  ( blink_sonar_swoop ) 1 replicateWord

  0.05 "blink_easeT" store 
  0.01 "blink_swoopT" store
  ( blink_sonar_swoop ) 3 replicateWord

  1.0 "blink_scale" store
  ( blink_arms ) 1 replicateWord
  0.5 "blink_scale" store
  ( blink_arms ) 2 replicateWord
  0.25 "blink_scale" store
  ( blink_arms ) 4 replicateWord
  0.05 "blink_scale" store
  ( blink_arms ) 5 replicateWord
) "blink_lightshow" store
```


