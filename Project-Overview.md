# Overview
## Synopsis
This project will implement an i2c interface driver to an ambient light sensor in order to display 
the ambient light in an area on a client computer using an extension of the existing AESD socket server application. It has possible applications in industrial automation and agriculture. 

## Goals
### Basic goals
* Modify the target of the existing base AESD socket application to a Raspberry Pi Model 3 (RPi). Verify that the base AESD socket server application has been built for this new platform and can interface with a client by issuing netcat commands from the client to the RPi. 
* Adapt an existing i2c Linux driver such that it can be built and integrated into the RPi image. Route physical connections from the RPi to an i2c ambient light sensor to receive ambient light readings via this i2c Linux driver.
* Create a central control application or driver that will provide scheduling and timing for when to retrieve data from the light sensor and when to send it over the socket. 
* Receive and display light sensor readings on a client application connected to the server. 

### Stretch goals 
* Implement my own custom i2c driver from scratch rather than simply integrating an existing driver. 
* Send ambient light sensor data to an MQTT broker rather than directly to clients. Prove that when a client connects to this broker, it receives the ambient light readings. 
* Create a more appealing client UI rather than a simple terminal connection to the RPi for displaying ambient light readings. 
* Implement a write command that the client can issue to the RPi to alter system parameters. For example, issue a command RATE_CHANGE:x, where x will specify a new frequency for the server to send light readings. 

## Motivation
IoT remote monitoring is a hot topic in industry and the real-time information it provides can offer massive value to businesses. While remote monitoring would often be implemented with baremetal low-power implementations such as BLE, bluetooth mesh, or Thread this project will explore creating an IoT hub with a full linux-driven IP stack to relay light sensor data. Although for this project the RPi will only be interfaced with a single light sensor, in an industrial setting this could act as a hub offering a wider variety of IP options for various low power sensor nodes. One possible application of remote light sensing is in agriculture. By knowing the intensity of light at different positions on their farm at different times of the year, farmers could make more intelligent decisions about where and when to plant and harvest each crop. Another possible application is in industrial/building automation. For example businesses can choose to turn off overhead lights when adequate light is being provided from windows. 

## Block Diagram

# Target Build System
The target image will be built with Buildroot. 

# Hardware Platform
## Intended Hardware Elements and Documentation
TBD: Mention hardware platform you plan to use.  Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

## Borrowed hardware
TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

## Team project members:
* Malcolm McKellips (Only member: will implement all elements of OS, software, hardware)

# Schedule Page
TBD: Include link to shared schedule wiki page below.