# Vision Processing Detailed Design

Author: Kyle Schultz

## Function of the Subsystem

The function of this subsystem is to handle image acquisition and analysis, then send results to the master controller. It has three primary tasks.

1. It shall decode the various AprilTags (41H12 tag family) on the course, including the starting AprilTag which reports the assigned pit box, and the various AprilTags within the pit boxes.

1. During the start of the race, it shall detect the lowering of the green start flag, which signals the start of the race.

1. It shall locate the position of the blue tire during the pit stop so the motorized scoop can collect it.

### Stakes

Game Manual 2 ties points to these tasks, which sets how reliable each one must be.

1. Pit assignment: 48 points depend on reading the tag correctly: 15 for ending in the assigned box, 13 more for the red-tire drop (25 instead of 12), and 20 more for the blue-tire pickup (40 instead of 20).

1. Start flag: a start on the green flag is worth 10 points. A premature start forfeits them and adds a 2-point penalty and a Yellow Card.

1. Blue tire location: the pickup is worth 40.

## Specifications and Constraints

#### Read Distance

The vision subsystem shall reliably identify 68 mm × 68 mm AprilTags at distances of approximately 2–22 inches.

Justification: This estimate is derived from the course dimensions.

#### Interface to the master controller

The master controller uses 3.3 V logic, so results shall leave the vision platform over a wired serial link at 3.3 V logic, through the peripheral connector used on the PCB.

Justification: The selected master controller board has no camera interface, so vision runs on a separate module.

#### Latency and update rate

The flag-raised report shall reach the master controller within 0.5 s of the physical change. Tag and tire reports shall have an end-to-end latency (exposure to last byte received) of 100 ms.

Justification: Suppose the robot targets 160 s for three laps, (finishing under 165 s earns the 30-point time bonus, leaving 5 s of margin). A 0.5 s start delay uses about 3% of it. At a 0.1 m/s tire approach, 100 ms of latency causes about 10 mm of position error.

#### Power and startup

The vision platform shall run only from the robot’s regulated 5 V rail, within an allocation of 1 A (5 W) excluding any light source. It shall ride through supply dips from motor and servo transients without resetting, shall produce its first valid output within 15 s of power-on, and shall tolerate abrupt power loss without corrupting its stored program or settings. The master controller shall latch the validated pit ID, so a vision reset does not lose it.

Justification: The 5 V rail is shared with the microcontroller. The whole robot must be ready within 60 s of power-on, and the emergency stop and battery disconnect remove power without warning.

Light sources

Any onboard illumination shall be continuous with no strobing (PWM dimming, if used, at 1 kHz or higher), diffuse, not aimed at referees, spectators, or other robots’ sensors, and shall use no visible-light laser.

Justification: Game Manual 1 bans strobes and visible lasers and prohibits lights bright enough to disturb scoring.

#### On-board processing

All image processing shall run on the robot, and the vision platform shall have no wireless link outside the robot.

Justification: Game Manual 1 requires all processing to be on the robot and bans any communication with outside computers or devices.

#### Privacy

Image frames shall be processed in memory only. Only result messages shall leave the vision platform. Image capture used for development shall be disabled in the competition firmware, and test footage shall include only consenting team members.

Justification: Referees and attendees near the Field are within the camera’s view and cannot opt out. IEEE Code of Ethics I.1 includes protecting the privacy of others [6].

#### Licenses and attribution

Third-party detectors, libraries, and example code shall be used within their licenses and credited in the documentation and in the public repository.

Justification: IEEE Code of Ethics I.5 requires proper credit to contributors, and publishing the code after the competition is a team commitment [6].

#### Team skills

The subsystem shall use an established, documented AprilTag detector and standard color-region detection, not custom-trained models or a custom decoder.

Justification: No team member has computer vision experience, so the work must rest on supported tooling with working examples.

## Overview of Proposed Solution

Describe the solution and how it will fulfill the specifications and constraints of this subsystem.

The proposed solution is to use an OpenMV N6 camera, which is a compact and low-power machine-vision camera board programmed with MicroPython.

<img width="415" height="415" alt="image" src="https://github.com/user-attachments/assets/f14bc49a-b3a6-42d0-b066-f45af754de8f" />

OpenMV N6 camera

#### Read Distance

The OpenMV N6 standard lens has about a 70-degree field of view [2]. The 68 mm x 68 mm AprilTag must fit within the camera’s field of view to successfully decode the tag number.

