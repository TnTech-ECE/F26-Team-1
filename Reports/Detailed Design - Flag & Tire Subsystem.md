# Flag Raising & Tire-Changing Actuators — Detailed Design

Author: Matthew Evans

## 1. Function of the Subsystem

The actuator subsystem provides the controlled mechanical motion necessary to complete the flag-raising and tire-exchange portions of the race. It includes three functional elements: a servo-operated flag, a servo-operated tire release gate, and a motorized scoop for picking up the pit stop tire. The master controller determines when each mechanism may operate based on race progress, pit assignment, navigation status, and system safety conditions. The mechanisms do not make independent navigation decisions.

The flag mechanism remains stowed during the initial portion of the race and raises the Tennessee Tech flag during lap three. The pit-stop mechanism carries the preloaded red spare tire, releases it in the assigned pit box after lap one or two, then collects a different blue spare tire, and keeps the new tire through the finish line. The pit box is identified by the AprilTag read by the vision subsystem [A2, Sec. 3.1, Sec. 3.6, Apps. D and G].

The two tasks directly account for 90 points in the competition: 25 for flag raising, 25 for depositing the red tire in the assigned pit box, and 40 for collecting and retaining the blue tire from that box. An exchange at an incorrect pit box earns reduced credit (12 and 20 points, respectively). The blue-tire pickup credit is lost if the tire is dropped before crossing the finish line. Failure to complete either task therefore affects the team’s competitive standing. A jam, unintended movement, or protruding mechanism could also interfere with navigation, damage the field, or cause an inspection or safety violation.

The principal stakeholders are the Tennessee Tech ECE department, capstone instructor, and the student team. The ECE team is responsible for actuator commands, electrical interfaces, control behavior, and electrical verification. The ME team is responsible for the geometry, mounting, load paths, retention, and mechanical clearance. Both teams must agree on dimensions, operating loads, travel limits, and fault behavior before integration.

## 2. Specifications and Constraints

### 2.1 Functional and performance specifications

The following are proposed subsystem requirements. These requirements are preliminary criteria, not values mandated by the competition or an industrial standard. Any changes to these requirements, acceptance criteria, or the subsystem must be authorized by the team and recorded in the design revision. ACT-09 is derived from an industrial standard and a competition safety rule; the risk assessment in Section 10.4 documents its application.

| ID | Requirement | Basis/verification |
| --- | --- | --- |
| ACT-01 | The flag shall remain stowed until the master controller authorizes deployment during lap three. | GM2 Sec. 3.1 and 3.6 [A2]; simulated lap sequences and practice runs. |
| ACT-02 | The flag shall reach its deployed position and remain visibly raised through the finish. | GM2 scoring [A2]; visual inspection/video and repeated operation. |
| ACT-03 | The mechanism shall release the preloaded red tire in the assigned pit box after lap one or two and before acquiring the blue tire. | GM2 App. G [A2]; video and scored practice runs. |
| ACT-04 | The scoop shall acquire a different blue tire and retain it through the finish line. | GM2 App. G [A2]; observe the acquired tire and inspect retention after each run. |
| ACT-05 | The mechanism shall accommodate the relevant field/game-element positional variation of ±25.4 mm. | GM2 G02 [A2]; trial pickups with representative offsets and tire orientations. |
| ACT-06 | The complete actuator exchange should be accomplished within a preliminary 10 s allocation, including navigation handshakes. | Team target; timed pit sequences, adjusted after navigation timing is known. |
| ACT-07 | Flag deployment should complete within 1 s of a valid command. | Team target; timestamped command and video/position feedback. |
| ACT-08 | Each mechanism should complete its intended function in at least 9 of 10 controlled trials before full-robot integration. | Team target; separate recorded success counts for flag, release, pickup and retention. |
| ACT-09 | A fault or emergency stop shall inhibit further actuator commands and shall not permit automatic restart after reset. | GM1 R04 [A1]; ISO 13850:2015 Sec. 4.1.1.2 [A4]; supervised fault-response verification. |
| ACT-10 | The master controller shall receive completion or fault status for each commanded task; an issued command alone shall not be counted as proof of mechanical success. | Team interface requirement; software simulation and sensor/visual confirmation. |
| ACT-11 | Actuator software shall operate without blocking navigation and the rest of the master controller’s control loop. | Team requirement; software review and timing tests. |

### 2.2 Physical, electrical and safety constraints

