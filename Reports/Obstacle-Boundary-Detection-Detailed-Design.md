# Obstacle and Boundary Detection Detailed Design

## Function of the Subsystem

The purpose of the sensing subsystem is to tell the master control where the robot is on the track, whether the lane in front is blocked, and when a lap is complete. The master control’s navigation logic makes steering and lane choices based on the data provided from this subsystem.

The racecourse is a rectangular box about 68 in long and 48 in wide inside 1×4 walls, with a 36 in center divider down the middle and a painted center line, shaped roughly like an octagon, around the divider [17]. The center line splits the course into an outer and an inner lane. The end of the course next to the pit area (the pit end) has no wall: a 16 in divider about 1 in tall sits between two 15 in openings, which are the start and finish lines. The obstacles are plush race cars about 8.55 in long, 8.2 in wide, and 4.5 in tall, with at least one in each lane [17].

The robot drives counterclockwise riding along the outer wall, keeping the wall always to its right. The subsystem is broken into six parts:

1. **Wall ranging.** Three VL6180X time-of-flight (ToF) sensors spread across the right side measure the distance to the outer wall. They keep the robot from hitting the wall and provide heading and lateral position references.
1. **Forward ranging.** A VL53L7CX 8×8 multizone ToF sensor (the front sensor) watches the robot’s path for an obstacle and sets the master control’s obstacle flag.
1. **Odometry.** Three dead wheels with AS5600 encoders measure travel between wall readings. A BNO085 IMU serves as a second heading source.
1. **Turn and lap counting.** Riding the outer wall, a lap is four 90° left turns, one at each corner. The front sensor sees the wall ahead at three of the four corners, the heading from odometry and the IMU confirms each turn, and four turns count as a full lap, checked against the odometry distance.
1. **Line sensing (optional).** A QTR-MD-08RC array on the left edge, riding over the center line along the long sides, is a backup lateral reference in case odometry is not accurate enough.
1. **Position estimation.** A complementary filter blends odometry with the wall, IMU, and line references into one position estimate.

This subsystem adds sensors, connectors, and firmware. The sensors only report measurements; all computing and processing is handled by the master controller (NUCLEO-H753ZI), as required in RS-8. From the sensor data, the firmware estimates the robot's position on the track, wall distance and heading, the obstacle and rear-clear flags, turn and lap events, line offset if the line sensor is used, and sensor health flags.

## Specifications and Constraints

Every specification from the conceptual design has a value, a verification method, and a trace to a system or the master control specification. WF-4, LP-1, PE-3, and PE-4 were added to match the master control detailed design [15], and WF-5 was added for the VL6180X’s offset calibration. Specification LS only applies if the line array is used. Any value marked TBD or changed here needs team approval.

### Specifications

| ID                                         | Requirement                                                                                | Value or tolerance                                                                                                      | Verification method                    | Traces to   |
|--------------------------------------------|--------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------------------|-------------|
| **Wall following**                         |                                                                                            |                                                                                                                         |                                        |             |
| **WF-1**                                   | Hold clearance to the outer wall while riding it                                           | Target 1.75 in (44 mm); never below 1.25 in (32 mm), measured from the chassis                                          | Logged wall distance over 3 laps       | SC-6, MC-15 |
| **WF-2**                                   | Measure distance to the outer wall                                                         | ±3 mm over 32 to 44 mm, the 1.25 to 1.75 in clearance band, after offset calibration (TBD after bench test)             | Bench test against a ruler             | WF-1        |
| **WF-3**                                   | Measure heading relative to the wall                                                       | ≤ 1°                                                                                                                    | Bench test at known angles             | OD-6        |
| **WF-4**                                   | Update each right-side sensor                                                              | 50 Hz (20 ms inter-measurement period)                                                                                  | Timestamp log                          | MC-04       |
| **WF-5**                                   | Match the front and rear right-side sensors’ range offsets                                 | Within 1 mm, with the robot square to a flat wall                                                                       | Calibration run; repeated at the venue | WF-3        |
| **Forward ranging and obstacle detection** |                                                                                            |                                                                                                                         |                                        |             |
| **RG-1**                                   | Detect an obstacle in the outer lane from at least d<sub>req</sub>                         | d<sub>req</sub> = 1.13 m at the 1 m/s design speed (Analysis)                                                           | Bench test with the obstacles          | PT-1, MC-05 |
| **RG-2**                                   | Report the lane in front as blocked (with distance) or clear                               | ≥ 19 of 20 correct at d<sub>req</sub>                                                                                   | Bench test                             | PT-1        |
| **RG-3**                                   | Confirm a passed obstacle has cleared the rear bumper before the robot returns to the wall | Rear sensor goes from reading the obstacle to reporting no target, and odometry confirms the robot has traveled past it | Scripted pass test                     | PT-1        |
| **RG-4**                                   | Mount where sensors see the 4.5 in tall obstacles and the walls                            | Per the mounting requirements and Figure 2                                                                              | Measurement                            | PT-1        |
| **RG-5**                                   | Use only Class 1 lasers                                                                    | Class 1 per IEC 60825-1                                                                                                 | Datasheet review                       | SC-4        |
| **Odometry**                               |                                                                                            |                                                                                                                         |                                        |             |
| **OD-1**                                   | Measure forward travel, sideways travel, and heading                                       | All three at the OD-3 rate                                                                                              | Logged data                            | OD-2        |
| **OD-2**                                   | Lateral position error over one lane change                                                | ±1 cm                                                                                                                   | Strafe test; wall reading on return    | PT-1        |
| **OD-3**                                   | Encoder sample rate                                                                        | 500 Hz (≥ 18.2 Hz required at 1 m/s with 35 mm wheels)                                                                  | Timestamp log                          | OD-1, MC-06 |
| **OD-4**                                   | Reset lateral position and heading from the wall when all three right-side sensors see it  | Every valid wall sample                                                                                                 | Code review and log                    | OD-2        |
| **OD-5**                                   | Keep all dead wheels on the floor while driving and strafing                               | Lateral reading within ±1 cm over a 20 cm strafe                                                                        | Strafe test                            | OD-2        |
| **OD-6**                                   | Heading error between wall references                                                      | ≤ 1°                                                                                                                    | Spin test; comparison with WF-3        | OD-2        |
| **OD-7**                                   | Calibrate dead-wheel geometry                                                              | Diameters matched within 0.5%; spacing W known within 0.5%                                                              | Calibration runs (Analysis)            | OD-6        |
| **Lap counting**                           |                                                                                            |                                                                                                                         |                                        |             |
| **LP-1**                                   | Detect each of the four corner turns and report each completed lap                         | Lap count correct in 10 of 10 runs                                                                                      | Run logs                               | MC-12       |
| **Line sensing (optional)**                |                                                                                            |                                                                                                                         |                                        |             |
| **LS-1**                                   | If used: detect the center line on the straightaways                                       | ≥ 99% of samples with the array over the line, across 10 passes                                                         | Logged data on the practice board      | OS-4        |
| **LS-2**                                   | If used: report the line’s offset                                                          | ±3 mm over ±25 mm of offset (TBD)                                                                                       | Bench jig at known offsets             | OD-4        |
| **LS-3**                                   | If used: calibrate to venue lighting before each match                                     | Inside the 60 s ready window                                                                                            | Timed power-on test                    | OS-5        |
| **Position estimate and health**           |                                                                                            |                                                                                                                         |                                        |             |
| **PE-1**                                   | Publish the position estimate and flags to the master control                              | ≥ 50 Hz, ≤ 20 ms latency                                                                                                | Timestamp log                          | OS-2        |
| **PE-2**                                   | Never report the lane in front clear unless it was observed clear                          | Zero false “clear” reports in testing                                                                                   | Scripted layouts                       | PT-1, PT-5  |
| **PE-3**                                   | Position error when parking in the pit box                                                 | ≤ 2.3 in per axis in the 12 in pit boxes [17], for a 10 in footprint                                                    | Parking trials (Analysis)              | MC-14       |
| **PE-4**                                   | Detect a failed or silent sensor                                                           | Within 100 ms                                                                                                           | Disconnect each sensor in turn         | MC-17       |

