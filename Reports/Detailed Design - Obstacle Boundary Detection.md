# Obstacle and Boundary Detection Detailed Design

Author: Austin Marcellino

## Function of the Subsystem

The purpose of the sensing subsystem is to tell the master control where the robot is on the track, whether the lane in front is blocked, and when a lap is complete. The master control’s navigation logic makes steering and lane choices based on this data.

The racecourse is a rectangular box about 68 in long and 48 in wide inside 1×4 walls, with a 36 in center divider down the middle and a painted center line, shaped roughly like an octagon, around the divider [17]. The center line splits the course into an outer and an inner lane. The end of the course next to the pit area (the pit end) has no wall: a 16 in divider about 1 in tall sits between two 15 in openings, which are the start and finish lines. The obstacles are plush race cars about 8.55 in long, 8.2 in wide, and 4.5 in tall, with at least one in each lane [17].

The robot drives counterclockwise along the outer wall, keeping the wall to its right. The subsystem has six parts:

1. **Wall ranging.** Three VL6180X time-of-flight (ToF) sensors on the right side measure distance and heading to the outer wall.
1. **Forward ranging.** A VL53L7CX 8×8 multizone ToF sensor (the front sensor) watches the robot’s path and sets the master control’s obstacle flag.
1. **Odometry.** Three dead wheels with AS5600 encoders track travel between wall readings, and a BNO085 IMU is a second heading source.
1. **Turn and lap counting.** A lap is four 90° left turns, counted from heading and checked against odometry distance.
1. **Line sensing (optional).** A QTR-MD-08RC array on the left edge, over the center line, is a backup lateral reference.
1. **Position estimation.** A complementary filter blends odometry with the wall, IMU, and line references.

The sensors only report measurements; all processing runs on the master controller (NUCLEO-H753ZI), as RS-8 requires.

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
| **PE-2**                                   | Never report the lane in front clear unless it was observed clear                          | Zero false "clear" reports in testing                                                                                   | Scripted layouts                       | PT-1, PT-5  |
| **PE-3**                                   | Position error when parking in the pit box                                                 | ≤ 2.3 in per axis in the 12 in pit boxes [17], for a 10 in footprint                                                    | Parking trials (Analysis)              | MC-14       |
| **PE-4**                                   | Detect a failed or silent sensor                                                           | Within 100 ms                                                                                                           | Disconnect each sensor in turn         | MC-17       |

### Constraints

| ID       | Constraint                                                                                              | Source                                                                 | Rationale                                                                                                                                                                                |
|----------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **SC-1** | Sensors stay inside the 11.75 in starting envelope                                                      | RS-1; GM1 R01 [1]                                                      | A protruding sensor fails inspection (OS-7).                                                                                                                                             |
| **SC-2** | All sensing and processing onboard                                                                      | RS-8; GM1 R18 [1]                                                      | Offboard processing is prohibited.                                                                                                                                                       |
| **SC-3** | Sensor signals at 3.3 V logic                                                                           | Master controller I/O                                                  | Avoids level shifters on every line.                                                                                                                                                     |
| **SC-4** | Class 1 lasers only                                                                                     | IEC 60825-1 [10]; GM1 ban on visible lasers [1]                        | Referees and spectators stand at eye level beside the field.                                                                                                                             |
| **SC-5** | I2C Fast-mode on all four buses: 400 kHz, rise time ≤ 300 ns, bus capacitance ≤ 400 pF                  | MC-10; NXP UM10204 [9]                                                 | The master control sets bus speeds; this section sizes the pull-ups. The VL6180X limits I2C1, I2C2, and I2C4 to 400 kHz [5], and I2C3 stays there until the VL53L7CX is tested at 1 MHz. |
| **SC-6** | No contact with walls or obstacles on the track                                                         | GM2 scoring [2]                                                        | Contact forfeits that lap’s points; WF-1’s 1.25 in minimum enforces this along the walls.                                                                                                |
| **SC-7** | Subsystem cost stays within its OS-8 share; procured and salvaged parts are reused                      | OS-8; Table 2 (M3, M4); the master control’s socio-economic constraint | Socio-economic: the department funds the project.                                                                                                                                        |
| **SC-8** | Pass/fail claims come only from logged test data; borrowed drivers keep their licenses and are credited | IEEE Code of Ethics [14]; the master control’s ethical constraint      | Ethics: performance is reported as measured, and vendor code (ST, CEVA) is used under its license.                                                                                       |
| **SC-9** | Parts come from Amazon and similar US retailers                                                         | Team purchasing constraint                                             | Socio-economic: limits part choice to breakout boards sold through those retailers.                                                                                                      |

