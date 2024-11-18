# Software Implementation for Orientation Package

This section documents the software implementation of the Orientation package, which is responsible for converting custom orientation data into standard ROS 2 IMU messages.

---

## Overview of the Code

The Orientation package is implemented as a ROS 2 node (`orientation_to_imu`) written in Python. The node subscribes to the `orientation_topic` and publishes converted data to the `/imu` topic in the standard `sensor_msgs/Imu` format. This conversion allows integration with other ROS 2 packages that utilize IMU data for navigation and localization.

Key functionalities include:
- **Subscription to Orientation Topic**: Listens for custom `Orientation` messages containing raw data from the orientation sensor.
- **Conversion to IMU Messages**: Converts the orientation, angular velocity, and linear acceleration data into the standard `Imu` message format.
- **Publication of IMU Data**: Publishes the converted `Imu` messages to the `/imu` topic for use by other components of the system.

---

## Code Walkthrough

### ROS 2 Node Initialization

The `OrientationToImu` class initializes the ROS 2 node and sets up:
1. A **Subscriber** for the `orientation_topic` to receive orientation data in the custom `Orientation` message format.
2. A **Publisher** for the `/imu` topic to output converted `Imu` messages.

### Listener Callback

The `listener_callback` method is triggered whenever a message is received on the `orientation_topic`. It performs the following tasks:
1. **Time Calculation**: Calculates the time difference (`dt`) between the current and last received messages.
2. **IMU Message Creation**: Constructs a `sensor_msgs/Imu` message with the received data:
   - **Linear Acceleration**: Populated from `lin_acc_x`, `lin_acc_y`, and `lin_acc_z`.
   - **Angular Velocity**: Populated from `gyro_x`, `gyro_y`, and `gyro_z`.
   - **Orientation (Quaternion)**: Populated from `quat_x`, `quat_y`, `quat_z`, and `quat_w`.
3. **Publishing**: Publishes the populated `Imu` message to the `/imu` topic.

### Shutdown Process

The node cleans up resources and shuts down gracefully after `rclpy.spin()` is complete.

---

## Challenges

1. **Message Conversion**:  
   Converting raw orientation data into a standard ROS 2 `Imu` message required careful mapping of data fields to ensure compatibility with downstream ROS 2 packages.

2. **Timestamp Synchronization**:  
   Proper time-stamping of messages was necessary to maintain synchronization between orientation updates and other system components.

3. **Accuracy of Data**:  
   Ensuring the integrity of data during the conversion process was critical to preserve the reliability of navigation and localization.

---

## Code Listing

Below is the complete code implementation for the Orientation package:

```python
import rclpy
from rclpy.node import Node
from orientation_msg.msg import Orientation
from sensor_msgs.msg import Imu
import numpy as np

class OrientationToImu(Node):
    def __init__(self):
        super().__init__('orientation_to_imu')
        self.subscription = self.create_subscription(
            Orientation,
            'orientation_topic',
            self.listener_callback,
            10)
        self.publisher_ = self.create_publisher(Imu, '/imu', 10)
        self.last_time = self.get_clock().now()

    def listener_callback(self, msg):
        current_time = self.get_clock().now()
        dt = (current_time - self.last_time).nanoseconds / 1e9
        self.last_time = current_time

        imu_msg = Imu()
        imu_msg.header.stamp = current_time.to_msg()
        imu_msg.header.frame_id = 'imu'

        # Populate IMU message with orientation data
        imu_msg.linear_acceleration.x = msg.lin_acc_x
        imu_msg.linear_acceleration.y = msg.lin_acc_y
        imu_msg.linear_acceleration.z = msg.lin_acc_z
        imu_msg.angular_velocity.x = msg.gyro_x
        imu_msg.angular_velocity.y = msg.gyro_y
        imu_msg.angular_velocity.z = msg.gyro_z
        imu_msg.orientation.x = msg.quat_x
        imu_msg.orientation.y = msg.quat_y
        imu_msg.orientation.z = msg.quat_z
        imu_msg.orientation.w = msg.quat_w

        self.publisher_.publish(imu_msg)

def main(args=None):
    rclpy.init(args=args)
    node = OrientationToImu()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