The robot’s legal starting size is 12 × 12 × 12 inches; the team specifies a tighter 11.75 in envelope. The red tire is also to be accommodated in the team’s chosen starting configuration. Expansion after the match begins is permitted under GM1 R01; the robot must remain within the field action envelope. The robot must also satisfy the competition minimum footprint and 12 kg mass limit; the team target is 11 kg maximum [A1, R01–R02; A2, S01–S02, App. G].

GM1 R16 restricts distribution voltage to 30 V or less and requires suitably rated conductors. The proposed servo interface uses the team’s regulated 5 V branch and 3.3 V control logic. The scoop driver supply and current requirements remain dependent on the selected motor and driver [A1; A3].

Mechanical travel and clearance must be reviewed against the chassis, wheels, sensor field of view, flag, pit walls, and carried game elements. The scoop must not launch a tire, damage the field, or reach beyond the field perimeter [A1, R11–R12; A2, S01–S03].

The current team document contains both a 500 ms actuator-power-removal requirement (RS-6) and a 50 ms power-section target. For this draft, 500 ms is the existing formal team criterion and 50 ms is a possible tighter design target subject to agreement and verification. Neither number is a fixed limit specified by ISO 13850. Physical cessation of motion must be evaluated separately from electrical power removal.

The pit sequence assumes the proposal’s existing minimum two-second dwell as a conservative team behavior. The finalized GM2 Rev. 3 Appendix G does not explicitly state that dwell requirement; confirm with the competition committee before treating it as a scoring rule.

## 3. Overview of Proposed Solution

### 3.1 Flag-raising system

A positional MG996R-class servo is the current candidate, and it will rotate a lightweight flag arm between stowed and deployed positions. A bracket attaches the servo to the chassis, and a short linkage or servo horn connects the output to the flag arm. The exact linkage configuration is subject to mechanical design approval. The flag will be positioned so that it does not obstruct the camera, interfere with the drivetrain, or extend outside the allowable starting configuration. A position-confirmation sensor is proposed where practical. A servo command is not equivalent to verified flag deployment.

This servo was chosen because it includes internal position control and is compatible with the team’s existing PCA9685 PWM controller. Using a separate solenoid with spring/latch or a DC gearmotor would introduce additional actuation or feedback hardware, so we decided against that. The system should support the flag mechanically in its raised position where practical instead of forcing the servo to hold against a hard stop. Commanded travel will be set inside the verified mechanical range, not at a continuous stall condition.

### 3.2 Tire-exchange system 

The tire-changing system consists of two independent mechanical functions. A dedicated cradle holds the preloaded red tire, and a servo-controlled gate releases it under gravity when the robot is positioned correctly. The red tire is deposited before the blue tire is acquired. The release mechanism is designed to avoid forceful ejection.

The blue tire is collected by a shallow front-mounted inclined ramp with low side guides and a retaining feature. The wider entrance is intended to reduce the need for precise camera alignment compared with a claw. The scoop may be rotated between stored, collection, and carrying configurations by a motorized mechanism. The proposed electrical design assumes the stepper motor and driver allocation already present in the team’s BOM. A reference/home sensor and a tire-presence sensor are proposed to help establish position and verify successful collection. A mechanical retention feature must prevent the tire from rolling or sliding out when the robot turns, accelerates, or loses actuator power.

The slope itself does not guarantee that a tire will climb it: this depends on tire orientation, friction, approach geometry, and the intake mechanism. Collection trials with the official tire replica will determine whether the inclined ramp is sufficient or whether the mechanical team needs a guided intake/retainer or other approved change. The final geometry and motor selection are not yet verified.

## 4. Interface with Other Subsystems

The current team architecture uses a Teensy-class master controller and a PWM controller [A3, A5–A6]. The flag servo and red-tire gate can use separate PWM channels. The scoop is provisionally assigned a step/direction motor-driver interface. The master controller remains responsible for navigation, pit localization, lap counting, race timing, and stopping the robot. The actuator module owns its position commands, task state, timeouts, and status reporting.

