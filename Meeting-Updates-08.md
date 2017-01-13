## What We Accomplished This Week

This week we had a detailed discussion about the remote user interface for this project as well as the details about bringing data into the machine learning database. This whiteboard discussion lead us to a few key decision about data preparation and storage within the system. We have begun creating a database to match the decisions that were made in these discussions. 

One of the key results from these discussions was the need for "time devices". These artificial devices will report various pieces of information about dates and times within the environment. These time devices will report on temporal characteristics such as minute within hour, hour in day, day in week, etc.

## Project Progress

The remote client has the ability to view the state of the system in textual form. It can also report on device information within the hub in textual format.

The communication exchange now has the ability to control and view state changes for a WeMo switch. Messages sent and received are now logged within the system. These messages are not yet recorded within the hub's message database.

We have an Arduino micro-controller that connects to a local area network over WiFi and can send UDP packets. The Arduino is connected to a light sensor and reports the ambient light in lux. If the Arduino receives a UDP packet it responds with a UDP packet that reports the current lux value of the sensor. An adapter has been started in the exchange to report the lux value of the sensor using the system's IPC protocol.    

## Who Accomplished What

#### Cameron

- Added auto-linking script for table of contents
- Re-organized appendix C into technical sections
- Added shutdown and startup script for exchange daemon
- Built testing suite for exchange server
- Added logging to gateway server

#### Jeremy

- Testing suite for exchange server
- WeMo device communication for controlling device
- Moved research from appendix to technical section
- Added logging to exchange server
- Wrote about selection of WeMo library
- Started adding connection between Exchange and database 

#### Peter

- Added light sensor to Arduino
- Added WiFi code for connecting Arduino to WiFi
- Created wire frame diagrams for remote interface
- Expanded SmartLight scenario to talk about inputs to the machine learning
- Started database scripts for creating the exchange database
- Started adding connection between Exchange and database

#### Matt

- Added light sensor to Arduino
- Coded WiFi connection library to Arduino
- Added UDP data transfer to Arduino
- Started exchange adapter for transferring data to and from Arduino 
- Added documentation of wire frame diagrams of remote user interface
- Expanded SmartLight scenario to talk about inputs to the machine learning