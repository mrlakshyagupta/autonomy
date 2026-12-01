# Autonomy

Everything needed to build autonomous robots end to end, physical and digital, plus the projects that tie it together.

## Layout

| Folder | Side | What's inside |
|---|---|---|
| [hardware/](hardware/) | Physical | Mechanical, electronics, sensors, actuators, power, compute |
| [firmware/](firmware/) | Physical ↔ digital | Microcontroller code: motor control, sensor I/O, comms |
| [software/](software/) | Digital | The autonomy stack: middleware, drivers, perception, state estimation, SLAM, planning, control, navigation, learning |
| [simulation/](simulation/) | Digital | Robot models and worlds for testing before hardware |
| [projects/](projects/) | Both | End-to-end robots built from the components above |
| [tools/](tools/) | Digital | Calibration, logging, visualization, setup scripts |
| [docs/](docs/) | | Learning path, notes, design decisions |

Components are reusable building blocks. Each project in `projects/` picks the components it needs and documents how they fit together.

## Learning path

The full study plan, with the core sources for each stage, is in [docs/learning-plan.md](docs/learning-plan.md). Each component folder's README has a **Learn** list of curated books, courses, papers, docs and videos.

| # | Stage | Where the work lives | Milestone |
|---|-------|----------------------|-----------|
| 0 | Foundations: linear algebra, probability, Python + C++, Linux | `docs/notes/` | Worked exercises |
| 1 | Kinematics & dynamics | `software/control/`, `simulation/` | 2D robot simulator |
| 2 | ROS 2 | `software/middleware/` | Teleoperated robot in sim |
| 3 | Hardware basics: motors, sensors, power, MCUs | `hardware/`, `firmware/` | Motor + encoder test rig |
| 4 | Perception | `software/perception/`, `software/drivers/` | Obstacle detector |
| 5 | State estimation | `software/state-estimation/` | EKF fusing odometry + IMU |
| 6 | Localization & mapping | `software/localization-mapping/` | Map a simulated world |
| 7 | Planning | `software/planning/` | Global + local planner |
| 8 | Control | `software/control/` | Path-tracking controller |
| 9 | Navigation stack | `software/navigation/` | Autonomous navigation in sim |
| 10 | Learning-based robotics | `software/learning/` | RL policy for a simple task |
| 11 | Capstone | `projects/diff-drive-rover/` | Real robot that maps and navigates a room |

## Progress

- [ ] 0 Foundations
- [ ] 1 Kinematics & dynamics
- [ ] 2 ROS 2
- [ ] 3 Hardware basics
- [ ] 4 Perception
- [ ] 5 State estimation
- [ ] 6 Localization & mapping
- [ ] 7 Planning
- [ ] 8 Control
- [ ] 9 Navigation stack
- [ ] 10 Learning-based robotics
- [ ] 11 Capstone