| Interface | Direction | Type / proposed allocation | Purpose |
| --- | --- | --- | --- |
| `race_active`, `current_lap` | Master → actuator software | Software state | Authorize flag deployment only on lap three. |
| `pit_authorized`, `assigned_pit_id` | Master → actuator software | Software state | Permit a single exchange after lap one or two in the correct pit area. |
| `drop_aligned` | Navigation → actuator software | Software event | Confirm positioning for red-tire release. |
| `pickup_aligned` | Navigation → actuator software | Software event | Confirm robot is ready for collection. |
| `FLAG_PWM` | PCA9685 → flag servo | PWM, proposed channel 0 | Command calibrated flag position. |
| `RED_GATE_PWM` | PCA9685 → gate servo | PWM, proposed channel 1 | Command hold or release position. |
| `SCOOP_CMD` | Master → motor driver | Step/direction/enable, provisional | Command scoop travel using the final selected driver. |
| `SCOOP_HOME`, `SCOOP_LIMIT` | Position sensors → master | Digital inputs, provisional | Establish position and report travel limit. |
| `BLUE_PRESENT`, `FLAG_POSITION` | Sensors → master | Digital or other compatible input, provisional | Confirm successful acquisition/deployment. |
| `ACTUATOR_STATUS` | Actuator software → master | Enum / event | Report IDLE, BUSY, COMPLETE, or FAULT. |
| `ESTOP_ACTIVE`, `FAULT` | Safety/power interface → actuator software | Status input | Inhibit new commands; latch fault until authorized recovery. |
| `5V_SERVO`, logic reference | Power subsystem → actuator subsystem | Regulated power / reference | Supply servo loads and compatible control interface. |

**Electrical interface considerations:** The PWM signals our controller generates; it does not supply servo motor current. The servo-power branch, motor driver, connectors, and conductors are subject to the team’s power-subsystem verification. Final pin assignments, address allocation, driver logic compatibility, and sensor polarity must be documented in the electrical interconnect design. The Teensy 4.1 uses 3.3 V I/O [A5]. Final wiring and power integration require review by the electrical team and supervising faculty.

### 4.1 Software architecture

The actuator software should use a non-blocking state machine updated from the master-control loop. A one-time deployment flag prevents multiple flag commands during lap three. A separate tire-exchange state tracks whether the red tire has been released and whether blue-tire pickup has been confirmed. The completion event is emitted only when the relevant evidence is available, not after a fixed delay alone. A timeout or inconsistent sensor signal produces a fault or incomplete-task status; the robot’s master controller decides whether to abandon the task and resume the race safely.

The following pseudocode specifies logical behavior, not hardware-ready firmware or a safety-rated control function:

```text
update_actuators(race_state, navigation_state, sensor_state):
    if safety_stop_or_fault:
        inhibit actuator requests
        report FAULT
        return

    if race_active and current_lap == 3 and flag_state == STOWED:
        request flag deployment once
        flag_state = DEPLOYING
    if flag_state == DEPLOYING:
        if deployment_confirmed: flag_state = RAISED
        else if deadline_exceeded: report flag FAULT

    update pit exchange state using the navigation and sensor handshakes
    publish current actuator status to master control
```

The independent hardware emergency-stop function is not replaced by software. Resetting an E-stop does not issue any new motion command. Recovery must require an intentional authorized restart outside normal match operation and verification that the mechanism is in a known state. The master controller must also prevent actuator motion following race completion or the match deadline.

### 4.2 Privacy and Licensing

The actuator subsystem does not need to collect, transmit, or store personally identifying information. The associated vision subsystem processes the arena AprilTag and, where needed, the blue tire location. Only task-relevant data such as pit ID, object location, and confirmation status should be passed to actuator logic. Diagnostic logs should consist of timestamps, subsystem states, command results, and fault codes. Images of competitors or spectators are unnecessary for actuator operation and should not be stored or transmitted by default. Competition autonomy also excludes external commands during the match [A1–A2].

The proposed PCA9685 software library from Adafruit is distributed under a BSD license; the team must retain the license and copyright notice when redistributing covered code [A7]. Any third-party dependencies, drivers, CAD models, or example code should be recorded with their version, source, and license. The team should select an appropriate license for its own original firmware and CAD assets in consultation with the department and repository maintainers rather than relying on whether public GitHub repositories grant unrestricted reuse. Use the official game-element STL and university logo in accordance with their respective permissions. The generated CAD illustration is an original conceptual visualization, not evidence of a manufactured prototype; the companion model files are simplified original concept geometry and should be labeled accordingly.

## 5. 3D Model of Custom Mechanical Components

*FULL ROBOT 3D FILE FROM ME TEAM HERE*

*Figure 1.*

The proposed ramp is a nearly flat inclined surface with a low leading edge and shallow side guides. Its upper end incorporates a backstop. The ramp concept is intended to be positioned at the front of the robot; actual pivot, actuator coupling, and tire-retention geometry will be developed jointly by the ME and ECE teams. A separate red-tire gate is not shown in the concept illustration.

The preliminary parametric model uses a 150 mm nominal width, 110 mm horizontal run, 30 mm rise, 3 mm nominal surface thickness, 8 mm side guides, and 18 mm rear stop. These are illustrative starting dimensions, not requirements or measured competition-tire dimensions. The 150 mm width must be checked against the official STL and the full robot envelope. The flag mockup shows a generic mounting base, servo envelope, upright flag arm, and flag. It does not model a working linkage or include final mounting-hole geometry.

