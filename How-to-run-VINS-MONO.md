1. Follow the [instruction](https://github.com/HKUST-Aerial-Robotics/VINS-Mobile) to download and compile VINS-Mono.

2. run the following commands:

`source ~/vins_ws/devel/setup.bash`

`roslaunch vins_estimator euroc.launch `

`roslaunch vins_estimator vins_rviz.launch`

3. Run the corresponding rosbag to file test the performance.

4. If you want to test it on MKZ, make sure the camera driver is running.