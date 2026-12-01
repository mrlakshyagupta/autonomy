# control

PID, pure pursuit, Stanley, LQR, MPC.

## Learn

**Legend:** ⭐ start here · 📖 book · 🎓 course · 🎥 video · 📄 paper · 🛠 docs/tool · 💲 paid (everything else is free)
Covers stage 1 (kinematics and dynamics) and stage 8 (control).

### Stage 1: kinematics and dynamics

| | Resource | Why |
|---|---|---|
| ⭐📖🎓 | [Modern Robotics, Lynch & Park (book + videos)](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) | Free book and lecture videos. Ch. 2 to 4 (configuration space, rigid-body motion, forward kinematics) and ch. 13 (wheeled mobile robots). |
| ⭐📖 | [Robotics, Vision and Control, Peter Corke (3rd ed., Python)](https://petercorke.com/rvc3p/home/) 💲 | Very readable, with code for every concept. Part I and the mobile robot chapters. |
| 🛠 | [Robotics Toolbox for Python](https://github.com/petercorke/robotics-toolbox-python) and [Spatial Maths](https://github.com/bdaiinstitute/spatialmath-python) | Play with poses, transforms and robot models in Python. |
| 🎥 | [QUT Robot Academy](https://robotacademy.net.au/) | Short free lessons by Peter Corke on transforms and mobile robots. |
| 🎥 | [Visualizing quaternions, 3Blue1Brown + Ben Eater](https://eater.net/quaternions) | Interactive intuition for quaternions. |
| 📄 | [A micro Lie theory for state estimation in robotics, Solà et al.](https://arxiv.org/abs/1812.01537) | Short, practical intro to SO(3)/SE(3). Read before stage 5. |
| 📖 | [Underactuated Robotics, Russ Tedrake](https://underactuated.mit.edu/) | Dynamics and control done properly, with runnable notebooks. Go deeper later. |

### Stage 8: control

| | Resource | Why |
|---|---|---|
| ⭐🎥 | [Control Systems Lectures, Brian Douglas](https://www.youtube.com/@BrianBDouglas) and [MATLAB Tech Talks](https://www.mathworks.com/videos/series/understanding-pid-control.html) | Clearest intuition for feedback, PID, root locus, Bode. |
| ⭐📖 | [Feedback Systems, Åström & Murray](https://fbswiki.org/) | Free classic textbook on feedback control. |
| 🎥 | [Control Bootcamp, Steve Brunton](https://www.youtube.com/playlist?list=PLMrJAkhIeNNR20Mz-VpzgfQs5zrYi085m) | State space, controllability, LQR, Kalman in a compact series. |
| ⭐🛠 | [PythonRobotics: path tracking](https://atsushisakai.github.io/PythonRobotics/modules/path_tracking/path_tracking.html) | Reference implementations of pure pursuit, Stanley, LQR and MPC trackers. |
| 📄 | [Implementation of the Pure Pursuit Path Tracking Algorithm, Coulter 1992](https://publications.ri.cmu.edu/implementation-of-the-pure-pursuit-path-tracking-algorithm) | The original pure pursuit write-up. |
| 📄 | [Automatic Steering Methods for Autonomous Automobile Path Tracking, Snider 2009](https://publications.ri.cmu.edu/automatic-steering-methods-for-autonomous-automobile-path-tracking) | Compares pure pursuit, Stanley and others. |
| 📖 | [Model Predictive Control: Theory, Computation, and Design, Rawlings et al.](https://sites.engineering.ucsb.edu/~jbraw/mpc/) | Free MPC textbook. |
| 🛠 | [CasADi](https://web.casadi.org/) and [acados](https://docs.acados.org/) | Tools for writing your own MPC. |
| 🛠 | [ros2_control docs](https://control.ros.org/) | How controllers plug into ROS 2 (diff_drive_controller). |

The full sequence is in [docs/learning-plan.md](../../docs/learning-plan.md).
