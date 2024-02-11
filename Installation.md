# Requirements
## FaMe-modeler
* [NodeJS](https://nodejs.org/en)

## FaMe-ROS
* Ubuntu 20.04 or later
* [ROS2 Foxy Fitzroy](https://docs.ros.org/en/foxy/Installation.html) or later
* [Gazebo simulator](https://gazebosim.org/docs/all/getstarted) or later (not required in real robot execution)
* [ROS web bridge](https://github.com/RobotWebTools/ros2-web-bridge) package

# Installation
**Clone the complete project**
```
git clone https://github.com/SaraPettinari/fame.git
```

## FaMe-modeler
**or clone the modeler repository**

```
git clone https://github.com/SaraPettinari/fame-modeler.git
```

**Install the dependencies**

```
cd fame-modeler
npm install
```

## FaMe-ROS
**or clone the ROS repository**
```
git clone https://github.com/SaraPettinari/fame-engine.git
```

**Install the dependencies and build the project**
```
cd fame_engine
rosdep install --from-paths src --ignore-src -r -y
colcon build
source install/setup.bash
```
