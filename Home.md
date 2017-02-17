# Introduction

Visualization is an application for real-time monitoring and control. To achieve this, it uses several types of widgets:
* Virtual instruments, for showing monitored values. These include instruments such as analog, digital, time plot, two axis plot, led instrument, etc. 
* Controls, for sending commands. Only action button is supported at the moment.
* Statics, for showing predefined images

Layout and properties of these components are loaded from configuration xml file during run-time. Application also includes WYSIWYG configuration editor. Work on editor is still in progress and it currently supports editing of signals and instruments. 

Following are two examples of different configurations. Both use exactly the same binary executable, the only difference is that different configuration xml file is used. This allows for very flexible run-time configuration.

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/cpu_monitor.png" width="500" alt="Example of CPU monitor configuration">

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/automotive.png" width="500" alt="Example of automotive configuration">

# Configuration 

Configurations are defined through xml file. File path to the xml file is given as a first command line parameter. If file path is missing, application will attempt to load configuration at path configs/default.xml. Configuration file consists of several important sections: basic configuration properties, list of signals, instruments, controls and statics.

By default, application will start in WYSIWYG editor mode. This allows loading existing configuration, adding and editing of signals and instruments. Editor is still in it's early stage, however it is usable and can be seen in action in the following image.

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/wysiwyg_configuration_editor.jpg"  alt="WYSIWYG configuration editor">

Components that are not supported can be edited directly through XML file.

## Configuration properties
First section (`configuration`) describes basic properties, such as window resolution and UDP port number. By changing UDP port number, it is possible to have many instances of application running on the same computer. One example of such usage could be support for multiple screens.

```
<configuration>
   <port>3334</port>
   <width>300</width>
   <height>100</height>
   <color_background>30,30,30,255</color_background>
   <name>CPU monitor</name>
</configuration>
```

## Signals
`signals` section of configuration describes list of signals that will be available for monitoring. Each signal must have unique id, which will be used by the instrument to specify which signal is being monitored. Signals are sent via their raw values. To convert raw value into usable form, signal is multiplied by factor, and then offset is added. Factor and offset values are defined for each signal. This enables application to use simple unsigned integers to transfer values in UDP, instead of using floats which may not be supported by some micro controllers. 
Also, as signal real value calculation is done on the application, this can simplify micro controller code implementation: for example, micro controller can send raw values received from ADC directly to the visualization server, and let the server handle conversion into user readable values.

```
<signal>
   <id>1</id>
   <name>Light 1</name>
   <unit>status</unit>
   <factor>1.0</factor>
   <offset>0.0</offset>
   <min>0</min>
   <max>1</max>
</signal>
```
## Instruments
This is group of dynamic widgets that reflect signal state. Each instrument is connected to at least one signal via `signal_id` parameter. Multiple instruments can show values for the same signal. It is possible for one instrument to show values for several signals, but this needs to be implemented in the instrument code. One such instrument is XY plot, which shows values from two different signals on two orthogonal axis. 

Other configurable properties depend on instrument `type`, and include properties such as positions, sizes, types, colors, font sizes as well as other instrument specific properties.

```
<widget>
   <id>1</id>
   <type>ANALOG</type>
   <signal_id>1</signal_id>
   <name>Analog 1</name>
   <width>300</width>
   <height>300</height>
   <x>30</x>
   <y>20</y>
   <color_background>30,30,30,255</color_background>
   <color_foreground>250,50,50,100</color_foreground>
   <color_static>255,50,50,255</color_static>
   <line_thickness>5</line_thickness>
   <major_len>10</major_len>
   <minor_len>5</minor_len>
   <major_cnt>5</major_cnt>
   <minor_cnt>2</minor_cnt>
   <font_size>14</font_size>
   <angle_start>1.570795</angle_start>
   <angle_end>3.14159</angle_end>
   <arrow_width>5</arrow_width>
   <draw_circle>0</draw_circle>
   <label_radius>95</label_radius>
   <name_x>120</name_x>
   <name_y>200</name_y>
   <offset_x>0</offset_x>
   <offset_y>0</offset_y>
</widget>
```

## Controls
Controls are widgets that can send messages via UDP protocol. Push button control sample XML is shown below. When clicked on button, message defined under tag `message` will be send to ip address and port specified under corresponding tags.
```
<widget>
    <id>2</id>
    <type>BUTTON</type>
    <width>100</width>
    <height>30</height>
    <x>40</x>
    <y>50</y>
    <label>Light 2</label>
    <action_ip>127.0.0.1</action_ip>
    <action_port>5000</action_port>
    <message>switch</message>
    <css>color: white;  border: 1px solid red; border-radius: 5px; border-style: outset;</css>
</widget>
```

## Statics

This component is used for widgets that don't change during application execution, such as images and labels. Images are base64 encoded and stored in configuration. This maintains principle that single configuration xml file holds all run-time specific details. 

# Network Interface

Visualization can receive values on UDP port specified by the <port> tag in configuration. Control buttons are supported so Visualization can also send UDP packets to control particular devices and serve as a control panel.

## Receiving signal updates
Structure of UDP package for receiving signal update values is given in the image below.

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/package.png" width="300" alt="UDP package structure">

## Sending commands

Push button is single control currently supported for sending commands from Visualization. Plan is to add additional controls such as slider and multiple position switch. When pressed, Visualization will send message in a form of UDP package to specified socket. Contents of the message, as well as IP and port are defined in configuration XML file.

# Multiplatform abilities

Visualization is developed with C++ and Qt. It was initially developed on GNU/Linux machine, however, no system specific features were used. This means that it should be quite easy to port it to different platforms. For desktop platforms (Windows, Mac OSX), it should work out of the box - by simply compiling code for target platform.

# Building and running from CLI

1. Open project folder

    `cd project`

2. Create Makefile

    `qmake visualization.pro`

3. Compile

    `make`

4a. Run with cpu_monitor configuration 

    `./visualization ../configs/cpu_monitor.xml`
4b. Run in editor mode (default)

`./visualization`
