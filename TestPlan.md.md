# Test Plan for Autonomous Boat

This document outlines the testing procedures for the autonomous boat, ensuring each component and the integrated system performs as expected.

---

## Sonar Sensor Testing
### Objectives:
1. Verify sonar sensors transmit accurate data.
2. Ensure 2D SLAM maps and 3D Octomap depth maps are generated correctly.

### Procedures:
1. **Hardware Setup**:
   - Connect sonar sensors to the Raspberry Pi.
2. **Launch Sensor Node**:
   - Start the sonar sensor node using the ROS 2 launch file.
3. **Data Verification**:
   - Use `ros2 topic echo` to check for realistic and consistent sonar data.
4. **Mapping Nodes**:
   - Launch 2D SLAM and Octomap mapping nodes.
5. **Visualization**:
   - Use Foxglove or a similar tool to verify maps are being generated.

---

## Boat Build Testing
### Objectives:
1. Confirm the boat’s stability in water.
2. Ensure the electronics container is waterproof.

### Procedures:
1. Place the boat in the pool to test balance.
2. Submerge the electronics container for 10 minutes to check for leaks.

---

## Orientation Sensor Testing
### Objectives:
1. Verify the orientation sensor outputs accurate data.

### Procedures:
1. Connect the BNO085 orientation sensor to the Raspberry Pi.
2. Launch the orientation sensor node.
3. Use `ros2 topic echo` to confirm data accuracy during manual movements.

---

## Motor Testing
### Objectives:
1. Test motor functionality for forward, backward, and turning motions.

### Procedures:
1. Pair the PS5 controller to the Raspberry Pi via Bluetooth.
2. Launch the `joy_controller_to_esc` package.
3. Test forward, backward, and turning motions using the controller.

---

## Battery Testing
### Objectives:
1. Ensure Battery 1 powers the Raspberry Pi and sensors.
2. Verify Battery 2 powers the motors.

### Procedures:
1. Simulate full load operations and monitor voltage levels for both batteries.

---

## Robot Localization Testing
### Objectives:
1. Validate robot position tracking using front sonar and orientation data.

### Procedures:
1. Launch the robot localization node.
2. Place the robot in the pool and move it manually.
3. Use `ros2 topic echo` to monitor the `/odom` topic for accurate x, y coordinates.
4. Check if the robot's position updates accurately when it moves or turns.

---

## Finalized Octomap Creation Testing
### Objectives:
1. Confirm the generated Octomap accurately represents the pool environment.

### Procedures:
1. Run the complete navigation program.
2. Save the generated Octomap file.
3. Visualize the Octomap in Foxglove and verify its accuracy.
4. Check for missed areas or artifacts and recalibrate if necessary.

---

## Behavior Tree Testing
### Objectives:
1. Ensure the behavior tree executes all tasks correctly, including navigation, mapping, and obstacle avoidance.

### Procedures:
1. Launch the behavior tree using the `bt_main` program.
2. Monitor the robot's behavior and logs to confirm:
   - Turns when encountering a wall.
   - Executes mapping actions (e.g., `AdjustAngle`, `Forward`, `Turn90Degrees`).
3. Simulate edge cases (e.g., sudden obstacle detection) and observe tree responses.

---

## Manual Control Testing
### Objectives:
1. Test the manual override system using the PS5 controller.

### Procedures:
1. Pair the PS5 controller with the Raspberry Pi.
2. Launch the manual control package.
3. Use the controller to:
   - Move forward and backward.
   - Turn left and right.
4. Confirm the boat responds accurately and promptly to all inputs.

---

## Pool Testing
### Objectives:
1. Test the integrated system’s functionality in a pool environment.

### Procedures:
1. Assemble and connect all components.
2. Place the boat in the pool and power it on.
3. Launch the main behavior tree.
4. Start mapping via Foxglove.
5. Monitor robot behavior, path, and mapping progress.
6. Secure the boat after mapping completion.
7. Analyze the generated map for completeness and accuracy.

---

## Lessons Learned & Adjustments
1. **Calibration**:
   - Recalibrate sensors and actuators as necessary for consistent performance.
2. **Test Conditions**:
   - Perform tests in various environmental conditions to account for external factors.
3. **Behavior Tree Refinement**:
   - Adjust tree logic based on observed edge cases during tests.
