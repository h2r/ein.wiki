Most of these sequences can be repeated or modified to have special behavior when looped, like advancing while sweeping.

## Sweeping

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
```
0.5 waitForSeconds 0 setSonarLed 0.5 waitForSeconds 4095 setSonarLed ;
```
```
0 11 switchSonarLed 0.25 waitForSeconds 0 10 switchSonarLed 0.25 waitForSeconds 0 9 switchSonarLed 0.25 waitForSeconds 0 8 switchSonarLed 1 11 switchSonarLed 0.05 waitForSeconds 0 7 switchSonarLed 1 10 switchSonarLed 0.05 waitForSeconds 0 6 switchSonarLed 1 9 switchSonarLed 0.05 waitForSeconds 0 5 switchSonarLed 1 8 switchSonarLed 0.05 waitForSeconds 0 4 switchSonarLed 1 7 switchSonarLed 0.05 waitForSeconds 0 3 switchSonarLed 1 6 switchSonarLed 0.05 waitForSeconds 0 2 switchSonarLed 1 5 switchSonarLed 0.05 waitForSeconds 0 1 switchSonarLed 1 4 switchSonarLed 0.05 waitForSeconds 0 0 switchSonarLed 1 3 switchSonarLed 0.05 waitForSeconds 1 2 switchSonarLed 0.25 waitForSeconds 1 1 switchSonarLed 0.25 waitForSeconds 1 0 switchSonarLed 0.25 waitForSeconds ;
```

```
0.5 waitForSeconds 0 "left_itb_light_outer" digitalIOCommand 0.5 waitForSeconds 0 "left_itb_light_inner" digitalIOCommand 0.5 waitForSeconds 1 "left_itb_light_outer" digitalIOCommand 0.5 waitForSeconds 1 "left_itb_light_inner" digitalIOCommand ;
```