*3D SLOPE MODEL FROM ME TEAM HERE*

*Figure 2.*

<!-- Insert Flag concept illustration here. -->

*Figure 3. Rough idea of the flag that is to be raised*

**Companion CAD files:**

<!-- Add companion CAD file links here. -->

## 6. Buildable Schematic and Construction Documentation

### 6.1 Preliminary electrical interconnect drawing

The following interface-level drawing establishes the division of functions between the master controller, shared PWM controller, actuators, position sensors and power/safety subsystem. Reference designators are provisional and correspond to the BOM below.

<!-- Insert Electrical interconnect drawing here. -->

*Figure 4. Provisional interconnect architecture. Power distribution, return paths, protection, connectors and device-level schematics.*

The final electrical schematic shall be approved by the PCB and power subsystem owners and supervising faculty. It identifies the exact motor and driver, all connector and pin assignments, signal levels, sensor types and polarity, power-domain limits, protection and reference designators. All component and connector ratings and values shall be derived from the final parts and the power team’s verified load analysis. The complete schematic must also show how the independent emergency-stop system affects every actuator and how the controller prevents unintended restart.

### 6.2 Construction and integration sequence

1. Obtain the official tire STL and confirm tire geometry, material, mass and representative orientations with the ME team. Agree on the starting envelope and the chassis mounting interfaces.
2. Release the dimensioned flag bracket, gate/cradle, ramp and retention geometry after a joint clearance, load and risk review. The current STL files are packaging concepts only.
3. Confirm the actuator, sensor and driver selections and obtain the approved electrical schematic, power allocation and connector/pin schedule. Reconcile the BOM with the team budget.
4. Assemble the approved mechanical parts and perform an unpowered fit and travel inspection, including clearance around the wheels and sensors, accessible moving joints and tire retention. Correct interference before proceeding.
5. Validate state transitions and fault behavior in software simulation. The ECE/ME team and faculty supervisor shall review the assembled electrical system before powered integration.
6. Conduct the supervised subsystem verification described in Section 10. Record the actual measurements and acceptance results. Release the subsystem for complete-robot testing only after the required criteria are satisfied.

## 7. Printed Circuit Board Layout

The actuator subsystem is currently planned to use the shared PWM controller and a separate motor-driver module rather than an independently designed actuator PCB. The team proposal assigns PCB and electrical interconnect design to the PCB subsystem owner. Consequently, a separate actuator PCB layout is not currently justified; the actuator connections must instead be incorporated into the shared robot PCB design and referenced here. A product photo or invented board rendering would not constitute a manufacturable layout.

The PCB owner shall confirm the connector assignments for M1–M3, U2–U3 and SW1–SW5; document electrical ratings and protection; and provide the released PCB schematic, layout and design-rule-check evidence for the complete robot. The actual board layout, manufacturing files and revision identifier remain pending. If a separate actuator interface board is ultimately required, its layout and corresponding component-level BOM must be added before detailed-design approval.

## 8. Flowchart

The actuator subsystem operates using a non-blocking state machine that communicates with the master controller. Each mechanism operates according to race progression, navigation status, sensor feedback, and system safety conditions.

### 8.1 Flag-Raising Control

The flag-raising mechanism remains stowed until the master controller determines that the robot has entered lap three. Once authorized, the servo deploys the flag and the actuator subsystem verifies successful deployment.

```mermaid
flowchart TD
    A([Start]) --> B[Determine Current Lap]
    B --> C{Safety Fault or E-Stop?}

    C -->|Yes| D[Inhibit Actuator Movement]
    D --> E([Report Fault])

    C -->|No| F{Race Active?}
    F -->|No| G([End Operation])

    F -->|Yes| H{Current Lap is 3?}
    H -->|No| B

    H -->|Yes| I{Flag Already Raised?}
    I -->|Yes| J([Maintain Raised Position])

    I -->|No| K[Command Flag Servo to Deploy]
    K --> L{Safety Fault or Match End?}

    L -->|Yes| D
    L -->|No| M{Deployment Confirmed?}

    M -->|Yes| N[Report Successful Deployment]
    N --> J

    M -->|No| O{Timeout Exceeded?}
    O -->|No| L
    O -->|Yes| D
```

*Figure 5. Flag-raising control flowchart.*

The flag deployment command is issued only once during lap three. Safety conditions and match status are monitored throughout operation. The mechanism remains raised through the finish line.

### 8.2 Tire-Changing Control

