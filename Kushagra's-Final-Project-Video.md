# Overview
This page provides the an overview of Kushagra's contribution to AESD project(Spring2020), "Sensor Fault Tolerant and Detection System".

# Video Outline
link to the video [here](https://drive.google.com/open?id=1iOD3fYM8SezOfP29tTXe--9gBQLc_x3i)

The video demonstrates
* I2C interface of temperature(BME 280) sensor with Beaglebone
* ADC interface on Arduino of temperature sensor TMP36
* Establishing UART communication between Arduino Uno and Beaglebone Black
* Showing the User modes to choose from to compare sensor readings
* Displaying comparison data on server(PC) using socket

# Challenges

Challenges faced during development:
* Interfacing SPI sensor with Beaglebone Black
* Calibrating the I2C sensor on Beaglebone Black

# Lessons Learned
* Got to learn about enabling hardware on Beaglebone and patch generation process for SPI
* Interfacing I2C based sensor on Beaglebone Black
* Communication through socket to send the compared sensor data
* Inter board communication using UART. 


