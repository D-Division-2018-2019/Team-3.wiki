# Gathering Pertinent Information

## * Introduction

As the name suggests, this is a demonstration of one military application in which the system automatically launches a missile when any object is detected and it comes within the range. In the actual system, there is microwave RADAR that detects any object and immediately fires the missile to shoot the target.

 It uses an ultrasonic sensor to detect any object. The sensor scans complete 360 degree circle by rotating continuously and when it detects any object that is within 2 feet (60 cm) range, it launches the missile. It is built using an AT89C51 microcontroller. It also uses LCD to display a different message as well as the distance of an object.
 Missile is a flying weapon has its own engine so that it can travel a long distance before exploding at the aimed place.[
 [6]

![fig-Missile toy](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRz3hCdxaEkLcNB_PIlQPzevKO9Q2KHvbBjpMV5NZFokg7SwEt5Kw)

## * Types of missile launcher

1. Air to Air Missiles:
          An air-to-air missile (AAM) is a missile fired from an aircraft for the purpose of destroying another aircraft.
![Air Missile](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=&url=https%3A%2F%2Fcommons.wikimedia.org%2Fwiki%2FFile%3ANy%25C3%25ADrtelek%2C_2K11_KRUG_surface-to-air_missile.jpg&psig=AOvVaw2N-fNANh8cni8K_bDMjQqI&ust=1535525372243768)

 2. Surface to Air Missiles:
           A surface-to-air missile (SAM), or ground-to-air missile (GTAM), is a missile designed to be launched from the ground to destroy aircraft or other missiles

 3. Defence Missiles:
           Defence Missiles are designed  to shield an entire country against incoming missiles, such as intercontinental ballistic missile (ICBMs) or other ballistic missiles.

  4.Submarine Launched Ballistic Missile: 
      A submarine-launched ballistic missile (SLBM) is a ballistic missile capable of being launched from submarines.
man-portable missile is an explosive-carrying, self-propelled projectile fired at a target, while being small enough to be carried by a single person and fired while held on one's shoulder. The word "missile" in this context is used in its original broad sense which encompasses all guided missiles and unguided rockets. In many instances, although not technically defining all shoulder-fired missiles, the name bazooka is used as an informal name regularly, although the actual Bazooka is a type of shoulder-fired unguided rocket launcher in its own right.

 5.man-portable missile is an explosive-carrying, self-propelled projectile fired at a target, while being small enough to be carried by a single person and fired while held on one's shoulder. The word "missile" in this context is used in its original broad sense which encompasses all guided missiles and unguided rockets. In many instances, although not technically defining all shoulder-fired missiles, the name bazooka is used as an informal name regularly, although the actual Bazooka is a type of shoulder-fired unguided rocket launcher in its own right.

## * Circuit Operation 

When the circuit is given power the initial message displayed on LCD as automatic missile launcher
 
• Then the UDM sensor is continuously given 10 us trigger pulse input at a rate of 5 Hz.  The sensor transmits ultrasonic sound burst of 40 KHz and tries to receive echo of transmitted burst
 
• The lower DC motor starts rotating clockwise and counterclockwise continuously. It rotates one revolution CW and one revolution CCW and thus UDM sensor mounted on DC motor scans complete 360o area in 6 sec
 
• When UDM sensor gets reflected echo from any object it gives echo signal to the microcontroller. The microcontroller calculates the distance of the object from the output pulse from sensor
 
• Then microcontroller checks the distance of the object and if it is less than 60 cm it displays object distance on LCD with message intruder detected. It stops rotating lower DC motor
 
• Immediately after this, the microcontroller rotates 2nd DC motor one revolution to trigger the missile. DC motor triggers the missile and missile is launched within 2 seconds. The message is displayed on LCD as- Missile Launched.........   
 
• Once again lower DC motor starts rotating CW-CCW to detect a new object and above process continues.   [7]
 


## * Engine

Missiles are powered by an engine, generally either a type of rocket engine or jet engine. Rockets are generally of the solid propellant type for ease of maintenance and fast deployment, although some larger ballistic missiles use liquid-propellant rockets. Jet engines are generally used in cruise missiles, most commonly of the turbojet type, due to its relative simplicity and low frontal area. Turbofans and ramjets are the only other common forms of jet engine propulsion, although any type of engine could theoretically be used. Long-range missiles may have multiple engine stages, particularly in those launched from the surface. These stages may all be of similar types or may include a mix of engine types − for example, surface-launched cruise missiles often have a rocket booster for launching and a jet engine for sustained flight.

Some missiles may have additional propulsion from another source at launch; for example, the V1 was launched by a catapult, and the MGM-51 Shillelagh was fired out of a tank gun (using a smaller charge than would be used for a shell).

## * Material collected

|Sl.No.|Components|Mechanism principle identified|Links|
|------|----------|------------------------------|-----|
|1|Arduino UNO|AVR ATmega328 microcontroller||
|2|DC motor|helps in rotational motion||
|3|Rechargeable Battery|Electrochemistry||
|4|PCB solder|||
|5|PVC pipes|||
|6|wheels|||
|7|LED lights|||

## * Cost  estimation

|Sl.no|Material |price|
|------|------------|-------|
|1|Arduino UNO|700|
|2|Rechargeable battery|300|
|3|PVC pipes|400|
|4|PCB solder|300|
|5|Wheels|100|
|||1800|



## * Material information

1. Arduino

![fig-Arduino](https://upload.wikimedia.org/wikipedia/commons/7/71/Arduino-uno-perspective-transparent.png)



It is the microcontroller board based on the ATMega328p.It has 14 digital input/output pins,6 analogs inputs , a 16 MHz quartz, USB connection,power jak.[3]
![Arduino](https://www.google.com/imgres?imgurl=https%3A%2F%2Fupload.wikimedia.org%2Fwikipedia%2Fcommons%2F7%2F71%2FArduino-uno-perspective-transparent.png&imgrefurl=https%3A%2F%2Fcommons.wikimedia.org%2Fwiki%2FFile%3AArduino-uno-perspective-transparent.png&docid=wGgJzcTVL0gjOM&tbnid=xDiNQGp80gfwAM%3A&vet=10ahUKEwjCupulmY_dAhUFq48KHez1ABYQMwjiASgCMAI..i&w=2176&h=1915&bih=602&biw=1242&q=arduino&ved=0ahUKEwjCupulmY_dAhUFq48KHez1ABYQMwjiASgCMAI&iact=mrc&uact=8)

2. Rechargeable battary


A rechargeable battery, storage battery, secondary cell, or accumulator is a type of electrical battery which can be charged, discharged into a load, and recharged many times, as opposed to a disposable or primary battery, which is supplied fully charged and discarded after use. It is composed of one or more electrochemical cells.[4]

![fig-Rechargeable Battery](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcThm6WyxtL0EM4I2KHC7-MfPsjphC-NgxQ3y_vnV59jKxNkfhSw)

3. PCB solder

Printed circuit board is the most common name but may also be called “printed wiring boards” or “printed wiring cards”.[5]


## *  DIY projects

1. https://youtu.be/HmSlP_JvInQ

2.https://youtu.be/N7MK4p60rMw

Images
![Image 1](https://goo.gl/images/NFvZyL)

![Image 2](https://goo.gl/images/tAJTGu)

![Image 3](https://goo.gl/images/DM1Kc3)
## * some solutions

1. The fetch-o-Matic ball launcher

It will launch a tennis ball through air about 25 feet and roll on for another 20-30 feet. It runs on 12-18 V DC.[1]

2. Ping pong ball launcher

The machine was constructed using a pair of foam wheels and motors ,which is used to launch the ping pong ball.The balls are stored above the wheels in a cardboard tube and released by a mechanical flap when triggered.[2]


## * Reference

[1]https://makezine.com/projects/make-31/fetch-o-matic/
[2]https://hackaday.com/2012/02/02/rapid-fire-remote-controlled-ping-pong-ball-turret/
[3]https://en.wikipedia.org/wiki/Arduino_Uno
[4]https://en.wikipedia.org/wiki/Rechargeable_battery
[5]https://learn.sparkfun.com/tutorials/pcb-basics
[6]https://www.engineersgarage.com/contribution/automatic-missile-launcher-angle-controller
[7]https://www.instructables.com/