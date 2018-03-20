The natural performance of the project involves a lot of processing. The reason is due to the need of reading two physical values, process this data to be shown, acting on 4 servo motors (maximum of two at the same time) and displaying and interact with the user through a graphical interface, GUI. Therefore the project has a multithread approach to keep an effective response task/environment. 
  
To achieve good response based on RaspBerry Pi, RPI, the selected language was C/C++. With C/C++ real multithread can be achieved. For low-level access to the hardware present on the project is used the C based library wiringPi, well documented and active support on the community. 

The GUI and the framework for the project were used Qt. Qt has well-documented information and guidance as well a predefined class to work with threads and is relatively easy to integrated with wiringPi to achieve low-level access. 
Threads:


According to the task of every requirement (list on README of the project) of the application and the max number of threads that the operating system, OS, will split equally between the cores of the RPI the next division was decided:

1.	 Main thread includes GUI: There is not high processing on this branch and no access to low-level hardware to split task. Is in charge of passing to the correct layer of the project that can carry specific process. Also, is in charge of updating the GUI, for example, the graph of the Temperature, Dials state, actual values, etc.

2.	Sensor thread: Everything related to the sensor is in this thread. Is a class that inherits from Qthread and run all the tasks related to reading from the sensor (sensorthread.h/.cpp). As part of the class, it has an instance of another class that represents the MBP180 sensor itself (bmp180.h/.cpp). This class is in charge of the low-level functions to communicate, read and convert the data from the physical sensor. 
This thread is constantly running while the application is on. It is a requirement that the temperature (mainly) and the pressure are always known.

3-	Buttons thread: This thread carry the task of the interface between the physical buttons and the motor selected by the user to be controlled with. There are two buttons of the three involved in this task (Go Left and Go Right buttons). The user can select which motor is going to be controlled by this buttons and how fast those he want the transitions between each step. This thread carries a lot of processing accessing the hardware and sending updates of position and acting on the motor through the i2c protocol. Therefore, it is only active when the user requires controlling another second motor. 
4-	Reset thread: This thread needs it to have the fastest response on the program. Thus, it is set as an interrupt. This way it skips the GUI since is connected using the wiringPi library to a global function to take down the actions. It does not affect the latency of the program since is sleep most of the time and only get active or awake when the interrupt happened.

There are some variables as the position of the motors and the servoslavei2c that can be accessed from more than one thread. To synchronize the access to this resources is used the Mutex through the class provided by Qt call QMutex.

### Protocol, Latency, buffer size:
The RPI those not include ADC, the natural component in the chain when reading physical values. But, it does have SPI and I2C protocols that actually skip the latency of converting from analogue to digital because is made on the peripheral device. In our project we control 4 motors through an IC that communicate using I2C, because using regular pins (not PWM dedicated) will carry heavy processing because is made by software and the responsive of the project will be affected, only two pins dedicated to this task is not advisable in the forums when real-time response is required. I2C allows the possibility of having more than one slave on the same bus. This feature was used to include the sensor bmp180. This sensor has I2C protocol and reads both temperature and pressure with a resolution of 12 bits for the temperature and 12 – 18 bits for pressure according to the working mode (for this project 12 bits for both). The low access to i2c on RPI is performed using a library provided by wiringPi as well, wiringPiI2C.h. Using this library, the object-oriented programing, OOP, and the datasheet of both components two new header files were created to represent each of them (bmp180.h and servoslavei2c.h). Both belong to the lower layer of the project as an interface with the hardware.
The latency of the project is set by the speed of the bus (100kHz to 400kHz), these values are less than can be achieved by the SPI but time required will depend on the speed of raising in case of a chemical reaction (faster) and the reaction of a human controlling the motors so, this speed fulfill the requirements and it does not lose the advantages of having both on the same bus. 
For the sample rate, the project aims to reduce it as little as possible, the final value was set to 20 milliseconds between readings. Because threads are been used and the RPI OS those not set priorities between threads this time will not be accurate, also it takes some time to had the data ready to be read. The 20 milliseconds are set as the sleeping time of the thread.   
For the pressure, the data store is the value of pressure when no load is on the clamp. This value is save for the purpose of controlling the grip of the giving object. Due to the strength of the motors, it could break the sample usually contains on small plastics container or request for too much current that can break the clamp and/or the motor.  
For the Temperature, the buffer will always be big enough to store the past 10 seconds of samples. It should be a maximum of 500 samples. The time when each sample is stored is saved together with the value and display on a graph on the GUI. More time storing samples affect the responsiveness of the application because it has to spend more time replotting the graph if the buffer size increase, any exothermic chemical reaction take less than 10 seconds to raise a delta of temperature big enough to damage the arm. With a previous record of ten milliseconds is enough to appreciate it on the graph.
Kernel and userspace. The conditions for the processing passing to kernel interface that occurs in this project are the use of threads, accessing the hardware and system calls which cause the switching from userspace to kernel space. Low-level implementation is done in C, but the project software does not need to be run as root user, this way is not able to accidentally damage the OS, only the kernel space has access to any location of the memory.
The GUI was made on Qt. For the motors was implemented using four dials, one for each motor, four spin box to enter the direction of the motors and the signals related to the objects. For the data representation of the temperature was used a 2D graph supported by qcustomplot and two labels to constantly showing the actual value of temperature and pressure and one spin box to indicate the temperature threshold. A set of three buttons with necessary actions such as reset, close the program and set initial conditions for the arm. Related to the physical buttons there are 5 radio buttons that indicated, if click, which motor will be export to be controlled by hardware and the fifth will indicate that all motors return to be controlled by software. And finally, a scroll bar to regulate how fast is the movement of the motor control by the physical buttons.
The GUI latency affects considerably the real-time responsive of the application. The request for updating the GUI are properly manager. For example, the buttons thread read from the buttons while press modified the Motor position, the new value is sent in a signal to the mainwindow thread to be updated on the GUI. If this signal sending changes to be outside the code when detecting keypress but inside the while loop it overloads the GUI refresh and slows the program considerably. The same happened when increasing the sample rate of the sensor and the speed for replotting the graph for the temperature mange by Qcustomplot.  
      
