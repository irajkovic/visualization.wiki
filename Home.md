# Introduction

Visualization is an application for real-time monitoring of any set of values. Values are shown on virtual instruments. Several types of instruments are developed, such as analog, digital, time plot, two axis plot, led instrument, etc. Layout and properties of these instruments are read from configuration xml file.

Following are two examples of different layouts. Both use exactly the same binary executable, the only difference is that different configuration XML file is used. This allows for very flexible run-time configuration.

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/cpu_monitor.png" width="500" alt="Example of CPU monitor configuration">

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/automotive.png" width="500" alt="Example of automotive configuration">

# Network Interface

Visualization can receive values on UDP port specified by the <port> tag in configuration. Control buttons are supported so Visualization can also send UDP packets to control particular devices and serve as a control panel.

## Receiving signal updates
Structure of UDP package for receiving signal update values is given in the image below.

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/package.png" width="300" alt="UDP package structure">

## Sending commands

Push button is single control currently supported for sending commands from Visualization. Plan is to add slider controls as well as multiple position switch control. When pressed, Visualization will send message in a form of UDP package to specified socket. Contents of the message, as well as IP and port are defined in configuration XML file.

# Configuration 

Configurations are defined through XML file. File path to the XML file is given as a first command line parameter. If file path is missing, application will attempt to load configuration at path configs/default.xml. Configuration file consists of three main sections.

First section (`configuration`) describes basic properties, such as window resolution and UDP port number. By changing UDP port number, it is possible to have many instances of application running on the same computer. One example of such usage could be support for multiple screens.

`signals` section describes list of signals that will be available for monitoring. Each signal must have unique id, which will be used by the instrument to specify which signal is being monitored. Signals are sent via their raw values. To convert raw value into usable form, signal is multiplied by factor, and then offset is added. Factor and offset values are defined for each signal. This enables application to use simple unsigned integers to transfer values in UDP, instead of using floats which may not be supported by some micro controllers. 
Also, as signal real value calculation is done on the application, this can simplify micro controller code implementation: for example, micro controller can send raw values received from ADC directly to the visualization server, and let the server handle conversion into user readable values.

`instruments` section lists positions, sizes, types, colors, font sizes and other instrument specific properties. Signal id is specified here as well. Multiple instruments can show values for the same signal. Also, it is possible for one instrument to show values for several signals, but this needs to be implemented in the instrument code. One such instrument is XY plot, which shows values from two different signals on two orthogonal axis.

# Multiplatform abilities

Visualization is developed with C++ and Qt. It was initially developed on GNU/Linux machine, however, no system specific features were used. This means that it should be quite easy to port it to different platforms. For desktop platforms (Windows, Mac OSX), it should work out of the box - by simply compiling code for target platform.

# Building and running from CLI

1. Open project folder

    `cd project`

2. Create Makefile

    `qmake visualization.pro`

3. Compile

    `make`

4. Run with cpu_monitor configuration 

    `./visualization ../configs/cpu_monitor.xml`
