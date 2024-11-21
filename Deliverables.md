## Deliverables

### Autonomous Mapping

| **Deliverable**             | **Description**                                                                 |
|------------------------------|---------------------------------------------------------------------------------|
| **3D Mapping**              | Generates a map of the pool floor and walls.                          |
| **Surface-Level Mapping**   | Operates at the water surface to complete the mapping process.                 |
| **Initial Positioning**     | Requires the boat to start with a wall .5-2 meters to the left and open space in front (2+meters). For proper mapping the boat must start facing in the direction that the depth changes |
| **Wireless Communication**  | Transmits data and messages via Wi-Fi to the user app (Foxglove).                        |
| **Rectangular Pools Only**  | Optimized for rectangular-shaped pools.                                        |
| **Excludes Objects**        | Does not include floating objects, ladders, or stairs in the map.              |

### User Application (Foxglove)

| **Deliverable**             | **Description**                                                                 |
|------------------------------|---------------------------------------------------------------------------------|
| **Near Real-Time Mapping**       | Renders the map dynamically during data collection                                                |
| **Start/Stop Controls**     | Includes a button to start/stop the navigation.                                |
| **Start Notification** | Notifies the user upon initiation of automatic mapping triggered by the user pressing the start button.                                      |
| **Completion Notification** | Alerts the user when mapping is complete.                                      |
| **Interruption Alerts**     | Sends notifications for manual stops during the mapping process.               |
