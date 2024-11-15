# R&R Trumpeter Conversion Kit (Outdated)

The original project plan aimed to modify a submarine kit to create a 3D map of a pool, detect cracks, and clean the pool. However, after the **Project Management presentation**, faculty feedback determined that the project scope was too ambitious to complete within the given timeline. As a result, the deliverables for cleaning the pool and crack detection were removed.

![submarine](https://github.com/user-attachments/assets/4cc3ca2e-3ecd-40e8-a97a-f69dace253c0)
---

## Evolution of the Project

1. **Initial Scope Adjustment**:
   - After faculty feedback, the project focus shifted solely to mapping the pool, discarding the cleaning and crack detection objectives.
   - This revised scope was carried into **Senior Project 1**.

2. **PDR (Preliminary Design Review)**:
   - During the PDR phase, the project was further simplified due to its remaining complexity.
   - It was determined that mapping could be accomplished without requiring the submarine to operate underwater, leading to the decision to move the project to the surface.

---

## Final Pivot

The project evolved into the **Autonomous Pool Mapper Boat**, a surface-level autonomous vehicle capable of mapping a pool in 3D. This pivot allowed for a more focused and achievable objective while still addressing the core goal of mapping confined water environments.

---

This section highlights the evolution of the project, documenting the challenges and decisions that led to the final, refined objective.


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



# Speed Sensor via Acceleration (Outdated)

The BNO085 orientation sensor, in addition to providing orientation data, also offered acceleration data. This led to the idea of utilizing it for robot localization by calculating velocity and distance traveled. However, despite initial attempts, this approach faced significant challenges.

---

## Why It Didn't Work

Several issues were encountered during implementation:
- **Noise in Data**: The acceleration data showed significant noise even when the boat was stationary, causing the system to incorrectly estimate movement.
- **Calibration Challenges**: Attempts to calibrate the sensor for improved accuracy were unsuccessful, as the calibration process could not be completed following the provided instructions.
- **False Localization**: The noisy data resulted in the boat "believing" it had traveled when it remained stationary, rendering the data unreliable for localization purposes.

---

## Lessons Learned

While the approach was ultimately discarded, the experience provided valuable insights:
- **Noise Filtering**: Implementing techniques such as a low-pass filter or a noise filter could potentially improve the reliability of the acceleration data.
- **Sensor Calibration**: Proper sensor calibration is crucial for ensuring data accuracy and system reliability.

---

## Future Potential

Although the use of acceleration data for localization was not successful in this project, further experimentation with noise reduction techniques and calibration could make this approach viable. Future work could revisit this concept with more time to refine the implementation.

---

This page documents the attempt to utilize acceleration data for robot localization and the reasons for its failure, preserving the knowledge for future consideration.

# Maxbotix Sonar Sensor (Outdated)

The Maxbotix sonar sensors were originally selected for use on the submarine to provide distance measurements. However, during the **Preliminary Design Review (PDR)**, it was discovered that these sensors were designed for air, not water, making them unsuitable for the intended underwater environment.

![126_underwaterSensor_01](https://github.com/user-attachments/assets/7ab9e15e-a5df-4af9-a45f-ffc0e204ba5d)


![maxbotix](https://github.com/user-attachments/assets/074d1df0-d526-4245-9d5c-84c24d22ef13)

---

## Why It Didn't Work

- **Environmental Compatibility**: The Maxbotix sonar sensors are optimized for air and do not natively function underwater.
- **Missed Information**: Although Maxbotix provides an article discussing potential methods for using their sonars underwater ([see here](https://maxbotix.com/blogs/blog/underwater-ranging?_pos=1&_sid=87cc880b4&_ss=r)), this information was not discovered until after the PDR presentation.
- **Uncertain Performance**: Even with the guidance provided in the article, there was no guarantee the sensors would perform reliably underwater.

---

## Lessons Learned

This experience highlighted the importance of thoroughly verifying component specifications and their compatibility with the project’s operating environment early in the design process. It also emphasized the value of exploring all available documentation for hardware before finalizing decisions.

---

This section documents the challenges encountered with the Maxbotix sonar sensors and explains why they were ultimately not viable for the project.



### Positioning via Front Sonar (Software)