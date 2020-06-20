<p align = "justify">
AGRIBOT has been developed with the aim of huge scope in the Agricultural field. Through this project, Engineers, roboticists, and scientists can explore and help Agricultural sectors for efficient quality products. With the same aim, we try to build robust, low cost and efficient prototype to solve problems. Here is the list of specifications and Technical attributes of AGRIBOT.    
</p>
    
### Specifications and Technical attributes :
 | Spec./ Attributes |               Value                       |   
 | ------------------|:-----------------------------------------:|
 | Weight            |             7 Kg (without components)     |
 | Dimensions         |              (65,65,40) cm^3              |
 | Battery(Lead Acid)|     7Ah,7C,12V,1.4A max initial current   |
 | Nvidia Jetson Nano|        4GB Memory, Quadcore Arm A57 CPU, 128 core Maxwell GPU         |
 |   GPS             |          UBLOX M8N GPS receiver           |  
 | MPU 9265          |          3 axis, 9 DOF Accelerometer, Gyroscope & Magnetometer        |
 | RPI 2 Camera      |          Sony IMX219 8-megapixel sensor                                 |
 | DC Geared Motor   |             Cytron 30RPM, 12V, 12Kgcm     |
 | Memory Card       |                  64 GB for Jetson         |
 |Cytron Motor Driver|                  Cytron 10A               |
 |   Controller      |                  Arduino Mega             |


**Note**: Due to COVID-19 we couldn't able to validate our design in realtime scenario, so we have simulated sensor data to work with our prototype with the help of Gazebo plugins.   

### Sensor Modelling 
We have modelled 4 sensors such as GPS, IMU, Magnetometer, Camera. Parameters are taken from hector gazebo packages. For more details of how to model different sensors and error model, refer our report at `Documents/G-13 UG Project Report.pdf` in the repository. For details about plugins refer [Gazebo tutorials](http://gazebosim.org/tutorials?tut=ros_gzplugins) & [hector_gazebo_pkg](http://wiki.ros.org/hector_gazebo_plugins). Simulated results are attached below.

<p>

#### Magnetometer Raw reading:
<img src="https://github.com/Dhruv2012/Autonomous-Farm-Robot/blob/master/Documents/readme-images/Magnetometer%20Reading.png"/>

#### GPS readings:
<img src="https://github.com/Dhruv2012/Autonomous-Farm-Robot/blob/master/Documents/readme-images/gps.png" width="45%"/>
<img src="https://github.com/Dhruv2012/Autonomous-Farm-Robot/blob/master/Documents/readme-images/GPS_data01.png" width="45%">
</p>