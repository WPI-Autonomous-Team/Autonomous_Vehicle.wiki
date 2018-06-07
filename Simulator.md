We use a gazebo simulator from Dataspeed Inc., in this project. The simulator is capable of emulating CAN Bus system and GPS, thereby facilitates us to test our algorithms before directly implementing on real car.

### Installation

Follow these instructions to install [ADAS Kit](https://bitbucket.org/DataspeedInc/dbw_mkz_ros) and [Simulator](https://bitbucket.org/DataspeedInc/dbw_mkz_simulation).

### How to use

Use this [launch](https://github.com/WPI-Autonomous-Team/Autonomous_Vehicle/blob/master/launch/dbw_sim.launch) file that opens up Gazebo simulator and Drive-by-Wire system.

### DBW Messages

Refer this [page](http://docs.ros.org/kinetic/api/dbw_mkz_msgs/html/index-msg.html) for details of various ROS messages we use. 

### Sequence

- Enable DBW by publishing an empty message on ```/vehicle/enable``` (for disabling ```/vehicle/disable```)
- Now the car is in parking mode. Change the gear by using ```/vehicle/gear_cmd```. You can change gear only after applying brake. So, before publishing to change the gear, keep publishing brake values on ```/vehicle/brake_cmd``` till the gear is changed.  
- Now you can drive the car (in driving or reverse gear) by publishing throttle ```/vehicle/throttle_cmd``` and steering commands ```/vehicle/steering_cmd```  

### Available Topics

#### Command Topics (For Control)

```/vehicle/can_bus_dbw/can_tx```  
```/vehicle/enable```  
```/vehicle/disable```  
```/vehicle/brake_cmd```  
```/vehicle/gear_cmd```  
```/vehicle/steering_cmd```  
```/vehicle/throttle_cmd```  
```/vehicle/turn_signal_cmd```  
```/vehicle/filtered_accel```  


#### Report topics (For Feedback)

##### For Vehicle Control
```/vehicle/can_bus_dbw/can_rx```  (difficult to read, seldom useful)
```/vehicle/dbw_enabled```  
```/vehicle/brake_report```   
```/vehicle/brake_info_report```  
```/vehicle/gear_report```  
```/vehicle/steering_report```  
```/vehicle/throttle_info_report```  
```/vehicle/throttle_report```  
```/vehicle/tire_pressure_report```
```/vehicle/wheel_position_report```  
```/vehicle/wheel_speed_report```  
```/vehicle/twist```  
```/vehicle/twist_controller/parameter_descriptions```  
```/vehicle/twist_controller/parameter_updates```  
```/vehicle/fuel_level_report```  


##### For Perception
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
```/vehicle/surround_report```  
```/vehicle/sonar_cloud```  
```/vehicle/velodyne_points```  


##### For Localization
```/vehicle/gps/fix```  
```/vehicle/gps/time```  
```/vehicle/gps/vel```  
```/vehicle/perfect_gps/fix```  
```/vehicle/perfect_gps/heading```  
```/vehicle/perfect_gps/utm```  
```/vehicle/perfect_gps/vel```  
```/vehicle/imu/data_raw```  

##### Misc. (To be updated)
```/vehicle/joint_states```  
```/vehicle/misc_1_report```  
```/vehicle/req_accel```  
```/vehicle/vin```  