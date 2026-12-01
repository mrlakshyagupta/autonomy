# Learning plan

A sequenced plan for the 12 stages in the [main README](../README.md), with the few sources to use at each step. Every component folder also has a longer **Learn** list in its README.

## How to use this plan

- **Pace.** Week counts assume about 10 hours a week. Halve them at 20 hours a week. Total is about 9 to 12 months.
- **One spine, not a library.** Each stage names one or two *core* sources. Finish those before opening anything from the "go deeper" lists.
- **Build every week.** Each stage ends in a milestone that lives in the repo. Reading without code doesn't count.
- **Write it down.** One note per topic in [docs/notes/](notes/): what it is, the key equation or diagram, a worked example, and what confused you.
- **Overlap hardware.** Order parts for the rover during stage 2 so they arrive by stage 3. Stages 3 and 4 can run in parallel with sim work.

## The spine

A handful of sources carry most of the path. Get to know them early.

| Source | Type | Used in stages |
|---|---|---|
| [Modern Robotics, Lynch & Park](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) | Free book + videos | 1, 8 |
| [ROS 2 Jazzy tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) | Docs | 2, 9 |
| [Articulated Robotics](https://articulatedrobotics.xyz/) | Video series | 2, 3, 9, 11 |
| Probabilistic Robotics, Thrun, Burgard & Fox | Book (paid) | 5, 6 |
| [Kalman and Bayesian Filters in Python, Labbe](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) | Free Jupyter book | 5 |
| [Cyrill Stachniss lectures](https://www.youtube.com/@CyrillStachniss) | Videos | 5, 6 |
| [PythonRobotics](https://atsushisakai.github.io/PythonRobotics/) | Code | 1, 6, 7, 8 |
| [Nav2 docs](https://docs.nav2.org/) | Docs | 6, 9, 11 |
| [linorobot2](https://github.com/linorobot/linorobot2) | Reference robot | 3, 9, 11 |

Only one paid book is on the critical path (Probabilistic Robotics). Corke's *Robotics, Vision and Control* and White's *Making Embedded Systems* are optional buys.

## Stages

### 0. Foundations (6 to 8 weeks)

- **Core:** [3Blue1Brown linear algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab), then [Mathematics for Machine Learning](https://mml-book.github.io/) ch. 2 to 6. [Missing Semester](https://missing.csail.mit.edu/) for Linux and Git. [LearnCpp.com](https://www.learncpp.com/) ch. 0 to 12 for C++.
- **Skip if** you can already invert a 3x3 matrix by hand, explain Bayes' rule with an example, and write a C++ class with a header.
- **Milestone:** `docs/notes/` has notes with worked exercises on vectors and matrices, eigenvalues, Gaussians, Bayes' rule, and a small C++ + Python program.
- **Sources:** [docs/notes](notes/README.md#learn)

### 1. Kinematics and dynamics (3 to 4 weeks)

- **Core:** Modern Robotics ch. 2 to 3 (rigid-body motion) and ch. 13.1 to 13.3 (wheeled robots). Visualizing quaternions. [Micro Lie theory](https://arxiv.org/abs/1812.01537) sections I to III.
- **Milestone:** a Python 2D simulator of a differential-drive robot: unicycle model, wheel speeds to body twist, pose integration, plotted trajectory. Put it in `simulation/` and `software/control/`.
- **Sources:** [software/control](../software/control/README.md#learn)

### 2. ROS 2 (4 to 5 weeks)

- **Core:** [ROS 2 Jazzy tutorials](https://docs.ros.org/en/jazzy/Tutorials.html) (beginner CLI, beginner client libraries, intermediate TF2 + URDF + launch). Articulated Robotics videos up to "robot in Gazebo".
- **Read:** [REP 105](https://www.ros.org/reps/rep-0105.html) on frames.
- **Milestone:** your robot's URDF in Gazebo, driven with a teleop keyboard, TF tree correct in RViz.
- **Also now:** pick the rover's parts list (see stage 11) and order it.
- **Sources:** [software/middleware](../software/middleware/README.md#learn), [simulation](../simulation/README.md#learn), [tools](../tools/README.md#learn)

### 3. Hardware basics (4 to 6 weeks, can overlap stage 4)

- **Core:** [SparkFun beginner tutorials](https://learn.sparkfun.com/tutorials) (Ohm's law, PWM, I2C/SPI/serial). [Battery University](https://batteryuniversity.com/) LiPo safety. [Understanding PID Control](https://www.mathworks.com/videos/series/understanding-pid-control.html). [Improving the beginner's PID](http://brettbeauregard.com/blog/2011/04/improving-the-beginners-pid-introduction/).
- **Milestone:** a motor + encoder test rig: MCU reads encoder counts with interrupts, runs a wheel-speed PID, and streams speed over serial. Plot step responses with PlotJuggler.
- **Then:** get the MCU on ROS 2 with [micro-ROS](https://micro.ros.org/) or a serial bridge.
- **Sources:** [hardware](../hardware/README.md#learn), [firmware](../firmware/README.md#learn) and their subfolders

### 4. Perception (4 to 5 weeks)

- **Core:** [First Principles of Computer Vision](https://fpcv.cs.columbia.edu/) (image formation, camera calibration, features). [OpenCV Python tutorials](https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html). [Open3D](https://www.open3d.org/docs/release/) basics.
- **Milestone:** obstacle detector: from a simulated (then real) 2D LiDAR scan and depth image, publish the nearest obstacles as a ROS 2 topic. Calibrate a real camera.
- **Optional:** [CS231n](https://cs231n.stanford.edu/) + [YOLO](https://docs.ultralytics.com/) for learned detection.
- **Sources:** [software/perception](../software/perception/README.md#learn), [software/drivers](../software/drivers/README.md#learn), [hardware/sensors](../hardware/sensors/README.md#learn)

### 5. State estimation (5 to 6 weeks)

- **Core:** [Understanding Kalman Filters](https://www.mathworks.com/videos/series/understanding-kalman-filters.html) to start. Then Probabilistic Robotics ch. 2 to 5 side by side with [Labbe's Kalman book](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) ch. 1 to 12.
- **Milestone:** write your own EKF in Python that fuses wheel odometry + IMU yaw rate for the simulated robot. Then run [robot_localization](https://github.com/cra-ros-pkg/robot_localization) on the same data and compare.
- **Sources:** [software/state-estimation](../software/state-estimation/README.md#learn)

### 6. Localization and mapping (5 to 6 weeks)

- **Core:** Stachniss [Robot Mapping course](http://ais.informatik.uni-freiburg.de/teaching/ws13/mapping/) (occupancy grids, EKF-SLAM, particle filters / FastSLAM, graph-SLAM). Probabilistic Robotics ch. 6, 8, 9.
- **Milestone:** write an occupancy grid mapper with known poses, then a particle-filter localizer on that map. Then map a Gazebo world with [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox) and localize in it with AMCL.
- **Go deeper later:** [SLAM Handbook](https://github.com/SLAM-Handbook-contributors/slam-handbook-public-release), [GTSAM](https://gtsam.org/), visual SLAM.
- **Sources:** [software/localization-mapping](../software/localization-mapping/README.md#learn)

### 7. Planning (3 to 4 weeks)

- **Core:** [Red Blob Games A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html). LaValle ch. 2 and 5. PythonRobotics A*, RRT, RRT*, DWA.
- **Milestone:** a global planner (A* on the occupancy grid from stage 6, with inflation) and a local planner (DWA) that avoids obstacles in sim.
- **Sources:** [software/planning](../software/planning/README.md#learn)

### 8. Control (3 to 4 weeks)

- **Core:** Brian Douglas control lectures. [Åström & Murray](https://fbswiki.org/) ch. 1 to 6 and 10 (PID). PythonRobotics path tracking. [Control Bootcamp](https://www.youtube.com/playlist?list=PLMrJAkhIeNNR20Mz-VpzgfQs5zrYi085m) for LQR.
- **Milestone:** pure pursuit and Stanley trackers following the stage 7 path, compared by cross-track error. Stretch: a simple MPC with [CasADi](https://web.casadi.org/).
- **Sources:** [software/control](../software/control/README.md#learn)

### 9. Navigation stack (3 to 4 weeks)

- **Core:** [Nav2 docs](https://docs.nav2.org/) Getting Started, then the [First-Time Robot Setup guide](https://docs.nav2.org/setup_guides/index.html) for your own URDF. [BehaviorTree.CPP](https://www.behaviortree.dev/) basics.
- **Milestone:** your simulated robot navigates autonomously to goals in a mapped world with Nav2, using your stage 6 map. Swap in your own planner or controller as a Nav2 plugin as a stretch.
- **Sources:** [software/navigation](../software/navigation/README.md#learn)

### 10. Learning-based robotics (5 to 6 weeks)

- **Core:** [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course) units 1 to 8. [Spinning Up](https://spinningup.openai.com/) intro + PPO.
- **Milestone:** train a PPO policy with [Stable-Baselines3](https://stable-baselines3.readthedocs.io/) for a simple task (e.g. diff-drive go-to-goal in a [Gymnasium](https://gymnasium.farama.org/) env you write), then test it with domain randomization.
- **Go deeper:** [CS285](https://rail.eecs.berkeley.edu/deeprlcourse/), [LeRobot](https://github.com/huggingface/lerobot) for imitation learning.
- **Sources:** [software/learning](../software/learning/README.md#learn)

### 11. Capstone: diff-drive rover (8 to 12 weeks)

- **Core:** Articulated Robotics mobile robot series and [linorobot2](https://github.com/linorobot/linorobot2) as reference designs.
- **Typical parts:** two 12 V gearmotors with encoders, a dual motor driver, an MCU (ESP32, Pico or Teensy), a Raspberry Pi 5 or Jetson Orin Nano, an RPLIDAR-class 2D LiDAR, an IMU, a 3S LiPo or Li-ion pack with a buck regulator, a 3D-printed or plywood chassis.
- **Milestone:** the real robot maps a room with slam_toolbox and navigates to goals with Nav2.
- **Sources:** [projects/diff-drive-rover](../projects/diff-drive-rover/README.md#learn), [projects](../projects/README.md#learn)

## Umbrella courses (optional, if you prefer structured courses)

| Course | Covers stages | Notes |
|---|---|---|
| [Modern Robotics specialization, Northwestern (Coursera)](https://www.coursera.org/specializations/modernrobotics) | 1, 8 | Free to audit. Manipulator-heavy. |
| [Self-Driving Cars specialization, U of Toronto (Coursera)](https://www.coursera.org/specializations/self-driving-cars) | 4 to 8 | Free to audit. Excellent on estimation and planning. |
| [RoboRacer (F1TENTH) course](https://roboracer.ai/) | 4 to 9 | Free lectures and labs on a small car. |
| [Underactuated Robotics, MIT](https://underactuated.mit.edu/) | 1, 8, 10 | For later, when you want rigorous dynamics and optimal control. |
