# product Architecture

### Functional structure

![screenshot 46](https://user-images.githubusercontent.com/42504509/45582275-b1da1c80-b861-11e8-8612-bd1bb5c299bb.png)


### Clustering of associated functions and sub functions into module chunks

![screenshot 51](https://user-images.githubusercontent.com/42504509/45582874-798c0b80-b86c-11e8-8476-22f6638476bd.png)




### Component Hierarchy

![screenshot 49](https://user-images.githubusercontent.com/42504509/45582493-f962a780-b865-11e8-94e5-dd21e91ee750.png)


### Interaction details between sub systems

|||Locomotory unit| Loading and storing unit| Controlling unit|
|-|-|------------|------------------------------------|-------|
|Launching unit| Material| No| Yes| No|
||Energy| Yes| No|No|
||Data| No| No|Yes|
||Spatial| Yes| Yes|No|

* There is the transfer of balls from storing unit to launching unit

* As there is the battery in the basement, there is flow of energy between basement and launching unit

* Launching unit should be moved in order to set the target so there is motion between Launching unit and basement and storing unit is connected to launching unit.
* Launching and setting target is controlled by Bluetooth. 
  
|||Launching unit| Loading and storing unit| Controlling unit|
|-|-|------------------|---------------------------------|---|
|Locomotory unit| Material| No| No|No|
||Energy| Yes| Yes|No|
||Data| No| No| Yes|
||Spatial| Yes| No| No|

* As there is the battery in the basement,there is the flow of energy from basement to launching unit and storing unit.
* Launching unit should be moved in order to set the target so there is motion between Launching unit and basement.
* The movement of the chassis is controlled using Bluetooth.

|||Launching unit| Locomotory unit| Controlling unit|
|-|-|------------------|--------------|-------------|
|Loading and storing unit| Material| Yes| No|No|
||Energy| No| Yes|No|
||Data| No| No|Yes|
||Spatial| yes| No|No|


* There is the transfer of balls from storing unit to launching unit.
* To rotate the geneva wheel power is supplied from locomotory unit.
* Controlling the rotation of geneva wheel by Bluetooth.
 
|||Launching unit|Locomotory unit|Loading and storing unit|
|-|-|------------|---------------|------------------------|
|Controlling unit|Material|No|No|No|
||Energy|No|No|No|
||Data|No|No|No|
||Spatial|Yes|Yes|Yes|

* Launching and setting target is controlled by Bluetooth.
* The movement of the chassis is controlled using Bluetooth.
* Controlling the rotation of geneva wheel by Bluetooth.
