# software

The autonomy stack that runs on the main computer.

| Folder | What goes here |
|---|---|
| [middleware/](middleware/) | ROS 2 setup, interfaces (msgs/srvs/actions), launch files, TF tree, URDF. |
| [drivers/](drivers/) | ROS 2 drivers that wrap sensors and actuators. |
| [perception/](perception/) | Image processing, point clouds, object detection and segmentation. |
| [state-estimation/](state-estimation/) | Kalman / EKF / UKF, particle filters, sensor fusion. |
| [localization-mapping/](localization-mapping/) | Occupancy grids, scan matching, SLAM. |
| [planning/](planning/) | Global and local planners: A*, RRT*, costmaps, trajectory optimization. |
| [control/](control/) | PID, pure pursuit, Stanley, LQR, MPC. |
| [navigation/](navigation/) | Nav2, behavior trees, mission logic, recovery behaviors. |
| [learning/](learning/) | Imitation learning, RL, sim-to-real. |
