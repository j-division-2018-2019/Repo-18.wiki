# Introduction
Color sensing and color sorting is tedious task in many packaging industries. In early days, manual sorting is the method used for this purpose. But it is time consuming, tedious, slow and variant process. Therefore we had taken the efforts to design and implement a new sorting machine, which is known as objecto-sortometer.It sort the object based on the color. This machine worked based on mechatronics .It was really an interesting and colorful machine worked with the help of aurdino UNO. sensing is done by the color sensor TCS3200.And color sorting is done by servo motors. This two steps are integrated by arduino UNO.

![SORTING MACHINE](http://hackedgadgets.com/wp-content/uploads/2013/01/Skittles-Sorting-Machine-based-on-a-Basic-Stamp-2_2.jpg)

                                                     Fig 1
# Benifits of Sorting machine
1. Reduce human work.
2. labour cost.
3. Errors.
4. Accuracy.
5. Flexibiltiy.


# Existing solutions

1.
![Magical marble sorting machine](http://discuss.littlebits.cc/uploads/default/optimized/2X/7/7db784ededf5152b40a2dcfb2c5f557c8264e8c7_1_690x457.JPG)

 
                                           Fig. 2


[Magical marble sorting machine ](https://youtu.be/Su7XWpVl-pI)

                               Video 1

2.
![Fruit Sorting Machine](https://sc01.alicdn.com/kf/HTB1zq_8XXXXXXa9bVXXq6xXFXXXW/220851191/HTB1zq_8XXXXXXa9bVXXq6xXFXXXW.jpg) 

                                           Fig. 3 



3. 
![Coin Sorting Machine](http://5.imimg.com/data5/OG/SH/GLADMIN-2/coin-sorting-machine-500x500.jpg)

                                            Fig. 4

 4. 
![Weight sorting machine](https://5.imimg.com/data5/YJ/JG/MY-2642544/fruit-grading-machine-250x250.jpg)

                                            Fig. 5

[weight sorting machine] https://youtu.be/ptyqynRU1bQ

                  Video 2

   5.
![Shape Sorting Machine](https://i.ytimg.com/vi/fREXuu2Ur-s/maxresdefault.jpg)

                                            Fig. 6

   6.
![Colour Sorting Machine](https://i.ytimg.com/vi/ceGlMV4sHnk/maxresdefault.jpg)

                                             Fig.7
[Color sorting machine]https://youtu.be/ceGlMV4sHnk
probk

                  Video 3
------------------------------------------------------------------------------------------------------
# Disadvantages of existing machines

The sorting machines which are built require lot of capital investment, which ultimately becomes unaffordable for new industrialists . These machines are excellent in performing difficult tasks in shorter span of time but the one operating these machines should perceive lot of training and expertise for proper handling. These machines lack object sensation program which makes it more reliable on the operator. These machines are heavy and not possible to carry from one place to another.
-----------------------------------------------------------------------------------------------------
## Component and their mechanism.

1.
###  Arduino Mega 2560

The Arduino Mega 2560 is a microcontroller board based on the ATmega2560 (datasheet). It has 54 digital input/output pins (of which 14 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started. The Mega is compatible with most shields designed for the Arduino Duemilanove or Diecimila.
The Mega 2560 is an update to the Arduino Mega, which it replaces.

![Arduino Mega 2560](http://www.geeetech.com/wiki/images/3/35/ArduinoMega2560_R3_Front.jpg)

                                      Fig. 8

2. 
### Color sensor

The Color Sensor is a complete color detector. It consists of a TAOS TCS3200 RGB sensor chip and 4 white LEDs. It can detect and measure a nearly limitless range of visible colors to a certain degree.
The color of an object we can see in fact is the chromatic light the object reflects in the white light (sunlight) after it absorbs the rest ones. The white color is a mixture of various visible colors, which means it includes each colored light like red (R), yellow (Y), green (G), blue (B), and purple (P). Based on the theory of three primary colors, any color is made by mixing the three primary colors (red, green, and blue) in a certain proportion.

![Color Sensor](http://wiki.sunfounder.cc/images/b/bc/Color1.jpg)

                                       Fig 9

3. 
### Servo motor

A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration. It consists of a suitable motor coupled to a sensor for position feedback. It also requires a relatively sophisticated controller, often a dedicated module designed specifically for use with servomotors.
Servomotors are not a specific class of motor although the term servomotor is often used to refer to a motor suitable for use in a closed-loop control system.
Servomotors are used in applications such as robotics, CNC machinery or automated manufacturing.

![Servo Motor](https://robu.in/wp-content/uploads/2017/09/IMG_0521.jpg)

                                            Fig. 10

4. 
### Dc  motor

A DC motor is any of a class of rotary electrical machines that converts direct current electrical energy into mechanical energy. The most common types rely on the forces produced by magnetic fields. Nearly all types of DC motors have some internal mechanism, either electromechanical or electronic, to periodically change the direction of current flow in part of the motor.

![DC Motor](https://4.imimg.com/data4/LW/QD/MY-125053/dc-motor-500x500.jpg)

                                              Fig 11

5. 
### Stepper motor

A stepper motor or step motor or stepping motor is a brushless DC electric motor that divides a full rotation into a number of equal steps. The motor's position can then be commanded to move and hold at one of these steps without any position sensor for feedback (an open-loop controller), as long as the motor is carefully sized to the application in respect to torque and speed.

![Stepper Motor](https://cdn.sparkfun.com//assets/parts/1/1/0/6/7/13656-01.jpg)

                                              Fig 12

6. 
### Ic socket

An IC socket, or integrated circuit socket, is used in devices that contain an integrated circuit. An IC socket is used as a placeholder for IC chips and is used in order to allow safe removal and insertion of IC chips because IC chips may become damaged from heat due to soldering.

![Ic Socket](https://estore.om/wp-content/uploads/2018/07/CN-IC-1603.jpg)

                                               Fig 13

7.
### Motor drive ic

A motor driver IC is an integrated circuit chip which is usually used to control motors in autonomous robots. Motor driver ICs act as an interface between microprocessors in robots and the motors in the robot. The most commonly used motor driver IC’s are from the L293 series such as L293D, L293NE, etc. These ICs are designed to control 2 DC motors simultaneously. L293D consist of two H-bridge. H-bridge is the simplest circuit for controlling a low current rated motor. For this tutorial we will be referring the motor driver IC as L293D only. L293D has 16 pins
 
![Motor drive ic](http://www.nooraziz.com/wp-content/uploads/2016/11/L298N-H-Bridge-Motor-Driver-IC.jpg)

                                                  Fig 14

8.

### Bluetooth Module HC-05

The Bluetooth module HC-05 is a MASTER/SLAVE module.By default the factory setting is SLAVE.The Role of the module (Master or Slave) can be configured only by AT COMMANDS.The slave modules cannot initiate a connection to another Bluetooth device, but can accept connections.Master module can initiate a connection to other devices.The user can use it simply for a serial port replacement to establish connection between MCU and GPS, PC to your embedded project, etc.

![Bluetooth Module HC-05](https://wiki.eprolabs.com/images/3/38/HC-05.jpg)

                                                  Fig 15

9. 
### Voltage Regulator

A voltage regulator is a system designed to automatically maintain a constant voltage level. A voltage regulator may use a simple feed-forward design or may include negative feedback. It may use an electromechanical mechanism, or electronic components. Depending on the design, it may be used to regulate one or more AC or DC voltages.

Electronic voltage regulators are found in devices such as computer power supplies where they stabilize the DC voltages used by the processor and other elements. In automobile alternators and central power station generator plants, voltage regulators control the output of the plant. In an electric power distribution system, voltage regulators may be installed at a substation or along distribution lines so that all customers receive steady voltage independent of how much power is drawn from the line.

![Voltage Regulator](https://cdn.sparkfun.com//assets/parts/4/4/2/4/12766-01.jpg)

                                                   Fig 16.

## Parts used as an electronics components

SL.no|Components or parts used|Mechanism/Working principle identified
-----|------------------------|--------------------------------------
1.|Arduino Mega 2560|It helps in storing of commands/data for execution.
2.|DC Motor|It revolves and helps in movement.
3.|Motor drive|It helps in controlling the movement.
4.|Bluetooth modoule|Helps in transfer of controls through bluetooth modoule.
5.|Stepper Motor|The speed of the motor is controlled by the frequency of the pulses. 
6.|Voltage Regulator|A voltage regulator is used to regulate voltage level.
7.|Color Sensor|The Color Sensor is a complete color detector.
8.|Ic Socket|An IC socket, or integrated circuit socket, is used in devices that contain an integrated circuit.
9.|Servo Motor|A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration.

SL.no|Components or parts used|Price(in Rs)
-----|------------------------|--------------------------------------
1.|Arduino Mega 2560 with cable|950.00
2.|DC Motor|170.00
3.|Motor drive|50.00
4.|Bluetooth modoule|240.00
5.|Stepper Motor|200.00
6.|Voltage Regulator|90.00
7.|Color Sensor|400.00
8.|Ic Socket|18.00
9.|Servo Motor|170.00


## References

1. Fig 1. 

(http://hackedgadgets.com/wp-content/uploads/2013/01/Skittles-Sorting-Machine-based-on-a-Basic-Stamp-2_2.jpg)

2. Fig 2. 

(http://discuss.littlebits.cc/uploads/default/optimized/2X/7/7db784ededf5152b40a2dcfb2c5f557c8264e8c7_1_690x457.JPG)

3. Fig 3.  

https://sc01.alicdn.com/kf/HTB1zq_8XXXXXXa9bVXXq6xXFXXXW/220851191/HTB1zq_8XXXXXXa9bVXXq6xXFXXXW.jpg

4. Fig.4.

(http://5.imimg.com/data5/OG/SH/GLADMIN-2/coin-sorting-machine-500x500.jpg)

5. Fig.5

(https://5.imimg.com/data5/YJ/JG/MY-2642544/fruit-grading-machine-250x250.jpg)

6.Fig 6.

(https://i.ytimg.com/vi/fREXuu2Ur-s/maxresdefault.jpg)

7.Fig 7.

(https://i.ytimg.com/vi/ceGlMV4sHnk/maxresdefault.jpg)

8.Fig. 8

(http://www.geeetech.com/wiki/images/3/35/ArduinoMega2560_R3_Front.jpg)

9.Fig. 9.

(http://wiki.sunfounder.cc/images/b/bc/Color1.jpg)

10.Fig. 10.

https://robu.in/wp-content/uploads/2017/09/IMG_0521.jpg

11.Fig. 11

(https://4.imimg.com/data4/LW/QD/MY-125053/dc-motor-500x500.jpg)

12.Fig. 12

(https://cdn.sparkfun.com//assets/parts/1/1/0/6/7/13656-01.jpg)

13.Fig. 13

(https://estore.om/wp-content/uploads/2018/07/CN-IC-1603.jpg

14.Fig. 14

(http://www.nooraziz.com/wp-content/uploads/2016/11/L298N-H-Bridge-Motor-Driver-IC.jpg)

15.Fig. 15

(https://wiki.eprolabs.com/images/3/38/HC-05.jpg)

16.Fig. 16

(https://cdn.sparkfun.com//assets/parts/4/4/2/4/12766-01.jpg)

17.Video 1.

(https://youtu.be/Su7XWpVl-pI)

18.Video 2.

https://youtu.be/ptyqynRU1bQ

19.Video 3.

https://youtu.be/ceGlMV4sHnk
probk




 







		
		
		
		
		
		


		
		
		
		

		
				
		
		
		
		
		
		
		

		
		
		
		
		
		
		
		


		
		
		
		
		
		
		
		






