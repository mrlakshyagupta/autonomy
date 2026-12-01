# Autonomy

My end-to-end learning path for autonomous robotics, from math foundations to a robot that navigates on its own.

## Learning path

| # | Stage | Topics | Milestone project |
|---|-------|--------|-------------------|
| 0 | Foundations | Linear algebra, probability, Python + C++, Linux, Git | Notebook of worked exercises |
| 1 | Kinematics & dynamics | Frames, transforms, quaternions, forward/inverse kinematics, differential-drive models | 2D robot simulator in Python |
| 2 | ROS 2 | Nodes, topics, services, actions, launch files, TF2, URDF | Teleoperated robot in Gazebo |
| 3 | Perception | Cameras, LiDAR, IMU, OpenCV, point clouds, object detection | Obstacle detector from sensor data |
| 4 | State estimation | Bayes filters, Kalman / EKF / UKF, particle filters, sensor fusion | EKF fusing odometry + IMU |
| 5 | Localization & mapping | Occupancy grids, scan matching, SLAM (slam_toolbox, ORB-SLAM) | Map a simulated environment |
| 6 | Planning | A*, Dijkstra, RRT/RRT*, costmaps, trajectory optimization | Global + local planner |
| 7 | Control | PID, pure pursuit, Stanley, LQR, MPC | Path-tracking controller |
| 8 | Navigation stack | Nav2, behavior trees, recovery behaviors | Autonomous navigation in sim |
| 9 | Learning-based robotics | Imitation learning, RL, sim-to-real | RL policy for a simple task |
| 10 | Capstone | Real hardware (e.g. TurtleBot / RC car + Jetson / Raspberry Pi) | Robot that maps and navigates a real room |

## Repo layout

```
00-foundations/
01-kinematics/
02-ros2/
03-perception/
04-state-estimation/
05-slam/
06-planning/
07-control/
08-navigation/
09-learning/
10-capstone/
notes/
```

Each folder holds code, notes, and a short write-up of what I learned.

## Progress

- [ ] 00 Foundations
- [ ] 01 Kinematics & dynamics
- [ ] 02 ROS 2
- [ ] 03 Perception
- [ ] 04 State estimation
- [ ] 05 Localization & mapping
- [ ] 06 Planning
- [ ] 07 Control
- [ ] 08 Navigation stack
- [ ] 09 Learning-based robotics
- [ ] 10 Capstone