### Constraints

| ID       | Constraint                                                                                              | Source                                                                 | Rationale                                                                                                                                                                                            |
|----------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **SC-1** | Sensors stay inside the 11.75 in starting envelope                                                      | RS-1; GM1 R01 [1]                                                      | A protruding sensor fails inspection (OS-7).                                                                                                                                                         |
| **SC-2** | All sensing and processing onboard                                                                      | RS-8; GM1 R18 [1]                                                      | Offboard processing is prohibited.                                                                                                                                                                   |
| **SC-3** | Sensor signals at 3.3 V logic                                                                           | Master controller I/O                                                  | Avoids level shifters on every line.                                                                                                                                                                 |
| **SC-4** | Class 1 lasers only                                                                                     | IEC 60825-1 [10]; GM1 ban on visible lasers [1]                        | Referees and spectators stand at eye level beside the field.                                                                                                                                         |
| **SC-5** | I2C Fast-mode on all four buses: 400 kHz, rise time ≤ 300 ns, bus capacitance ≤ 400 pF                  | MC-10; NXP UM10204 [9]                                                 | The master control sets bus speeds and this section sizes the pull-ups. I2C3 stays at 400 kHz until the VL53L7CX is tested at 1 MHz; the other three buses stay at 400 kHz, the VL6180X’s limit [5]. |
| **SC-6** | No contact with walls or obstacles on the track                                                         | GM2 scoring [2]                                                        | Contact forfeits that lap’s points. WF-1’s 1.25 in minimum clearance enforces this along the walls. The pit allows wall contact, but the design avoids it there too.                                 |
| **SC-7** | Subsystem cost stays within its OS-8 share; procured and salvaged parts are reused                      | OS-8; Table 2 (M3, M4); the master control’s socio-economic constraint | Socio-economic: the department funds the project.                                                                                                                                                    |
| **SC-8** | Pass/fail claims come only from logged test data; borrowed drivers keep their licenses and are credited | IEEE Code of Ethics [14]; the master control’s ethical constraint      | Ethics: performance is reported as measured, and vendor code (ST, CEVA) is used under its license.                                                                                                   |
| **SC-9** | Parts come from Amazon and similar US retailers                                                         | Team purchasing constraint                                             | Socio-economic: limits part choice to breakout boards sold through those retailers.                                                                                                                  |

## Overview of Proposed Solution

The robot rides the outer wall by default, so lateral position and heading come from the wall over most of the track. Riding the wall keeps the robot mostly in the outer lane, but an 8.2 in wide obstacle in the inner lane can still reach into its path (Analysis). That leaves the front sensor one job: reporting whether anything is in the robot’s path, where it sits across the path, and how far away it is. Figure 1 shows how sensor data flows through the firmware to navigation. At each corner, the front sensor’s distance to the wall ahead sets where the robot turns and corrects its forward position. Odometry runs continuously and tracks the robot when the right-side sensors are blind: along the pit end, which has no wall they can see, during a lane change, when the wall is beyond their range, and through the pit stop, where it does most of the work.

<img width="2079" height="1094" alt="fig_block" src="https://github.com/user-attachments/assets/c17cad31-e088-4674-872b-bd78cb5740a4" />

*Figure 1. Sensing subsystem block diagram*

Figure 2 shows where each part sits on the robot while it rides the outer wall at the 1.75 in target clearance. The front sensor sits centered at the front of the chassis. The three VL6180Xs sit at the front, middle, and rear of the right side, flush with the side panel. The two forward-rolling dead wheels are set wide apart near the edges of the robot, and the sideways-rolling wheel and the BNO085 both sit near the center of rotation. The optional line array sits at the left edge, over the center line along the long sides. The robot outline is a placeholder until the mechanical team settles the chassis design.

<img width="1797" height="1500" alt="fig_place" src="https://github.com/user-attachments/assets/b979faa4-72ff-4f5b-a628-fe0fbfa4d331" />

*Figure 2. Sensor placement, top view*

### Data flow

The dead wheels update odometry at 500 Hz. When all three right-side sensors see the wall, their 50 Hz readings correct lateral position and heading through a complementary filter. When the wall is out of view, the IMU handles heading. If the line array is used, it cross-checks the lateral position on the straightaways. The front sensor runs at 15 Hz and feeds the obstacle check.

Forward position along the track comes from odometry and is corrected at the three corners with a wall ahead, where the front sensor measures the distance to the wall ahead. Odometry is not reset from the AprilTag each lap.

### Obstacle check and lane change

Riding the wall puts any obstacle in the outer lane almost directly ahead, so it stays in the front sensor’s view until the robot is close. Only zones inside the robot’s path, its width plus a margin (TBD), are checked, so an inner-lane obstacle counts only if it reaches into that path. A zone counts as blocked when it reads shorter than its expected distance (the floor baseline or the predicted wall) by more than a set margin (TBD) for three consecutive frames. A confirmed block sets the master control’s obstacle flag, and the blocked zones’ columns give the obstacle’s left and right edges. The check compares against an expected distance because a fixed distance threshold would also trip on the wall ahead at every corner.

When the obstacle flag is set, the master control uses the obstacle’s edges to choose a response. For an obstacle in the outer lane, it runs the lane change:

1. Strafe left until the robot’s right edge clears the obstacle’s far side by 1 in, about 7.5 to 10 in depending on where the obstacle sits in its lane (Analysis). Forward speed stays at or below about 0.2 m/s (TBD) while strafing, because the right-side sensors lose the wall once it is more than 100 mm away and odometry has to carry the robot until they find it again (OD-2, Analysis).
1. Drive past the obstacle. The right-side sensors range its side at about 1 in, front to rear, which measures the actual gap.
1. Return to the outer wall only after the rear-clear flag is set (RG-3). The right-side sensors pick the wall up again inside 100 mm and guide the robot back to the target clearance.

For an inner-lane obstacle that reaches into the path, the robot moves toward the wall, down to the WF-1 minimum, and passes if that clears it; otherwise it slows and stops (PE-2). The lane change only works if no inner-lane obstacle sits beside the outer-lane obstacle being passed. Side by side, the two would leave about 6.4 in of open track on the long sides, too narrow for the 10 in robot. The build guide says only that at least one obstacle goes in each lane and that the judges place them before each match and may move them between runs [17], so GM2 [2] still needs to be checked for a spacing rule.

### Turn and lap counting

Riding the outer wall counterclockwise, the robot makes one 90° left turn at each corner of the racecourse, four per lap. Approaching three of the corners, the front sensor ranges the wall ahead, which tells the master control where to turn (Analysis) and corrects the robot’s forward position. The fourth corner, where the robot turns onto the pit end, has an opening ahead instead of a wall, so its turn point comes from odometry. The counter marks a turn complete when the heading from odometry and the IMU has advanced 90° since the previous turn. After three of the turns, the right-side sensors find the new wall about 2.6 in away, inside their range; along the pit end they report no target.

A lap is complete after four turns, once odometry places the robot past the finish line at the pit end. The lap event sets the master control’s lap flag. The master control’s pseudocode currently expects that flag from a lap-gate sensor that is never defined, so this event replaces it. If the robot instead followed the octagonal center line with the line array, each lap would be eight 45° turns, and the same counter would work with a 45° step.