The tire-changing operation is divided into two stages: depositing the preloaded red tire and collecting the replacement blue tire.

#### Part 1 — Pit Authorization and Red-Tire Release

```mermaid
flowchart TD
    A([Start]) --> B[Determine Current Lap]
    B --> C{Safety Fault or E-Stop?}

    C -->|Yes| D[Inhibit Actuator Movement]
    D --> E([Report Fault])

    C -->|No| F{Race Active?}
    F -->|No| G([End Operation])

    F -->|Yes| H{Pit Stop Authorized?}
    H -->|No| B

    H -->|Yes| I{Tire Exchange Already Completed?}
    I -->|Yes| G

    I -->|No| J[Receive Assigned Pit ID]
    J --> K[Identify Pit Box Using AprilTag]

    K --> L{Correct Pit Box?}
    L -->|No| M[Report Incorrect Pit Location]
    M --> N([Return Control to Master])

    L -->|Yes| O{Drop Position Confirmed?}
    O -->|No| P[Wait for Navigation Alignment]
    P --> Q{Timeout or Safety Fault?}

    Q -->|Yes| D
    Q -->|No| O

    O -->|Yes| R[Command Red-Tire Release Gate]
    R --> S{Safety Fault or Match End?}

    S -->|Yes| D
    S -->|No| T{Red Tire Released?}

    T -->|No| U{Timeout Exceeded?}
    U -->|No| S
    U -->|Yes| D

    T -->|Yes| V[Report Successful Red-Tire Deposit]
    V --> W([Proceed to Part 2])
```

*Figure 6. Pit authorization and red-tire release control flowchart.*

The master controller authorizes the pit stop after lap one or two. The red tire is released only after the assigned pit box and the robot's alignment have been confirmed.

#### Part 2 — Blue-Tire Collection and Retention

```mermaid
flowchart TD
    A([Start Part 2]) --> B{Red-Tire Release Confirmed?}

    B -->|No| C([Report Incomplete Exchange])
    B -->|Yes| D{Safety Fault or E-Stop?}

    D -->|Yes| E[Inhibit Actuator Movement]
    E --> F([Report Fault])

    D -->|No| G{Race Active?}
    G -->|No| H([End Operation])

    G -->|Yes| I[Locate Blue Tire]
    I --> J{Pickup Alignment Confirmed?}

    J -->|No| K[Wait for Navigation Alignment]
    K --> L{Timeout or Safety Fault?}

    L -->|Yes| E
    L -->|No| J

    J -->|Yes| M[Command Scoop to Collection Position]
    M --> N[Coordinate Tire Collection with Master Controller]

    N --> O{Safety Fault or Match End?}
    O -->|Yes| E

    O -->|No| P{Blue Tire Detected?}
    P -->|No| Q{Timeout Exceeded?}

    Q -->|No| O
    Q -->|Yes| E

    P -->|Yes| R[Command Scoop to Carrying Position]
    R --> S{Tire Retention Confirmed?}

    S -->|No| E
    S -->|Yes| T[Report Successful Tire Exchange]

    T --> U[Return Control to Master Controller]
    U --> V[Monitor Tire Retention]

    V --> W{Safety Fault?}
    W -->|Yes| E

    W -->|No| X{Tire Still Present?}
    X -->|No| Y([Report Tire Loss])

    X -->|Yes| Z{Finish Line Crossed?}
    Z -->|Yes| AA([Task Complete])
    Z -->|No| AB{Race Active?}
    AB -->|Yes| V
    AB -->|No| H
```

*Figure 7. Blue-tire collection and retention control flowchart.*

After the red tire has been deposited, the scoop collects the replacement blue tire and moves into its carrying configuration. The replacement tire must remain secured until the robot crosses the finish line.

### 8.3 Safety and Fault Handling

All actuator operations are subject to the following safety conditions:

- Emergency-stop monitoring.
- Actuator movement timeouts.
- Mechanical travel limits.
- Race authorization and match deadlines.
- Position and tire-presence verification.
- Prevention of unintended or repeated actuator commands.
- Prevention of automatic restart following an emergency stop.

Safety conditions are evaluated continuously, including during alignment, actuator movement, and tire retention. The independent hardware emergency-stop function remains separate from the software control logic.

No unbounded retries are permitted. If an actuator fails to complete its assigned operation, the fault is reported to the master controller, which determines whether the task can be safely abandoned.

Resetting a fault or emergency stop shall not automatically initiate actuator movement.


## 9. BOM

