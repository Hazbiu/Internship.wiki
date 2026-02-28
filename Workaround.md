Step 1:
Issac Sim

Step 2:
Rviz2

Step3:
ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 map odom

Step4:
ros2 run tf2_ros static_transform_publisher \
0 0 0 0 0 0 base_link sim_lidar

Step 5:
hazbiu@c13-105:~/github/Internship$ python3 ~/github/Internship/odom_to_tf.py --ros-args -p use_sim_time:=true

Step6: Move the Kaya