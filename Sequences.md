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


