# Gathering Pertinent Information

## * Introduction

As the name suggests, this is a demonstration of one military application in which the system automatically launches a missile when any object is detected and it comes within the range. In the actual system, there is microwave RADAR that detects any object and immediately fires the missile to shoot the target.

 It uses an ultrasonic sensor to detect any object. The sensor scans complete 360 degree circle by rotating continuously and when it detects any object that is within 2 feet (60 cm) range, it launches the missile. It is built using an AT89C51 microcontroller. It also uses LCD to display a different message as well as the distance of an object.
 Missile is a flying weapon has its own engine so that it can travel a long distance before exploding at the aimed place.[
 [6]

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
![fig-Rechargeable battary](data:image/jpeg;base64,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)

A rechargeable battery, storage battery, secondary cell, or accumulator is a type of electrical battery which can be charged, discharged into a load, and recharged many times, as opposed to a disposable or primary battery, which is supplied fully charged and discarded after use. It is composed of one or more electrochemical cells.[4]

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