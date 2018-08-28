# Gathering Pertinent Information

## * Introduction

As the name suggests, this is a demonstration of one military application in which the system automatically launches a missile when any object is detected and it comes within the range. In the actual system, there is microwave RADAR that detects any object and immediately fires the missile to shoot the target.

 It uses an ultrasonic sensor to detect any object. The sensor scans complete 360 degree circle by rotating continuously and when it detects any object that is within 2 feet (60 cm) range, it launches the missile. It is built using an AT89C51 microcontroller. It also uses LCD to display a different message as well as the distance of an object.
 Missile is a flying weapon has its own engine so that it can travel a long distance before exploding at the aimed place.[
 [6]

![fig-Missile toy](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRz3hCdxaEkLcNB_PIlQPzevKO9Q2KHvbBjpMV5NZFokg7SwEt5Kw)

![fig-missile launcher toy](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS96SjqBrQgriG3fy59Uhw935s3gUDH6uSWvmpqy4KmfTEDtbb2)


## * Material collected

|Sl.No.|Components|Mechanism principle identified|Links|
|------|----------|------------------------------|-----|
|1|Arduino UNO|AVR ATmega328 microcontroller||
|2|DC motor|helps in rotational motion||
|3|Rechargeable Battery|Electrochemistry||
|4|PCB Rewith solder|||
|5|PVC pipes|||
|6|wheels|||
|7|LED lights|||
|8|Resistors|||
|9|Jumper wires|||
|9|Acrylic sheet|||

## * Cost  estimation

|Sl.no|Material |price|
|------|------------|-------|
|1|Arduino UNO|500|
|2|Rechargeable battery 12V|320|
|3|PVC pipes|400|
|4|PCB solder|300|
|5|Wheels|100|
|6|DC motors 30 rpm |520|
|7|LED'S|10|
|8|Jumper wires|100|
|9|Acrylic sheets|400|
||Total|2650|




## * Material information

###  Arduino

![fig-Arduino](https://upload.wikimedia.org/wikipedia/commons/7/71/Arduino-uno-perspective-transparent.png)



It is the microcontroller board based on the ATMega328p.It has 14 digital input/output pins,6 analogs inputs , a 16 MHz quartz, USB connection,power jak.Arduino is a open source platform used for building electronic project.Arduino consists of both a physical programmable circuit board(microcontroller) and a peice of software or IDE(Integrated Development Environment).It is popular with people just starting out with electronics.Arduino does not need a seperate peice of hardware and it uses a simplified version of C++.The UNO is one of the more popular boards in the Arduino family and a great choices for begineers.[3]



###  Rechargable battery


A rechargeable battery, storage battery, secondary cell, or accumulator is a type of electrical battery which can be charged, discharged into a load, and recharged many times, as opposed to a disposable or primary battery, which is supplied fully charged and discarded after use. It is composed of one or more electrochemical cells.[4]

![fig-Rechargeable Battery](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcThm6WyxtL0EM4I2KHC7-MfPsjphC-NgxQ3y_vnV59jKxNkfhSw)

 ### PCB solder

Printed circuit board is the most common name but may also be called “printed wiring boards” or “printed wiring cards”.It is a board that has lines and pads that connect various points together there are traces that electrically connect the various connectors and components to each other.A pcb allows signals and power to be routed between physical devices.[5]

![fig-PCB solder](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQHHGHb_TN0Onz7uePD1-mN8u6P5ogRTd_mk_xHCL8ItxPG3UQn1w)

### IR sensor

![fig-IR sensor](data:image/jpeg;base64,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)

* IR sensor which sense the object surroundings to it.
* It also detects the temperature of the object.
* These are used in many sensor based projects.

## * Existing solution to the problem

Mini missile launcher which already exist in market are not ensuring the safety of the kids.
They are made up of plastic material and are not automatic to control,which does not entertain 
the kids.And also they do not use the rechargeable battery.


## *  DIY projects:

1. https://youtu.be/HmSlP_JvInQ

2.https://youtu.be/N7MK4p60rMw

3.https://www.youtube.com/watch?v=Q_Ezlmnb5m4

4.How Stinger Missiles Work | HowStuffWorks
https://science.howstuffworks.com › Science › Military › Explosives

5.Fetch-O-Matic — DIY How-to ~ automated ball launcher | DIY - toy ...
https://www.pinterest.com/pin/13088655139709995/

6.Ping Pong Ball Launcher by Jimmy Wu on Prezi
https://prezi.com/axvzydgptwi5/ping-pong-ball-lWhat is the working principle of an anti-aircraft missile launcher ...
https://www.quora.com/What-is-the-working-principle-of-an-anti-aircraft-missile-launcherauncher/

7.What is the working principle of an anti-aircraft missile launcher ...
https://www.quora.com/What-is-the-working-principle-of-an-anti-aircraft-missile-launcher

8.Mini Missile launcher - YouTube
https://www.youtube.com/watch?v=dmr-KLe5myE


## * some solutions

### 1. The fetch-o-Matic ball launcher

It will launch a tennis ball through air about 25 feet and roll on for another 20-30 feet. It runs on 12-18 V DC.[1]

![fig-fetch-o-matic ball launcher](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR3cafs5kW0l_qVepBc4gQjwtjC6ED74vjFECoq1-u7CoZfIoGN)

 ### 2. Ping pong ball launcher

The machine was constructed using a pair of foam wheels and motors ,which is used to launch the ping pong ball.The balls are stored above the wheels in a cardboard tube and released by a mechanical flap when triggered.[2]

![fig-Ping Pong ball launcher](https://cdn.thisiswhyimbroke.com/images/chain-reaction-ping-pong-game.jpg)


### 3. Anti- aircraft missile launcher

This missile launcher is specially used as toy for  kids.  There are setups done in PVC pipes for ignition of the rocket launched. The material used for the body of the launcher is made of wood.
The left right movement is done with the help of DC motor. 
Toy anti aircraft missile launcher uses tactile switches that are wired to a corresponding metals. These metals are bolts or typical screws that are tapped to a small scale springs (both sides of the spring)  and it heats up after closing the switch. This setup on wirings, bolts, and springs are used particularly for the ignition process of the rocket that filled into the PVC pipes or the barrel of this toy anti aircraft missile launcher.

![fig-anti aircraft missile launcher](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRfrOPlSaBfxRPKxjNerOnOJypLkRwGp67YXyqB3WZ-e6bhZsqbQA)

 ###  4. Stinger missiles
 Stinger missiles are the basic fireworks rocket missiles  which are 3/4-inch x 3-inches long. These should be parallel wound tubes with a wall-thickness between 1/8-inch and 1/4-inch. Skylighter TU1060 tubes were designed specifically for these motors for a reason: Their thinner walls mean this short rocket is carrying less dead weight and will fly higher.
![fig-stinger missiles](https://upload.wikimedia.org/wikipedia/commons/9/9b/Stinger.jpg)



### 5.  Mini missile launcher

![fig-Mini missile launcher](https://upload.wikimedia.org/wikipedia/commons/1/11/FCS-MULE-ARV-2007.jpg)

https://www.google.co.in/url?sa=t&source=web&rct=j&url=https://m.youtube.com/watch%3Fv%3DQ_Ezlmnb5m4&ved=2ahUKEwjGyLbM9I_dAhUINo8KHZYIDH4QtwIwDnoECAAQAQ&usg=AOvVaw0o0-d8OOQhOrJ4dr0tAV8p



## * Reference

[1]https://makezine.com/projects/make-31/fetch-o-matic/
[2]https://hackaday.com/2012/02/02/rapid-fire-remote-controlled-ping-pong-ball-turret/
[3]https://en.wikipedia.org/wiki/Arduino_Uno
[4]https://en.wikipedia.org/wiki/Rechargeable_battery
[5]https://learn.sparkfun.com/tutorials/pcb-basics
[6]https://www.engineersgarage.com/contribution/automatic-missile-launcher-angle-controller
[7]https://www.instructables.com/