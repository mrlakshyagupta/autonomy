# sensors

Cameras, LiDAR, IMU, GPS, encoders, ultrasonic: datasheets, calibration notes and test rigs.

## Learn

**Legend:** ⭐ start here · 📖 book · 🎓 course · 🎥 video · 📄 paper · 🛠 docs/tool · 💲 paid (everything else is free)
| | Resource | Why |
|---|---|---|
| ⭐📖 | Probabilistic Robotics, ch. 6 (sensor models) 💲 | How to model a range sensor's noise. |
| ⭐🛠 | [SparkFun: I2C](https://learn.sparkfun.com/tutorials/i2c), [SPI](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi), [serial](https://learn.sparkfun.com/tutorials/serial-communication) | How every sensor talks to your MCU. |
| 🛠 | [Slamtec RPLIDAR](https://www.slamtec.com/en/support) | Cheap 2D LiDAR used on most hobby rovers. |
| 🛠 | [Luxonis OAK docs](https://docs.luxonis.com/) | Depth cameras with on-board AI. |
| 🛠 | [Encoder library notes, PJRC](https://www.pjrc.com/teensy/td_libs_Encoder.html) | How quadrature encoders work and how to read them for odometry. |
| 📄 | [IMU noise model (Kalibr wiki)](https://github.com/ethz-asl/kalibr/wiki/IMU-Noise-Model) | What the IMU noise numbers in a datasheet mean. |
| 🛠 | [Allan variance ROS tool](https://github.com/ori-drs/allan_variance_ros) | Measure your own IMU's noise. |

The full sequence is in [docs/learning-plan.md](../../docs/learning-plan.md).