The following is a preliminary procurement BOM, with provisional reference designators matching Figure A4. This is a rough estimate of what might need to be bought and is subject to change. Costs marked allowance are the existing team estimates or placeholders, not verified quotes.

| Ref. | Component | Manufacturer | Mfr. part no. | Distributor | Distributor part no. | Qty. | Unit USD | Ext. USD | Purchasing URL / status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M1 | Positional flag servo | TowerPro (candidate) | MG996R | SpeedDemon RC | 1294 | 1 | 14.95 | 14.95 | Listing |
| M2 | Positional red-tire gate servo | TowerPro (candidate) | MG996R | SpeedDemon RC | 1294 | 1 | 14.95 | 14.95 | Listing |
| M3, U3 | Scoop motor and compatible driver | TBD | TBD | TBD | TBD | 1 set | 15.00\* | 15.00\* | Pending measured load and actuator selection |
| SW1–SW2 | Scoop home and travel sensing | TBD | TBD | TBD | TBD | 2 | 2.50\* | 5.00\* | Pending approved sensor type and geometry |
| SW3–SW5 | Red release, blue presence and flag position sensing | TBD | TBD | TBD | TBD | 3 | — | 5.00\* | Group allowance; revise after selection |
| ME1 | Custom inclined ramp, guides and retaining feature | Team fabricated | TBD drawing | TBD | N/A | 1 set | — | 8.00\* | Material and fabrication allowance |
| ME2 | Red-tire cradle and release gate | Team fabricated | TBD drawing | TBD | N/A | 1 set | — | 4.00\* | Material and fabrication allowance |
| ME3 | Flag bracket, linkage, flag and mounting hardware | Team fabricated / TBD | TBD drawing | TBD | N/A | 1 set | — | 8.00\* | Material and hardware allowance |
| U2 | Shared PCA9685 servo PWM module | Adafruit (candidate) | 815 | Adafruit | 815 | 1 shared | 14.95 | 0.00 | Listing; allocated elsewhere |
| U1 | Shared master controller | PJRC (team candidate) | Teensy 4.1 | TBD | TBD | 1 shared | — | 0.00 | Manufacturer; allocated elsewhere |
| J1–Jn | Wiring, connectors and protected power distribution | TBD | TBD | TBD | TBD | Shared | — | 0.00 | Final count and ratings in PCB/power BOM |
|  | **Estimated incremental total** |  |  |  |  |  |  | **74.90** | Excludes shared hardware, tax, shipping and any unpriced changes |

The $74.90 figure is a planning estimate, not a complete quoted procurement total.

## 10. Analysis

### 10.1 Flag Servo Torque

The gravitational moment is greatest when a simple flag arm is approximately horizontal. For a direct-drive concept with the equivalent moving mass *m* and its center of mass at distance *r* from the pivot:

**τ<sub>g</sub> = mgr**

For an illustrative moving assembly of 0.060 kg and center-of-mass radius of 0.080 m:

**τ<sub>g</sub> = (0.060)(9.81)(0.080) = 0.0471 N·m**

Assuming an additional 0.020 N·m allowance for linkage friction and a preliminary design factor of 2:

**τ<sub>design</sub> = 2(0.0471 + 0.020) = 0.134 N·m**

TowerPro lists a nominal stall torque of 9.4 kgf·cm at 4.8 V for the MG996R [A8], approximately 0.922 N·m. The illustrative load is below that published stall value, but stall torque is not a continuous allowable torque rating.

This calculation is only a first-pass screening of the candidate. Actual flag mass, center of mass, linkage moment arm, acceleration, friction, available voltage, servo duty cycle and temperature must be evaluated using the final purchased servo. Final acceptance requires reliable deployment without binding or prolonged stall.

### 10.2 Inclined Scoop Geometry and Pickup Behavior

Using the nominal concept-model rise of 30 mm and horizontal run of 110 mm, the ramp angle is:

**θ = tan<sup>−1</sup>(h/L)**

**θ = tan<sup>−1</sup>(30/110) ≈ 15.3°**

For a simple sliding-object model, the idealized force parallel to the ramp is:

**F = mg(sin θ + μ cos θ)**

For illustration only, if a tire replica had mass 0.050 kg and an effective sliding-friction coefficient of 0.50, the estimated force would be approximately 0.366 N.

The actual TPU tire may roll, slide, deform, rotate or catch at the leading edge; its orientation and friction are not known. This model cannot demonstrate collection feasibility or determine scoop motor torque.

The ME team should use measured tire geometry and mass plus the actual pivot/linkage moment arms to establish the actuator's required travel and load. The ramp must also be evaluated for pickup tolerance, wheel clearance, secure retention, and stability of the complete robot.

