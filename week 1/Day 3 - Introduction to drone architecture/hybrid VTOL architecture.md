**Hybrid VTOL architecture**  

<img src="image-11.png" width="350">  

A hybrid VTOL has additional propulsion requirements compared with a conventional multirotor.  

For a lift-and-cruise configuration, we have:  
• Dedicated vertical lift motors    
• A separate cruise motor  
• Corresponding ESCs  
• Fixed wings  
• Flight controller capable of managing the different flight modes  

<img src="image-13.png" width="400">  

## Why is transition logic important?  

Imagine the aircraft is hovering.  
The vertical lift motors are supporting its weight.  
Now the aircraft begins accelerating forward.  
As forward speed increases, the wings begin generating lift.  
The flight controller must coordinate the propulsion systems so that the aircraft maintains sufficient total lift throughout the transition.  
If vertical thrust is reduced too early, the aircraft may lose altitude.  
If it is maintained unnecessarily for too long, energy consumption increases.  