### Pit stop and parking

The pit area is reached through the two 15 in openings at the pit end [17]. It holds three pit stops, each marked with its own AprilTag. The judges assign each team one of the tags, posted in the start area, and the robot has to find that pit, make any pit actions (the tire change is optional), finish the race, and return to the same pit to park [17]. The right-side sensors cannot see the 1 in tall divider between the openings, so odometry and the IMU track the robot into the pit. Parking has to leave at least 75% of the footprint in the assigned box (MC-14), which sets PE-3’s position tolerance for the 12 in pit boxes. The pit maneuver itself is TBD until the pit rules from GM2 are added here.

### Changes since the conceptual design

1. The robot rides the outer wall counterclockwise instead of following the center line.
1. All side ranging moves to the right side, with three VL6180Xs replacing one sensor per side. They mount flush with the side panel: the VL6180X is rated from 0 to 100 mm [5], and the 1.25 to 1.75 in clearance band sits well inside that range.
1. Every I2C device keeps its default address, and the master control’s four-bus layout keeps devices with the same address on separate buses, so the multiplexer and shutdown-pin re-addressing are no longer needed.
1. The front sensor only checks the robot’s path and sets the obstacle flag. The two-lane classifier and quadrant table are removed.
1. Turn and lap counting moves into this subsystem. Turns are counted from heading, and the wall ahead at three of the four corners replaces the per-lap AprilTag reset as the forward-position reference.
1. The line array becomes optional and moves to the left edge.
1. The BNO085 goes from an optional addition to a standard second heading source.
1. The front sensor is still the VL53L7CX rather than a fan of single-zone sensors. The VL6180X’s rated 100 mm range is about a tenth of d<sub>req</sub> [5], and a longer-range single-zone part such as the VL53L0X averages every return in its 25° cone, so a small obstacle blends in with the wall behind it [12].

## Interface with Other Subsystems

The subsystem uses four I2C buses, the BNO085’s interrupt and reset lines, the VL53L7CX’s interrupt and I2C-reset lines, the optional line array’s GPIO, and the 3.3 V rail. This section covers the sensor side of each interface: which device sits on which bus, its address, its rate, and its data. MCU pin numbers belong in the master control’s interface tables, and the main-board layout belongs in the PCB section.

### Hardware signals and addresses

All four I2C buses run bidirectionally in Fast-mode at 400 kHz (SC-5); I2C3 stays at 400 kHz until the VL53L7CX is tested at 1 MHz. Every connector also carries 3.3 V and ground from the power subsystem.

| Bus or signal                        | Devices (7-bit address)                                                            | Rate                                        | Connector  |
|--------------------------------------|------------------------------------------------------------------------------------|---------------------------------------------|------------|
| **I2C1**                             | AS5600, forward-left (0x36)<br>VL6180X, right-front (0x29) [5]                     | 500 Hz encoder; 50 Hz wall                  | J5, J2     |
| **I2C2**                             | AS5600, forward-right (0x36)<br>VL6180X, right-rear (0x29)                         | 500 Hz encoder; 50 Hz wall                  | J6, J4     |
| **I2C3**                             | VL53L7CX (0x29) [6]                                                                | 15 Hz                                       | J1         |
| **I2C4**                             | AS5600, lateral (0x36)<br>VL6180X, right-middle (0x29)<br>BNO085 (0x4A) [8]        | 500 Hz encoder; 50 Hz wall; 100 Hz IMU      | J7, J3, J8 |
| **BNO085 INT, NRST**                 | INT: active-low EXTI input to the MCU<br>NRST: output to the sensor                | INT on each report; NRST at startup         | J8         |
| **VL53L7CX INT, I2C_RST**            | INT: active-low EXTI input to the MCU<br>I2C_RST: active-high output to the sensor | INT on each frame; I2C_RST for bus recovery | J1         |
| **Line outputs ×8, CTRL (optional)** | QTR-MD-08RC outputs read by RC discharge timing on GPIO; CTRL drives the emitters  | 100 Hz                                      | J9         |

No two devices share an address on the same bus, so no re-addressing or boot sequencing is needed. The AS5600 address is fixed, and every other device stays at its default. The lateral wheel and the middle right-side sensor are on I2C4 because the master control notes that the BNO085 can hold that bus’s clock low. If that happens, the robot keeps its forward-wheel heading and its front and rear right-side sensors, so it still has a heading source and the rear-clear check.

The BNO085 reports its Game Rotation Vector at 100 Hz, twice the wall-correction rate. That report combines only the gyroscope and accelerometer [8], so the drive motors’ magnetic fields cannot pull the heading.

### Software outputs to the master control

| Field                      | Units                                                                                                   | Rate         | Notes                                                                          |
|----------------------------|---------------------------------------------------------------------------------------------------------|--------------|--------------------------------------------------------------------------------|
| **x, y**                   | m, track frame                                                                                          | 500 Hz       | Origin at the start box (TBD)                                                  |
| **Heading**                | rad                                                                                                     | 500 Hz       | —                                                                              |
| **Wall distance**          | mm, from the robot’s right side                                                                         | 50 Hz        | One value per sensor plus the combined clearance; valid flags                  |
| **Heading to wall**        | rad                                                                                                     | 50 Hz        | Valid only when all three sensors see the wall                                 |
| **Lane ahead**             | BLOCKED with distance (m) and the obstacle’s left and right edges (mm from the wall), CLEAR, or UNKNOWN | 15 Hz        | BLOCKED sets the master control’s obstacle flag; UNKNOWN until observed (PE-2) |
| **Wall ahead**             | m                                                                                                       | 15 Hz        | Distance to the wall ahead when approaching a corner; valid flag               |
| **Rear clear**             | Boolean                                                                                                 | 50 Hz        | Gates the return to the wall (RG-3)                                            |
| **Turn and lap events**    | Event with count                                                                                        | On event     | A lap event sets the master control’s lap flag (LP-1)                          |
| **Line offset (optional)** | mm                                                                                                      | 100 Hz       | Valid flag                                                                     |
| **Health**                 | Bitfield, one bit per sensor                                                                            | 500 Hz       | Set within 100 ms of a NACK, timeout, or implausible data (PE-4)               |
| **Timestamp**              | ms since start                                                                                          | Every update | —                                                                              |

From the master control, the subsystem receives a mode command (CALIBRATE, RUN, STOP) and a command to reset the position estimate to the start position.

### Handoffs to other subsystems

**Master control.** The output fields above replace the pseudocode’s ToF-threshold and lap-gate interrupts. To keep the two documents consistent, the master control design needs:

- MC-04, MC-05, MC-06, MC-10, and MC-17 to cite WF-4, RG-1, OD-3, SC-5, and PE-4.
- The avoid-obstacle flowchart to handle both cases under Obstacle check and lane change, and to end with a return to the outer wall gated by the rear-clear flag.
- A corner turn that rotates only once the robot is about 2.6 in (TBD) from both walls, so its corners clear the walls (Analysis).
- A forward-speed limit of about 0.2 m/s (TBD) while strafing during a lane change, so odometry stays within OD-2 while the right-side sensors are out of range (Analysis).
- A single BNO085 reset pin; both PB2 and PG1 currently appear.
- Two GPIOs for the VL53L7CX: INT on an EXTI input and I2C_RST as an output.
- Nine GPIOs and a microsecond timer if the line array stays (TIM7 is unallocated).
- An I2C layer that can carry the VL53L7CX driver’s firmware upload at startup, about 84 KB written in blocks far longer than a normal register access [16].

**PCB.** The sensor-end connector pinouts J1 to J9, the I2C pull-ups, and the decoupling capacitors, all given under Buildable Schematic.

