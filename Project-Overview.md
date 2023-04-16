# Automotive Emissions Monitoring System

# Overview

The goal of this project is to create a system that can effectively monitor and measure the pollutants emitted by a vehicle's engine. This system is composed of two primary sensors: the BME280 sensor and the MQ7 sensor (I2C), both of which are connected to a Raspberry Pi.
The MQ7 sensor (I2C) will be used to measure the concentrations of different gases in the exhaust system, such as oxygen, carbon monoxide, and nitrogen oxides. This information can be used to optimize the engine's combustion process and reduce emissions. The BME280 sensor (I2C) is used to monitor the ambient air quality around the car. This information can be utilized to optimize the engine's emissions control system and reduce pollution.
The system will continuously transmit sensor values to a host machine (Client) via a Socket communication. This data can then be analyzed and processed in order to make informed decisions about how to improve the engine's efficiency and reduce emissions.
This system has the potential to make a significant impact on the environment by helping to reduce the amount of pollution emitted by vehicles. By monitoring the pollutants emitted by the engine and optimizing the engine's combustion process, the system can help reduce the overall carbon footprint of a vehicle.

Extended Goal - Adding the BME280 sensor to Raspberry Pi would be an extended goal.

# Project Motivation
The main motivation for this project is to learn to implement the Buildroot build environment for the hardware platform i.e on Raspberry Pi. Further, learn about interfacing the sensors and establish socket communication in the respective build environment

# Block Diagram
![image](https://user-images.githubusercontent.com/112426457/231609664-8fcaabda-8231-46b8-acdf-8d6a26a602e3.png)

# Target Build System
Buildroot will be used as a target build system, for Raspberry PI Board.

# Hardware Platform
1. Rasberry PI 3 (Count 1 - Borrowed from the department)
2. BME280 Sensor (count 1 - will source by myself)
3. MQ7 Sensor (Count 1 - will source by myself)

Supporting Links:
1. [I2C Hardware Support Link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c)
2. [Docker on Buildroot](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Docker-on-Buildroot)


# Open Source Projects Used
1. [MQ7 Driver](https://github.com/fjebaker/MQ7)
2. [BME280 Driver](https://github.com/boschsensortec/BME280_driver)
3. [I2C Example](https://github.com/shenki/linux-i2c-example/blob/master/i2c_example.c)

# Previously Discussed Content
1. Socket Communication from Assignments (For Socket Communication Implementation)
2. Buildroot Setup from Assignments (For Buildrrot Setup for Rasberry PI)

# New Content
1. Buildroot on Rasberry Pi
2. I2C communication protocol on buildroot

# Shared Material
N/A

# Source Code Organization
Buildroot Repository will be hosted at [Buildroot Repository](https://github.com/adna4700/final-project-adna4700-buildroot)

Application code will be hosted in a repository at [Application Code](https://github.com/adna4700/final-project-adna4700)


## Team project members:
Aditi Nanaware
- Interfacing Sensors with the Raspberry PI (Server)
- Setting up Buildroot for the system
- Implementing Socket Programming

# Schedule Page
Link to the [Schedule - Wiki Page](https://github.com/users/adna4700/projects/1/views/1)