## Overview of Proposed Solution

The robot rides the outer wall, so lateral position and heading come from the wall over most of the track. That leaves the front sensor one job: reporting whether anything is in the robot’s path, where it sits across the path, and how far away it is. It is a multizone sensor rather than a fan of single-zone sensors because a single-zone sensor averages everything in its cone, so a small obstacle blends in with the wall behind it [12]. Odometry tracks the robot wherever the right-side sensors are blind: along the pit end, during lane changes, and in the pit. Figure 1 shows how the sensor data flows to navigation.

<img width="2079" height="1094" alt="fig_block" src="https://github.com/user-attachments/assets/c17cad31-e088-4674-872b-bd78cb5740a4" />

*Figure 1. Sensing subsystem block diagram*

Figure 2 shows where each part sits at the 1.75 in target clearance. The three VL6180Xs sit flush with the side panel at its front, middle, and rear. The two forward-rolling dead wheels are spaced wide, and the sideways-rolling wheel and the BNO085 sit near the center of rotation. The robot outline is a placeholder until the mechanical team settles the chassis.

<img width="1797" height="1500" alt="fig_place" src="https://github.com/user-attachments/assets/b979faa4-72ff-4f5b-a628-fe0fbfa4d331" />

*Figure 2. Sensor placement, top view*

### Data flow

The dead wheels update odometry at 500 Hz. When all three right-side sensors see the wall, their 50 Hz readings correct lateral position and heading through the complementary filter; otherwise the IMU carries heading. The line array, if used, cross-checks lateral position on the straightaways, and the front sensor runs at 15 Hz. Forward position comes from odometry, corrected at the three corners with a wall ahead; it is not reset from the AprilTag.

### Obstacle check and lane change

Only zones inside the robot’s path, its width plus a margin (TBD), are checked. A zone counts as blocked when it reads shorter than its expected distance (the floor baseline or the predicted wall) by a set margin (TBD) for three consecutive frames. Comparing against an expected distance keeps the wall ahead at each corner from tripping the check. A confirmed block sets the master control’s obstacle flag, and the blocked zones give the obstacle’s left and right edges.

For an obstacle in the outer lane, the master control runs the lane change:

1. Strafe left until the robot’s right edge clears the obstacle’s far side by 1 in, about 7.5 to 10 in (Analysis), at no more than about 0.2 m/s forward (OD-2).
1. Drive past. The right-side sensors range the obstacle’s side at about 1 in.
1. Return to the wall only after the rear-clear flag is set (RG-3).

An inner-lane obstacle that reaches into the path is cleared by moving toward the wall, down to the WF-1 minimum; if that is not enough, the robot slows and stops (PE-2). The lane change fails if an inner-lane obstacle sits beside the one being passed, since the pair would leave about 6.4 in of track for a 10 in robot. The build guide leaves placement to the judges [17], so GM2 [2] still needs to be checked for a spacing rule.

### Turn and lap counting

The robot makes one 90° left turn at each corner, four per lap. At three corners the front sensor ranges the wall ahead, which sets the turn point and corrects forward position. At the fourth, where the robot turns onto the pit end, there is an opening instead, so the turn point comes from odometry. A turn counts when heading has advanced 90°, and a lap counts after four turns once odometry places the robot past the finish line. The lap event sets the master control’s lap flag, replacing the undefined lap-gate sensor in its pseudocode.

### Pit stop and parking

The pit has three stops, each with its own AprilTag. The robot reads its assigned tag at the start, finds that pit, makes any pit actions, and returns there to park [17]. The right-side sensors cannot see the 1 in tall divider at the pit end, so odometry and the IMU carry the robot into the pit. Parking needs at least 75% of the footprint inside the 12 in box (MC-14), which sets PE-3. The pit maneuver is TBD until GM2’s pit rules are added.

### Changes since the conceptual design

The robot now rides the outer wall instead of following the center line. All side ranging moves to three VL6180Xs on the right side, turn and lap counting moves into this subsystem, the line array becomes optional, and the BNO085 becomes a standard heading source. The four-bus layout removes the multiplexer and sensor re-addressing.

## Interface with Other Subsystems

This section covers the sensor side of each interface. MCU pin numbers belong to the master control, and board layout to the PCB section.

### Hardware signals and addresses

All four buses run at 400 kHz (SC-5), and every connector carries 3.3 V and ground.

