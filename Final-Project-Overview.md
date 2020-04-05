# Overview
# Sensor Fault-Tolerant System and Detection
The stated project intends to deal with making a fault-tolerant system and its detection, based on sensor voting technique. For the purpose of demonstration, we will be implementing a temperature sensor feedback loop control systems used in thermal power plants or nuclear power plants. The aim of this project is to acquire the temperature feedback of the power generating core with a set of three completely independent hardware which includes the controlling unit, sensors, and software bring up, which includes Operating systems, communication protocols, coding styles, and languages. This type of implementation reduces and to some extent completely removes the interdependency of the hardware setup. Along with that this implementation provides an alternative path to acquire the feedback in case one or two systems fail except system three which acts as our client and receives the data which otherwise for critical systems such as thermal or nuclear power plants could prove to be fatal. The term voting technique indicates that at any given time the reading that is received from majority of the sensors will be considered for further actions. As per stated project if two out of three sensors give similar reading then that reading will be considered for display and the reading received from the third sensor will be indicated as a faulty reading.

# Block Diagram
![Block Diagram](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE/blob/master/BLOCK%20DIAGRAM.JPG)

We will be using the following set up:

**1. System 1:**  Raspberry pi 3 B+ with Raspbian and python, interfaced using I2C to a temperature sensor and transmitting data via UART to the System 3.

**2. System 2:** Arduino, using AVR enhanced RISC architecture and C/C++, interfaced using ADC to a temperature sensor and transmitting data via UART to the System 3.

**3. System 3:** Beaglebone Black with custom Linux, interfaced with temperature sensor using SPI. Synchronizing and receiving data from System 1 and System 2. Displaying the output on the localhost using socket and driving the LED for fault detection. 

The future scope for this project could be in designing Inertial navigation of flights, autonomous vehicles, drones and robots using different sensors such as IMU, LIDARS instead of temperature sensor. With proper modeling and analysis, it could even be reduced to a two-sensor system.



# Target Build System
We intend to use Buildroot as the bring up tool to generate Linux image on Beaglebone Black and Raspbian Linux image on Raspberry pi 3B+.


# Hardware Platform
Intended hardware platforms for this project:

**1.** Beaglebone Black

**2.** Raspberry pi 3 B+

**3.** Arduino Mega

**4.** Temperature sensors:

**5.** Communication protocols: UART, I2C, SPI.

**6.** ADC 

# Open Source Projects
* [ldd3](https://github.com/cu-ecen-5013/ldd3) repository will be used as a reference to implement the Linux device drivers

# Previously used Contents
**1.**	Multithreading using Posix threads

**2.**	Signal handlers

**3.**	Posix Timer and Clocks

**4.**	Inter-Process Communication- Socket Programming

**5.**	Circular Buffer and Linked list

**6.**	Char Device Drivers

**7.**	aesdchar kernel module

	

# New Contents
**1.**	Buildroot image for Beaglebone Black

**2.**	Buildroot image for Raspberry Pi

**3.**	Creating modules that interact with hardware

**4.**	UART driver for Raspberry Pi , Beaglebone and Arduino

**5.**	I2C interface for raspberry Pi

**6.**	SPI interface for Beaglebone

**7.**	ADC interface with Arduino

**8.**	IPC

# Shared Material
Presently no shared material with the class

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
#### Vaidehi: Buildroot set-up for Beaglebone, UART driver on BBB, Multithreading, Integration and Testing


# Schedule Page
* [Project Schedule](https://github.com/cu-ecen-5013/final-project-HARSH1911RATHORE/wiki/Project-Schedule)

