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
![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/updated.png)
The block diagram is representative of how each device should be interconnected. The focal point of the Smart Birdhouse is the automatic door driven by a DC motor, which is controlled by an H-Bridge motor driver. The user can remotely send open and close requests via the Raspberry Pi, which will subsequently hold the trap door open or closed. The temperature sensor displays the current and average temperatures over the past 30 minutes, which is displayed back to the user. 

The ToF sensor is integrated with the Pi camera to generate a response once a bird has been detected. If the sensor indicates a bird has entered the house, the camera will capture an image and display it on a locally hosted website using NodeRED. 

## Pin Layout
| LPC1768 Pin | Component | Component Pin | Other Pin |
|-------------|-----------|---------------|-----------|
| p9          | ICM20948  | DA            | -         |
| p10         | ICM20948  | CL            | -         |
| Vout (3.3V) | ICM20948  | Vin           | -         |
| GND         | ICM20948  | ADO           | -         |
| GND         | ICM20948  | GND           | -         |
| Vout (3.3V) | VL53LOX   | Vin           | -         |
| GND         | VL53LOX   | GND           | -         |
| p28         | VL53LOX   | SDA           | -         |
| p27         | VL53LOX   | SCL           | -         |
| p26         | VL53LOX   | SHDN          | -         |
| -           | TB6612FNG | AIN1          | Motor Lead (R) |
| -           | TB6612FNG | AIN2          | Motor Lead (B) |
| -           | TB6612FNG | VMOT          | Motor Power + |
| Vout (3.3V) | TB6612FNG | STBY          | -         |
| GND         | TB6612FNG | GND           | -         |
## Setup Images

# Source Code
***

Thread thread1;
Thread thread2;
Thread thread3;

int main(void)
{   
    
    printf("start...\r\n");
    thread1.start(birdDetected);
    thread2.start(temp);
    thread3.start(toggleMotor);
    
    while (1) {
        Thread::wait(100);
    }
}
## Sensors and Motor
***
```
void toggleMotor() {
    while (true) {
        
        // Wait for button press


        if (button.read() && !doorCheck && !doorOpen) { // door opening
            printf("Motor opening...\r\n");
            motor.speed(-0.8); // open the door
            ThisThread::sleep_for(550); // motor runs for 1.0 second
            doorOpen = true;
            doorCheck = true;
        } else if (!button.read() && doorCheck && doorOpen) {
            printf("Motor closing...\r\n");
            motor.speed(0.3); // close the door
            ThisThread::sleep_for(200); // motor runs for 1.0 second
            doorOpen = false;
            doorCheck = false;
        } else {
            printf("Door is closed...\r\n");
            printf("%d",button.read());
        }
        motor.speed(-0.1); // stop the motor after running
        piSignal = doorOpen; // Update the signal/LED to reflect door state
        ThisThread::sleep_for(500); // Additional debounce delay after release
    }
}

```
```
void birdDetected() {
    while (1) {
        int status;
        uint32_t distance;
        DevI2C *device_i2c = new DevI2C(p28, p27);
        /* creates the 53L0A1 expansion tof_sensor singleton obj */
        tof_sensor = XNucleo53L0A1::instance(device_i2c, A2, D8, D2);
        shdn = 0; //must reset sensor for an mbed reset to work
        wait(0.1);
        shdn = 1;
        wait(0.1);
        /* init the 53L0A1 tof_sensor with default values */
        status = tof_sensor->init_board();
        while (status) {
            printf("Failed to init tof_sensor! \r\n");
            status = tof_sensor->init_board();
        }
        //loop taking and printing distance
        int count = 0;
        
        while (1) {
            status = tof_sensor->sensor_centre->get_distance(&distance);
            if (distance < 200) {
                count++;
                if (count == 3) {
                    printf("BIRD HOME!\r\n");
                    piSignal = 1; // signal out to pi
                }
            } else {
                piSignal = 0;
                printf("Nest Empty...\r\n");
                count = 0;
            }
        }
    }
}
```
## NodeRED
For the raspberry pi portion of the project, all example code will be written assuming a Raspberry Pi Zero, but the procedures would be similar setting it up on a different Pi. 

First begin by setting up a disk image here if you don’t currently have one. 

After initializing a disk image, you may have to change a few settings to enable to camera. 
Ensure that your connection to the PiCamera is facing the right direction. The pins on the band should be facing towards the camera lens.


![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/yesno.png)

You can test the camera connection by typing 
`libcamera-hello` 
In the terminal and seeing if the camera connection is found. 

If the camera itself is found, you can move on to the next steps. 

The next steps begin with setting up the node-red environment. 

