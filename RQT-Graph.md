# Introduction

The autonomous boat project is designed to navigate and map a swimming pool environment autonomously, leveraging ROS2 for communication and control. The system integrates multiple hardware components, including sonar sensors, ESC motors, and an orientation sensor, with software modules for navigation, mapping, and behavior control.

This document provides an overview of the system's architecture, with a focus on how the various nodes and topics interact to achieve the project's goals.

---

# RQT Graph

The following RQT graph provides a visual representation of the ROS2 nodes and topics used in the system. Each node performs a specific function, such as processing sensor data, controlling motors, or managing the behavior tree. The topics illustrate the flow of information between nodes.

![RQT Graph](https://github.com/user-attachments/assets/0b020cb4-9c1e-4437-bfdb-c31cc0c4fd4d)

### Key Nodes:
- **Sonar Node**: Publishes distance measurements for mapping and obstacle avoidance.
- **Motor Controller Node**: Subscribes to navigation commands and controls ESC motors.
- **Localization Node**: Combines sensor data to estimate the robot's position.
- **Behavior Tree Node**: Manages decision-making and task execution.

### Key Topics:
- `/sonar_data`: Publishes processed sonar readings for mapping.
- `/cmd_vel`: Communicates velocity commands to the motor controller.
- `/odom`: Provides localization data for navigation and behavior control.

The RQT graph visually emphasizes the modularity and interconnected nature of the ROS2 system, demonstrating the logical flow of data and control signals throughout the project.
