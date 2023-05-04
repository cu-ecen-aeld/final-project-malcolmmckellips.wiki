# Overview

This page provide's an overview of Malcolm's contribution to the AESD Final Project IoT Light Sensor

# Video Outline
See [the video here](https://drive.google.com/file/d/1ShlaMFjvAjfSijFyXuI7LqOD9BL83rYW/view?usp=sharing)

The video demonstrates:
* Running I2C light sensing program on the Raspberry Pi (I2C device is automatically loaded at boot, but userspace program "i2cioctl" is run manually on Raspberry Pi). 
* Displaying light sensor data from the Raspberry Pi Linux instance on a monitor and altering the light value with a flashlight. 
* Connecting to the Raspberry Pi via a socket connection from an Ubuntu host.
* Writing to the socket connection with the Ubuntu host to fetch the most recent 10 light valuesand altering the values with a flashlight. 
* Using a HiveMQ cluster with their provided test code for Paho C to publish a message to the cluster from the Ubuntu host and viewing the sent message on a web client subscribed to the same topic. 

## Challenges
My most difficult challenges when implementing this project were:
* Interfacing with Buildroot to enable I2C. 
* Performing I2C reads which required an I2C write+read.
* Integrating Buildroot package for Paho C MQTT (was not able to complete). It likely would have been better to go with the provided MQTT Python approach, but I wanted to try it with the Paho C package that was included in Buildroot and C code that I knew to be working that was provided by Hive MQ and tested on my Ubuntu instance. 

## Lessons Learned
The most important topics I learned from this project were:
* I2C, particularly in Linux. It was interesting to see the "Everything is a file" nature of Linux first hand with actual hardware. It is pretty cool that we can use the same userspace functions to interface with a light sensor as we would with a simple text file. 
* Integrating and repurposing drivers. I used my aesdchar driver as we had it configured in class as a 10 item circular buffer to fill it with light sensor data. It showed me possible applications of the circular FIFO and benefits of having drivers on hand that can be repurposed for different applications.
* Buildroot customization beyond what we were overtly instructed on. It gave me a better appreciation for how many options Buildroot has and the multitude of configurable packages and settings already included with Buildroot. 
* Creating Linux images for an actual hardware platform. It was definitely cool to see the same code I had been developing all semester in QEMU run on the Raspberry Pi and it provided a large sense of accomplishment. It taught me another benefit of Buildroot and build frameworks in general that the same Linux image/packages can be relatively easily re-targeted to other supported hardware platforms.
* MQTT. While I did not get it working on the Raspberry Pi, I did read up on it a lot and learn about how the publish/subscribe method and hierarchical topic/subtopic structure is perfectly suited for IoT applications. I also learned about MQTT brokers and instantiated my own HiveMQ cluster. It is definitely good to know that there are free options available that still let you create user credentials to keep your messages private. Although the limit to 100 connected devices and the limit of total data sent per day would likely not make this a feasible option for most industrial IoT, it still is an option for my own private use and future smaller device networks. 
* Use of GitHub for project management. I really liked the scheduling and issues tracking methods in GitHub and had not used them before.