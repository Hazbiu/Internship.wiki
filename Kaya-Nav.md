****Source ROS 2 Jazzy****

  ```bash
  source /opt/ros/jazzy/setup.bash
  ```

**Go to your workspace and clean its properly**

  ```bash
  cd ~/ros2_ws
  rm -rf build install log
  ```

**Source workspace**


  ```bash
  cd ~/ros2_ws/src/IsaacSim-ros_workspaces/jazzy_ws
  colcon build --symlink-install
  source install/setup.bash
  ```
**Start Nav2 for Kaya**

  ```bash
  ros2 launch kaya_navigation kaya_navigation.launch.py
  ```

**Start RViz for Kaya**

  ```bash
  ros2 launch nav2_bringup rviz_launch.py
  ```


  ```bash
ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 map odom
  ```
