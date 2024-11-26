# Technical Design

The technical design document serves to fully document the engineering design and should be written in such a way that an engineer with similar skills can understand, replicate, or modify your design.

## Format
The format of this document varies, but a good technical design will include, at a minimum, the following sections:

## 1. Introduction

Maintaining pools is a challenging task, and neglect can lead to costly repairs. For example, the Roy Complex faced a two-year shutdown due to significant issues, including broken boilers, rusted and damaged pool floors, and other structural problems. These challenges resulted in a $2 million repair and renovation effort.

The initial goal of this project was to design a water vehicle capable of mapping the pool and identifying surface damages. However, due to the complexity of the task, the focus shifted to autonomous navigation and mapping, which forms the core of this project. While there are pool cleaning robots available on the market, none provide the capability to alert users to potential structural damages. This highlights the need for a product like this, aimed at enhancing pool maintenance through automation and early detection.

## 2. Scope
This document outlines the design and implementation of a solution addressing a critical aspect of pool maintenance: [autonomous pool mapping](https://github.com/Weber-State-Submarine-Project/Submarine/wiki/Project-Introduction). It focuses on the system's capabilities and design for creating pool maps but does not address the detection of surface damages or pool cleaning functionalities. This focuses purely on the creation of the boat, components used for navigation, and the navigation behaviors.


## 3. Design Overview

In this section, we’ll delve into the project’s requirements, dependencies, theory of operation, and explore
potential design alternatives.

### 3.1 Requirements
This section enumerates the design requirements (i.e., what the device must do). Requirements usually fall into sub-categories such as:
- Functional requirements
- Performance requirements
- Interface requirements  

All the requirements should be testable (see Section 5).

There are two main focuses, a vehicle able to autonomously create 3D maps of a rectangular swimming pool, and a user app to view the progress it's making. Here are tables of our deliverables:

#### 3.1.1 Autonomous Mapping Deliverables

| **Deliverable**             | **Description**                                                                 |
|------------------------------|---------------------------------------------------------------------------------|
| **3D Mapping**              | Generates a map of the pool floor and walls.                          |
| **Surface-Level Mapping**   | Operates at the water surface to complete the mapping process.                 |
| **Initial Positioning**     | Requires the boat to start with a wall .5-2 meters to the left and open space in front (2+meters). For proper mapping the boat must start facing in the direction that the depth changes |
| **Wireless Communication**  | Transmits data and messages via Wi-Fi to the user app (Foxglove).                        |
| **Rectangular Pools Only**  | Optimized for rectangular-shaped pools.                                        |
| **Excludes Objects**        | Does not include floating objects, ladders, or stairs in the map.              |

#### 3.1.2 User Application (Foxglove) Deliverables

| **Deliverable**             | **Description**                                                                 |
|------------------------------|---------------------------------------------------------------------------------|
| **Near Real-Time Mapping**       | Renders the map dynamically during data collection                                                |
| **Start/Stop Controls**     | Includes a button to start/stop the navigation.                                |
| **Start Notification** | Notifies the user upon initiation of automatic mapping triggered by the user pressing the start button.                                      |
| **Completion Notification** | Alerts the user when mapping is complete.                                      |
| **Interruption Alerts**     | Sends notifications for manual stops during the mapping process.               |


### 3.2 Constraints
This section enumerates the design constraints (i.e., what limitations are imposed on the design). Constraints include:
- Cost
- Physical limitations
- Scheduling constraints
- Safety considerations  

Often, constraints are verified through analysis rather than direct testing.

### 3.3 Applicable Standards
This section lists the engineering standards applicable to the design (if any). For example, standards for:
- USB
- I2C
- SPI
- CAN
- RS-232
- Ethernet  

### 3.4 Dependencies
This section specifies the external devices or supplies required for the device to function, such as:
- Power supplies
- Clocks
- Microprocessor buses  

### 3.5 Theory of Operation
This section provides a high-level overview of the design, including block diagrams and possibly flow charts. Each block's functionality and integration should be explained.

### 3.6 Design Alternatives
(Optional) Include if alternative designs were considered and rejected. Present each alternative and the reasons for its rejection.

## 4. Design Details
This section provides sufficient detail for another engineer to understand and duplicate your design.  
- Avoid including full schematics and code listings here (those belong in the Appendices).
- Include excerpts as figures if they clarify key points.  

As a general rule, this section should constitute more than half of the technical design document (excluding Appendices).

## 5. Testing
This section enumerates the tests performed to verify that the design meets the requirements. For each test:
- Describe the test procedure
- State the expected results
- Present the actual results
- Link the test to specific requirement(s)

## 6. Conclusion
This section summarizes test results and observations about the design's performance and functionality. Include insights for potential future improvements.

## 7. References and Bibliography
This section lists references to other works you used to write this document.

## 8. Appendices
This section includes items for reference only, such as:
- Full schematics
- Data sheets
- Code listings