| Bus or signal                        | Devices (7-bit address)                                                            | Rate                                        | Connector  |
|--------------------------------------|------------------------------------------------------------------------------------|---------------------------------------------|------------|
| **I2C1**                             | AS5600, forward-left (0x36)<br>VL6180X, right-front (0x29) [5]                     | 500 Hz encoder; 50 Hz wall                  | J5, J2     |
| **I2C2**                             | AS5600, forward-right (0x36)<br>VL6180X, right-rear (0x29)                         | 500 Hz encoder; 50 Hz wall                  | J6, J4     |
| **I2C3**                             | VL53L7CX (0x29) [6]                                                                | 15 Hz                                       | J1         |
| **I2C4**                             | AS5600, lateral (0x36)<br>VL6180X, right-middle (0x29)<br>BNO085 (0x4A) [8]        | 500 Hz encoder; 50 Hz wall; 100 Hz IMU      | J7, J3, J8 |
| **BNO085 INT, NRST**                 | INT: active-low EXTI input to the MCU<br>NRST: output to the sensor                | INT on each report; NRST at startup         | J8         |
| **VL53L7CX INT, I2C_RST**            | INT: active-low EXTI input to the MCU<br>I2C_RST: active-high output to the sensor | INT on each frame; I2C_RST for bus recovery | J1         |
| **Line outputs ×8, CTRL (optional)** | QTR-MD-08RC outputs read by RC discharge timing on GPIO; CTRL drives the emitters  | 100 Hz                                      | J9         |

No two devices share an address on a bus, so no re-addressing is needed. The lateral wheel and the middle wall sensor share I2C4 with the BNO085, which can hold that bus’s clock low; if it does, the forward wheels and the front and rear wall sensors still give heading and the rear-clear check. The BNO085’s Game Rotation Vector uses only the gyroscope and accelerometer [8], so the motors’ magnetic fields cannot pull the heading.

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

**Master control.** The output fields above replace the pseudocode’s ToF-threshold and lap-gate interrupts. This subsystem also needs from the master control: two GPIOs for the VL53L7CX (INT on an EXTI input, I2C_RST as an output); nine GPIOs and a microsecond timer if the line array stays; corner turns that rotate only about 2.6 in (TBD) from both walls; and a forward speed of about 0.2 m/s (TBD) while strafing (Analysis).

**PCB, power, and mechanical.** These take the parts under Buildable Schematic, the 0.35 A budget under Analysis, and the mounting requirements below.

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

Each VL6180X’s GPIO0/CE pin stays at the breakout’s pull-up, which keeps the sensor enabled [5], so J2 to J4 need only four pins. J9’s CTRL pin wires to the QTR board’s CTRL ODD, the only one an 8-channel MD array uses [3].

On J1, INT lets the master control read each frame on an interrupt, and I2C_RST resets the sensor’s I2C interface during bus recovery (PE-4); LPn stays pulled up. Check J1’s pin order against the board’s silkscreen before ordering connectors.

### Component values

| Ref          | Part            | Value  | Net                    | Note                                                     |
|--------------|-----------------|--------|------------------------|----------------------------------------------------------|
| **R1, R2**   | Resistor, 0603  | 2.2 kΩ | SDA1, SCL1 to 3V3      | Final value after summing breakout pull-ups (Analysis)   |
| **R3, R4**   | Resistor, 0603  | 2.2 kΩ | SDA2, SCL2 to 3V3      | Same as R1, R2                                           |
| **R5, R6**   | Resistor, 0603  | 2.2 kΩ | SDA3, SCL3 to 3V3      | Resize if I2C3 moves to 1 MHz                            |
| **R7, R8**   | Resistor, 0603  | 2.2 kΩ | SDA4, SCL4 to 3V3      | Same as R1, R2                                           |
| **C1 to C9** | Capacitor, 0603 | 100 nF | 3V3 to GND at J1 to J9 | One per connector                                        |
| **C10, C11** | Capacitor, 0805 | 10 µF  | 3V3 to GND             | Bulk: C10 at J1 for the VL53L7CX, C11 shared by J2 to J9 |

The VL53L7CX breakout runs from 3.3 V (confirm from its listing [7]) and draws about 95 mA while ranging, up to 130 mA [6], so C10 sits at J1. The VL6180X itself runs from 2.6 to 3.0 V [5], so its breakouts must carry their own regulator and level shifting; confirm both on the purchased board.

## Printed Circuit Board Layout

This subsystem does not have a board of its own. Its main-board parts (R1 to R8, C1 to C11, J1 to J9) sit in a sensor-connector region of the main PCB, and the layout of that region will be shown here once the main board is drawn. These are the layout requirements handed to the PCB owner:

