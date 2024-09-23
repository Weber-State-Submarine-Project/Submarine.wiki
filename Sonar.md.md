[Converting UltraSonic](https://dronebotworkshop.com/waterproof-ultrasonic/)

[Maxbotix Underwater](https://maxbotix.com/blogs/blog/underwater-ranging?_pos=1&_sid=6f013d88d&_ss=r)

[Current Sonar](https://wiki.dfrobot.com/Underwater_Ultrasonic_Obstacle_Avoidance_Sensor_3m_SKU_SEN0598)

Note that in the dfrobot documentation the Arduino wiring diagram/code is correct but the board overview RX and TX are switched the wiring should actually be as follows:
| **Wire Color** | **Pin** | **Description**                       |
|----------------|---------|---------------------------------------|
| Red line       | VCC     | power supply input positive pole      |
| Black line     | GND     | power ground wire                     |
| White line     | RX      | UART receiving data line              |
| Yellow line    | TX      | UART transmitting data line           |


[UART Communication and Distance Calculaion](https://github.com/Weber-State-Submarine-Project/Submarine/blob/master/src/ros_pkg/sonars/sonars/sonar_node.py)

## Sonar Mount
![sonar_mount](https://github.com/user-attachments/assets/7454f793-f45c-46f6-ae12-3c394656287e)