**Power.** The 3.3 V load in the power budget under Analysis: about 0.18 A typical and 0.31 A peak, including the line array.

**Mechanical.** The mounting requirements below and the layout in Figure 2.

### Mounting requirements for the mechanical team

- **Front sensor:** centered at the front of the robot, about 2 in above the floor (TBD), tilt TBD. No part of the robot may sit in its 60° × 60° field of view, to avoid false positives.
- **Right VL6180X ×3:** front, middle, and rear of the right side, at least 8 in apart end to end, aimed perpendicular to the wall, about 2 in above the floor, and flush with the side panel. No part of the chassis may sit in each sensor’s 25° ± 5° emitter cone [5]. Leave the sensors uncovered: a window adds crosstalk, and the laser-safety section bars lenses.
- **QTR array (optional):** left edge, over the center line along the long sides while riding the wall, about 5 mm above the floor, Pololu’s optimal sensing distance [3].
- **Forward dead wheels ×2:** spring-loaded and as far apart laterally as the chassis allows (OD-6).
- **Lateral dead wheel:** spring-loaded and as close as possible to the center of rotation.
- **BNO085:** rigidly mounted near the center of rotation.
- **Keep-outs:** no part of the mechanical design may block any sensor’s view.

One open question is which team builds the dead-wheel pods.

## 3D Model of Custom Mechanical Components

This subsystem does not need any custom mechanical components. The sensor mounts and dead-wheel pods come from the mechanical team and are built to the mounting requirements in the Interface section and the layout in Figure 2. Once the mechanical team’s CAD shows the mounted sensors, those views will replace Figure 2 as the placement reference.

## Buildable Schematic

The schematic is split into three sheets so every label stays readable. Until the KiCad sheets are drawn, the netlist below defines them. The pull-ups and decoupling capacitors sit on the main board but are listed here because they exist only for this subsystem; their layout is in the PCB section.

1. **Sheet 1, I2C1 and I2C2:** J2, J4, J5, J6, pull-ups R1 to R4.
1. **Sheet 2, I2C3 and I2C4:** J1, J3, J7, J8, pull-ups R5 to R8, BNO085 INT and NRST, VL53L7CX INT and I2C_RST.
1. **Sheet 3, line sensor (optional):** J9 with eight outputs and emitter control.

### Connector pinouts (sensor end)

| Ref    | Device                 | Bus  | Pin 1 | Pin 2 | Pin 3 | Pin 4 | Pins 5 and up         |
|--------|------------------------|------|-------|-------|-------|-------|-----------------------|
| **J1** | VL53L7CX breakout      | I2C3 | 3V3   | GND   | SDA3  | SCL3  | 5: INT, 6: I2C_RST    |
| **J2** | VL6180X, right-front   | I2C1 | 3V3   | GND   | SDA1  | SCL1  | —                     |
| **J3** | VL6180X, right-middle  | I2C4 | 3V3   | GND   | SDA4  | SCL4  | —                     |
| **J4** | VL6180X, right-rear    | I2C2 | 3V3   | GND   | SDA2  | SCL2  | —                     |
| **J5** | AS5600, forward-left   | I2C1 | 3V3   | GND   | SDA1  | SCL1  | —                     |
| **J6** | AS5600, forward-right  | I2C2 | 3V3   | GND   | SDA2  | SCL2  | —                     |
| **J7** | AS5600, lateral        | I2C4 | 3V3   | GND   | SDA4  | SCL4  | —                     |
| **J8** | BNO085                 | I2C4 | 3V3   | GND   | SDA4  | SCL4  | 5: INT, 6: NRST       |
| **J9** | QTR-MD-08RC (optional) | GPIO | 3V3   | GND   | CTRL  | OUT1  | 5 to 11: OUT2 to OUT8 |

The connector series follows the electrical interconnect section of the conceptual design. Each VL6180X’s GPIO0/CE (shutdown) pin has to be held high to keep the sensor enabled [5]; it stays at the breakout’s pull-up (confirm on the purchased board) and is not wired to J2 to J4, because no re-addressing is needed. On the QTR board only the CTRL ODD pin affects an 8-channel MD array [3], so J9’s CTRL pin wires to CTRL ODD, CTRL EVEN is left open, and J9 stays at 11 pins.

J1 has six pins for the VL53L7CX board. INT lets the master control read each frame on an interrupt instead of polling, and I2C_RST resets the sensor’s I2C interface during bus recovery (PE-4). LPn stays at the board’s pull-up, which keeps I2C enabled; nothing else shares I2C3, so it never needs switching. Only a power cycle fully resets the sensor [16], so if the team wants that recovery path, J1’s 3V3 needs a GPIO-controlled load switch. The pin names and order still need to be checked against the board’s silkscreen before the connector is ordered.

### Component values

| Ref          | Part            | Value  | Net                    | Note                                                     |
|--------------|-----------------|--------|------------------------|----------------------------------------------------------|
| **R1, R2**   | Resistor, 0603  | 2.2 kΩ | SDA1, SCL1 to 3V3      | Final value after summing breakout pull-ups (Analysis)   |
| **R3, R4**   | Resistor, 0603  | 2.2 kΩ | SDA2, SCL2 to 3V3      | Same as R1, R2                                           |
| **R5, R6**   | Resistor, 0603  | 2.2 kΩ | SDA3, SCL3 to 3V3      | Resize if I2C3 moves to 1 MHz                            |
| **R7, R8**   | Resistor, 0603  | 2.2 kΩ | SDA4, SCL4 to 3V3      | Same as R1, R2                                           |
| **C1 to C9** | Capacitor, 0603 | 100 nF | 3V3 to GND at J1 to J9 | One per connector                                        |
| **C10, C11** | Capacitor, 0805 | 10 µF  | 3V3 to GND             | Bulk: C10 at J1 for the VL53L7CX, C11 shared by J2 to J9 |

The VL53L7CX breakout runs from the 3.3 V rail, which keeps its I2C levels matched to the MCU; its supply range and any onboard regulator should be confirmed from the listing [7]. The sensor draws about 95 mA while ranging (45 mA on AVDD plus 50 mA on IOVDD, typical) and up to 130 mA [6], far more than any other sensor here, which is why C10 sits at J1.

The VL6180X itself runs from 2.6 to 3.0 V, and its I/O is referenced to that supply [5], so each breakout must carry its own regulator and I2C level shifting to run from the 3.3 V rail. Both should be confirmed on the purchased board before it is connected.

## Printed Circuit Board Layout

This subsystem does not have a board of its own. Its main-board parts (R1 to R8, C1 to C11, J1 to J9) sit in a sensor-connector region of the main PCB, and the layout of that region will be shown here once the main board is drawn. These are the layout requirements handed to the PCB owner:

1. Place J2 to J4 on the right board edge, nearest the right-side sensors, to keep cable runs short (SC-5).
1. Keep each bus’s SDA and SCL traces together and away from the motor-driver and PWM traces.
1. Place C1 to C9 at their connectors and C10 at J1.
1. Route the four buses separately. They share only 3V3 and ground.
1. Pour solid ground under the I2C traces.

## Flowchart

Initialize Sensors runs once when the master control calls it during startup and finishes by reporting READY (Figure 3). After that, the sensing task runs inside the master control’s main loop (Figure 4). A 500 Hz timer tick sets a flag, and the I2C transfers use DMA so that a slow device cannot stall the loop past the watchdog limit (MC-16). If a device fails, it is marked invalid and the task keeps running on the remaining sensors, so a fault never restarts initialization.

For each VL6180X, Initialize Sensors waits for the sensor’s SYSTEM__FRESH_OUT_OF_RESET flag, loads ST’s standard ranging settings, which are required after every power-up [13], clears the flag, writes the sensor’s stored offset (WF-5), sets the 20 ms inter-measurement period and 13 ms maximum convergence time, and starts continuous ranging. The sensing task reads each flag about once a second (TBD). A sensor that has reset is marked invalid and set up again, because it would otherwise range without ST’s settings or its offset.

