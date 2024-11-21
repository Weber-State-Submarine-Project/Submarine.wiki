# Introduction

Down below is a list of core components used to create the boat.

## Part List

| **Part**                           | **Description**                                                                                       | **Voltage Requirement** | **Current Requirement** | **Link**                                                                                 |
|------------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------|--------------------------|------------------------------------------------------------------------------------------|
| **PVC Pipes**                      | Structural components used to build the frame of the bot.                                             | N/A                      | N/A                      | [link](https://www.homedepot.com/b/Plumbing-Pipe-Fittings-Pipe-PVC-Pipe/N-5yc1vZ1z18i41) |
| **Brushless Motor**                | Motors for propulsion, enabling movement in the water.                                                | 12V - 14.8V             | 5A - 13A                | [link](https://www.amazon.com/Underwater-bi-Directional-Waterproof-Photography-Exploration/dp/B09BVKKKTJ/ref=sr_1_1)           |
| **Side/Bottom Sonar Sensor**       | Waterproof sonar sensors used for navigation and mapping.                                             | 5V                       | 0.3A                    | [link](https://www.dfrobot.com/product-2759.html)                                        |
| **Front Sonar Sensor**             | Ping2 sonar used for forward-facing distance measurement and mapping.                                 | 5V                       | 0.9A                    | [link](https://bluerobotics.com/store/sensors-sonars-cameras/sonar/ping-v1/)             |
| **Orientation Sensor**             | BNO085 orientation sensor providing angular velocity and linear acceleration data.                    | 3.3V                    | 0.012A                  | [link](https://www.adafruit.com/product/2472)                                           |
| **DC to DC Converter**             | Voltage regulator for powering components requiring different voltages.                               | N/A                      | N/A                      | [link](https://www.dimensionengineering.com/products/anyvolt3)                          |
| **LIPO Battery**                   | Power source for the ESCs and motors.                                                                 | 14.8V                    | 2.4A                    | [link](https://www.amazon.com/Zeee-Graphene-Quadcopter-Helicopter-Airplane/dp/B07Y64VRZ5?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=A646DVGSXYMNH) |
| **USB Buck Converter**             | Converts USB power to a regulated voltage for small components.                                       | 5V                       | 2A                      | [link](https://www.amazon.com/Converter-DROK-Charging-Regulator-Transformer/dp/B0D141CZMZ/ref=sr_1_3)                         |
| **Cables**                         | Wiring required for connecting components.                                                            | N/A                      | N/A                      | N/A                                                                                      |
| **Wire Kit (Crimping)**            | Kit for creating and managing custom wire connections.                                                | N/A                      | N/A                      | N/A                                                                                      |
| **UART to USB Adapter**            | Adapter for interfacing UART signals with USB ports, required for sonar sensors.                      | 5V                       | 0.5A                    | [link](https://www.amazon.com/IZOKEE-CP2102-Converter-Adapter-Downloader/dp/B07D6LLX19) |
| **Resin**                          | Material for creating protective and structural elements.                                             | N/A                      | N/A                      | N/A                                                                                      |
| **Epoxy**                          | Waterproof adhesive for securing components and sealing connections.                                  | N/A                      | N/A                      | [link](https://www.amazon.com/Crystal-Casting-Coating-Projects-Painting/dp/B07S1MLQMJ/ref=asc_df_B07S1MLQMJ/)                 |
| **Corrosion X**                    | Lubricant used to protect electronics from corrosion and waterproof them.                             | N/A                      | N/A                      | [link](https://www.corrosionx.com/)                                                     |
| **Raspberry Pi 5**                 | Primary processing unit for running ROS 2 and other software components.                              | 5.1V                     | 5A                      | [link](https://www.amazon.com/Raspberry-Pi-Computer-8GB-Quicker/dp/B0CPGPJ3JC)          |

## Hardware Wiring Setup

![IMG_3783](https://github.com/user-attachments/assets/ee240951-ce29-4cde-bdd5-83503bd37c66)  
**Description**: This image illustrates the hardware wiring setup inside the box. It shows the connections between the Raspberry Pi, ESC motors, sonars, and other components. The layout ensures proper power distribution and signal flow, enabling seamless communication between sensors and the onboard processor.


