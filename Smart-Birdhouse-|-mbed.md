# Introduction
## Team Members
Tejas Kakade, Holden Knope, Gabriel Weese

## Project Concept
Birdhouses have been a staple structure to feed birds outside of homes for decades now. They tend to have a simple design, serving both purposes of sheltering and feeding any bird that chooses to enter. There has been little to no technological advancement with the architecture of birdhouses, but now we have created an IoT Smart Birdhouse. The Smart Birdhouse can detect the temperature and open/close the operational door accordingly and also capture an image that is displayed back to the user if a bird is sensed within the house.

![](https://github.com/tjkakade/SmartBirdhouse/blob/8eccaac08e0a85bb2fe67be1243b5a6f6acb2237/house1.jpg)

# Design and Architecture
## Parts List
* [LPC1768 mbed Microcontroller](https://os.mbed.com/platforms/mbed-LPC1768/)
* [Raspberry Pi](https://www.raspberrypi.com/)
* [VL53L0X LIDAR Time of Flight Sensor](https://www.adafruit.com/product/3317)
* [TB6612FNG H-Bridge Breakout Motor Driver](https://www.sparkfun.com/products/14451)
* [DG01D DC Motor](https://www.sparkfun.com/products/18625)
* [ICM20948 Breakout Temperature Sensor](https://www.sparkfun.com/products/15335)
* [Raspberry Pi CSI Camera](https://www.raspberrypi.com/products/camera-module-v2/)

## Wiring Analysis and Setup
![](https://github.com/tjkakade/SmartBirdhouse/blob/718d786104774614bf625e1bc559e69df725080e/images/house2.jpg)
The block diagram is representative of how each device should be interconnected. The focal point of the Smart Birdhouse is the automatic door driven by a DC motor, which is controlled by an H-Bridge motor driver. The user can remotely send open and close requests via the Raspberry Pi, which will subsequently hold the trap door open or closed. The temperature sensor displays the current and average temperatures over the past 30 minutes, which is displayed back to the user. 

The ToF sensor is integrated with the Pi camera to generate a response once a bird has been detected. If the sensor indicates a bird has entered the house, the camera will capture an image and display it on a locally hosted website using NodeRED. 

## Pin Layout
## Setup Images

# Source Code
## Sensors and Motor
## NodeRED

# Demo

# Conclusions
## Error Analysis
We diagnosed and debugged quite a few unexpected errors that challenged us throughout the design process for the birdhouse. The errors with corresponding analyses and solutions are listed below:
* The motor was initially not torqued enough to spool up the birdhouse door, so to combat the lab of tension and moment, we replaced the initially heavy trap door with a much lighter one. The motor was still not able to pull it up because of a steep angle, so we added a wheel to the motor to act as a makeshift wire spool. With the wheel attached, we also moved the motor to a steeper-angled location on the roof, which effectively opened and closed the door. At times the door did not fully close, which was mitigated by increasing motor speed and adding a weight to the door so it would drop down easier.
* The sonar sensor... <what happened, why switch to TOF?>
* The NodeRED integration was initially intended to send out a tweet with the image of the bird that was captured. However, the software was outdated and Twitter no longer had a compatible developer API, so we pivoted to using a local webpage to display the image instead. This solution was effective and transmitted easily.
* The initial implementation of the sensors within the birdhouse was implemented using interrupts, which caused a string of errors. This issue was handled far more effectively when we switched to threads, as multiple sensors could display readings at the same time.

## Future Steps
There are three primary ways we would like to branch out to a more cohesive product in the future:
* The final product should have waterproofing implemented as it is an outdoor-only device. In order for the electrical components to survive in harsh climates and varying environments, they must be encased in a waterproof system.
* A live video feed would be a better way to display the bird within the house rather than a single image. Current Raspberry Pi/NodeRed libraries have limited support for the camera integration, but future ideas could include a NodeRED-accessible live video of the birdhouse interior that can be locally streamed to the user.
* The final product could be implemented with a speaker to play the noise of a bird singing, which would attract more birds to the house. Including a speaker would be soothing for the birds and generate more overall activity. 


