# firmware

Code that runs on microcontrollers close to the hardware.

| Folder | What goes here |
|---|---|
| [motor-control/](motor-control/) | Low-level motor control loops, PWM, encoder reading. |
| [sensor-io/](sensor-io/) | Sensor drivers and sampling on the MCU. |
| [comms/](comms/) | Serial / CAN / micro-ROS bridges between MCU and the main computer. |

## Learn

**Legend:** ⭐ start here · 📖 book · 🎓 course · 🎥 video · 📄 paper · 🛠 docs/tool · 💲 paid (everything else is free)
Stage 3 (hardware basics). Subfolder lists cover motor control, sensor I/O and comms.

| | Resource | Why |
|---|---|---|
| ⭐📖 | Making Embedded Systems, Elecia White (2nd ed.) 💲 | Best introduction to firmware design: interrupts, timers, state machines. |
| ⭐🛠 | [Arduino docs](https://docs.arduino.cc/) or [PlatformIO](https://docs.platformio.org/) | Fastest way to get code on a board. PlatformIO for real projects. |
| 🛠 | [ESP-IDF docs](https://docs.espressif.com/projects/esp-idf/en/stable/) and [Raspberry Pi Pico SDK](https://www.raspberrypi.com/documentation/microcontrollers/c_sdk.html) | Going below Arduino. |
| 🛠 | [Interrupt blog, Memfault](https://interrupt.memfault.com/) | High-quality articles on real-world firmware. |
| 🛠 | [FreeRTOS docs](https://www.freertos.org/Documentation/00-Overview) | When you need several tasks on one MCU. |

The full sequence is in [docs/learning-plan.md](../docs/learning-plan.md).
