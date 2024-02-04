# Introduction
The FaMe framework is supported by a toolchain composed of software and artifacts, developed for experimenting with the model-driven development approach for ROS-based MRSs. The modeling, configuration, and execution phases can be fully automated through the use of the provided toolchain.
Specifically, two packages support the FaMe framework. The FaMe-modeler is a web app facilitating the modeling and configuration phases, whereas FaMe-ROS is a ROS package that contains the splitter node and the engine node. This design enables the reuse and integration of these packages with different robots. Communication between packages is enabled by the [ros2-web-bridge](https://github.com/RobotWebTools/rosbridge_suite), which provides a JSON interface to ROS, allowing any client to send JSON to publish or subscribe to ROS topics.


![image](https://github.com/SaraPettinari/fame/assets/26749593/032aac4c-7a32-4630-811d-7854c7b0d908)