![](https://i.imgur.com/b23syk7.png)
UML classes and their relation. 
First the sensor branch:
        
![](https://i.imgur.com/9PbB90w.jpg)
The class bmp180 is the lowest one, and it works with the sensor hardware. It is the interface between the sensor thread controller and the sensor itself. All the data conversion of the raw values are performed in this class. This operations introduce latency on the performance but are compulsory to have a useful value. To make the delay less the operation mode for the pressure is the lowest and it is affordable because 18bit precision is not required. Temperature only has one mode of 12bit.  
  
For the motor slave controller branch:

![](https://imgur.com/cgKAJgV.jpg)

The servo slave IC can control up to 12 motors. This structure of this branch had a low-level class that represents only one motor and interact directly with the hardware, this makes the motor independent from the control source and the code more legible. 
ServoController represent the IC itself, as private it has the list of 12 motors that can handle. ServoController is the interface between any user of the class and the low-level access. It provides the necessary public methods for controlling the motors.  

Buttons Thread:

![](https://imgur.com/GBmmyNS.jpg)

This class represent the thread that deals with the buttons on the board (Left and Right Button). It has a variable to control and keep update the value of the motor position, access to the servo controller, sped control and signals to indicate when the button is released and other to send the actual position. In this project, this signal is used to update the interface (The Dial corresponding to the motor be controlled). It works directly with the servo slave who is in charge of the motors.   
Instances of this class are not meant to run continuously while the application is running. Is set not to affect the load of the program but is set to be terminated if the user decides not use it by clicking the ‘none’ radio button from the interface.  
QCustomPLot:
Is a library provide and support that use a QWidget to represent graphs on Qt. The documentation can be seen online on the official webpage. 

Integration Diagram of the Project:

![](https://imgur.com/0KhESAu.jpg)

MainWindow (class provided by Qt) is the main thread. It contains pointers to the thread were the code for the buttons are running, the thread for the sensor processing and the class where the interface is controlled through the ‘ui’ pointer. As you can see MainWindow is independent of the low processes, the only exception is the reset button interrupt that runs as global in the main due to the need for fast reaction, it has to avoid the queues as much as possible. 
The servo slave is accessed either from the mainwindow or the buttons thread. This object is shared between them. Threads and mainwindow share information using signal and slots as shown in the diagram. This synchronized the program flow. The interface update of the physical values will only be updated if it receives a signal from the sensor thread with the actual values, for example. This avoids unnecessary latencies on the responsiveness.    



    
