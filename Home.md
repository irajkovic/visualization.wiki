# Introduction

Visualization is an application for real-time monitoring of any set of values. Values are shown on virtual instruments. Several types of instruments are developed, such as analog, digital, time plot, two axis plot, led instrument, etc. Layout and properties of these instruments are read from configuration xml file.

Following are two examples of different layouts. Both use exactly the same binary executable, the only difference is that different configuration XML file is used. This allows for very flexible run-time configuration.

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/cpu_monitor.png" width="500" alt="Example of CPU monitor configuration">

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/automotive.png" width="500" alt="Example of automotive configuration">

# Interface

At the moment, visualization can only receive values on UDP port specified by the <port> tag in configuration. Plans are to provide communication in other direction as well, via command buttons and virtual pots. This would extend use cases of visualization so it can be used as a control panel for any device capable of using UDP protocol.

UDP interface has structure given in the image below.

<img src="https://raw.githubusercontent.com/wiki/irajkovic/visualization/images/package.png" width="300" alt="UDP package structure">





