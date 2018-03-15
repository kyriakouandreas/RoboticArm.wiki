## The Mechanical part:
This page contains a render of the 3D printed parts and then an explanation of the role of each one will follow
![](https://i.imgur.com/zH5w3AP.jpg)
## List of numbered parts:
 1. First shoulder servo  (provides vertical   movement). 
 2. Second shoulder servo (provides horizontal movement). 
 3. Elbow servo.
 4. Claw mount.

All motors are metal gear, angle controlled servo motors that have a range of 0-270 degrees, {0.05 - 0.25}ms on the model we selected. If another motor is chosen then changes need to be made accordingly.
One of the main factors in this project is to have it be easily replicable, for that reason all the files needed to reproduce it are included in this GitHub.

 Now to explain what each motor add to the design.

### First shoulder servo motor:
This motor adds the vertical movement to the arm. It replicates the up and down movements of the human arm.
It holds the most amount of stress compared to the other motors and that should be taken into account when selecting the motor.

### Second shoulder servo:
This servo motor provides the horizontal movement of the arm. It replicates the lateral movement of the human arm. It holds almost the same amount of stress as the second shoulder motor, so that also needs to be taken into account when selecting the motor.

### Elbow servo.
This is a horizontal movement motor, the horizontal movement added by this motor is on the same plane as the second shoulder motor. It adds the ability to go around obstacles if they interfere with the path to the point that needs to be reached.

### Claw mount (manipulator)
The claw itself will rest on this mount, as all the other joints its made of 3D printed plastic. The claw was not added to the design to give the users the freedom to choose their own manipulators and not be limited to the claw we chose. 