<img width="556" height="1369" alt="fig_init" src="https://github.com/user-attachments/assets/9432f7d3-4c94-4145-9a1c-2b904c790a49" />

*Figure 3. Initialize Sensors low-level logic*

<img width="1018" height="2056" alt="fig4-sensing-task" src="https://github.com/user-attachments/assets/b8405d25-2e15-4524-a681-db9347ca470c" />

*Figure 4. Sensing task low-level logic*

## BOM

Because the team buys from Amazon and similar retailers (SC-9), each module row uses the chip or model number as the MPN and the Amazon ASIN as the distributor part number. Passive rows use DigiKey cut-tape prices checked in November 2026.

| Ref              | Component                                          | Manufacturer                      | MPN             | Distributor | Distributor PN   | Qty         | Unit price | Ext. price  | URL                                                                              |
|------------------|----------------------------------------------------|-----------------------------------|-----------------|-------------|------------------|-------------|------------|-------------|----------------------------------------------------------------------------------|
| J1 device        | 8×8 ToF breakout (VL53L7CX)                        | TBD (ST VL53L7CX chip)            | VL53L7CX        | Amazon      | B0FS77NZRC       | 1           | \$22.00    | \$22.00     | amazon.com/dp/B0FS77NZRC                                                         |
| J2 to J4 devices | VL6180X breakout with regulator and level shifting | TBD (ST VL6180X chip)             | VL6180X         | Amazon      | TBD (team BOM)   | 3           | TBD        | TBD         | TBD                                                                              |
| J5 to J7 devices | AS5600 magnetic encoder, 3-pack                    | TBD (ams OSRAM AS5600 chip)       | AS5600          | Amazon      | B094F8H591       | 1 pack      | \$7.99     | \$7.99      | amazon.com/dp/B094F8H591                                                         |
| J8 device        | BNO085 IMU breakout                                | Teyleten Robot (CEVA BNO085 chip) | BNO085          | Amazon      | B0CL26J81F       | 1           | \$22.99    | \$22.99     | amazon.com/dp/B0CL26J81F                                                         |
| J9 device        | QTR-MD-08RC array (optional, not procured)         | Pololu                            | QTR-MD-08RC     | Pololu      | 4148             | 1           | \$9.90     | \$9.90      | pololu.com/product/4148                                                          |
| R1 to R8         | Resistor, 2.2 kΩ 1%, 0603                          | Yageo                             | RC0603FR-072K2L | DigiKey     | 311-2.20KHRCT-ND | 10 (8 used) | \$0.025    | \$0.25      | digikey.com/en/products/detail/yageo/RC0603FR-072K2L/729963                      |
| C1 to C9         | Capacitor, 100 nF 50 V X7R, 0603                   | Samsung Electro-Mechanics         | CL10B104KB8NNNC | DigiKey     | 1276-1000-1-ND   | 10 (9 used) | \$0.032    | \$0.32      | digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNNC/3886658 |
| C10, C11         | Capacitor, 10 µF 25 V X5R, 0805                    | Samsung Electro-Mechanics         | CL21A106KAYNNNE | DigiKey     | 1276-2891-1-ND   | 2           | \$0.21     | \$0.42      | digikey.com/en/products/detail/samsung-electro-mechanics/CL21A106KAYNNNE/3888549 |
| J1 to J9         | Connectors and cables                              | Per interconnect section          | TBD             | TBD         | TBD              | 9           | TBD        | TBD         | TBD                                                                              |
| —                | Dead-wheel pods                                    | Mechanical BOM                    | —               | —           | —                | 3           | —          | —           | —                                                                                |
| **Total**        |                                                    |                                   |                 |             |                  |             |            | **\$53.97** | Excludes the VL6180X row and connectors; \$63.87 with the line array             |

The front sensor (\$22.00) and the AS5600 and BNO085 modules are priced from the team’s order receipts, and the QTR array (\$9.90) is Pololu’s list price. The total excludes the connectors and the VL6180X breakouts, whose ASIN and price still need to be copied from the team BOM. If CL21A106KAYNNNE is out of stock, DigiKey lists CL21A106KAFN3NE as a direct substitute.

## Analysis

At the 1 m/s design speed, the analysis below shows that the selected sensors meet WF-1, WF-3, WF-4, RG-1, OD-3, and SC-5. OD-2 is met only if the robot slows to about 0.2 m/s while strafing, because the VL6180X loses the wall during a lane change. Riding the wall eliminates the long dead-reckoning stretches that set the odometry budget in the conceptual design. Any value that depends on unfinished mechanical or field dimensions is marked TBD.

### Wall-following geometry

The front and rear right-side sensors, spaced L<sub>s</sub> apart, give the robot’s heading relative to the wall:

```math
\theta = \arctan\frac{d_{f} - d_{r}}{L_{s}}
```

Every wall on the racecourse is straight, so the three readings should fall on one line. The middle sensor checks that: a reading off the line through the other two marks an obstacle’s side, a wall end, or a failing sensor, and that sample is dropped. It also keeps distance and heading available, at half the spacing, if an end sensor fails.

With L<sub>s</sub> = 8 in (20 cm, TBD), two errors feed the heading. ST gives the VL6180X’s ranging noise as at most 2.0 mm (one standard deviation) [5], which gives about 0.8° of heading error per sample; averaging four samples (80 ms at 50 Hz) halves that to about 0.4°. A fixed difference between the front and rear sensors’ offsets adds a steady bias of about 0.28° per millimeter. ST’s own offset check accepts a sensor anywhere within ±3 mm [5], which could leave a 6 mm mismatch and a 1.7° bias, so WF-5 matches the two sensors to within 1 mm against a flat wall. That holds the total near 0.7°, inside WF-3. A 1° heading error swings the robot’s front corner about 4.5 mm over its 10 in length. The 1.75 in target sits 0.5 in (13 mm) above the 1.25 in minimum, so that swing plus WF-2’s ±3 mm ranging error (7.5 mm in all) still leaves about 5 mm of margin, which meets WF-1.

### Sensor range at the wall

ST rates the VL6180X for 0 to 100 mm; ranging beyond that is possible with some targets and lighting but not guaranteed [5]. Mounted flush with the side panel, each right-side sensor reads the clearance directly: about 44 mm at the 1.75 in target and 32 mm at the 1.25 in minimum. Even in ST’s 5 kLux high-ambient case, a 17% reflectance target stays in range past 60 mm [5], so venue lighting does not threaten the clearance band. Two error sources need bench work. Soldering can shift a sensor’s offset by up to 13 mm, which recalibration removes, and the offset drifts with temperature by about 9 mm typical [5]. WF-2’s ±3 mm therefore assumes each sensor is calibrated with ST’s offset procedure and checked again at the venue.

During a lane change the side panel is about 10.4 to 11.6 in (265 to 295 mm) from the wall, beyond the VL6180X’s range, so the right-side sensors report no target from the point where the strafe takes them past about 100 mm until the return brings them back inside it. During the pass they range the obstacle’s side at about 25 mm, which measures the actual gap to the obstacle, though the plush sides are too uneven to serve as a position reference. Across the gap, position comes from odometry with IMU heading (Odometry error budget).

### Rear-clear check

