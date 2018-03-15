# User Interface

In this page we will explain, in a simple guide, how the user can interact with the robotic arm.
All the motors for the robotic arm can be controlled in two different ways. Either using the control knobs on the user interface, or by pressing the buttons on the case of the robotic arm. 

**NOTE: Only one motor can be controlled using the buttons at each time!**

![](https://i.imgur.com/6zSsI0x.png)

## Arm Control Section

### 1.Control knobs
The control knobs is the first way to control each servo separately on the robotic arm. Each knob corresponds to a different servo written above the knob. By moving the knob left or right, the corresponding servo translated this movement accordingly.

### 2.Address Box
The address box is added in order to make it more convenient for the user to be able to change the address of the corresponding servo on the driver chip. This is done as the user may decide to use more, less, or different ports on the driver. Instead of having to change the code in every case, now you can easily change the address of the servos corresponding to them.

### 3. Speed Slider
The speed slider is used when the user wants to control a servo using the buttons. The slider allows the user to choose the speed in which the servo turns. This is used in cases where the application of the hand may require slower more precise movements or faster movements accordingly.

### 4.Export Buttons / None Button
The export buttons allows the user to choose which servo will be controlled using the button on the robotic arm box. By clicking the corresponding "Export" button of the motor the user wishes to control with buttons, the control knob automatically disengages in order to make sure there are no two conflicting signals reaching the servo. The "None" button deselects all "Export" buttons returning control of all the motors to the user interface.

## Temperature Plane

### 1.Temperature graph
The temperature graph is a live visual representation of the temperature read from the sensor an the tip of the manipulator. The graph is shows as blue when the temperature reading is held below the user chosen threshold temperature. If the threshold is exceeded the graph becomes red and all other controls disengage, the robot returns to the specified reset position and the arm is held at the safety position until the temperature falls below the threshold or the user hits the reset button (not recommended).

### 2.Reset / Close / Set initial position buttons
The reset button as explained above reset the system in case the temperature reaches above the threshold. It is NOT recommended to use as the disengaged system offer safety to the components. The close button closes the program. The Set initial position button is the most important. This is how the user chooses what the safety position of the arm (the position that the arm returns when the temperature exceeds the threshold) will be. The way the user can choose that is by moving the arm to that position using the knobs and then the user is satisfied with the position he/she can clock this button and their choice will be saved.

### 3.Threshold temperature selection box
In this box the user can choose the threshold temperature explained above. The user can either type in the required temperature or just click the up and down arrows to alter it. The temperature range is from 0-99.99 but can be easily changed from the code of the program.

### 4.Temperature and Pressure Display
This part is not controllable by the user. It offers the numerical representation of the current temperature and pressure in real time.

# Button Control Box

![](https://i.imgur.com/TJjFkDi.jpg)

### 1."Up/Down" / "Left/Right" Buttons
Those two buttons are operational when the user "exports" a motor to the button control box as explained above. The speed can be also controlled as explained above. Depending on the motor the user chooses, the buttons take the corresponding role of up, down, left, right accordingly. The buttons have a continues signal. This simply means that the servo will keep moving until the button is released ( or the servo reaches its limit).

### 2."Reset" Safety Button
This button acts as safety mechanism. The button has a maximum priority in the coding and acts as an interrupt. If this button is pressed the system react the same way as if the threshold temperature has been reached.

### 3. Red / Green LED
The LEDs act as a visual aid to the user. The green LED lights while a movement button is pressed where the red button lights in two cases. The threshold temperature has been exceeded or the "reset" button has been pressed.