1. Place J2 to J4 on the right board edge, nearest the right-side sensors, to keep cable runs short (SC-5).
1. Keep each bus’s SDA and SCL traces together and away from the motor-driver and PWM traces.
1. Place C1 to C9 at their connectors and C10 at J1.
1. Route the four buses separately. They share only 3V3 and ground.
1. Pour solid ground under the I2C traces.

## Flowchart

Initialize Sensors runs once at startup and ends by reporting READY (Figure 3). It loads ST’s required settings into each VL6180X [13], writes each sensor’s stored offset (WF-5), and starts continuous ranging. The sensing task then runs inside the master control’s main loop on a 500 Hz tick (Figure 4), with DMA transfers so a slow device cannot stall the loop past the watchdog limit (MC-16). A failed device is marked invalid and the task continues on the rest; a VL6180X that has reset, seen on a check of its reset flag about once a second (TBD), is set up again.

<img width="556" height="1369" alt="fig_init" src="https://github.com/user-attachments/assets/9432f7d3-4c94-4145-9a1c-2b904c790a49" />

*Figure 3. Initialize Sensors low-level logic*

<img width="1018" height="2056" alt="fig4-sensing-task" src="https://github.com/user-attachments/assets/b8405d25-2e15-4524-a681-db9347ca470c" />

*Figure 4. Sensing task low-level logic*

## BOM

Because the team buys from Amazon and similar retailers (SC-9), module rows use the chip or model number as the MPN and the Amazon ASIN as the distributor part number. Passive rows use DigiKey cut-tape prices from November 2026.

| Ref              | Component                                  | Manufacturer                      | MPN             | Distributor | Distributor PN   | Qty         | Unit price | Ext. price  | URL                                                                              |
|------------------|--------------------------------------------|-----------------------------------|-----------------|-------------|------------------|-------------|------------|-------------|----------------------------------------------------------------------------------|
| J1 device        | 8×8 ToF breakout (VL53L7CX)                | TBD (ST VL53L7CX chip)            | VL53L7CX        | Amazon      | B0FS77NZRC       | 1           | \$22.00    | \$22.00     | amazon.com/dp/B0FS77NZRC                                                         |
| J2 to J4 devices | VL6180X breakout, 2-pack (3 used, 1 spare) | HiLetgo (ST VL6180X chip)         | VL6180X         | Amazon      | B0834JTHT2       | 2 packs     | \$8.99     | \$17.98     | amazon.com/dp/B0834JTHT2                                                         |
| J5 to J7 devices | AS5600 magnetic encoder, 3-pack            | TBD (ams OSRAM AS5600 chip)       | AS5600          | Amazon      | B094F8H591       | 1 pack      | \$7.99     | \$7.99      | amazon.com/dp/B094F8H591                                                         |
| J8 device        | BNO085 IMU breakout                        | Teyleten Robot (CEVA BNO085 chip) | BNO085          | Amazon      | B0CL26J81F       | 1           | \$22.99    | \$22.99     | amazon.com/dp/B0CL26J81F                                                         |
| J9 device        | QTR-MD-08RC array (optional, not procured) | Pololu                            | QTR-MD-08RC     | Pololu      | 4148             | 1           | \$9.90     | \$9.90      | pololu.com/product/4148                                                          |
| R1 to R8         | Resistor, 2.2 kΩ 1%, 0603                  | Yageo                             | RC0603FR-072K2L | DigiKey     | 311-2.20KHRCT-ND | 10 (8 used) | \$0.025    | \$0.25      | digikey.com/en/products/detail/yageo/RC0603FR-072K2L/729963                      |
| C1 to C9         | Capacitor, 100 nF 50 V X7R, 0603           | Samsung Electro-Mechanics         | CL10B104KB8NNNC | DigiKey     | 1276-1000-1-ND   | 10 (9 used) | \$0.032    | \$0.32      | digikey.com/en/products/detail/samsung-electro-mechanics/CL10B104KB8NNNC/3886658 |
| C10, C11         | Capacitor, 10 µF 25 V X5R, 0805            | Samsung Electro-Mechanics         | CL21A106KAYNNNE | DigiKey     | 1276-2891-1-ND   | 2           | \$0.21     | \$0.42      | digikey.com/en/products/detail/samsung-electro-mechanics/CL21A106KAYNNNE/3888549 |
| J1 to J9         | Connectors and cables                      | Per interconnect section          | TBD             | TBD         | TBD              | 9           | TBD        | TBD         | TBD                                                                              |
| —                | Dead-wheel pods                            | Mechanical BOM                    | —               | —           | —                | 3           | —          | —           | —                                                                                |
| **Total**        |                                            |                                   |                 |             |                  |             |            | **\$71.95** | Excludes connectors; \$81.85 with the line array                                 |

