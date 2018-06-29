1. Follow the [instruction](https://github.com/HKUST-Aerial-Robotics/VINS-Mobile) to download and compile VINS-Mono.

2. run the following commands:

`source ~/vins_ws/devel/setup.bash`

`roslaunch vins_estimator euroc.launch `

`roslaunch vins_estimator vins_rviz.launch`

3. Run the corresponding rosbag to file test the performance.

4. If you want to test it on MKZ, make sure the camera driver is running.

NB: It is necessary to have the right yaml file in the 'VINS_config_file' directory. If the camera position changes, run the package with 'estimate_extrinsic: 2' to estimate the new extrinsic parameters between the camera and IMU. You can then re-use those parameters next time with use 'estimate_extrinsic: 1' to refine them. If the camera focus is changed, those changes need to be taken in consideration by modifying the distortion_parameters and projection_parameters. The ROS package camera_calibration can be used to retrieve those parameters easily