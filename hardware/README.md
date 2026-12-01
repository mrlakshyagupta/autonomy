# hardware

Physical components of an autonomous system.

| Folder | What goes here |
|---|---|
| [mechanical/](mechanical/) | Chassis, frames, mounts, wheels and drivetrains. CAD files (STEP/STL), drawings and BOMs. |
| [electronics/](electronics/) | Schematics, PCBs, wiring harnesses and microcontroller boards (KiCad projects, pinouts). |
| [sensors/](sensors/) | Cameras, LiDAR, IMU, GPS, encoders, ultrasonic: datasheets, calibration notes and test rigs. |
| [actuators/](actuators/) | Motors (DC, BLDC, servo, stepper), ESCs and motor drivers, with tuning notes. |
| [power/](power/) | Batteries, BMS, voltage regulation and power budgets. |
| [compute/](compute/) | Onboard computers (Jetson, Raspberry Pi, MCUs): setup, OS images and benchmarks. |

## Learn

**Legend:** ⭐ start here · 📖 book · 🎓 course · 🎥 video · 📄 paper · 🛠 docs/tool · 💲 paid (everything else is free)
Stage 3 (hardware basics). Each subfolder has its own list. General starting points:

| | Resource | Why |
|---|---|---|
| ⭐🛠 | [SparkFun tutorials](https://learn.sparkfun.com/tutorials) | Voltage, current, resistance, Ohm's law, PWM, I2C/SPI/UART, soldering. Start with the beginner set. |
| ⭐🛠 | [Adafruit Learning System](https://learn.adafruit.com/) | Project-based guides for motors, sensors, power. |
| 📖 | Practical Electronics for Inventors, Scherz & Monk 💲 | The friendly reference book for components and circuits. |
| 📖 | The Art of Electronics, Horowitz & Hill 💲 | The deep reference. Look things up, don't read cover to cover. |

The full sequence is in [docs/learning-plan.md](../docs/learning-plan.md).
