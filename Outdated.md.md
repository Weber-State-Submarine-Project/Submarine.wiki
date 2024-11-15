### R&R Trumpeter Conversion Kit 


# Servo Controller (Outdated)

The servo controller was initially intended to manage fins for the submarine. However, after a design pivot, this component is no longer utilized in the current system. Despite its discontinuation, working with servos provided valuable experience in controlling devices using PWM signals, which directly informed our implementation of ESC motor control. This page preserves the archived documentation for reference and potential future applications.

---

### Archived Documentation

The servo controller was implemented as an action node that subscribed to the topic `servo_position` to control servo movements. It accepted a float value between `-1.0` and `1.0`, translating this input into a corresponding servo position relative to its duty cycle.

#### Testing Instructions

To test the servo setup:
1. Connect the servo to **GPIO pin 12**.
2. Build and run both the `servo` and `servo_client` nodes.  

**Note**: The system requires the installation of `RPI.GPIO`.

---

#### Known Limitations
- The servo node was hardcoded for **GPIO pin 12**, designated for PWM output.
- Expansion for dual servo control was planned but not implemented.

---

#### Additional Notes

For more details on the servo node and GPIO control in ROS 2, refer to this [Stack Exchange resource](https://robotics.stackexchange.com/questions/105554/how-to-use-raspberry-pi-gpio-ports-in-ros-2).

---

This wiki page retains the important information about the servo controller while clearly marking it as outdated. It serves as a record of the original implementation and the lessons learned for future reference.


# Garmin Speed Sensor with Arduino (Outdated)

The Garmin speed sensor was originally intended to measure velocity to enhance robot localization. The sensor outputs analog data, which posed a challenge since the Raspberry Pi only has digital ports. To address this, an Arduino Nano was utilized as an analog-to-digital converter (ADC) to facilitate communication with the Raspberry Pi. A custom ROS package was developed to publish velocity data to the `Odom` topic, integrating it into the localization pipeline.

---

## Why It Didn't Work

Despite the functional integration of the speed sensor and Arduino, the project encountered a critical limitation:
- The Garmin speed sensor relies on a water wheel to measure velocity.
- The boat’s operating speed was insufficient to spin the water wheel, resulting in no usable data being generated.
- As a result, the sensor failed to provide the required velocity measurements, leading to its discontinuation.

---

## Lessons Learned

This experience highlighted the importance of matching sensor capabilities to the vehicle’s operating conditions. While the Garmin speed sensor was technically functional, its design and physical requirements made it unsuitable for the boat's slow speeds.

---

## Image

![Garmin Speed Sensor](https://github.com/user-attachments/assets/e5518d96-dd86-4326-9141-0ec9c3deaa33)

The image above shows the Garmin speed sensor that was integrated into the system but ultimately not utilized.

---

This page preserves the attempt to integrate the Garmin speed sensor while documenting the reasons for its failure, ensuring the knowledge can inform future projects.



### Speed Sensor via Acceleration (Software)
Our orientation Sensor BNO085x also provided acceleration. Because of this we thought we could use it for robot localization. However when we tried to implement it, there was a lot of noise when we were not moving at all. This lead the boat to think it traveled far when it stayed in place. We tried to calibrate the sensor so that it would give more precise data, however we couldn't get it to calibrate following their instructions. Because of this we decided to discard the idea of using the Acceleration for robot localization. However I do believe if we incorporate a Low Pass Filter or even a Noise Filter there is a chance we could get this to work with further time.

### Positioning via Front Sonar (Software)