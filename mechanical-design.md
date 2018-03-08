## the mechanical part:
first here is a render of the parts and then an explanation of the role of each one will follow
![](https://i.imgur.com/zH5w3AP.jpg)
list of the numbered parts:
 1. first shoulder servo  (provides vertical   movement). 
 2. second shoulder servo (provides horizontal movement). 
 3. elbow servo.
 4. claw mount.

all the motors are servo motors that have a range of 0-270 degrees, {0.05 - 0.25}ms on the model we selected if another motor is chosen then changes need to be made accordingly.
one of the main factors in this project is to have it be easily replicable, for that reason all the files needed to reproduce it are included in this GitHub.
 now to explain what each motor add to the design.
### first shoulder servo motor:
this motor adds the vertical movement to the arm, it replicates the up and down movements of the human arm.
it holds the most amount of stress compared to the other motors and that should be taken into account when selecting the motor.
### second shoulder servo:
this one provides the horizontal movement of the arm, it replicates the side by side movement of the human arm, it holds almost the same amount of stress as the second shoulder motor, so that also needs to be taken into account when selecting the motor.
### elbow servo.
this a horizontal movement motor, the horizontal movement added by this motor is on the same plane as the second shoulder motor, it adds the ability to go around obstacles if they interfere with the path to the point that needs to be reached.
### claw mount
the claw itself will rest on this mount, as all the joints its made of plastic, the claw was not added to the design to give the users the freedom to choose their own claw and not be limited to the claw we chose