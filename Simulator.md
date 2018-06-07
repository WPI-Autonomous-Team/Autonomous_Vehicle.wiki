We use a gazebo simulator from Dataspeed Inc., in this project. The simulator is capable of emulating CAN Bus system and GPS, thereby facilitates us to test our algorithms before directly implementing on real car.

### Installation

Follow these instructions to install [ADAS Kit](https://bitbucket.org/DataspeedInc/dbw_mkz_ros) and [Simulator](https://bitbucket.org/DataspeedInc/dbw_mkz_simulation).

### How to use

Use this [launch](https://github.com/WPI-Autonomous-Team/Autonomous_Vehicle/blob/master/launch/dbw_sim.launch) file that opens up Gazebo simulator and Drive-by-Wire system.

### Available Topics
```/camera_control/parameter_descriptions```  
```/camera_control/parameter_updates```  
```/clock```  
```/gazebo/link_states```  
```/gazebo/model_states```  
```/gazebo/parameter_descriptions```  
```/gazebo/parameter_updates```  
```/gazebo/set_link_state```  
```/gazebo/set_model_state```  
```/rosout```  
```/rosout_agg```  
```/tf```  
```/tf_static```  
```/vehicle/brake_cmd```  
```/vehicle/brake_info_report```  
```/vehicle/brake_report```  
```/vehicle/can_bus_dbw/can_rx```  
```/vehicle/can_bus_dbw/can_tx```  
```/vehicle/cmd_vel```  
```/vehicle/cmd_vel_stamped```  
```/vehicle/cmd_vel_with_limits```  
```/vehicle/dbw_enabled```  
```/vehicle/disable```  
```/vehicle/enable```  
```/vehicle/filtered_accel```  
```/vehicle/front_camera/camera_info```  
```/vehicle/front_camera/image_raw```  
```/vehicle/front_camera/image_raw/compressed```  
```/vehicle/front_camera/image_raw/compressed/parameter_descriptions```  
```/vehicle/front_camera/image_raw/compressed/parameter_updates```  
```/vehicle/front_camera/image_raw/compressedDepth```  
```/vehicle/front_camera/image_raw/compressedDepth/parameter_descriptions```  
```/vehicle/front_camera/image_raw/compressedDepth/parameter_updates```  
```/vehicle/front_camera/image_raw/theora```  
```/vehicle/front_camera/image_raw/theora/parameter_descriptions```  
```/vehicle/front_camera/image_raw/theora/parameter_updates```  
```/vehicle/front_camera/parameter_descriptions```  
```/vehicle/front_camera/parameter_updates```  
```/vehicle/fuel_level_report```  
```/vehicle/gear_cmd```  
```/vehicle/gear_report```  
```/vehicle/gps/fix```  
```/vehicle/gps/time```  
```/vehicle/gps/vel```  
```/vehicle/imu/data_raw```  
```/vehicle/joint_states```  
```/vehicle/misc_1_report```  
```/vehicle/perfect_gps/fix```  
```/vehicle/perfect_gps/heading```  
```/vehicle/perfect_gps/utm```  
```/vehicle/perfect_gps/vel```  
```/vehicle/req_accel```  
```/vehicle/sonar_cloud```  
```/vehicle/steering_cmd```  
```/vehicle/steering_report```  
```/vehicle/surround_report```  
```/vehicle/throttle_cmd```  
```/vehicle/throttle_info_report```  
```/vehicle/throttle_report```  
```/vehicle/tire_pressure_report```  
```/vehicle/turn_signal_cmd```  
```/vehicle/twist```  
```/vehicle/twist_controller/parameter_descriptions```  
```/vehicle/twist_controller/parameter_updates```  
```/vehicle/velodyne_points```  
```/vehicle/vin```  
```/vehicle/wheel_position_report```  
```/vehicle/wheel_speed_report```  