<img width="975" height="689" alt="image" src="https://github.com/user-attachments/assets/7fc96d00-6026-4a95-998f-64a9972384fa" />


<img width="472" height="95" alt="image" src="https://github.com/user-attachments/assets/c0d27c41-da54-4d33-a2cf-c10084e0fe59" />

<img width="246" height="25" alt="image" src="https://github.com/user-attachments/assets/1f91a3fb-8194-448f-9b84-e8a99d08882f" />

<img width="176" height="48" alt="image" src="https://github.com/user-attachments/assets/75ee94d9-6384-4067-8caf-0cf5a61dd0c4" />


Using the above formulas, the minimum distance the camera module can be from an AprilTag is 1.91-inches, which falls just under the 2-inch constraint. The camera module is 1280 x 800 pixels. At the 22 inch (559 mm) upper limit, the visible width is 783 mm, so the 1280-pixel-wide sensor resolves ~111 pixels across the tag, plenty for the 41H12 AprilTag family.

#### Interface to the master controller

The OpenMV N6 features 18 3.3 V logic level I/O pins, including multiple communication buses such as I2C, CAN, SPI, and UART. UART has been selected as the primary communication interface between the camera module and master controller.

#### Latency and update rate

The OpenMV N6's global-shutter sensor supports up to 1280 x 800 at 120 FPS (an 8.3 ms frame period). Its 800 MHz Cortex-M55 runs AprilTag, blue tire, and flag detection onboard, so exposure-to-result latency is a few frame periods plus processing time, which fits within 100 ms. The 0.5 s flag-report limit is therefore easily met.

#### Power and startup

The OpenMV N6 features a VIN power pin, which can receive a raw voltage input between 3.6 V – 5.7 V [1], meaning the 5 V power rail can properly power the camera module. The camera consumes roughly 0.75 Watts in full-power mode [3]. The camera runs a short bootloader at power-up and only takes a few seconds before being ready to run its scripts. [5].

Light sources

The external light source / headlight shall be powered via the 5V power rail. It will be controlled via an OpenMV N6 GPIO pin. This pin will be PWM-capable so the brightness of the headlamp can be adjusted if necessary. A MOSFET switch drive capable of PWM adjustment will be used to control the headlamp. The headlight draws a max of 3W, which fits within the team’s power budget.

<img width="361" height="370" alt="image" src="https://github.com/user-attachments/assets/466ef145-83dc-44b8-b5e9-44f9133bf245" />

MOSFET Switch Drive Module WITH 0-20KHz PWM Adjustment
DC 5V-36V 400W, 15A

<img width="493" height="287" alt="image" src="https://github.com/user-attachments/assets/d1b11e2a-a309-431f-be7d-b7d39077e24a" />

RC Car LED Lights, 5-12V 3W

An added benefit of this switch drive is that it could drive a 12V light source if it were powered directly off the battery, if the team later decided that was a more viable option to the 5V source. The headlight turning on could potentially cause a dip in the 5V supply voltage, so this may be a viable option if testing reveals this to be the case. The selected headlights support 5V-12V.

#### On-board processing

The OpenMV N6 camera module can process images on the module itself. The module does feature Wi-Fi & Bluetooth connectivity. To meet the constraints set out for on-board processing, these will be disabled. The robot must act autonomously and may not send or receive communication with any resource not contained within the robot’s starting configuration.

#### Privacy

The OpenMV N6 camera module features an SD card slot where image frames / video could be saved onto. To meet the constraints set for privacy, this will not be utilized during the competition.

#### Team skills

The OpenMV N6 runs on MicroPython scripts and plenty of example code built into OpenMV’s IDE. The API is publicly available with plenty of documentation. This meets the constraints set out for team skills because it is a much smaller learning curve than manually building up our own vision processing interface.

## Interface with Other Subsystems

The vision processing subsystem will only interface with the master control subsystem and the power subsystem. The OpenMV N6 camera is powered via the 5V rail from the power subsystem, and the camera sends/receives commands from the master control subsystem via UART. The OpenMV N6 camera also has an active-low wake-up pin that will be controlled by the master controller. This is so the camera can be enabled/disabled via the master controller. Any external light source will be powered from the 5V power rail and controlled via the OpenMV N6’s GPIO pins.

<img width="725" height="545" alt="image" src="https://github.com/user-attachments/assets/c4b92462-843f-467c-84d8-3fb88104bfa2" />

High-level block diagram showing interface with other subsystems

### UART Data Frames

