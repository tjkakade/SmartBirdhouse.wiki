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


