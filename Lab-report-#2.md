# Lab 2 - Soldering/ Build

# By: Kayla Danicki & Truc Nguyen
# Summary
The goal of this lab is to learn and practice soldering techniques, assembling a robot, and how to install Arduino. Soldering is used to put together and glue circuit components permanently together by using hot components, supplies that contain lead, and liquid metal. After practicing soldering some resistors and electrical wires into a protoboards, we learned how to build a robot following steps by steps of assembling a robot provided by Sparkfun.com site. The robot then is run by installing Arduino on Robot Chassis. The outcome is expected that all robot chassis's wheels spin in the same direction.
Lab goal; summary of work performed; summary of outcome
Lab 1 will be somewhat different since this is an introduction to the equipment.
# Materials
* 2 x Wheel - 65 mm Rubber Tire
* 1 x Shadow Chassis
* 2 x Hobby Gearmotor - 140 RPM
* 1 x Breadboard - Mini Modular (Blue)
* 1 x Breadboard - Self-Adhesive (White)
* 1 x Breadboard Power Supply Stick - 5V/3.3V
* 1 x Motor Driver - Dual TB6612FNG (with headers)
* 2 x RedBot Sensor - Line Follower
* 1 x RedBoard Programmed with Arduino
* 1 x Jumper Wire Pack 
* 1 x Vastar Full Set 60 W 110V Soldering Iron Kit

# Assembly Procedures
The main goal of this lab is to conduct an assembly and write a procedure for the assembly, specifically the assembly of the car. 

To start off, the motors and the wheels must be assembled. To do so, follow the steps below.
1. Gather the following: 2 Front Motor Mounts, 2 Rear Motor Mounts, 2 Motors, 2 Wheels, and Chassis. 
2. Gather one motor and one motor mount. 
3. Take the motor and hold the attached wires against the mid-section of the motor. 
4. Slide a rear motor mount around the wires and the motor. 
5. To secure, hold the motor and wire pair and rotate the rear motor mount until you hear a click. 
6. Repeat steps 2-5 for the other motor and the other rear motor mount. 
![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/3/3/7/Redbot_Kit-43.jpg)
(retrieved from https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/2-motors-and-wheels)
7. Gather one motor and rear mount pair and one front motor mount. 
8. Attach a front motor mount to the rear side of the motor mount and rear mount pair.
9. It will be attached once you hear a click and the yellow eyelet will be protruding out of the front motor mount. Make sure that the two flat sides are facing the same direction. 
10. Repeat steps 7-9 for the other front motor mount and the rear motor mount and motor pair. 
11. Retrieve the chassis and the two assembled motor and mount pairs. 
12. Place one motor and mount pair onto the chassis board. Make sure that the round sides of the mounts are pointed inwards and that the end with the wheel shaft is pointed towards the front. The front of the chassis is the side with the square closest to the end.
13. Repeat step 11 and 12 for the other motor and mount pair. 
![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/3/3/7/Redbot_Kit_Brian_Revisions-09.jpg)
(retrieved from https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/2-motors-and-wheels)
14. Retrieve the now assembled chassis and the two wheels. 
15. Take one wheel and slide it onto one of the motor's wheel shaft. 
16. Repeat step 15 for the other wheel. 
17. Complete. The motors and wheels are now assembled!
![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/3/3/7/Redbot_Kit_Brian_Revisions-08.jpg)
(retrieved from https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/2-motors-and-wheels)

After completion of the motor and wheel assembly, the line follower must be built.
1. Gather 1 line follower mount, 1 line follower mount plate, 2 line follower boards, and 2 3-wire jumper cables.
2. Place 1 line follower board on each side of the line follower mount by making sure the rectangular pegs are in the circular hole on each of the line follower boards and that the sensors are facing away from the mount. 
3. Place the line follower mount plate on top of the line follower mount with the sensors. Make sure that the center pegs of the line follower board snap into the line follower mount plate. 
4. With this assembly, attach one 3-wire jumper cable to each of the line follower boards with following wire setup: Black to Ground, Red to VCC, and White to Out.
5. Attach this assembly to the bottom chassis plate so that the wires are facing inward and the center pegs of the line follower board snap into the front of the bottom chassis plate. 
6. You are now complete with the line follower assembly. 
![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/3/3/7/Redbot_Kit_Brian_Revisions-07.jpg)
(retrieved from https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/3-line-follower)