Module prices come from the team’s order receipts and the QTR array from Pololu’s list price. The total excludes the connectors. CL21A106KAFN3NE substitutes for CL21A106KAYNNNE if it is out of stock.

## Analysis

At the 1 m/s design speed, the analysis below shows the selected sensors meet WF-1, WF-3, WF-4, RG-1, OD-3, and SC-5; OD-2 holds only if the robot slows to about 0.2 m/s while strafing. The remaining specifications are verified by the tests in the specification table. Values that depend on unfinished mechanical or field dimensions are marked TBD.

### Wall-following geometry

The front and rear right-side sensors, spaced L<sub>s</sub> apart, give the robot’s heading relative to the wall:

```math
\theta = \arctan\frac{d_{f} - d_{r}}{L_{s}}
```

Every wall is straight, so the three readings should fall on one line. A middle reading off that line marks an obstacle, a wall end, or a failing sensor, and that sample is dropped.

With L<sub>s</sub> = 8 in (TBD), the VL6180X’s noise of at most 2.0 mm (one standard deviation) [5] gives about 0.8° of heading error per sample, or 0.4° averaged over four samples (80 ms). A fixed offset difference between the front and rear sensors adds about 0.28° per millimeter. ST’s own offset check passes sensors within ±3 mm [5], which could leave a 1.7° bias, so WF-5 matches the pair within 1 mm. That holds heading near 0.7°, inside WF-3. A 1° error swings the robot’s front corner about 4.5 mm; with WF-2’s ±3 mm, that is 7.5 mm against the 13 mm between the 1.75 in target and the 1.25 in minimum, which meets WF-1.

### Sensor range at the wall

ST rates the VL6180X for 0 to 100 mm [5]. Mounted flush, each sensor reads the clearance directly: about 44 mm at the target and 32 mm at the minimum, well inside that range even in ST’s 5 kLux high-ambient case, which still ranges a 17% target past 60 mm [5]. Soldering can shift a sensor’s offset by up to 13 mm and temperature by about 9 mm [5], so WF-2 assumes each sensor is calibrated with ST’s procedure and rechecked at the venue.

During a lane change the side panel is 265 to 295 mm from the wall, so the sensors report no target from about 100 mm out until the return brings them back. During the pass they range the obstacle’s side at about 25 mm, which measures the gap. In between, position comes from odometry with IMU heading.

### Rear-clear check

As the rear sensor passes the obstacle’s trailing edge, its reading jumps from about 25 mm to no target, since the wall behind is out of range; any reading beyond 100 mm counts as no target. The flag sets after that jump plus a further d<sub>rb</sub> of odometry travel, the rear sensor-to-bumper distance plus a margin (TBD). A failed sensor cannot fake this: faults arrive as I2C errors, timeouts, or system-error codes, while no target arrives as a valid range status [5].

### Lane change geometry

On the long sides the outer wall sits about 22.8 in from the center divider, with the 1 in center line about 11 in from the wall. That gives an outer lane about 10.6 in wide and an inner lane about 11.2 in wide (scaled from the build guide’s drawing [17], ±0.25 in; confirm against GM2). An 8.2 in obstacle’s far side therefore sits 9.4 in (centered) to 10.6 in (against the line) from the wall. Riding at clearance c, the robot shifts its right edge past the far side x<sub>f</sub> plus a margin m:

```math
\Delta y = x_{f} + m - c = 10.6 + 1 - 1.75 \approx 9.85\ \text{in}
```

A centered obstacle needs about 7.65 in. During the pass a 10 in robot reaches 20.4 to 21.6 in from the wall, leaving 1.2 to 2.4 in to the divider.

Riding the wall clears most inner-lane placements. At the 1.75 in target the robot reaches 11.75 in from the wall. A centered inner-lane obstacle starts at 13.1 in, but one against the center line starts at 11.6 in and overlaps by about 0.15 in; moving to the 1.25 in minimum clears it by 0.35 in. Every inch of chassis width beyond 10 in takes an inch from both margins.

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

That gives d<sub>req</sub> = 1.13 m at 1 m/s (0.62 m at 0.5 m/s); MC-05 should cite this value. The front sensor ranges to 3.5 m, about 3.1 times d<sub>req</sub>. Riding the wall puts the robot’s centerline 6.75 in from the wall, so an outer-lane obstacle sits nearly dead ahead; at d<sub>req</sub> it spans about one and a half 15 cm zones.

