### Terminal 1 — Start the robot in Gazebo

```bash
source /opt/ros/jazzy/setup.bash
source ~/bookros2_ws/install/setup.bash
ros2 launch br2_tiago sim.launch.py
```


### Terminal 2 — Start Navigation (Nav2)

```bash
source /opt/ros/jazzy/setup.bash
source ~/bookros2_ws/install/setup.bash
ros2 launch br2_navigation tiago_navigation.launch.py use_sim_time:=true
```