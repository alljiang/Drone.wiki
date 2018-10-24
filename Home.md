
 
About Me
My name is Allen Jiang, and I am currently a senior at Glenda Dawson High School. I’m a decent student, but my passion is in engineering. I was introduced to engineering when I joined the robotics team (FRC 5414) in late 2016, and one of the things I learned that fascinated me were PID loops. Before I had even seen a drone in person, I figured out that they used PID loops, and I wanted to try to make one myself. During the 2017 robotics offseason, I needed a challenge to stay sane, so I started this project at home.

Project Introduction
This ongoing project, a quadcopter, started in October 2017. One of the key points of this project was cost efficiency. I was able to save a considerable of money by 3D-printing the frame and design an alternative to the easy and popular but expensive RC transmitter. Another key point of this project was the flight controller: I understood that buying a conventional flight controller would be easy, but I decided to take up the challenge of creating and programming my own controller. I wanted to see if I could write my own program to create a reasonable result while having fun and learning from this major project instead of flying around with someone else’s code.
The purpose of this documentation is to share with others in hopes of inspiring others to try out computer science/engineering and teaching through my own mistakes. I have split this documentation into three parts: “Build”, “Program”, and “Control”. The “Build” section describes the physical frame and electronics of the quadcopter; The “Program” section describes most of the software on both the driver station and Arduino side including the communication and the user interface; The “Control” section describes the tuning and the rest of the software including ESC signals and PID loop control.




PART 1: BUILD
3D-Printed Frame
The standard frame for a quadcopter about the size of mine will cost anywhere between $25 to $60. I printed mine with PLA at home using a CR-10 3D printer, and the total cost of the frame was about $7. In addition, a 3D-printed frame is easily customizable and can be printed with mounting holes to fit my electronics. I designed the body of the drone using Fusion 360. 
There are three layers to the body: The top, middle, and battery tray. The top layer is mounted to the arms using zip ties, and the gyro and Arduino are both mounted on the top layer. The middle layer is attached to the arms using M4 bolts threaded into nuts press-fitted into the arms. The 4-in-1 electronic speed controller is housed inside here, which provides a proper combination of protection and airflow. The battery tray is attached to the middle layer using four sets of M4 bolts and standoffs. A Velcro strap is looped around the battery and the tray to hold the battery in place during flight. I used the arms from Mike Bristol’s Crossfire 2 Drone design instead of creating my own because of its impressive stability and durability.
The frame creates an “X” shape, which is symmetric both horizontally and vertically and simplifies the control loop. The battery tray is offset to keep the center of gravity in the center of the drone, where the IMU is located. Overall, the entire frame weighs about 1.1 kilograms.  


Electronics
The brain of the drone is the Arduino, which handles control and communication. I am using the convenient and cheap Arduino Nano v3.0, which is based on the ATMega328P. It has 14 DIO pins, 8 analog input pins, and a clock speed of 16MHz. The Arduino is connected various components: an MPU6050, an HC-12 Module, and a Racerstar 4-in-1 electronic speed controller.
The MPU6050 is a 6-axis IMU (gyroscope and accelerometer) and has a sample frequency of about 800Hz, which is fast enough for controlling a drone. While the MPU6000 is significantly faster because it communicates using an SPI bus (and therefore is used on most flight controllers), it is much more expensive than I am willing to pay.
The HC-12 Module is a cheap transceiver that communicates through UART. The module on the drone communicates with a second HC-12 Module at the driver station, which relays commands to the computer. The HC-12 uses a short spring antenna that extends the transmission range. I used the HC-12 instead of the NRF2401 or the ESP8266 because of its longer range. At 57600 baud, the maximum theoretical transmission distance of the HC-12 is 250m, which is enough for this project.
The Racerstar 4-in-1 ESC controls the Racerstar BR2205 2300kV brushless DC motors (with 5045 tri-blade propellers) and can handle up to 30A. The Arduino communicates to the ESC through signal pulses, which are controlled by the Arduino DIO pins. This 4-in-1 ESC also provides a +5V output, which is useful for powering the flight controller: in this case, the Arduino Nano. The ESCs are powered by a 3S 60C 3500mAh lithium-polymer battery, which is connected to the board through a T-plug. I’ve added a voltage divider to the battery (R1 = 10kΩ, R2 = 5kΩ), which provides a maximum voltage of 4.2V (at a maximum initial voltage of 12.6V) to the analog input, allowing the Arduino to calculate the battery voltage to compensate for low power while in flight. The 4 BLDC motors are attached to the ends of the drone arms using M2 screws. 


 
Schematic of Electronics on the Quadcopter (designed with Altium 18)

