Below is the (tentative) system architecture for WPI Autonomous vehicle

|**Hierarchy**|**Task**|**Input**|**Output**|**Methods**|**Comments**
:-:|:-:|:-:|:-:|:-:|:-:|:-:
**Perception**|Perception|Obstacle Detection |Point Cloud data, Images|mesh generation with information of
free space and obstacle information|…|…
**Planning**|Behavioral Planning|Plan Generation|Road Network, Mission Data
(RNDF, MDF)|Way points as GPS Coordinates|Graph Theory|RNDF is a standard file
format used in DARPA
challenge and not so difficult
to extract data and build a graph
 | |Plan Selection|Obstacle Data, Distance to Goal| |---|TBD
 |Path Planning|Path Generation|Way points|Curve parameters|Splines or Bezier Curves to generate smooth paths|Standard libraries are available
 | |Trajectory Generation|Obstacles, Curvatures,
Velocity and Acceleration bounds
(Comfortable settings)|Reference velocities and steering angles|State lattice methods, Frenet frames, minimum jerk trajectories|Working on NURBs based trajectory planners
**Control**|State Estimation|State Estimation|GPS data, IMU data, Wheel odometry|State of the vehicle (Pose and velocity)|Kalman filters, SLAM…| 
 |Control|Trajectory Tracking|Trajectory|Actual velocities and steering angles to be
Given to low-level controller|LQR
MPC
Tube based MPC|- LQR tracking is implemented by Jinwei,
needs some tuning and proper state estimation.

- Open loop MPC is implemented, working on
Trajectory tracking using Dataspeed Simulator 