### Vertical field of view

The front sensor’s view is also 60° vertically, so with a level mount at 5 cm (2 in) its rows see the following, for the 4.5 in (11.4 cm) obstacles [17]:

| Zone row (from top) | Center angle   | What it sees                                        |
|---------------------|----------------|-----------------------------------------------------|
| 1, 2                | 26° and 19° up | Over every obstacle beyond about 19 cm; masked      |
| 3                   | 11° up         | Obstacle tops within about 32 cm                    |
| 4                   | 4° up          | Obstacles at every range; filled within about 0.5 m |
| 5                   | 4° down        | Floor from about 76 cm out                          |
| 6                   | 11° down       | Floor from about 25 cm out                          |
| 7                   | 19° down       | Floor from about 15 cm out                          |
| 8                   | 26° down       | Floor from about 10 cm out                          |

Any obstacle closer than a row’s floor intercept reads shorter than that row’s startup baseline. At d<sub>req</sub> the obstacle fills about 40% of row 4 and a third of row 5, and most of both by 0.6 m. The 3.5 in wall ahead shows in the same rows from about 0.6 m, which gives the corner fix. Mount height and tilt are TBD from the bench test (RG-4).

### Turn and lap detection

A turn counts when heading has advanced 90° ± 10° (TBD) and settled. With dead-wheel spacing calibrated within 0.5% (OD-7), wheel heading drifts about 0.5° per turn, and the BNO085 checks it independently, so drift cannot miss or double-count a turn. The wall resets heading on every side but the pit end. A lap also requires odometry distance within 10% of the 4.5 m lap (TBD), so one bad turn count cannot miscount a lap (LP-1).

### Corner geometry

Rotating in place, a 10 in square robot sweeps a 7.1 in radius (a/√2), but at the 1.75 in target its center is only 6.75 in from the wall. It must stop about 2.6 in from both walls (a 0.5 in margin, TBD), rotate, and return to the target. Both clearances are measured at the two corners away from the pit; at the pit-end corners one comes from odometry.

### Odometry error budget

A 35 mm wheel rolls 0.027 mm per AS5600 count, so resolution is not a limit, and dead reckoning only has to cross gaps in the wall. Over a gap of forward travel D, a heading error θ<sub>0</sub> from the last wall fix and a wheel-diameter mismatch ε add lateral error, for dead-wheel spacing W:

```math
y_{err} = \theta_{0} D + \frac{\varepsilon\, D^{2}}{2W}
```

The BNO085 holds heading across gaps, which removes the second term unless the IMU is lost. The values below use θ<sub>0</sub> = 0.7°, ε = 0.5%, and W = 0.20 m (TBD).

Because the wall is lost beyond 100 mm, a lane-change gap covers most of both strafes as well as the pass. About 195 mm of each worst-case strafe is out of range, 0.65 s at 0.3 m/s, so D = 0.52 m + (1.3 s)v, where 0.52 m is the pass (TBD) and v is the forward speed while strafing.

| Forward speed while strafing        | D      | θ<sub>0</sub>D (IMU heading) | εD²/(2W) (wheel heading only) |
|-------------------------------------|--------|------------------------------|-------------------------------|
| 0 (stop, strafe, pass, strafe back) | 0.52 m | 6 mm                         | 3 mm                          |
| 0.2 m/s                             | 0.78 m | 9.5 mm                       | 8 mm                          |
| 1 m/s                               | 1.82 m | 22 mm                        | 41 mm                         |

OD-2 therefore holds only at or below about 0.2 m/s, which costs little given PT-4’s average under 0.14 m/s; at 1 m/s the error would use most of the 30 mm worst-case room beside the divider. Along the 0.85 m pit end, the error is about 10 mm from heading and 9 mm from wheel mismatch. OD-7 still calls for calibration within 0.5% by Borenstein’s UMBmark procedure [11].

### Sampling and I2C timing

OD-3 requires f<sub>s</sub> ≥ 2v<sub>max</sub>/(πd<sub>w</sub>) = 18.2 Hz at 1 m/s with 35 mm wheels; the design samples at 500 Hz to match MC-06. WF-4’s 50 Hz is the VL6180X’s inter-measurement period, which ST sets in 10 ms steps and requires to cover the maximum convergence time plus 5 ms within 90% of the period [5]. A 20 ms period caps convergence at 13 ms, far above the roughly 1 ms the wall needs [5]. The sensor tops out at 100 Hz, so MC-04’s 232 Hz is out of reach and MC-04 should cite WF-4.

