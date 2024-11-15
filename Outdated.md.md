### R&R Trumpeter Conversion Kit 


# Servo Controller (Outdated)

The servo controller was initially intended to manage fins for the submarine. However, after a design pivot, this component is no longer utilized in the current system. Despite its discontinuation, working with servos provided valuable experience in controlling devices using PWM signals, which directly informed our implementation of ESC motor control. This page preserves the archived documentation for reference and potential future applications.

---

## Archived Documentation

The servo controller was implemented as an action node that subscribed to the topic `servo_position` to control servo movements. It accepted a float value between `-1.0` and `1.0`, translating this input into a corresponding servo position relative to its duty cycle.

### Testing Instructions

To test the servo setup:
1. Connect the servo to **GPIO pin 12**.
2. Build and run both the `servo` and `servo_client` nodes.  

**Note**: The system requires the installation of `RPI.GPIO`.

---

### Known Limitations
- The servo node was hardcoded for **GPIO pin 12**, designated for PWM output.
- Expansion for dual servo control was planned but not implemented.

---

### Additional Notes

For more details on the servo node and GPIO control in ROS 2, refer to this [Stack Exchange resource](https://robotics.stackexchange.com/questions/105554/how-to-use-raspberry-pi-gpio-ports-in-ros-2).

---

This wiki page retains the important information about the servo controller while clearly marking it as outdated. It serves as a record of the original implementation and the lessons learned for future reference.


### Garmin Speed Sensor/Arduino (Hardware)
We needed a way to measure velocity to ensure robot localization. The device spat out a analog data, which was an issue since we only had digital ports on the pi. Because of this we used a simple Arduino nano to act as a ADC for easy communication. We coded up a package that would send the velocity over the Odom topic where we could use it for localization. However we later discovered that due to the speed sensor being a water wheel, we were not nearly going fast enough to get the wheel to even spin. Therefor this lead to a failure of usage since we could not get any data from it without speeding up our boat.

![garmin_speed_sensor](https://github.com/user-attachments/assets/e5518d96-dd86-4326-9141-0ec9c3deaa33)


### Speed Sensor via Acceleration (Software)
Our orientation Sensor BNO085x also provided acceleration. Because of this we thought we could use it for robot localization. However when we tried to implement it, there was a lot of noise when we were not moving at all. This lead the boat to think it traveled far when it stayed in place. We tried to calibrate the sensor so that it would give more precise data, however we couldn't get it to calibrate following their instructions. Because of this we decided to discard the idea of using the Acceleration for robot localization. However I do believe if we incorporate a Low Pass Filter or even a Noise Filter there is a chance we could get this to work with further time.

### Positioning via Front Sonar (Software)