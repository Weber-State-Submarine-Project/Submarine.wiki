# Introduction

This section describes the structure and logic of the behavior tree (BT) implemented for the autonomous navigation of the robot. Behavior trees are modular and hierarchical structures that enable complex decision-making and control flow for robotic systems.

---

## Behavior Tree Structure

The behavior tree for the robot navigation is divided into logical sequences and fallback nodes to handle various actions such as waiting, navigation, and obstacle avoidance. Below is an explanation of the major components:

### 1. Initialization
- **`<WaitForSeconds>`**: Ensures a delay of 10 seconds before initiating the robot's navigation system.
- **`<StartPos>`**: Sets the starting position of the robot, allowing subsequent localization and mapping.

### 2. Wait for User Input
- **`<RetryUntilSuccessful>`**: Loops until the user presses the "start" button on the website.
- **`<CheckStart>`**: A condition node that checks if the user has initiated the mapping process.

### 3. Main Navigation Loop
The main sequence handles the robot's navigation while ensuring the following behaviors:
- **Obstacle Avoidance**:
  - **`<CheckFront>`**: Detects obstacles in front of the robot.
  - **`<Turn90Degrees>`**: Executes a 90-degree turn if an obstacle is detected.
- **Mapping Progress**:
  - **`<MapFinished>`**: Checks if the mapping process is complete.
  - **`<AdjustAngle>`**: Aligns the robot with the walls for accurate mapping.
- **Movement**:
  - **`<Forward>`**: Moves the robot forward in the absence of obstacles.

### 4. Stopping Logic
- **`<StopMotors>`**: Ensures the robot's motors are stopped when necessary.
- **`<Stop>`**: Final stop sequence executed after mapping is complete.

### 5. Logging
- **`<PublishLog>`**: Publishes log messages to record significant events during the navigation process, such as user input and mapping completion.

---

## Behavior Tree Diagram

The behavior tree is designed to provide a clear and modular structure, making it easy to debug and extend. Below is the corresponding diagram:

![behaviorTree.pdf](https://github.com/user-attachments/files/16117536/behaviorTree.pdf)

---

## Advantages of Using a Behavior Tree

1. **Modularity**: Each behavior is encapsulated in its own node, making it reusable and easy to modify.
2. **Fallback Mechanism**: Provides robustness by ensuring alternative actions are taken when primary ones fail.
3. **Clarity**: The hierarchical structure improves readability and debugging.
4. **Scalability**: Additional behaviors can be incorporated without affecting the existing logic.

---

This behavior tree ensures smooth navigation and mapping by combining conditional checks, obstacle avoidance, and user interaction in a structured and efficient manner.