| Bus                   | Traffic                                                                                 | Time per transfer at 400 kHz | Rate   | Bus load |
|-----------------------|-----------------------------------------------------------------------------------------|------------------------------|--------|----------|
| **I2C1, I2C2 (each)** | AS5600 angle read                                                                       | 0.13 ms                      | 500 Hz | 6.5%     |
| **I2C1, I2C2 (each)** | VL6180X status and range read, interrupt clear (16-bit register addresses)              | 0.46 ms                      | 50 Hz  | 2.3%     |
| **I2C3**              | VL53L7CX frame with distance, status, and target count only (about 300 bytes, estimate) | 6.8 ms                       | 15 Hz  | 10%      |
| **I2C4**              | AS5600 and VL6180X traffic, same as I2C1                                                | —                            | —      | 8.8%     |
| **I2C4**              | BNO085 Game Rotation Vector: 4-byte header read, then about 21-byte packet (estimate)   | 0.6 ms                       | 100 Hz | 6%       |

Every bus stays under 15% load. The VL53L7CX row assumes its driver is built with unused outputs turned off; with all of them on, a frame takes 32 ms, nearly half of I2C3 [16]. Its firmware upload at startup takes about 2 s at 400 kHz, inside the 60 s ready window. Every row should be confirmed with a logic analyzer during bring-up.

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

Typical currents are datasheet values in the mode this design uses; peak currents are the worst listed case.

| Device                        | Qty | Typical each                                           | Peak each             | Typical total | Peak total |
|-------------------------------|-----|--------------------------------------------------------|-----------------------|---------------|------------|
| **VL6180X [5]**               | 3   | 8.5 mA (ranging at 50 Hz, scaled from 1.7 mA at 10 Hz) | 38 mA                 | 25.5 mA       | 114 mA     |
| **AS5600 [4]**                | 3   | 6.5 mA                                                 | 6.5 mA (typical used) | 19.5 mA       | 19.5 mA    |
| **VL53L7CX [6]**              | 1   | 95 mA (ranging)                                        | 130 mA                | 95 mA         | 130 mA     |
| **BNO085 [8]**                | 1   | 11 mA (fusion at 100 Hz)                               | 14.6 mA (1 kHz mode)  | 11 mA         | 14.6 mA    |
| **QTR-MD-08RC, optional [3]** | 1   | 30 mA (emitters at full brightness)                    | 30 mA                 | 30 mA         | 30 mA      |
| **Total**                     |     |                                                        |                       | **181 mA**    | **308 mA** |

Without the line array the totals are 151 mA typical and 278 mA peak. Adding every peak is conservative, and no-target frames during a lane change (about 22 mA per VL6180X [5]) stay inside the peak column. Breakout regulators and LEDs add a few milliamps each, so the assembled boards should be measured. The power subsystem should budget at least 0.35 A on the 3.3 V rail.

### Filter constant

The complementary filter’s α sets its time constant τ for an update period T:

```math
\alpha = \frac{\tau}{\tau + T}
```

With T = 2 ms (the 500 Hz tick) and a starting τ of 0.5 s, α ≈ 0.996. τ has to be longer than the wall-reading noise and shorter than the time it takes odometry drift to reach OD-2’s limit. The final value will come from bring-up logs.

### Failure modes

| Failure                                         | Detection                                                     | Response                                                                                |
|-------------------------------------------------|---------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| **Sensor NACK or timeout**                      | I2C error, or no new data within 100 ms (PE-4, MC-17)         | Mark invalid, set its health bit, recover the bus, retry                                |
| **Front sensor lost, or lane not yet observed** | Health bit, or no valid frame covering the lane               | Report UNKNOWN; the master control slows or stops (PE-2)                                |
| **One right-side sensor lost**                  | Health bit                                                    | The other two give distance and heading                                                 |
| **All right-side sensors lost**                 | Health bits                                                   | Odometry and IMU only; the master control reduces speed                                 |
| **I2C4 held low by the BNO085**                 | Bus timeout                                                   | Heading from the forward wheels and the front and rear wall sensors; laps from odometry |
| **Unexpected wall gap**                         | All right-side sensors report no target away from the pit end | Hold on odometry and IMU; flag the master control                                       |
| **Clearance near the WF-1 minimum**             | Under 1.5 in (38 mm, TBD)                                     | Flag the master control to strafe away                                                  |
| **Dead wheel lifts or slips**                   | Wheel heading off the wall or IMU heading by more than 2°     | Trust the wall or IMU heading                                                           |
| **VL6180X resets (brownout)**                   | Its reset flag is set on the periodic check                   | Reload ST’s settings and the stored offset                                              |

