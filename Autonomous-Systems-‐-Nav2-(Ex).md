Using this

https://moodle-thu.de/pluginfile.php/217920/mod_resource/content/6/01%20Ubuntu%2024.04%20LTS%20ROS2%20Jazzy-Jalisco.pdf


### Terminal 1 — Start the robot in Gazebo

```bash
source /opt/ros/jazzy/setup.bash
source ~/bookros2_ws/install/setup.bash
ros2 launch br2_tiago sim.launch.py
```


https://moodle-thu.de/pluginfile.php/217931/mod_resource/content/3/02%20Ubuntu%2024.04%20LTS%20ROS2%20Jazzy%20Jalisco%20-%20Nav2.pdf


### Terminal 2 — Start Navigation (Nav2)

```bash
source /opt/ros/jazzy/setup.bash
source ~/bookros2_ws/install/setup.bash
ros2 launch br2_navigation tiago_navigation.launch.py use_sim_time:=true       #To synchronize the time between Gazebo and Nav2

```

Note:
Nav2 couldn’t use the map because the TF transforms were broken due to a simulation-time mismatch. The map was publishing, but Nav2 couldn’t transform the robot pose into the map frame, so localization and planning failed