You can check that node-red is installed by typing 
`which node-red` 
It is recommended that you start node-red from the application window instead of the terminal because some of the default node-red symbolic links don’t always link to the latest version of node-red. 


![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/nodestart.png)

 
After node-red initializes, you can navigate to IP address of the PI. 
You should be prompted with the blank node-red screen:

![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/empty.png)

The important nodes on the left-side are the **inject, exec, GPIO In, and GPIO Out** pins. 

First begin by wiring up the camera section. This will include one of the **exec** functions. 


You will want the following command in the command box of the command portion of the **exec** function 
`libcamera-jpeg -o test.jpg`

![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/Capture.JPG) 

This will save a maximum resolution image using the picamera in the directory that node-red is launched in. 

You can cause this to trigger based on an outside input by connecting it to a **GPIO In** input node. 

![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/ddkkdkdkd.JPG) 
 
The GPIO node will give you the option to assign a pin value to the input. For the purposes of the example, GPIO5 was chosen, but most pins should work. 

By connecting the this GPIO in to the **exec** function, a picture can be taken when the input is read. 

The next component of the node-red interface is the open/close functionality of the door. This is where the **Interrupt** and **GPIO Out** pins come in handy. You can attach both outputs to a GPIO pin set similarly to the past example. 

After setting the value of the **Open** payload to 1, and the value of the closed payload to 0, you can now modify the GPIO pin output value based on interrupts.
 
![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/dlkjdklsa.JPG) 

![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/fndndn.JPG) 

This functionality should allow for the pi to send and receive GPIO input and use that functionality to prompt a picture to be taken.
After adding outputs for the exec debug functions it should look like the following
![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/kdkdkd.JPG) 

## Node.js
For the purposes of this demo we will be hosting the site on a node.js server and serving the image taken statically. After installing node.js, the following image.js will allow a static node server to host the image we have taken using node-red 

```
const http = require("http");
const fs = require("fs");
http.createServer((req, res) => {
res.writeHead(200, {
            "Content-Type": ‘image/jpg’
        });
fs.readFile(‘test.jpg’,
            function (err, content) {
                // Serving the image
                res.end(content);
            });
});
    .listen(3000, "127.0.0.1");
```
This will spin up a small node.js server. You can change the filepath from ‘test.jpg’ to any other alternative if you’d like to save the pictures in a different location.
# Demo
![](https://github.com/tjkakade/SmartBirdhouse/blob/main/images/housegif.gif?raw=true)
Video Link - https://www.youtube.com/watch?v=jd_XqFfXsD8

# Conclusions
##  Conclusions and Error Analysis
We diagnosed and debugged quite a few unexpected errors that challenged us throughout the design process for the birdhouse. The errors with corresponding analyses and solutions are listed below:
* The motor was initially not torqued enough to spool up the birdhouse door, so to combat the lab of tension and moment, we replaced the initially heavy trap door with a much lighter one. The motor was still not able to pull it up because of a steep angle, so we added a wheel to the motor to act as a makeshift wire spool. With the wheel attached, we also moved the motor to a steeper-angled location on the roof, which effectively opened and closed the door. At times the door did not fully close, which was mitigated by increasing motor speed and adding a weight to the door so it would drop down easier.
* The sonar sensor was having some difficulty integrating with other libraries due to an Mbed library mismatch with other components, so we ended up pivoting to a TOF sensor.
* There is an out of date library dependency in the native camera-api library for node-red. It has num-py dependency for python 2.7 that is no longer even available. This prevents using the built-in camera-api and requires calling a terminal command instead. 
* The NodeRED integration was initially intended to send out a tweet with the image of the bird that was captured. However, the software was outdated and Twitter no longer had a compatible developer API, so we pivoted to using a local webpage to display the image instead. This solution was effective and transmitted easily.
* The initial implementation of the sensors within the birdhouse was implemented using interrupts, which caused a string of errors. This issue was handled far more effectively when we switched to threads, as multiple sensors could display readings at the same time.

## Future Steps
There are three primary ways we would like to branch out to a more cohesive product in the future:
* The final product should have waterproofing implemented as it is an outdoor-only device. In order for the electrical components to survive in harsh climates and varying environments, they must be encased in a waterproof system.
* A live video feed would be a better way to display the bird within the house rather than a single image. Current Raspberry Pi/NodeRed libraries have limited support for the camera integration, but future ideas could include a NodeRED-accessible live video of the birdhouse interior that can be locally streamed to the user.
* The final product could be implemented with a speaker to play the noise of a bird singing, which would attract more birds to the house. Including a speaker would be soothing for the birds and generate more overall activity. 


