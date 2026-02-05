Terminal 1
cd ~/github/Internship/issac_sim_map
ros2 run nav2_map_server map_server \
--ros-args -p yaml_filename:=movement_working.yaml -p use_sim_time:=true

Terminal 2
ros2 lifecycle set /map_server configure
ros2 lifecycle set /map_server activate
ros2 topic echo /map --once