As the rear sensor’s beam passes the obstacle’s trailing edge, its reading jumps from the obstacle’s side (about 25 mm) to no target, because the wall behind it is 265 to 295 mm away, beyond the VL6180X’s range. Any reading beyond 100 mm counts as no target, which also covers a stray floor return near the edge of the cone. The rear-clear flag sets only after that jump and after odometry shows a further d<sub>rb</sub> of travel, where d<sub>rb</sub> is the distance from the rear sensor to the rear bumper plus a margin (TBD from mounting). A failed sensor cannot fake this: a fault shows up as an I2C error, a timeout, or a system-error status (codes 1 to 5), while a valid no-target reading arrives as a range-status code over a working bus [5].

### Lane change geometry

On the long sides, the outer wall’s face sits about 22.8 in from the center divider, and the 1 in center line runs about 11 in from the wall. That leaves an outer lane about 10.6 in wide and an inner lane about 11.2 in wide (scaled from the build guide’s drawing [17], about ±0.25 in; confirm against GM2). The obstacles are about 8.2 in wide [17], so an outer-lane obstacle’s far side sits anywhere from about 9.4 in from the wall (centered in the lane) to 10.6 in (against the center line). Riding at clearance c, the robot has to shift its right edge past the far side x<sub>f</sub> plus a margin m:

```math
\Delta y = x_{f} + m - c = 10.6 + 1 - 1.75 \approx 9.85\ \text{in}
```

That is the worst case; a centered obstacle needs about 7.65 in. During the pass the robot’s right edge sits 10.4 to 11.6 in from the wall, so a 10 in robot reaches 20.4 to 21.6 in, leaving about 2.4 to 1.2 in to the center divider.

Riding the wall clears most inner-lane placements, but not all of them. A 10 in robot at the 1.75 in target reaches 11.75 in from the wall. An inner-lane obstacle centered in its lane starts about 13.1 in out, which leaves about 1.35 in; one pushed against the center line starts about 11.6 in out and overlaps the robot by about 0.15 in. Moving to the 1.25 in minimum clears even that case by about 0.35 in. These clearances assume the 10 in minimum chassis; every inch wider takes an inch from both the inner-lane clearance and the room beside the center divider.

### Detection distance d<sub>req</sub>

The front sensor has to confirm an obstacle early enough for the robot to finish its strafe before reaching it:

```math
d_{req} = v_{\max}\left( t_{lc} + t_{s} \right) + d_{m}
```

where:

- v<sub>max</sub> = 1.0 m/s is the design ceiling (PT-4 implies an average under 0.14 m/s);
- t<sub>lc</sub> = 0.83 s is the time to strafe the worst-case 9.85 in (0.25 m) at an assumed 0.3 m/s, to be confirmed by motor control;
- t<sub>s</sub> = 0.20 s is the three-frame confirmation at 15 Hz; and
- d<sub>m</sub> = 0.10 m is a chosen margin.

That gives d<sub>req</sub> = 1.13 m at 1 m/s, or 0.62 m at 0.5 m/s. MC-05 uses the same formula and should cite this value. The front sensor ranges to 3.5 m, about 3.1 times d<sub>req</sub>, so RG-1 has ample margin. Riding at 1.75 in puts the robot’s centerline 6.75 in from the wall, inside the space an outer-lane obstacle occupies, so the obstacle sits almost dead ahead and stays in view until the robot is within inches of it. At d<sub>req</sub> one zone is about 15 cm wide, so an 8.2 in (21 cm) obstacle spans about one and a half zones.

### Vertical field of view

The front sensor’s view is also 60° vertically, so with a level mount the lower four rows look at the floor. The table below shows what each row sees at a 5 cm (2 in) mount height, with the 4.5 in (11.4 cm) obstacles [17]:

| Zone row (from top) | Center angle   | What it sees                                        |
|---------------------|----------------|-----------------------------------------------------|
| 1, 2                | 26° and 19° up | Over every obstacle beyond about 19 cm; masked      |
| 3                   | 11° up         | Obstacle tops within about 32 cm                    |
| 4                   | 4° up          | Obstacles at every range; filled within about 0.5 m |
| 5                   | 4° down        | Floor from about 76 cm out                          |
| 6                   | 11° down       | Floor from about 25 cm out                          |
| 7                   | 19° down       | Floor from about 15 cm out                          |
| 8                   | 26° down       | Floor from about 10 cm out                          |

Any obstacle closer than a row’s floor intercept reads shorter than that row’s floor baseline, which is captured at startup. At d<sub>req</sub> the obstacle’s top sits about 3° above the sensor axis and its bottom about 3° below, so it fills about 40% of row 4 and a third of row 5. By 0.6 m it fills most of both. The walls are 1×4 boards about 3.5 in tall [17], so the wall ahead at a corner shows up in rows 4 and 5 from about 0.6 m out, which is where the corner fix comes from. The final mount height and tilt are TBD from the bench test (RG-4).

### Turn and lap detection

Each corner is a 90° left turn. The counter declares a turn complete when the heading has advanced 90° ± 10° (TBD) since the previous turn and the robot has settled on its new heading. OD-7 calibrates the dead-wheel spacing within 0.5%, which limits wheel heading error to about 0.5° per turn, and the BNO085 gives an independent check, so drift cannot make the counter miss a turn or count one twice. The right-side sensors reset heading along every wall except the pit end, so heading error does not build up from lap to lap.

A lap requires four turns plus an odometry distance within 10% of the lap length, about 4.5 m along the robot’s centerline (TBD). That way one missed or extra turn cannot miscount a lap (LP-1).

### Corner geometry

If the robot rotates in place to turn, its corners sweep a circle of radius a/√2, about 7.1 in for a 10 in square. Riding at the 1.75 in target puts the robot’s center only 6.75 in from the wall beside it, so rotating there would hit the wall. The robot has to stop with about 2.6 in of clearance to both walls (a 0.5 in margin, TBD), rotate, and then return to the target clearance. The front sensor measures the distance to the wall ahead and the right-side sensors measure the distance to the wall beside, so both clearances are measured directly at the two corners away from the pit. At the two pit-end corners, one of them comes from odometry.

### Odometry error budget

Encoder resolution is not a limiting factor, since a 35 mm wheel rolls 0.027 mm per AS5600 count. The wall corrects lateral position and heading at 50 Hz wherever it is in range, so dead reckoning only has to carry the robot across gaps. Across a gap of forward travel D, a heading error θ<sub>0</sub> carried from the last wall fix and a wheel-diameter mismatch ε each add lateral error, for dead-wheel spacing W:

```math
y_{err} = \theta_{0} D + \frac{\varepsilon\, D^{2}}{2W}
```

The BNO085 holds heading across a gap, which removes the second term, so θ<sub>0</sub>D dominates; the second term returns only if the IMU is lost (Failure modes). The values below use θ<sub>0</sub> = 0.7° (Wall-following geometry), ε = 0.5%, and W = 0.20 m (TBD).

Because the right-side sensors lose the wall beyond 100 mm, a lane-change gap runs from partway through the strafe out until partway through the strafe back, not just past the obstacle. At the worst-case 9.85 in strafe, about 195 mm of each strafe happens out of range, which takes 0.65 s each way at 0.3 m/s. The gap is then D = 0.52 m + (1.3 s)v, where 0.52 m covers the pass (the 8.55 in obstacle, the robot, and margin, TBD) and v is the forward speed while strafing.

| Forward speed while strafing        | D      | θ<sub>0</sub>D (IMU heading) | εD²/(2W) (wheel heading only) |
|-------------------------------------|--------|------------------------------|-------------------------------|
| 0 (stop, strafe, pass, strafe back) | 0.52 m | 6 mm                         | 3 mm                          |
| 0.2 m/s                             | 0.78 m | 9.5 mm                       | 8 mm                          |
| 1 m/s                               | 1.82 m | 22 mm                        | 41 mm                         |

