# Overview
## Synopsis
This project will implement an i2c interface driver to an ambient light sensor in order to display 
the ambient light in an area on a client computer using an extension of the existing AESD socket server application. It has possible applications in industrial automation and agriculture. 

#Demo Video 
Please see this [link](https://github.com/cu-ecen-aeld/final-project-malcolmmckellips/wiki/Malcolm's-Final-Project-Video) for the demo video and outline page. 

## Goals
### Basic goals
* Modify the existing base AESD socket application to target a Raspberry Pi Model 3 (RPi). Verify that the base AESD socket server application has been built for this new platform and can interface with a client by issuing netcat commands from the client to the RPi. 
* Adapt an existing i2c Linux driver such that it can be built and integrated into the RPi image. Route physical connections from the RPi to an i2c ambient light sensor to receive ambient light readings via this i2c Linux driver.
* Create a central control application or driver that will provide scheduling and timing for when to retrieve data from the light sensor and when to send it over the socket. 
* Receive and display light sensor readings on a client application connected to the server. 

### Stretch goals 
* Implement my own custom i2c driver from scratch rather than simply integrating an existing driver. 
* Send ambient light sensor data to an MQTT broker rather than directly to clients. Prove that when a client connects to this broker, it receives the ambient light readings. 
* Create a more appealing client UI rather than a simple terminal connection to the RPi for displaying ambient light readings. 
* Implement a write command that the client can issue to the RPi to alter system parameters. For example, issue a command RATE_CHANGE:x, where x will specify a new frequency for the server to send light readings. 

### Contingency Plan for Goals
* If there is an issue with the light sensor, i2c driver, or integration, dummy light sensor data can be periodically sent to at least show server IP function is working correctly. 
* If there is an issue with server IP function such as sending data over a socket from the RPi, light sensor data can instead be displayed via a monitor connected to the RPi. 

## Motivation
IoT remote monitoring is a hot topic in industry and the real-time information it provides can offer massive value to businesses. While remote monitoring would often be implemented with baremetal low-power implementations such as BLE, bluetooth mesh, or Thread this project will explore creating an IoT hub with a full linux-driven IP stack to relay light sensor data. Although for this project the RPi will only be interfaced with a single light sensor, in an industrial setting this could act as a hub offering a wider variety of IP options for various low power sensor nodes. One possible application of remote light sensing is in agriculture. By knowing the intensity of light at different positions on their farm at different times of the year, farmers could make more intelligent decisions about where and when to plant and harvest each crop. Another possible application is in industrial/building automation. For example businesses can choose to turn off overhead lights when adequate light is being provided from windows. 

## Block Diagram
![](https://github.com/cu-ecen-aeld/final-project-malcolmmckellips/blob/master/build-proof-imgs/blockdiagram.png)
Above is the general hardware block diagram. Note the dotted border on the MQTT broker indicating it is a stretch goal element. If it is not incorporated, the TCP/IP socket will be directly between the Raspberry Pi and the host computer client. 

# Target Build System
The target image will be built with Buildroot. 

# Hardware Platform
## Intended Hardware Elements and Documentation
* **Raspberry Pi 3 Model B V1.2** (https://www.raspberrypi.com/products/raspberry-pi-3-model-b/). This board is one of the supported hardware platforms for the class and so the instructor has provided various resources about coming up to speed with the RPi and integrating it with buildroot.
* **VEML7700** 16-bit resolution, i2c digital ambient light sensor (https://www.sparkfun.com/products/18981). This light sensor is supplied by sparkfun which also links to several useful pages of documentation including one for designing the sensor into an application (https://cdn.sparkfun.com/assets/3/6/b/a/1/VEML7700_Application_Note.pdf).

## Borrowed hardware
From the department I have borrowed: 

(1) Raspberry Pi 3 Model B V1.2 

(1) Micro SD card

# Open Source Projects Used
* i2c example implementations: 1) https://forums.raspberrypi.com/viewtopic.php?t=301652 2) https://raspberry-projects.com/pi/programming-in-c/i2c/using-the-i2c-interface
* Paho c library: https://www.eclipse.org/paho/index.php?page=clients/c/index.php
* MQTT Broker, cluster, web client, and paho C instructions/code: https://console.hivemq.cloud

# Previously Discussed Content
* Initially, I hope to use the aesdsocket and aesdchar components from my previous assignments in their entirety to get a basic image up and running on the RPi. Later, I will likely alter these components to only send the most recent light sensor value and to send the value based on the central control application rather than whenever a user sends a newline over the socket. 
* I will start with my existing buildroot implementation from assignment9 as the base for my buildroot repository and will modify it to build for the new target and incorporate the new necessary scripts. 

# New Content
## New Content Discussed in Class
* MQTT server 

## New Content not Discussed in Class
* I2C driver
* Targeting a Raspberry Pi 
* Control Application for real-time transfer of data from server to client

# Shared Material
* I am not basing this on any content from previous semesters or any of my other classes. I am however incorporating elements of previous AESD assignments of mine as discussed above.

# Source Code Organization
Buildroot or Yocto Repository will be hosted at (https://github.com/cu-ecen-aeld/final-project-malcolmmckellips)

I2C and control code will be hosted in a repository at (https://github.com/cu-ecen-aeld/assignments-3-and-later-malcolmmckellips)

Project Page will be hosted in a repository at (https://github.com/users/malcolmmckellips/projects/1)

## Team project members:
* Malcolm McKellips (Only member: will implement all elements of OS, software, hardware)

# Schedule Page
(https://github.com/users/malcolmmckellips/projects/1/views/1?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C39108331%2C%22Labels%22%5D&groupedBy%5BcolumnId%5D=39108331)

# Progress in Sprint 1
* All parts have been ordered and received
* Initial buildroot repository has been set up and an initial build has successfully built
* SD card has been formatted and loaded with buildroot image. Image successfully boots buildroot linux instance on RPi. 
* AESD socket server and aesdchar driver have been verified on RPi by connecting to them over netcat from VM and issuing writes to the client and receiving expected response. 

# Progress in Sprint 2
* VEML7700 has had necessary hardware adaptations to interface with RPi (4-pin header soldered on, jumper wires connecting to breakout header on RPi for 3.3V power, SDA, SCL, and GND)
* I2C tools and drivers have been added and formatted in Buildroot config and RPi Firmware Config
* Init scripts updated to load modules and instantiate i2c-1 device driver at boot on RPi
* Correct identification of VEML7700 has been verified with i2cdetect from i2c-tools library
* Userspace program created to use the i2c driver to interface with VEML7700 and print LUX values every second
* Userspace program verified by shining light at sensor and observing large LUX increase and then covering sensor and observing LUX decrease. 

# Progress in Sprint 3
* Integrated I2C program with socket/aesdchar programs to allow users to get 10 most recent lux values by issuing a write to the socket connection with a raspberry pi. 
* Explored MQTT. Set up an MQTT cluster on HiveMQ and created client credentials. 
* Demonstrated simple publish/subscribe to the HiveMQ MQTT cluster using paho mqtt c from ubuntu host. 
* Attempted to integrate MQTT into raspberry pi (failed). Successfully got dynamic libs for paho mqtt c in the raspberry pi, but when trying to build the mqtt test application and load it on the RPi, buildroot gave error that all of the mqtt functions were undefined. 