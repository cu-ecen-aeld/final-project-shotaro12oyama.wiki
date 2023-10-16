# Overview
This page provides an overview of Shotaro Oyama's AESD Final Project, to create remote temperature and humidity information collector (I called temp_collector).

# Video Outline
[Demo Video](https://drive.google.com/file/d/1XWznJC8HpvY5y9I7gI15bpGxQQRI5a4k/view?usp=drive_link) 

The video demonstrates:
* Overview of temp_collector
* Boot sequence of Linux on the device
* Test script running

## Challenges
My most difficult challenge when implementing this project were:
* Understand I2C and IIO configuration
* How to implement the access to the HDC1080 sensor

## Lessons Learned
The most important topics I learned from this project were:
* How to build embedded Linux Image for Raspberry pi
* How to implement I2C & IIO drivers
* How to overlay a file structure onto the device