OD-2’s ±1 cm holds only at or below about 0.2 m/s, a limit that costs little against PT-4’s average under 0.14 m/s. At 1 m/s the error would use up most of the 1.2 in (30 mm) worst-case room beside the center divider. d<sub>req</sub> keeps its 1 m/s assumption, which is conservative once the robot slows to strafe.

Along the pit end the robot travels about 0.85 m with no wall on its right, which gives about 10 mm from heading error and 9 mm from wheel mismatch, small against the 1.75 in clearance. By comparison, 3 m of uncorrected wheel-only dead reckoning would give about 11 cm of error, which is why the wall references matter more than calibration. OD-7 still requires calibration within 0.5% using Borenstein’s UMBmark procedure [11].

### Sampling and I2C timing

OD-3 requires f<sub>s</sub> ≥ 2v<sub>max</sub>/(πd<sub>w</sub>) = 18.2 Hz at 1 m/s with 35 mm wheels. This is the same half-revolution limit behind the master control’s MC-06, and the design samples at 500 Hz to match MC-06. WF-4’s 50 Hz comes from the VL6180X’s continuous-mode inter-measurement period, which is set in 10 ms steps. ST requires the maximum convergence time plus 5 ms to fit within 90% of that period [5], so a 20 ms period caps the maximum convergence time at 13 ms. A 17% target at 40 to 50 mm converges in about 1 ms [5], so the cap only shortens no-target frames, which would otherwise run to ST’s 49 ms default. The fastest the sensor can run is 100 Hz, with convergence capped at 4 ms, so MC-04’s 232 Hz is not reachable and MC-04 should cite WF-4 instead.

| Bus                   | Traffic                                                                                 | Time per transfer at 400 kHz | Rate   | Bus load |
|-----------------------|-----------------------------------------------------------------------------------------|------------------------------|--------|----------|
| **I2C1, I2C2 (each)** | AS5600 angle read                                                                       | 0.13 ms                      | 500 Hz | 6.5%     |
| **I2C1, I2C2 (each)** | VL6180X status and range read, interrupt clear (16-bit register addresses)              | 0.46 ms                      | 50 Hz  | 2.3%     |
| **I2C3**              | VL53L7CX frame with distance, status, and target count only (about 300 bytes, estimate) | 6.8 ms                       | 15 Hz  | 10%      |
| **I2C4**              | AS5600 and VL6180X traffic, same as I2C1                                                | —                            | —      | 8.8%     |
| **I2C4**              | BNO085 Game Rotation Vector: 4-byte header read, then about 21-byte packet (estimate)   | 0.6 ms                       | 100 Hz | 6%       |

I2C1 and I2C2 each carry about 9% load, I2C3 about 10%, and I2C4 about 15% with the BNO085 included, so every bus stays well under half its capacity. The front sensor’s frame size depends on which outputs are enabled in ST’s VL53L7CX driver. With every output left on, a frame grows to about 1.4 KB, which takes 32 ms at 400 kHz and nearly half of I2C3’s time at 15 Hz, so the driver should be built with the unused outputs disabled; ST recommends keeping target status and target count [16]. The driver also loads the sensor’s firmware over I2C at startup, which adds roughly 2 s at 400 kHz, or under 1 s at 1 MHz, well inside the 60 s ready window. Every row should be confirmed with a logic analyzer during bring-up.

### Pull-up sizing

Per NXP UM10204 in Fast-mode (3 mA sink, 300 ns rise time) [9]:

```math
R_{p,min} = \frac{V_{DD} - V_{OL,max}}{I_{OL}} = \frac{3.3 - 0.4}{3\ \text{mA}} \approx 967\ \Omega\quad\quad R_{p,max} = \frac{t_{r}}{0.8473\, C_{b}}
```

A 2.2 kΩ pull-up holds the rise time for bus capacitance up to about 160 pF. Breakout boards add their own pull-ups in parallel. On I2C4, three boards with 10 kΩ each plus the 2.2 kΩ give about 1.3 kΩ, which is still above the 967 Ω floor. C<sub>b</sub> and each board’s pull-ups should be measured before R1 to R8 are finalized (SC-5). If I2C3 moves to 1 MHz, Fast-mode Plus allows a 20 mA sink but needs a 120 ns rise time, so R5 and R6 would need to shrink to match.

### Pit parking tolerance

For a square footprint of side a in a box of the same size, offsets e<sub>x</sub> and e<sub>y</sub> leave a fraction (1 − e<sub>x</sub>/a)(1 − e<sub>y</sub>/a) inside. Holding that at 75% (MC-14) with equal errors gives:

```math
e \leq \left( 1 - \sqrt{0.75} \right)a \approx 0.13\, a
```

For a 10 in robot that is about 1.3 in per axis. A box of side B larger than the robot adds (B − a)/2 to each axis. The build guide’s pit boxes are about 12 in square [17], which gives about 2.3 in per axis (PE-3). Heading error trims this slightly.

### Power budget (3.3 V rail)

Typical currents are datasheet values in the operating mode this design uses; peak currents are the worst listed case.

| Device                        | Qty | Typical each                                           | Peak each             | Typical total | Peak total |
|-------------------------------|-----|--------------------------------------------------------|-----------------------|---------------|------------|
| **VL6180X [5]**               | 3   | 8.5 mA (ranging at 50 Hz, scaled from 1.7 mA at 10 Hz) | 38 mA                 | 25.5 mA       | 114 mA     |
| **AS5600 [4]**                | 3   | 6.5 mA                                                 | 6.5 mA (typical used) | 19.5 mA       | 19.5 mA    |
| **VL53L7CX [6]**              | 1   | 95 mA (ranging)                                        | 130 mA                | 95 mA         | 130 mA     |
| **BNO085 [8]**                | 1   | 11 mA (fusion at 100 Hz)                               | 14.6 mA (1 kHz mode)  | 11 mA         | 14.6 mA    |
| **QTR-MD-08RC, optional [3]** | 1   | 30 mA (emitters at full brightness)                    | 30 mA                 | 30 mA         | 30 mA      |
| **Total**                     |     |                                                        |                       | **181 mA**    | **308 mA** |

Without the line array, the total current draw is 151 mA typical and 278 mA peak. The VL6180X peak is the emitter pulse on top of the core’s draw while ranging [5], so adding every peak is conservative. While the wall is out of range, no-target frames keep each VL6180X ranging almost continuously at about 22 mA (14 mA core plus 8 mA emitter, averaged while ranging) [5], still inside the peak column. Breakout regulators and power LEDs add a few milliamps per board, so the assembled boards should be measured. The power subsystem should budget at least 0.35 A on the 3.3 V rail for this subsystem, about 14% above the summed peak.

### Filter constant

The complementary filter’s α sets its time constant τ for an update period T:

```math
\alpha = \frac{\tau}{\tau + T}
```

With T = 2 ms (the 500 Hz tick) and a starting τ of 0.5 s, α ≈ 0.996. τ has to be longer than the wall-reading noise and shorter than the time it takes odometry drift to reach OD-2’s limit. The final value will come from bring-up logs.

### Failure modes