After completion of the motor, wheel, and line follower assembly, the battery pack must be built. 
1. Gather 1 battery pack clip, 1 battery holder, and 4 AA batteries. 
2. Insert the 4 AA batteries into the battery holder via the directions on this inside of the battery holder. 
3. Place the battery holder on top of the bottom plate of the chassis.
4. Place the battery pack clip on top of the battery holder. Make sure that the battery pack clip snaps into the slots of the board and that the barrel jack cable comes out of the left side of the robot. 
![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/3/3/7/Redbot_Kit_Reshoot-06.jpg)
(retrieved from https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/9-batteries)
5. The battery pack is now complete. 

After installing the battery pack, the chassis must be assembled. 
1. Gather 4 side struts, 1 nub caster, and the top chassis plate. 
2. Snap the nub caster into the bottom of the bottom chassis plate. Make sure that it is placed on the opposite side of the motors. 
3. On all four corners, there are diagonal slots that the side struts must be placed into. Make sure that they are secure and snap into the bottom chassis board. 
4. Grab the top chassis, place on top of the assembly, and pull the wires through the top chassis in this order. 
* Through the left oval, pull through the left bumper sensor, left line follower, (red and black) left motor wires, and the left wheel encoder. 
* Through the right oval, pull through the right bumper sensor, right line follower, (red and black) right motor wires, and the right wheel encoder. 
5. Snap the top chassis onto the current assembly by snapping the chassis onto the side struts but make sure that the holes on the chassis boards line up.
![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/3/3/7/Redbot_Kit_Reshoot-03.jpg)
(retrieved from https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/5-chassis)
6. You are now complete with the chassis assembly. 

Now that the chassis is assembled, set the wiring components from the information that follows.
1. Gather the breadboard, power supply stick, TB6612 h-bridge, mini breadboard, Arduino, and wires. 
2. Remove the sticky paper from the breadboard and place on the top chassis plate.  
3. Place the power supply stick on the half bread board. 
4. Place the TB6612 h-bridge on the mini breadboard.
![](https://github.com/trucnguyen297/BAE305-Spring2019-Lab01/blob/master/Chassis%2CWires%2CMiniBreadboard.jpeg) 
5. Install the Arduino on the chassis. 
6. Connect the components via this wiring chart:
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Spring2019-Lab01/master/BAE%20305%20Wiring%20Chart.png)
7. Place the barrel jack cable into the V_IN connector. 
8. Make sure that there is power running from your source to you components, if not, run a hot and a ground wire from the source to the components. 
9. You are now complete with the physical build, you can now download you code to test. 
![](https://github.com/trucnguyen297/BAE305-Spring2019-Lab01/blob/master/FinalBuild.jpeg)
![](https://github.com/trucnguyen297/BAE305-Spring2019-Lab01/blob/master/FinalBuild(2).jpg)

# Test Equipment
* Assembled Car
* Arduino Code 
* Arduino Coding Program 
* Connection Cable for the computer and the Arduino
# Test Procedures
After completion of the assembly described above, the assembly was checked and once verified, the Arduino board was programmed. The program that was downloaded to the board via a cable that connected the car and the computer. This program was written to run both of the wheels at the same time in the same direction. Whether or not the wheels would spin and spin in the same direction was the test of the assembly.
# Test Results
As described in the section above, the test of the assembly was to see whether or not the wheels would spin and spin in the same direction. If this happened, then the test was a success. If this did not happen, the test was a failure. In our case, once programmed, the assembly proved to be a success. 
# Discussion
Even though building the robot mainly depends on instruction provided by sparkfun.com site, only assembling the motors and wheels are followed. Installing an Arduino and running the robot are followed up the lab note. This is done by placing a mini breadboard on the robot and place the TB6612 h-bridge on the board, then install the Arduino on the chassis, and finish up by wiring.
After building, we test the robot if the wheels can spin in the same direction by downloading the code in Arduino. However, we failed as the first time testing that the wheels did not spin. This was because we missed wiring a hot and a ground wire from the components to the source. After adding wiring, we succeed getting the wheels spin, and retrieve the expected results.
# Reference
1. https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/2-motors-and-wheels
2. https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/3-line-follower
3. https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/5-chassis
4. https://learn.sparkfun.com/tutorials/assembly-guide-for-redbot-with-shadow-chassis/9-batteries