A useful lateral-tolerance screening relationship is:

**W<sub>opening</sub> ≥ W<sub>tire,projected</sub> + 2e<sub>lat</sub> + c**

Where:

- **W<sub>opening</sub>:** Width of the scoop opening.
- **W<sub>tire,projected</sub>:** Projected tire width.
- **e<sub>lat</sub>:** Target lateral positioning error.
- **c:** Allowance for clearance and manufacturing variation.

For the field tolerance of ±25.4 mm, the opening needs at least 50.8 mm additional lateral width before adding any separate clearance.

Navigation error and game-element variation must be combined appropriately during verification; a wide ramp alone does not guarantee successful pickup. The 150 mm concept width is not yet an approved dimension.

### 10.3 Electrical and timing analysis

The selected PCA9685 has 16 channels and 12-bit PWM resolution, with a programmable frequency shared by its outputs [A6]. At a nominal 50 Hz servo frame period of 20 ms, one PWM count corresponds to approximately 4.88 microseconds. The flag and gate position commands can therefore be represented as calibrated pulse widths. Actual servo travel must be measured; generic pulse endpoints are not final values.

Servo and scoop loads are part of the power subsystem’s combined current budget. The team must verify that its 5 V rail remains within the actual connected devices’ ratings under representative operation, and that the selected motor driver and distribution branch are compatible with the battery and motor. Staggering independent actuator actions where the race permits can reduce simultaneous peak demand. No unmeasured current or converter rating is treated as demonstrated capacity.

The race allows 180 s, with a bonus for finishing in less than 165 s [A2]. The preliminary 10 s tire-exchange allocation is intended to leave more time for three laps and final parking. Actual times for alignment, drop, pickup, retention, and travel will be measured separately so the master-control team can revise this allocation. Fault and retry limits must fit the remaining match time.

### 10.4 Standards-driven risk analysis and verification

ISO 12100:2010 Secs. 5.4–5.6 provide a structured process for identifying, estimating, and evaluating hazards; Sec. 6 describes risk reduction [A9]. This project applies those principles as design guidance, not as a claim of formal certification. The initial qualitative actuator risk assessment is summarized below. A formal severity/likelihood evaluation and residual-risk acceptance will be completed with the mechanical team and faculty supervisor before powered testing.

**Flag linkage:** Unexpected movement, binding or access to moving joints may create pinch or interference hazards. The design will prioritize geometry and clearance, mechanically bounded travel, and protection of accessible moving joints. Software travel limits are supplementary. Verification includes review of the actual movement envelope, inspection of pinch-point protection, and documented results from supervised operation.

**Tire scoop and release gate:** Movement near the chassis or floor can introduce pinch points, jamming, game-element loss, or field contact. The design will prioritize a smooth ramp, non-damaging edges, bounded travel, guarded movement where needed, and mechanically secure retention. Verification includes clearance inspection and representative pickup and retention trials with the official tire replica.

**Unexpected restart:** ISO 13850:2015 Sec. 4.1.1.2 requires deliberate reset and prevents restart merely as a consequence of resetting the emergency-stop function [A4]. The actuator module therefore inhibits motion requests on fault/E-stop and does not automatically resume an interrupted operation. The independent hardware stop and the software response must both be reviewed. Supervised verification will document removal of actuator power against RS-6, actual cessation of movement, safe behavior of the flag and retained tire after power loss, and no unintended motion after reset. The emergency stop is supplementary protection, not a substitute for safe mechanical design.

**Electrical loading and thermal behavior:** GM1 R14–R16 require a safe electrical implementation within the competition limits [A1]. Driver, servo, connectors, insulation and power-distribution ratings will be checked against actual component documentation and the measured operating load. Acceptance depends on the completed power-team test records rather than simply listing nominal component ratings.

### 10.5 Verification plan

All physical tests are planned for a faculty-supervised, controlled engineering test setup. No test is claimed completed at this design stage. A test log will be created.