### Laser safety

ST rates the VL6180X Class 1 under IEC 60825-1:2007 [5] and the VL53L7CX Class 1 under the 2014 edition [6], [10], meeting RG-5 and SC-4. The VL6180X stays Class 1 only with ST’s recommended settings [5], so loading them at every boot is also a safety step. Both sensors emit in the near infrared (850 and 940 nm), outside GM1’s visible-laser ban [1], and ST bars focusing optics, so no mount may put a lens over either sensor.

## References

[1] IEEE Region 3, "IEEE SoutheastCon 2027 Hardware Competition: Game Manual 1," Ver. 3.0 (rules R01, R18, and the visible-laser ban). Accessed: Dec. 3, 2026. [Online]. Available: https://ieeesoutheastcon.org/student-competitions/

[2] IEEE Region 3, "IEEE SoutheastCon 2027 Hardware Competition: Game Manual 2," Ver. 3.0, including Appendix E (field and obstacle layout). Accessed: Dec. 3, 2026. [Online]. Available: https://ieeesoutheastcon.org/student-competitions/

[3] Pololu, "QTR-MD-08RC Reflectance Sensor Array: 8-Channel, 8mm Pitch, RC Output," Product page, item #4148. Available: https://www.pololu.com/product/4148

[4] ams OSRAM, "AS5600 — 12-Bit Programmable Contactless Potentiometer," Datasheet, Rev. 1-06, 2018. Available: https://www.mouser.com/datasheet/2/588/AS5600_DS000365_5-00-1877365.pdf

[5] STMicroelectronics, "VL6180X: Proximity and ambient light sensing (ALS) module," Datasheet DocID026171, Rev. 7, Mar. 2016. Available: https://www.st.com/resource/en/datasheet/vl6180x.pdf

[6] STMicroelectronics, "VL53L7CX — Time-of-Flight 8x8 multizone ranging sensor with 90° FoV," Datasheet, 2024. Available: https://www.st.com/resource/en/datasheet/vl53l7cx.pdf

[7] Amazon, "VL53L7CX 8x8 64-pixel ToF distance sensor breakout (ASIN B0FS77NZRC)," Product listing. Available: https://www.amazon.com/Distance-VL53L7CX-64-Pixel-Compatible-Raspberry/dp/B0FS77NZRC

[8] CEVA, Inc., "BNO080/BNO085 Datasheet," Doc. 1000-3927, Rev. 1.17, Jul. 2023. Available: https://www.ceva-ip.com/wp-content/uploads/BNO080_085-Datasheet.pdf

[9] NXP Semiconductors, "UM10204: I2C-bus specification and user manual," Rev. 7.0, Oct. 2021. Available: https://www.nxp.com/docs/en/user-guide/UM10204.pdf

[10] IEC 60825-1:2014, "Safety of laser products — Part 1: Equipment classification and requirements," IEC, 2014.

[11] J. Borenstein and L. Feng, "UMBmark: A benchmark test for measuring odometry errors in mobile robots," in Proc. SPIE Mobile Robots X, 1995.

[12] ST Community, "How does a VL53L0X react with multiple targets in FoV?" Available: https://community.st.com/t5/imaging-sensors/how-does-a-vl53l0x-react-with-multiple-targets-in-fov/m-p/83368

[13] STMicroelectronics, "AN4545: VL6180X basic ranging application note," DocID026571, Rev. 1, Jun. 2014. Available: https://www.pololu.com/file/0J962/AN4545.pdf

[14] IEEE, "IEEE Code of Ethics," IEEE Policies, Sec. 7.8. Available: https://www.ieee.org/about/corporate/governance/p7-8.html

[15] Team 1, "Master Controller Detailed Design," Internal document, Nov. 2026.

[16] STMicroelectronics, "UM3038: A guide to using the VL53L7CX multizone Time-of-Flight ranging sensor with 90° FoV," User manual, Rev. 2, Sep. 2022. Available: https://www.st.com/en/embedded-software/stsw-img036.html

[17] Valencia College IEEE Student Branch, "IEEE SoutheastCon 2027 Hardware Competition Arena Build Guide," Jun. 2026. Available: https://ieeesoutheastcon.org/wp-content/uploads/sites/755/SEC-2027-Arena-Build-Guide.pdf
