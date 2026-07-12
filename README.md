# Gesture Controlled Car using Arduino and Bluetooth

## Overview

This project presents a **Gesture Controlled Robotic Car** that can be operated through hand movements using an **accelerometer-based transmitter** and **Bluetooth communication**. The system provides an intuitive and wireless method of controlling a robotic vehicle without the need for traditional remote controllers.

The project demonstrates the practical application of embedded systems, wireless communication, and sensor-based control using Arduino.

---

## Objectives

- Design a gesture-based wireless vehicle control system.
- Detect hand movements using an accelerometer.
- Transmit movement commands over Bluetooth.
- Control the robotic car using Arduino and a motor driver.

---

## Features

- Wireless Bluetooth communication
- Gesture-based navigation
- Forward movement
- Reverse movement
- Left turn
- Right turn
- Stop command
- Low-cost embedded system implementation

---

## Hardware Components

- Arduino Uno (2)
- Bluetooth Module (HC-05 / HC-06)
- Accelerometer (ADXL335 / MPU6050)
- L298N Motor Driver
- DC Gear Motors
- Robot Chassis
- Wheels
- Battery Pack
- Jumper Wires

---

## Software Used

- Arduino IDE
- Embedded C
- Serial Communication

---

## Project Structure

```
Gesture_Controlled_Car/
│
├── transmitter/
│   └── transmitter.ino
│
├── receiver/
│   └── receiver.ino
│
├── images/
│   ├── prototype.jpg
│   ├── transmitter.jpg
│   ├── receiver.jpg
│   ├── circuit_diagram.png
│   ├── hardware_setup.jpg
│   └── working_demo.jpg
│
├── report/
│   └── Gesture_Controlled_Car_Report.pdf
│
└── README.md
```

---

## Working Principle

1. The accelerometer measures the tilt of the user's hand.
2. Arduino converts the sensor readings into movement commands.
3. Commands are transmitted wirelessly using the Bluetooth module.
4. The receiver Arduino receives the commands.
5. The L298N motor driver controls the DC motors.
6. The robotic car performs the desired movement.

---

## Gesture Mapping

| Hand Gesture | Car Movement |
|--------------|--------------|
| Tilt Forward | Move Forward |
| Tilt Backward | Reverse |
| Tilt Left | Turn Left |
| Tilt Right | Turn Right |
| Neutral Position | Stop |

---

## Circuit Diagram

Add the circuit diagram here.

```markdown
![Circuit Diagram](images/circuit_diagram.png)
```

---

## Hardware Setup

```markdown
![Hardware Setup](images/hardware_setup.jpg)
```

---

## Working Prototype

```markdown
![Prototype](images/prototype.jpg)
```

---

## Project Demonstration

If available, include a video or GIF showing the car responding to gestures.

---

## Applications

- Robotics
- Gesture-based control systems
- Educational embedded systems projects
- Human–Machine Interface (HMI)
- Wireless automation

---

## Future Improvements

- Mobile application integration
- Obstacle avoidance using ultrasonic sensors
- Camera-based monitoring
- Voice control
- IoT-based remote monitoring
- Machine Learning based gesture recognition

---

## Learning Outcomes

- Arduino programming
- Bluetooth communication
- Accelerometer interfacing
- Motor driver control
- Embedded systems development
- Sensor integration
- Wireless control systems

---

## Author

**Shivam Jaiswal**

B.Tech Mechanical Engineering

National Institute of Technology Warangal

---

## License

This project is shared for educational and learning purposes.
