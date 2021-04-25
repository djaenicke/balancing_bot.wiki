# Motivation

Most mechatronics hobbyists are aware of the self balancing robots that others have built using Arduino and the MPU6050 inertial measurement unit. I happened to have all the parts to build one of these lying around, so I figured it would be a good way to freshen up my control systems skills.

## Finished Design
![Assembled Hardware](https://github.com/djaenicke/balancing_bot/blob/4095a6a31e6157b14fdf790f87a9343cac48eba3/photos/front.jpg)

# Hardware

### Mechanical
The robot chassis consists of two 3-D printed plates that are connected with 60mm of brass standoffs. The bottom plate holds the Arduino Uno and serves as the attachment point for the motors. The top plate is used to mount a battery holder for two 18650 Lithium-ion cells. For a self balancing robot, it's important to have most of the mass located away from the axis of rotation.

* [Bottom Plate CAD](https://github.com/djaenicke/balancing_bot/blob/f881f2d4806caccab43f401a39ccf980747f5347/mechanical/bottom_plate.ipt)
* [Top Plate CAD](https://github.com/djaenicke/balancing_bot/blob/f881f2d4806caccab43f401a39ccf980747f5347/mechanical/top_plate.ipt)

![CAD Assembly](https://github.com/djaenicke/balancing_bot/blob/4095a6a31e6157b14fdf790f87a9343cac48eba3/photos/cad_assembly.PNG)

### Electrical
A custom Arduino shield was created to interface the sensors and motor drive circuitry to the Arduino Uno.

Key features include:
* Battery input
* Battery input monitoring circuit
* 5V linear voltage regulator
* Headers for plugging in MPU6050
* Headers for plugging in TB6612FNG
* Headers for plugging in right and left motor encoders

[Schematic](https://github.com/djaenicke/balancing_bot/blob/41e5f34220bc03c35a2c0e9c8d29720787a39e45/electrical/balancing_bot_shield.pdf)

Eagle CAD Files:
* [Schematic](https://github.com/djaenicke/balancing_bot/blob/41e5f34220bc03c35a2c0e9c8d29720787a39e45/electrical/balancing_bot_shield.sch)
* [Board](https://github.com/djaenicke/balancing_bot/blob/41e5f34220bc03c35a2c0e9c8d29720787a39e45/electrical/balancing_bot_shield.brd)

# System Architecture

![](https://github.com/djaenicke/balancing_bot/blob/f881f2d4806caccab43f401a39ccf980747f5347/photos/system_diagram.PNG)
