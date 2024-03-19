## On your device:

Download the [modeler](https://github.com/SaraPettinari/fame-modeler/tree/main), all the dependencies, and run: 
```
npm run fame

```
Download the [engine package](https://bitbucket.org/proslabteam/fame/src/master/fame_engine/) and run the splitter node: 
```
ros2 launch fame_engine splitter.launch.py
```


***

## Inside each robot:

Download the [engine package](https://bitbucket.org/proslabteam/fame/src/master/fame_engine/) in each robot.

Build each ROS package:
```
cd <package_name>
colcon build
source install/setup.bash
```

Run the engine launch file in each robot: 
```
ros2 launch fame_engine <launch_file_name>.py
```
