# Automotive Emissions Monitoring System

# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.

The goal of this project is to create a system that can effectively monitor and measure the pollutants emitted by a vehicle's engine. This system is composed of two primary sensors: the BME280 sensor and the MQ7 sensor (I2C), both of which are connected to a Raspberry Pi.

The MQ7 sensor (I2C) will be used to measure the concentrations of different gases in the exhaust system, such as oxygen, carbon monoxide, and nitrogen oxides. This information can be used to optimize the engine's combustion process and reduce emissions. The BME280 sensor (I2C) is used to monitor the ambient air quality around the car. This information can be utilized to optimize the engine's emissions control system and reduce pollution.

The system will continuously transmit sensor values to a host machine (Client) via a Socket communication. This data can then be analyzed and processed in order to make informed decisions about how to improve the engine's efficiency and reduce emissions.

This system has the potential to make a significant impact on the environment by helping to reduce the amount of pollution emitted by vehicles. By monitoring the pollutants emitted by the engine and optimizing the engine's combustion process, the system can help reduce the overall carbon footprint of a vehicle.

Extended Goal - Adding the MQ7 sensor to Raspberry Pi would be an extended goal.

# Block Diagram
![image](https://user-images.githubusercontent.com/112426457/230775420-9cebba69-e51e-4392-bdba-e832aa998988.png)


# Target Build System
TBD: Mention whether you plan to use buildroot or Yocto.
Buildroot will be used as a target build system, for Raspberry PI Board.

# Hardware Platform
TBD: Mention the hardware platform you plan to use.  Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

1. Rasberry PI 3 (Count 1 - Borrowed from the department)
2. BME280 Sensor (count 1 - will source myself)
3. MQ7 Sensor (Count 1 - will source myself)

Supporting Links:
1. [I2C Hardware Support Link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c)https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c
2. [Docker on Buildroot](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Docker-on-Buildroot)https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Docker-on-Buildroot
3. [MQ7 Driver](https://github.com/fjebaker/MQ7)
4. [BME280 Driver](https://github.com/boschsensortec/BME280_driver)
5. [I2C Example](https://github.com/shenki/linux-i2c-example/blob/master/i2c_example.c)

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

# Open Source Projects Used
TBD: Mention any open-source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.
N/A 

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the as socket or eschar components either partially or completely.

1. Socket Communication from Assignments
2. Buildroot Setup from Assignments


# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

1. Buildroot on Rasberry Pi
2. I2C communication protocol on buildroot


# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

N/A

# Source Code Organization
TBD: Modify the content below:

Buildroot Repository will be hosted at [Buildroot Repository](https://github.com/cu-ecen-aeld/assignment-5-adna4700)

Application code will be hosted in a repository at [Application Code](https://github.com/adna4700/final-project-adna4700)


## Team project members:

TBD: list members.  List high-level roles in the project for each member

Aditi Nanaware
- Interfacing Sensors with the Raspberry PI (Server)
- Setting up Buildroot for the system
- Implementing Socket Programming

# Schedule Page
Link to the [Schedule - Wiki Page](https://github.com/adna4700/final-project-adna4700)