UART frames will be packaged as a fixed binary frame with checksum, which is standard for this type of project [4]. The exact layout of these frames will be determined during testing and implementation; however, they will follow a standard layout like the below figure.

<img width="912" height="353" alt="image" src="https://github.com/user-attachments/assets/b87768cc-cbcf-4dec-9244-7d6cb6863f2f" />

example standard UART package frame

## Buildable Schematic

OpenMV N6 pinout [1]

<img width="975" height="527" alt="image" src="https://github.com/user-attachments/assets/fda7004d-155e-436e-8c62-7ea55f277451" />

VIN <- 5V Power Rail

GND <- GND Rail

P11 <- Master Controller GPIO

P4 -> Master Controller RX

P5 <- Master Controller TX

P6 -> External Light Control

<img width="975" height="689" alt="image" src="https://github.com/user-attachments/assets/a1aeff3e-9b90-40dd-8e51-33da8d082c50" />

Full schematic for vision processing subsystem

## Flowchart

<img width="901" height="640" alt="image" src="https://github.com/user-attachments/assets/2be29c5f-a293-49cc-9f33-36f6bf0b02c1" />

General flow for UART interface between master controller and OpenMV N6

Camera module will remain inactive until it receives UART command to do start task. The primary functions to be performed by camera module are to search for lowering of start flag, search for AprilTag, and search for blue tire. Each of these functions will have a START and STOP command to be sent by the master controller.

For example, when the master controller is ready to begin AprilTag detection, the master controller will send UART command to start searching for AprilTag. The camera module will then periodically send whether an AprilTag is detected, and what tag number is associated with whichever AprilTag is detected. Once the master controller receives AprilTag tag number (or no tag number has been detected for too long), the master controller will then issue a command to stop searching for AprilTag. Each function will follow a similar structure.

TEMPORARY NOTE TO GRADER: A more in-depth flow chart for each function running in the OpenMV N6 will be created later. Admittedly, I ran out of time to create a fleshed-out flow chart for each function. My priority for this subsection was to get the camera operational, which was accomplished. Both AprilTag detection & color blob detection are working. I also believe it will be easier to create these flow charts while creating test scripts with the camera, which I plan to do during the first couple weeks of January.

## BOM

