Obstacle-Avoiding/Light-seeking Autonomatron -- aka BroBot 5000

BroBot 5000 is the product of Summer session 2016 at CCA.  The autonomatron is capable of navigating a linear plane that has a strong light source and obstacles -- hardware set up relies upon a system of micro servos that support forward and reverse motion control and panning left and right for a head mounted ultrasonic sensor along with secondary light sensors mounted to the left and right sides of the chassis.  Servos and sensor utilize an Arduino Uno that serves as system controller -- the ultrasonic sensor (US) provides distance readings and proximity to the control system while the light sensors differentiate between the darkest and lightest areas within the robot's environment. If/Then statements in the programming take read proximity and light data -- calculations indicate navigation write instructions that initiate servvo activity.  

Initially I worked with the H-Bridge subsequent configuration examples that the class investigated throughout the course.  I found difficulty getting the H-bridge and Arduino to accurately control the servo/DC motor configuration.  An attempt at a complete rebuild and temporary arduino shield configuration resulted in a removal of the pan servo for the sake of simplifying US sweeping. I found that my robot had difficulty "sensing" its position and often circled in a loop in its spacial rectification process.  


Trouble shooting measures included: 
Complete tear down and rewiring of wires, H-bridge chip, Arduino, breadboard, power source, and DC motors.
Loading simplified Arduino ultrasonic (US) sensor program and running serial port monitor to determine functionality.
Dual-Motor H-Bridge script developed through the course of instruction with subsequent serial monitor scan. 
Recognition and repair of wiring and Arduino digital and analogue port controlling. 

After exhaustive testing my robot still wasn't performing the sufficient scanning and decisionmaking to navigate effectively within its environment.   I opted to scrap my original configuration and go with one that simplified hardware to solely using the arduino for all instruction routing vs. implementing H-Bridge routing for DC motors.  Furthermore my troubleshooting investigation led me toward utilizing continuous servos as drivers for my vehicular mobility.  

New configuration consists of: 
Trio of servos mounted to breadboard with dedicated 9-Volt power coupled to capacitor reserves.  

Mounting US to servo via head mount.

Simplified wiring from breadboard to arduino and power sources.  

New coding based on revamped hardware options -- servos operate of degree instructions vs gradiated 0-through-200 instructions for DC motors.  0-60-90-120 indicate -- no activity -- reverse -- halt -- forward.  

Pan servo set to 0-90-120 indicate -- left-center-right for sweep motion with an instruction to center after every sweep function.   

Follow on tests revealed a necessity to alter degree controls on servos to more accurately control motor direction. 

The result of investigating and alternative hardware and coding configuration produced a robot that is capable of accurately sensing its environment and moving toward a bright light source while also navigating around obstacles.  

One final note is Im unsure how to fine tune motor control manually or digitally to more accurately produce a true forward bearing.  At the moment my robot lists to the right when driving forward.  This may be a byproduct of servo calibration that may be rectified in manually adjusting the degree-control on my servo.      