| Test | Requirements | Method and proposed acceptance criterion |
| --- | --- | --- |
| Flag deployment logic | ACT-01, ACT-09, ACT-10 | Simulate laps 1–3, repeated update calls, fault, and match end. No early or duplicate deployment; correct status/fault response. |
| Flag mechanical function | ACT-02, ACT-07, ACT-08 | Record ten supervised trials; at least nine reach the intended raised state, with deployment within the proposed 1 s target and no binding/interference. |
| Red-tire release | ACT-03, ACT-08 | Ten representative trials in assigned pit geometry; at least nine successful deposits, with no launch or field damage. |
| Blue tire acquisition | ACT-04, ACT-05, ACT-08 | Ten representative trials covering centered and offset tire positions, including ±25.4 mm variation and plausible tire orientations; at least nine successful pickups. |
| Tire retention | ACT-04, ACT-08 | Use practice race trajectories; verify the acquired tire remains held through the finish in at least nine of ten trials. |
| Pit duration | ACT-06 | Record full exchange including navigation handshakes; compare with preliminary 10 s target and remaining race-time budget. |
| Emergency stop / restart | ACT-09, RS-6 | Faculty-supervised verification of hardware stop, actual motion cessation, power-loss retention behavior, and reset without unintended movement. Compare measured shutdown with agreed RS-6 limit. |
| Interface & control timing | ACT-10, ACT-11 | Software-in-the-loop testing of normal handshakes, missing sensor events, timeouts and invalid commands; verify status accuracy and continued master-loop execution. |
| Mechanical envelope | GM1 R01–R02, GM2 S01–S03 | Inspect assembled robot in stowed and deployed configurations against sizing, mass, clearance and field action-envelope requirements. |
| Electrical compatibility | GM1 R14–R16 | Review actual device ratings and power-team measurement records; confirm suitable operating limits and safe electrical integration. |

The subsystem reliability targets are initial engineering goals and do not override mandatory safety or competition rules. Final integrated performance must also be evaluated using the team’s randomized full-race practice runs.

## 11. Justification of Design Decisions

The servo was selected over the solenoid-and-spring and DC-gearmotor options because it offers compact positional control, simpler firmware, and direct compatibility with the existing PWM/5 V architecture. This reduces the number of new interfaces and simplifies independent subsystem testing. Torque, range, and holding behavior remain subject to validation.

The inclined motorized scoop was selected over the servo claw because its wider entrance offers greater tolerance to tire position and robot alignment. It shifts some complexity from image processing and precise localization to mechanical geometry and retention. Although the scoop may require additional mechanical space, motor control, and cost, the potential improvement in pickup reliability justifies evaluating the design. The separate red-tire gate allows the deposit and pickup functions to be tested independently and supports the sequence in GM2 Appendix G. The final decision to use the particular ramp geometry and stepper motor is conditional on successful collection, safe operation, and integration testing; the exact parts have not yet been finalized.

### Final Words

Most, if not all, items in this paper are subject to change if the team or professors deem it necessary for better functionality of the robot.

## 12. References

These are local section reference identifiers. Merge/deduplicate them with the team’s existing IEEE-numbered bibliography before submission; do not overwrite existing reference numbers.

- [A1] IEEE, SoutheastCon 2027 Hardware Competition: Stock Car Race — Game Manual 1, Rev. 3.0, Oct. 9, 2026, provided team copy, especially Sec. 5.2 and Appendix A.

- [A2] IEEE, SoutheastCon 2027 Hardware Competition: Stock Car Race — Game Manual 2, Rev. 3.0, Oct. 9, 2026, provided team copy, especially Secs. 3.1, 3.5, 3.6, Appendices D and G.
- [A3] Tennessee Tech University Capstone Team 1, Fall 2026 Midterm Design Document: Project Proposal & Conceptual Design, team Markdown copy dated Nov. 6, 2026, internal project document.
- [A4] ISO, ISO 13850:2015, Safety of machinery — Emergency stop function — Principles for design, 2015.
- [A5] PJRC, “Teensy 4.1,” product and technical documentation. [Online]. Available: https://www.pjrc.com/store/teensy41.html.
- [A6] NXP Semiconductors, PCA9685: 16-channel, 12-bit PWM Fm+ I²C-bus LED controller, Rev. 4, Apr. 16, 2015.
- [A7] Adafruit Industries, “Adafruit PCA9685 PWM Servo Driver Library,” BSD license.
- [A8] TowerPro, “MG996R,” product specifications. [Online]. Available: https://towerpro.com.tw/product/mg996r/.
- [A9] ISO, ISO 12100:2010, Safety of machinery — General principles for design — Risk assessment and risk reduction, 2010.
- [A10] SpeedDemon RC, “TowerPro MG996R Servo,” distributor part 1294, listed price $14.95. Accessed Nov. 29, 2026. [Online]. Available: https://speeddemonrc.net/towerpro-mg996r-servo-25t-11kg-016sec-55g-mg996r.html.
- [A11] Adafruit Industries, “16-Channel 12-bit PWM/Servo Driver — I2C interface — PCA9685,” product 815, listed price $14.95. Accessed Nov. 29, 2026. [Online]. Available: https://www.adafruit.com/product/815.