| Item | Cost | Link |
|---|---:|---|
| OpenMV N6 | $225.00 | [Amazon](https://www.amazon.com/OpenMV-N6-Intelligent-Processing-Industrial/dp/B0H8SSNBYK/ref=sr_1_1?crid=37VJ5NBOMRUPS&dib=eyJ2IjoiMSJ9.S4olLvL34LqezZ--065dXOJ6u9lBvbOkGmtJLqrDxwaxqUJvGo7xoagW4_o96LCD9GSHkHS088gsVXSpLVhEycvSSvHO-b4_T3etq5qJi97PEhDl-pQ7dygyOg89vfd66YcPzbNUF0ZdLaboV18D3n4MFuaJgA5vOlGCEfrHz9g.CwXdUFbh2gRJOYvU0lh8zPczfZ3eZA2LSE4qCacWdSQ&dib_tag=se&keywords=openmv+n6&qid=1796435542&sprefix=openmv+n%2Caps%2C239&sr=8-1) |
| MOSFET Trigger Switch | $5.79 | [Amazon](https://www.amazon.com/High-Power-Adjustment-Electronic-Controller-Brightness/dp/B0FMJH3DML/ref=sr_1_3?dib=eyJ2IjoiMSJ9.RfgNbZTyRsEEcIp_mWNV7Z26bv4wPPyTMAluG_UR0YsJCG2ukHw1ZMrK1eAFLE9fJYYlEfYbMkMW5pEH1hMC6EzbIzpq606LgWPm9WzleAGrPZBlN7oDpaad8J6R3LjQtwOzgNwg-6wn1DxdNl1k_SpUCUQElVD6h6MMaDQvpl9d0Z-ZBQA1vYNqwhVdLu5FH5wcXVc0aXdgiO68dPQ3UJaBqcCh2ylCe_QB_mwip8Q.F5ygZcju3x6tuBsicWUJTWAJpk7Z6tm1fwg7-NCs3EE&dib_tag=se&keywords=logic+level+mosfet&qid=1796427646&sr=8-3) |
| RC Car Headlights | $16.99 | [Amazon](https://www.amazon.com/AMK-10-LED-Lights-Accessories/dp/B0GX6PZQB2/ref=sr_1_22?crid=4JUOSQGKH1D1&dib=eyJ2IjoiMSJ9.pQWZXtEHE3e-CYYqvGy2E3t3fkhLgBX-83zyJjYNUs4cqOT1x_QXHNOulc2MBUorX8u9A-KRI1TvOjALYy1EdYaBdatjjCh9LyxEc_-07SF3z81ABTTnIqtrSgO7QoHh8zEA23PL9ESpaae572fTJ1jgI_exHQIqtQp9RFuDBi4CbDeKjTCs8bJToRYX2Rr1EshNfES7RAppF3ZbBu-iGiYIHLNiYBgAc3SQQ6L6iO3enbRRw2DrDox10EuRY708-qwTkImns0uHusfrXrC8lADJVdvNX9-C1xA8xJzM20g.LNd-wQK91-lD0-p2sMiGyjLDks-6R-69amA73TM41xY&dib_tag=se&keywords=5%2Bvolt%2Bheadlight&qid=1796435602&sprefix=5%2Bvolt%2Bheadligh%2Caps%2C209&sr=8-22&th=1) |
| **TOTAL COST** | **$247.78** | |

## Analysis

The OpenMV N6 is robust in every area where it could fail. The vision-dependent tasks put roughly 20–25% of the total achievable points at stake, so a robust solution is necessary.  The tag read at the 22 in limit leaves about 111 pixels across a 68 mm tag. The 41H12 pattern is a 9 x 9 grid, so each cell spans about 12 pixels, well above the few pixels per cell that detectors typically need [7]. This also means the 2–22 in range does not depend on running the sensor at full resolution. Lowering the resolution to speed up processing is a viable option. If the 5V rail proves tight, the PWM-controlled headlight can be dimmed or moved to the battery, as the design already allows. The global shutter is the main reason to choose the N6 over cheaper rolling-shutter cameras, which skew and smear images of moving objects. Onboard processing means no image data crosses the UART, only a few bytes per result, so the link is never a bottleneck, and the 3.3 V logic matches the master controller directly. The wake-up pin, the START/STOP command structure, and the master controller's latched pit ID mean a camera fault cannot cost the pit assignment once it has been read. At 120 FPS, requiring the green flag to be lowered for several consecutive frames before reporting it adds only tens of milliseconds. Given the time constraint for the competition, this is important. The tag and tire tasks carry no penalty for a missed read, so the master controller can safely retry or time out. Other options were considered to meet the constraints. A single-board Linux computer with a USB camera has more raw processing power, but it typically takes tens of seconds to boot, draws several watts, and risks SD card corruption on abrupt power loss. A low-cost rolling-shutter module such as the ESP32-CAM has limited processing headroom and no supported AprilTag detection. A color-tracking camera such as the Pixy2 has no AprilTag support. The N6 is the only option considered that meets startup, power, latency, and team-skills requirements at once.

## References

[1] “OpenMV N6,” Openmv.io, 2026. https://docs.openmv.io/dev/openmvcam/quickref/openmv-n6.html (accessed Dec. 04, 2026).

[2] OpenMV, LLC, “OpenMV Telephoto Lens.” Apr. 04, 2026. Accessed: Dec. 04, 2026. [Online]. Available: https://raw.githubusercontent.com/openmv/openmv-datasheets/datasheets-build/lenses/OpenMV-Telephoto-Lens-Datasheet.pdf

[3] “OpenMV N6,” OpenMV, 2026. https://openmv.io/products/openmv-n6 (accessed Dec. 04, 2026).

[4] R. Pelayo, “Designing a Production-Grade UART Packet Protocol on STM32,” PCBCool, Sept. 22, 2026. https://pcbcool.com/technical-guides/designing-a-production-grade-uart-packet-protocol-on-stm32/ (accessed Dec. 04, 2026).

[5] “Starting Speed of Openmv,” OpenMV Forums, June 25, 2018. https://forums.openmv.io/t/starting-speed-of-openmv/800 (accessed Dec. 04, 2026).

[6] IEEE, “IEEE Code of Ethics | IEEE,” Ieee.org, 2020. https://www.ieee.org/about/corporate/governance/p7-8 (accessed Dec. 04, 2026).

[7] J. Wang and E. Olson, “AprilTag 2: Efficient and Robust Fiducial Detection,” 2016. Accessed: Dec. 04, 2026. [Online]. Available: https://april.eecs.umich.edu/pdfs/wang2016iros.pdf
