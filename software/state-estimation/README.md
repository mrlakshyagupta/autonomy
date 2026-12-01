# state-estimation

Kalman / EKF / UKF, particle filters, sensor fusion.

## Learn

**Legend:** ⭐ start here · 📖 book · 🎓 course · 🎥 video · 📄 paper · 🛠 docs/tool · 💲 paid (everything else is free)
Stage 5 (state estimation).

| | Resource | Why |
|---|---|---|
| ⭐📖 | Probabilistic Robotics, Thrun, Burgard & Fox 💲 | The core text for this stage and the next. Ch. 2 to 4 (Bayes, Kalman, particle filters), 5 to 6 (motion and sensor models), 7 to 8 (localization). |
| ⭐📖 | [Kalman and Bayesian Filters in Python, Roger Labbe](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) | Free Jupyter book. Builds intuition from g-h filters to EKF/UKF/particle filters with code. Do it alongside Thrun. |
| ⭐🎥 | [Understanding Kalman Filters, MATLAB (Brian Douglas)](https://www.mathworks.com/videos/series/understanding-kalman-filters.html) | Short visual intro. Watch first. |
| 🎥 | [Cyrill Stachniss lectures](https://www.youtube.com/@CyrillStachniss) | Bayes filter, KF/EKF/UKF, particle filter lectures, and many 5-minute explainers. |
| 🎓 | [State Estimation and Localization for Self-Driving Cars, U of Toronto](https://www.coursera.org/learn/state-estimation-localization-self-driving-cars) | Least squares, EKF/ES-EKF, sensor fusion of IMU + GNSS + LiDAR, with assignments. Free to audit. |
| 📖 | [State Estimation for Robotics, Tim Barfoot (2nd ed.)](https://www.cambridge.org/core/books/state-estimation-for-robotics/00E53274A2F1E6CC1A55CA5C3D1C9718) | Rigorous treatment, including Lie groups. Go deeper. |
| 📄 | [Quaternion kinematics for the error-state Kalman filter, Solà](https://arxiv.org/abs/1711.02508) | The reference for IMU-based EKFs. |
| 🛠 | [robot_localization](https://github.com/cra-ros-pkg/robot_localization) | The standard ROS 2 EKF/UKF for fusing odometry + IMU (+ GPS). Your milestone package. |

The full sequence is in [docs/learning-plan.md](../../docs/learning-plan.md).
