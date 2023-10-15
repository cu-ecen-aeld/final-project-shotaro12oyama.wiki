# Overview
## Motivation
I worry about my kids play outside in extreme hot summer.
My project aim at tracking the weather information in the park periodically, then find if it is safe.
So I would like to make the device which can record the temperature and humidity of its location, and send to the cloud service in order to be checked the record remotely. At this time, project schedule and my resource are limited, I would like to focus on configuring the device, sensor, OS build and device driver. 

## Project Goals
+ Build a custom build root image for the Rapsberry pi
+ Write a custom I2C driver to communicate the temperature & humidity sensor.
+ Write a user application to record the log of sensor information periodically

## Block Diagram
![Block Diagram](https://github.com/shotaro12oyama/final-project-assignment-shotaro12oyama/blob/main/Block.jpg)


# Target Build System
Target Build System is buildroot. 

# Hardware Platform
1. I am using Rapsberry pi. Refer to the detais are [here](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support). 
2. I am using Pmod HYGRO as a temperature and humidity sensor [here](https://digilent.com/reference/pmod/pmodhygro/start?redirect=1).

# Open Source Projects Used
1. [Linux source code tree](https://github.com/torvalds/linux)
2. [Raspberry Pi](https://www.raspberrypi.com/)
3. [HDC100x sensor driver](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/iio/humidity/hdc100x.c) 
4. [Industrial IIO](https://github.com/analogdevicesinc/libiio/tree/main)

# Previously Discussed Content
1. Device Driver development - Lectures, Assignment (7-9), Linux Device Drivers, 3rd Edition, Jonathan Corbet, Alessandro Rubini.
2. Building Linux kernel and image with buildroot - Lectures, Assignment 4,5,7,8


# New Content
+ Buildroot build for Raspberry Pi
+ Temperature & Humidity sensors configuration
+ I2C custom driver and device tree configuration
+ Industrial IIO configuration

# Shared Material
N/A

# Source Code Organization
+ Source code of this project is [here](https://github.com/cu-ecen-aeld/final-project-shotaro12oyama)
+ Also, I utilized the course repository for driver development [here](https://github.com/cu-ecen-aeld/assignments-3-and-later-shotaro12oyama.git)

# Team Project Member(s)
I will be working this project by myself.

# Schedule Page
Shedule is [here](https://github.com/users/shotaro12oyama/projects/1).
