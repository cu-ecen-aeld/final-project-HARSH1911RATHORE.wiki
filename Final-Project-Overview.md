# Overview
# Sensor Fault-Tolerant System and Detection
The stated project intends to deal with making a fault-tolerant system and its detection, based on sensor voting technique. For the purpose of demonstration, we will be implementing a temperature sensor feedback loop control systems used in thermal power plants or nuclear power plants. The aim of this project is to acquire the temperature feedback of the power generating core with a set of three completely independent hardware which includes the controlling unit, sensors, and software bring up, which includes Operating systems, communication protocols, coding styles, and languages. This type of implementation reduces and to some extent completely removes the inter-dependency of the hardware setup. Along with that this implementation provides an alternative path to acquire the feedback in case one or two systems fail which otherwise for critical systems such as thermal or nuclear power plants could prove to be fatal. System three which is Beaglebone Black, in our case is an exception that should not fail, as it acts as our client and receives the data.  The term voting technique indicates that at any given time the reading that is received from the majority of the sensors will be considered for further actions. As per the stated project if two out of three sensors give similar reading then that reading will be considered for display and the reading received from the third sensor will be indicated as a faulty reading.

System created works as a hard real time system, which takes the sensor readings at set time interval irrespective of how much time  the sensors take to send data over to beaglebone(as long as the combined time for all the senors sending data to beaglebone is less than the set tie interval). System has a feature of auto recovery,i.e. even if one of teh sensors is disconnected BBB will continue to look for data coming from that channel. Once the sensors are back in the circuit, reading are taken evry set time interval. This system gives the user to choose between different operation modes for sensor comparison.
Comparison mode: In this mode sensor readings are compared with each other in various combinations and the majority reading i.e. when 2 or more sensor out of three give the readings in the set range is displayed on the server.
Reference mode:In this mode one of the three sensors is taken as a reference sensor and readings from other two sensors are compared with the reference in order for them to be correct. This mode especially can be used when one of the sensors is very reliable and the other sensors are not so much.
Statistic mode: In this mode, an average of all the reading from the sensors which are within a range is taken as the final reading which is then sent to the server. 
# Block Diagram
![Block Diagram](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE/blob/master/Block%20diagram.PNG)

We have used the following set up:

**1. System 1:**  Raspberry pi 3 B+ with Buildroot Linux image, interfaced using I2C to a temperature sensor and transmitting data via UART to the System 3.

**2. System 2:** Arduino, using AVR enhanced RISC architecture and C/C++, interfaced using ADC to a temperature sensor and transmitting data via UART to the System 3.

**3. System 3:** Beaglebone Black with custom Linux, interfaced with temperature sensor using I2C. Synchronizing and receiving data from System 1 and System 2. Displaying the output on the localhost using socket with messages.

The future scope for this project could be in designing Inertial navigation of flights, autonomous vehicles, drones and robots using different sensors such as IMU, LIDARS instead of the temperature sensor. With proper modeling and analysis, it could even be reduced to a two-sensor system.



# Target Build System
We intend to use Buildroot as the bring up tool to generate Linux image on Beaglebone Black and Buildroot Linux image on Raspberry pi 3B+.


# Hardware Platform
Intended hardware platforms for this project:

* [Beaglebone Black](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Beaglebone-Black-Hardware-Support)

* [Beaglebone Black UART](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Enabling-UART-on-BeagleBone-Black)

* [Raspberry pi](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)

* [Raspberry pi buildroot setup](https://cellux.github.io/articles/diy-linux-with-buildroot-part-1/)

* [Arduino Uno](https://www.arduino.cc/en/Guide/ArduinoUno)

* Temperature sensors

# Open Source Projects
 N/A

# Previously used Contents
* Buildroot

* Multithreading using Posix threads

* Signal handlers

* Clocks

* Socket Programming

	

# New Contents
* Buildroot image for Beaglebone Black

* Buildroot image for Raspberry Pi

* Creating modules that interact with hardware

* UART driver for Raspberry Pi, Beaglebone and Arduino

* I2C interface for raspberry Pi

* I2C interface for Beaglebone

* ADC interface with Arduino


# Shared Material
[Buildroot setup for Raspberry Pi](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Setting-up-Buildroot-for-Hardware-Builds)
[Flashing generating image to SD card](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Flashing-Images-to-SDCard)

# Source Code Organization
* [Project Overview](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE/wiki)
* [Project Schedule](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE/wiki/Project-Schedule)
* [Harsh's Repository](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE)
* [Kushagra's Repository](https://github.com/cu-ecen-5013/final-project-Kushagra42)
* [Vaidehi's Repository](https://github.com/cu-ecen-5013/final-project-Vaidehisalway)


# Group Overview:
### Team Project Members
#### Harsh: Loading kernel to Raspberry pi, drivers for I2C and UART on Raspberry Pi, Integration and testing.
#### Kushagra: SPI driver on BBB, Socket implementation, Arduino ADC and UART interface, Integration and testing
#### Vaidehi: Buildroot set-up for Beaglebone, UART driver on BBB, Multithreading, Integration, and Testing

# Student Video Demos
* [HARSH'S VIDEO OUTLINE LINK](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE/wiki/Harsh's-Final-Project-Video)
* [KUSHAGRA'S VIDEO OUTLINE LINK](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE/wiki/Kushagra's-Final-Project-Video)
* [VAIDEHI'S VIDEO OUTLINE LINK](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE/wiki/Vaidehi's-Final-Project-Video)

# Schedule Page
* [Project Schedule](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE/wiki/Project-Schedule)