$2.59 Arduino Nano v3.0
$15.38 ($7.69 each) 2x Geekcreit HC-12 Wireless Transceiver
$1.89 6DOF MPU-6050 Gyroscope and Accelerometer
$25.99 Racerstar RS30x4 30A 4in1 ESC
$29.99 Racerstar BR2205 2300KV Brushless Motor
$20.99 ZOP Power 3500mAh 3S 60C Lipo Battery
$5.99 10 Pairs Kingkong 5045 3-Blade Propeller
PART 2: PROGRAM
Communication
One of the ways I saved money was by using cheap wireless modules to communicate between the drone and the base instead of using a standard transmitter, usually costing between $60 and $200. I used HC-12 wireless transceivers, which were long range and easy to use. 
Through testing, I determined that a baud rate 57,600 was the lowest speed the driver station could communicate with the drone without inconsistency. The HC-12 is configured through grounding the SET pin and sending it commands found on this manual. I have configured the HC-12 for maximum transmission power to extend the maximum transmission distance.
One HC-12 is connected to the Arduino flight controller on the quadcopter, and the other is connected to a second Arduino that is plugged in to the driver station laptop via USB. This Arduino will relay data received from the driver station to the drone and vice versa. 
 
Driver Station
The driver station is a laptop that sends commands to the drone. I was inspired by the driver station program used in the FIRST Robotics Competition, which was simple yet useful. The laptop runs a Java GUI I have created for tuning and controlling the drone and visualizing collected data. I created this interface using the IntelliJ GUI creator. It connects via Bluetooth to an Xbox game controller that I use to drive the drone. 
The driver station interface has 3 tabs: “Controller”, “PID Tuning”, and “Motor Testing”. The “Controller” tab shows the controller mappings and helps to make sure the controller is working correctly. The “PID Tuning” tab displays the IMU values and the current motor values. There are also fields to enter PID values to tune the feedback loop on the drone. The “Motor Testing” tab has four sliders that control each motor and is useful for ensuring the functionality of each motor/ESC safely. 
A separate window also pops up every time the drone is disabled after a flight, displaying a line graph of data collected by the gyroscope. This graph is useful for understanding what PID constant to tune and by how much. 
Communication Protocol
The communication protocols went through a few different revisions to optimize. I started out by communicating via string text. For example, setting the PID values would look something like: “PID,0.052,0.0001,0.100”. Obviously, this sucked. When the drone was directly connected to the laptop, it was slow but slightly functional at a very high baud rate. When I tried to fly the drone wirelessly, it instantly turned on and flew into a tree at full speed, frying the ESC. I have gone through many improvements, and what I have right now is much more efficient than the protocol I started out with. At the beginning of each packet is the command byte, which identifies which command is about to be sent. At the end of each packet is the checksum, which ensures that the command is correct (this was also why my quad had decided to fly into a tree by itself before). The following ugly piece of text is the complete list of commands I am using to communicate between the driver station and the quadcopter.
Between every single packet there is 7 milliseconds of delay, signaling the end of a packet. This is useful because the loop time of my entire drone code is set to 4 milliseconds, so if the drone does not receive any new data between the last loop and the current loop but the packet is still not complete, it means that some data was lost, and the packet should be thrown away.
GitHub & Other Links
I’ve started keeping track of my code using GitHub in late February, and my code can be found on https://github.com/alljiang/Drone. I’m also using various libraries in my code, and the links are below.
JFreeChart – Used for graphing IMU data
Lightweight Java Game Library (LWJGL) – Getting Xbox controller input data
JSerialComm – Serial communication from laptop to Arduino
MPU6050_tockn – Used for reading and interpreting data from the MPU6050

Part 3: Control
ESC Control
I am using the Racerstar 30A 4-in-1 ESC, which controls the motors. This ESC runs BLHeli, a popular and well-supported ESC firmware, which allows configuration of the ESCs using an Arduino. 