| Failure                                         | Detection                                                           | Response                                                                                                                                      |
|-------------------------------------------------|---------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| **Sensor NACK or timeout**                      | I2C error, or no new data within 100 ms (PE-4, MC-17)               | Mark invalid, set its health bit, recover the bus, retry; apply the matching fallback below                                                   |
| **Front sensor lost, or lane not yet observed** | Health bit, or no valid frame covering the lane                     | Report UNKNOWN; the master control slows or stops (PE-2)                                                                                      |
| **One right-side sensor lost**                  | Health bit                                                          | Remaining two give distance and heading (at half the spacing if an end sensor is lost); turn counting continues on heading                    |
| **All right-side sensors lost**                 | Health bits                                                         | Odometry and IMU only; the master control reduces speed                                                                                       |
| **I2C4 held low by the BNO085**                 | Bus timeout                                                         | Lose the IMU, lateral wheel, and middle sensor; heading from the forward wheels and the front and rear right-side sensors; laps from odometry |
| **Wall gap outside a lane change**              | All three right-side sensors report no target or read beyond 100 mm | Pit end: expected; odometry and IMU. Anywhere else: hold on odometry and IMU; flag the master control                                         |
| **No wall ahead at a corner**                   | Front sensor finds no wall where one is expected                    | Take the turn point from odometry                                                                                                             |
| **Clearance approaching the WF-1 minimum**      | Combined clearance under 1.5 in (38 mm, TBD)                        | Flag the master control to strafe away before the 1.25 in minimum                                                                             |
| **Dead wheel lifts or slips**                   | Wheel heading disagrees with wall heading or IMU by more than 2°    | Flag; trust the wall or IMU heading                                                                                                           |
| **False forward return (floor or wall)**        | Matches the baseline, or fails the three-frame confirmation         | Ignored                                                                                                                                       |
| **Right-side sensor resets (brownout)**         | Its SYSTEM__FRESH_OUT_OF_RESET flag reads 1 on the periodic check   | Mark invalid; reload ST’s settings and the stored offset, then resume                                                                         |
| **Device missing at startup**                   | No answer at its expected address                                   | Retry; withhold the ready indicator (OS-5)                                                                                                    |

### Laser safety

ST rates the VL6180X as a Class 1 laser device under IEC 60825-1:2007 [5] and the VL53L7CX under IEC 60825-1:2014 [6], [10], which meets RG-5 and SC-4. The VL6180X datasheet says its output stays within Class 1 limits “under all reasonably foreseeable conditions,” including single faults, as long as ST’s recommended settings are used [5]. Loading those settings at every boot (Flowchart) is therefore a laser-safety requirement as well as a ranging one. The VL6180X emits at 850 nm and the VL53L7CX at 940 nm, both near-infrared and outside the visible band, so neither falls under GM1’s visible-laser ban [1]. ST also warns against raising the output power or focusing the beam with optics, so no mount may place a lens in front of either sensor.

### Compliance summary

| Specification        | Status                                                                                                                              |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **WF-1**             | Met by analysis (4.5 mm corner swing plus 3 mm ranging error, inside the 13 mm margin above the 1.25 in minimum); 3-lap log pending |
| **WF-2**             | Pending bench test after offset calibration (ST lists up to 13 mm of offset shift after soldering, removed by recalibration)        |
| **WF-3**             | Met by analysis (about 0.7°: 0.4° of noise after four-sample averaging plus 0.3° from a 1 mm offset mismatch); bench test pending   |
| **WF-4**             | Met by design (20 ms period with a 13 ms maximum convergence time)                                                                  |
| **WF-5**             | Pending calibration runs                                                                                                            |
| **RG-1**             | Met by analysis (about 3.1× range margin); bench test pending                                                                       |
| **RG-2, RG-3**       | Pending bench and pass tests                                                                                                        |
| **OD-2**             | Met by analysis at or below about 0.2 m/s while strafing (9.5 mm); not met at 1 m/s (22 mm)                                         |
| **OD-3**             | Met: 500 Hz against 18.2 Hz required                                                                                                |
| **OD-6**             | Met through wall references; IMU covers gaps                                                                                        |
| **LP-1**             | Pending run logs                                                                                                                    |
| **PE-1, PE-2, PE-4** | Met by design; latency, scripted, and disconnect tests pending                                                                      |
| **PE-3**             | Pending parking trials (about 2.3 in per axis allowed)                                                                              |
| **RG-5, SC-4**       | Met by datasheet rating                                                                                                             |
| **SC-5**             | Met by analysis; bus capacitance to be measured                                                                                     |
| **LS-1 to LS-3**     | Apply only if the line array is used                                                                                                |

## References

[1] IEEE Region 3, “IEEE SoutheastCon 2027 Hardware Competition: Game Manual 1,” Ver. 3.0 (rules R01, R18, and the visible-laser ban). Accessed: Dec. 3, 2026. [Online]. Available: https://ieeesoutheastcon.org/student-competitions/

[2] IEEE Region 3, “IEEE SoutheastCon 2027 Hardware Competition: Game Manual 2,” Ver. 3.0, including Appendix E (field and obstacle layout). Accessed: Dec. 3, 2026. [Online]. Available: https://ieeesoutheastcon.org/student-competitions/

[3] Pololu, “QTR-MD-08RC Reflectance Sensor Array: 8-Channel, 8mm Pitch, RC Output,” Product page, item #4148. Available: https://www.pololu.com/product/4148

[4] ams OSRAM, “AS5600 — 12-Bit Programmable Contactless Potentiometer,” Datasheet, Rev. 1-06, 2018. Available: https://www.mouser.com/datasheet/2/588/AS5600_DS000365_5-00-1877365.pdf

[5] STMicroelectronics, “VL6180X: Proximity and ambient light sensing (ALS) module,” Datasheet DocID026171, Rev. 7, Mar. 2016. Available: https://www.st.com/resource/en/datasheet/vl6180x.pdf

[6] STMicroelectronics, “VL53L7CX — Time-of-Flight 8x8 multizone ranging sensor with 90° FoV,” Datasheet, 2024. Available: https://www.st.com/resource/en/datasheet/vl53l7cx.pdf

[7] Amazon, “VL53L7CX 8x8 64-pixel ToF distance sensor breakout (ASIN B0FS77NZRC),” Product listing. Available: https://www.amazon.com/Distance-VL53L7CX-64-Pixel-Compatible-Raspberry/dp/B0FS77NZRC

[8] CEVA, Inc., “BNO080/BNO085 Datasheet,” Doc. 1000-3927, Rev. 1.17, Jul. 2023. Available: https://www.ceva-ip.com/wp-content/uploads/BNO080_085-Datasheet.pdf

[9] NXP Semiconductors, “UM10204: I2C-bus specification and user manual,” Rev. 7.0, Oct. 2021. Available: https://www.nxp.com/docs/en/user-guide/UM10204.pdf

[10] IEC 60825-1:2014, “Safety of laser products — Part 1: Equipment classification and requirements,” IEC, 2014.

[11] J. Borenstein and L. Feng, “UMBmark: A benchmark test for measuring odometry errors in mobile robots,” in Proc. SPIE Mobile Robots X, 1995.

[12] ST Community, “How does a VL53L0X react with multiple targets in FoV?” Available: https://community.st.com/t5/imaging-sensors/how-does-a-vl53l0x-react-with-multiple-targets-in-fov/m-p/83368

[13] STMicroelectronics, “AN4545: VL6180X basic ranging application note,” DocID026571, Rev. 1, Jun. 2014. Available: https://www.pololu.com/file/0J962/AN4545.pdf

[14] IEEE, “IEEE Code of Ethics,” IEEE Policies, Sec. 7.8. Available: https://www.ieee.org/about/corporate/governance/p7-8.html

[15] Team 1, “Master Controller Detailed Design,” Internal document, Nov. 2026.

[16] STMicroelectronics, “UM3038: A guide to using the VL53L7CX multizone Time-of-Flight ranging sensor with 90° FoV,” User manual, Rev. 2, Sep. 2022. Available: https://www.st.com/en/embedded-software/stsw-img036.html

[17] Valencia College IEEE Student Branch, “IEEE SoutheastCon 2027 Hardware Competition Arena Build Guide,” Jun. 2026. Available: https://ieeesoutheastcon.org/wp-content/uploads/sites/755/SEC-2027-Arena-Build-Guide.pdf
