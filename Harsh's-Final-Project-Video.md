## *Overview*
This page provides an overview of Harsh's contribution to the AESD Final Project (Spring 2020) - Sensor Fault-tolerant and detection system

## *Video Outline*
Click on the link to view the video: [GOOGLE DRIVE VIDEO LINK](https://drive.google.com/drive/u/1/folders/1Uyc1pF5sX5DbAqE8rXqUZzr_hQ7YSOA2)

## *The video demonstrates:*
I2c based temperature sensor acquisition

Using buildroot to build an image for Raspberry pi 

Uart based communication from raspberry pi to beaglebone

# *Challenges*
Challenges faced during the course of the project:

* Interfacing the sensor (temperature sensor) was a big challenge when running in continuous mode to get updated temperature values.

* I faced a challenge to read and write to get updated values from the sensor

* Building a buildroot image for raspberry pi to get the i2c tools and i2c dev structure was a challenge, which needed to be updated by enabling busybox binaries and busybox packages, also enabling i2c tools from the Linux menuconfig

* Testing the Uart loopback on raspberry pi was tough which involved setting appropriate flags and bringing the connection without reading any garbage values.

# *Lessons Learned*
Uart communication between different boards.

Synchronization of data from being read and transmitted

Interfacing the sensor to the other boards and sensor and synchronizing their operation

Understanding the various tools and methods to build a necessary image for the Raspberry pi

