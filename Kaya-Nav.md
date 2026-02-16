****Source ROS 2 Jazzy****

  ```bash
  source /opt/ros/jazzy/setup.bash
  ```

**Go to your workspace**

  ```bash
  cd ~/ros2_ws
  ```

**Build**

  ```bash
  colcon build --symlink-install
  ```

**Source workspace**


  ```bash
  cd ~/ros2_ws/src/IsaacSim-ros_workspaces/jazzy_ws
  colcon build --symlink-install
  source install/setup.bash
  ```
**Start Nav2 for Kaya**

  ```bash
  ros2 launch nav2_bringup rviz_launch.py
  ```