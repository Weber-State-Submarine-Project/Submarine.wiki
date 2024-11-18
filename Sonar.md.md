
# Introduction
This section discusses the hardware implementation of the sonar sensors.

---

## IP68 Sonars

We decided to use the DFRobotics IP68 Waterproof Sonars as our down and left sonars. This is mostly due to budget. We simply did not have enough budget to purchase only Ping2 Sonars. These sonars measure up to 6m underwater and communicates over UART. There are some weird issues with this sonar though. It seems that the signal it receives must be strong enough for it to decide if its a valid distance reading. This seems to cause it to only read values of surfaces it is parralel with. Due to this it had issues going down to deeper depths of the pool. However due to how sonar signals bounces, along the way up to shallow water, it would actual receive distances due to how strong the signal is.

![IP68](https://github.com/user-attachments/assets/9f8b6ff6-1f55-468e-93a9-266cfddbb99f)

---

### DFRobotics IP68 Sonar Specifications

| **Parameter**               | **Value**                                |
|-----------------------------|------------------------------------------|
| **Measurement Range**       | 5–600 cm                                |
| **Measurement Accuracy**    | ±(0.5 + S * 0.5%) cm @ ＜2 m <br> ±(1 + S * 1%) cm @ ＞2 m |
| **Electrical**              |                                          |
| Operating Voltage           | 5–24 V                                  |
| Standby Current             | ≤1 mA                                   |
| Operating Current           | ≤10 mA                                  |
| **Communication**           |                                          |
| Output Mode                 | UART controlled                         |
| **Performance**             |                                          |
| Power-on Startup Time       | ≤500 ms                                 |
| Output Response Time        | 14 ms                                   |
| Angle                       | 8–16°                                   |
| **Environmental**           |                                          |
| Operating Temperature       | -15~50°C                                |
| Storage Temperature         | -25~80°C                                |
| Storage Humidity            | 65%–90% RH (non-condensing)             |


---

### IP68 Wiring Situation

Note that in the DFRobotics documentation the Arduino wiring diagram/code is correct but the board overview RX and TX are switched the wiring should actually be as follows:
| **Wire Color** | **Pin** | **Description**                       |
|----------------|---------|---------------------------------------|
| Red line       | VCC     | power supply input positive pole      |
| Black line     | GND     | power ground wire                     |
| White line     | RX      | UART receiving data line              |
| Yellow line    | TX      | UART transmitting data line           |



[UART Communication and Distance Calculaion](https://github.com/Weber-State-Submarine-Project/Submarine/blob/master/src/ros_pkg/sonars/sonars/sonar_node.py)

---

## Blue Robotics Ping2 Sonar

We would prefer to use only Ping2 sonars but couldn't due to our budget. We however was able to purchase a single Ping2 Sonar. We are using this sonar as our front sonar. This is from a company called Blue Robotics that specializes in underwater explorations for underwater robotics. This sonar was discovered to be able to read data facing downwards the whole time when going shallow to deep end. We however could not use this as our depth sensor because we needed to use it facing forward for Robot Localization.

![ping2](https://github.com/user-attachments/assets/146b6434-4b37-4bc9-a4ce-abbea240a643)

---

### Ping2 Sonar Specification

| **Parameter**                 | **Value**                                |
|-------------------------------|------------------------------------------|
| **Electrical**                |                                          |
| Supply Voltage                | 4.5–5.5 V                               |
| Logic Level Voltage           | 3.3 V (5 V tolerant)                    |
| Current Draw                  | 100 mA (typical) <br> 900 mA (peak)     |
| **Communication**             |                                          |
| Signal Protocol               | TTL Serial (UART)                       |
| Available Firmware Baud Rates | 115200 bps (default) <br> 9600 bps      |
| Message Protocol              | Ping Protocol                           |
| Message Subsets               | common, ping1d                          |
| Software Development Libraries| Arduino <br> ArduPilot (limited) <br> C++ <br> Python <br> Rust |
| **Cable**                     |                                          |
| Cable Used                    | BR-100452                               |
| Cable Length                  | 875 mm / 34.5 in                        |
| Maximum Cable Length          | 8 m / 26 ft                             |
| Conductor Gauge               | 24 AWG                                  |
| Wires                         | Black (Ground) <br> Red (Vin) <br> White (TX out) <br> Green (RX in) |
| Installed Penetrators         |                                          |
| Device Side                   | M06-4.5mm-LC                            |
| Cable End                     | M10-4.5mm-LC                            |
| **Acoustics**                 |                                          |
| Frequency                     | 115 kHz                                 |
| Source Level                  | 198 dB re 1 uPa @ 1 m                   |
| Beamwidth (-3 dB from peak)   | 25 degrees                              |
| Typical Minimum Range         | 0.3 m / 1 ft                            |
| Typical Usable Range¹         | 100 m / 328 ft                          |
| Range Resolution              | 0.5% of range                           |
| Range Resolution at 100 m     | 50 cm / 19.7 in                         |
| Range Resolution at 2 m       | 1 cm / 0.4 in                           |
| **Physical**                  |                                          |
| Depth Rating                  | 300 m / 984 ft                          |
| Temperature Range             | 0–30°C / 32–86°F                        |
| Weight in Air (w/ cable)      | 187 g / 0.41 lb                         |
| Weight in Water (w/ cable)    | 100 g / 0.22 lb                         |
| Mounting Bracket Screw Size   | M5x16 mm                                |
| **Internals**                 |                                          |
| Air Chamber O-Ring            | AS568-030, Buna-N, 70A                  |


¹ **Notes**:  
- "Waterfall range" refers to the maximum detection range for object reflections in water, not directly measured values.

---

## Sonar Mount
![sonar_mount](https://github.com/user-attachments/assets/7454f793-f45c-46f6-ae12-3c394656287e)
Description: HAFB LaunchPad designed a sonar mount to attached our sonars to the boat

---