# Detailed Design - PCB Design & Motor Control

December 4th, 2026
Author: Ty Ahrens

## Part 1 - PCB Design

### Function of the Subsystem

The carrier PCB is the board every other electrical part plug into, and it distributes battery power safely to the motor drivers and the logic.

The NUCLEO-H753ZI master controller plugs into the board through its ST morpho headers. The board takes battery power in through a single connector and fuse, feeds it to the motor drivers and the 5 V converter, clamps every motor with flyback diodes, mounts the 5 V buck converter, and breaks every MCU signal out to a keyed, labeled connector. Every electrical subsystem (vision, obstacle and boundary detection, actuators, power and motor control) connects to the robot through this board, so it is the physical form of the interfaces agreed in the conceptual design.

### Specifications and Constraints

The PCB inherits the robot-level constraints from the midterm document (RC-, OC-, RS- and IC- IDs) and adds its own measurable specifications (PCB- IDs). Each line names where it comes from.

#### Constraints

| ID | Constraint | Source and rationale |
| -- | -------- | ---------------------- |
| PC-1 | All power distribution on the PCB shall operate at 12 V or less, with every trace and connector rated for its load. | Game Manual 1 R16 (RC-12). The 3S LiPo peaks at 12.6 V, so the limit is met with margin; the trace and connector ratings are what must be designed. |
| PC-2 | The E-stop shall remove power from the robot within 500 ms, and releasing it shall not restart any motor until a START command is given. | GM1 R04 (RC-5, OC-6) and **ISO 13850:2015 Sec. 4.1.1.2** (standards constraint). The STOP switch sits in series with the battery lead, so pressing it removes all power; after it is released the firmware boots into DISABLED and waits for START (Part 2). |
| PC-3 | PCB copper for currents above 1A shall be sized by **IPC-2221** for a temperature rise of 20 °C or less. | Standards constraint. An undersized trace is a fire and burn hazard to the people handling the robot (IEEE Code of Ethics I.1). |
| PC-4 | The board and its connectors shall fit inside the 11.75 in starting cube alongside the battery, drivers and mechanisms. | RS-1. Proposed outline: 160 mm x 120 mm maximum, to be confirmed with the mechanical team. |
| PC-5 | The PCB shall provide overcurrent protection on the battery input. | IC-9, IEC 62133-2. The fuse rating itself is chosen by the power subsystem; the PCB provides the holder and copper for it. |
| PC-6 | Total cost of this subsystem shall stay within the \$1,200 robot budget. | OS-8. Socio-economic constraint: the budget is shared departmental money (D2 in the midterm). |

#### Specifications

| ID    | Specification                                                                                                                                                    | Verification                                        |
|-------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| PCB-1 | Every off-board connection shall use a keyed, polarized connector: JST GH 1.25 mm for signals, screw terminals or XT60/XT30 for power.                           | Inspection; reverse-insertion test on each harness. |
| PCB-2 | The Nucleo shall be powered from the board's 5V rail through 5V_EXT, and sensors from a separate buck converter from 12 V to 3.3 V with a max current of 800 mA. | Measure both rails under full sensor load.          |
| PCB-3 | Every PWM input to the motor drivers shall default to 0 % duty when the MCU is in reset or unprogrammed.                                                         | Scope the PWM nets while holding NRST low.          |
| PCB-4 | Battery voltage shall be measurable by the MCU with 0.1 V accuracy from 9 V to 16 V.                                                                             | Compare ADC reading against a DMM at 3 voltages.    |

### Overview of Proposed Solution

The carrier is a two-layer, 2 oz copper board that the Nucleo plugs into, built from five functional blocks:

1. **Battery input and E-stop.** The 3S LiPo's positive lead runs through the red STOP switch before it reaches the board's XT60 connector, then a blade fuse, onto the battery bus VBAT. Pressing STOP opens the battery line and removes power from everything. The XT60 is keyed so it cannot mate reversed, and a 16 V TVS diode clamps transients from motor braking. XT60 replaces the XT30 named in the conceptual design: XT30 is rated about 15 A continuously, and the bus is sized for 20 A until the actual motors' stall current is measured (Analysis).

2. **Motor power and flyback clamps.** VBAT runs straight to the three XT30 driver outputs; this driver-feed copper will be called VMOT on the board. Each motor's leads come back through the board on a screw terminal, where four Schottky diodes clamp both motor terminals to VMOT and ground. They catch inductive kickback before the drivers' own MOSFET body diodes must.

3. **Logic power.** VBAT also feeds the Volrantise 5 V / 15 A buck module (mounted on the board with screw terminals). 5 V goes to the Nucleo's 5V_EXT pin, the OpenMV, and the three servos. Another 12 V to 3.3 V buck converter makes a 3.3 V sensor rail so the sensors do not load the Nucleo's own regulator.

4. **Signals.** The Nucleo sits on two 2x35 female morpho sockets, which expose every MCU pin. Each peripheral gets its own JST GH connector, labeled on the silkscreen with its net name. Drive-motor PWM lines have 10 kohm pull-downs, so the drivers stay off while the MCU boots or resets.

5. **Sensing.** A 100 kohm / 22 kohm divider brings VBAT to an ADC pin for battery feedforward and the low-voltage cutoff.

Motor current only flows through the XT30 connectors and 5.08 mm screw terminals, never through the 1.25 mm signal connectors; each encoder's four wires (VCC, GND, A, B) come back on their own JST GH connector.

### Interface with Other Subsystems

Every subsystem's wiring lands on the carrier board. MCU pin numbers are in the team pinout; this table defines each physical connection the board provides.

| Interface                  | From -\> To                       | Connector                        | Signal / power                          | Notes                                                             |
|----------------------------|-----------------------------------|----------------------------------|-----------------------------------------|-------------------------------------------------------------------|
| Battery in                 | Battery -\> STOP switch -\> PCB   | XT60                             | 9.0-12.6 V, up to 20 A                  | STOP is in series with the battery's + lead; fuse F1 on the board |
| Driver power               | PCB -\> MDD10A \#1, \#2, \#3      | XT30 x 3                         | VMOT (= VBAT after F1), up to 15 A each | Removed when STOP is pressed                                      |
| Motor leads                | MDD10A outputs -\> PCB -\> motors | 4-pos 5.08 mm screw terminal x 5 | Motor A/B in from driver, out to motor  | Schottky flyback clamps on board                                  |
| 5 V buck module            | PCB \<-\> buck module             | 4-pos screw terminal             | VBAT in, 5 V out                        | Module mounts on standoffs                                        |
| Master controller          | PCB \<-\> Nucleo                  | 2 x morpho socket                | Every MCU pin; 5 V into 5V_EXT          | Nucleo JP2 set to 5V_EXT                                          |
| Battery voltage            | PCB -\> MCU                       | On-board divider                 | 0-2.9 V for 0-16 V                      | Used by motor control                                             |
| Driver control             | PCB -\> MDD10A \#1, \#2, \#3      | JST GH 5-pin                     | PWM, DIR x 2, GND                       | 10 kohm pull-downs on PWM                                         |
| Drive encoders             | Motors -\> PCB                    | JST GH 4-pin x 4                 | 3.3 V, GND, A, B                        | Pull-ups and 220 pF filters                                       |
| Sensors, vision, actuators | Other subsystems -\> PCB          | JST GH (4- to 11-pin)            | See pinout workbook                     | Silkscreen labels match net names                                 |
| Servo power                | PCB -\> flag and tire servos      | 2-pos screw terminal             | 5 V                                     | Separate from logic connectors                                    |

### Buildable Schematic - Nucleo Pin Connections

For this draft, the schematic covers every connection from a NUCLEO-H753ZI pin to the part it drives or reads, with the small parts placed in line on the carrier board. The power-side circuit (fuse, TVS, buck module, 3.3 V rail, motor flyback clamps) is described in the Overview and Analysis and will be drawn as its own sheet over winter break. The full connector pin numbering is in the pinout workbook.

**\[Schematic Goes Here\]**

| Nucleo pin  | Net (CubeMX label) | MCU function                    | Connects to (part)      | Part pin      | In-line parts on PCB                       |
|-------------|--------------------|---------------------------------|-------------------------|---------------|--------------------------------------------|
| PA6         | LF_MOTOR           | TIM3_CH1 PWM                    | MDD10A \#1              | PWM1          | 1 kohm series, 10 kohm pull-down           |
| PA13        | LF_DIR             | GPIO output                     | MDD10A \#1              | DIR1          | 1 kohm series                              |
| PA7         | RF_MOTOR           | TIM3_CH2 PWM                    | MDD10A \#1              | PWM2          | 1 kohm series, 10 kohm pull-down           |
| PA11        | RF_DIR             | GPIO output                     | MDD10A \#1              | DIR2          | 1 kohm series                              |
| PB0         | LB_MOTOR           | TIM3_CH3 PWM                    | MDD10A \#2              | PWM1          | 1 kohm series, 10 kohm pull-down           |
| PA12        | LB_DIR             | GPIO output                     | MDD10A \#2              | DIR1          | 1 kohm series                              |
| PB1         | RB_MOTOR           | TIM3_CH4 PWM                    | MDD10A \#2              | PWM2          | 1 kohm series, 10 kohm pull-down           |
| PA10        | RB_DIR             | GPIO output                     | MDD10A \#2              | DIR2          | 1 kohm series                              |
| PE9 / PE11  | LF_ENCODER_P / N   | TIM1 encoder mode               | LF motor encoder        | A / B         | 4.7 kohm pull-up, 220 pF to GND (each)     |
| PA5 / PB3   | RF_ENCODER_P / N   | TIM2 encoder mode               | RF motor encoder        | A / B         | 4.7 kohm pull-up, 220 pF to GND (each)     |
| PD12 / PD13 | LB_ENCODER_P / N   | TIM4 encoder mode               | LB motor encoder        | A / B         | 4.7 kohm pull-up, 220 pF to GND (each)     |
| PA0 / PA1   | RB_ENCODER_P / N   | TIM5 encoder mode               | RB motor encoder        | A / B         | 4.7 kohm pull-up, 220 pF to GND (each)     |
| PB14        | TIRE_MOTOR         | TIM12_CH1 PWM                   | MDD10A \#3              | PWM1          | 1 kohm series, 10 kohm pull-down           |
| PA9         | TIRE_DIR           | GPIO output                     | MDD10A \#3              | DIR1          | 1 kohm series                              |
| PC6         | FLAG_RAISE         | TIM8_CH1 PWM (servo)            | Flag servo              | Signal        | -                                          |
| PC7         | TIRE_ACT1          | TIM8_CH2 PWM (servo)            | Tire servo 1            | Signal        | -                                          |
| PC8         | TIRE_ACT2          | TIM8_CH3 PWM (servo)            | Tire servo 2            | Signal        | -                                          |
| PB10 / PB11 | CAM_TX / CAM_RX    | USART3                          | OpenMV camera           | UART RX / TX  | -                                          |
| PB13        | START_PB           | GPIO EXTI13                     | START pushbutton        | Switch to GND | -                                          |
| PB6 / PB7   | I2C1_SCL / SDA     | I2C1                            | AS5600 \#1, VL6180X \#1 | SCL / SDA     | 4.7 kohm pull-ups to 3.3 V                 |
| PF1 / PF0   | I2C2_SCL / SDA     | I2C2                            | AS5600 \#2, VL6180X \#2 | SCL / SDA     | 4.7 kohm pull-ups to 3.3 V                 |
| PA8 / PC9   | I2C3_SCL / SDA     | I2C3                            | VL53L7CX                | SCL / SDA     | 4.7 kohm pull-ups to 3.3 V                 |
| PF14 / PF15 | I2C4_SCL / SDA     | I2C4                            | AS5600 \#3, BNO085      | SCL / SDA     | 4.7 kohm pull-ups to 3.3 V                 |
| PB2         | IMU_RST            | GPIO output                     | BNO085                  | RST           | -                                          |
| PB12        | IMU_INT            | GPIO (set as output in CubeMX)  | BNO085                  | INT           | -                                          |
| PA2 / PA3   | (no label)         | USART2 TX / RX                  | Unassigned              | -             | -                                          |
| CN11 pin 6  | 5V_EXT             | Nucleo 5 V input (JP2 = 5V_EXT) | 5 V buck module         | +5 V out      | -                                          |
| GND pins    | GND                | Common ground                   | All parts               | GND           | Single star point at the battery connector |

Each I2C bus carries at most one of each fixed-address sensor (AS5600 at 0x36, VL6180X and VL53L7CX at 0x29, BNO085 at 0x4A), so no multiplexer or address-setting pins are needed.

#### Pin issues as of this iteration

- **PA13 (LF_DIR) is SWDIO.** Once it is configured as a GPIO, the ST-LINK can no longer program or debug the board normally.

- **PB12 (IMU_INT) is set as an output.** The BNO085 drives its INT line, so the pin should be an EXTI input.

- **PA1, PA2, PA7 and PB13 are wired to the Nucleo's Ethernet PHY** (RB_ENCODER_N, USART2_TX, RF_MOTOR, START_PB).

- **PB14 (TIRE_MOTOR) and PB0 (LB_MOTOR) also drive the Nucleo's user LEDs (LD3 red, LD1 green).** The LEDs will flicker with the PWM

- **PA9-PA12 go to the Nucleo's USB user connector.** Fine as long as that USB port stays unused.

- **Not yet assigned:** a battery-voltage ADC pin (needed for motor feedforward and the 10.0 V cutoff, for example PC0), the START indicator LED required by RS-4, and the line sensor, if it is still in the design.

- **USART2 (PA2 / PA3)** is enabled with no label. Confirm what it is for or disable it.

### Printed Circuit Board Layout

The board is a 2-layer, 2 oz copper, 1.6 mm FR-4 design that any low-cost fab (JLCPCB or PCBWay) can build with standard rules.

**\[PCB Layout Goes Here\]**

#### Fabrication rules

| Parameter                  | Value                                                                      | Why                                                                                                                 |
|----------------------------|----------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Layers / copper            | 2 layer or 4 layer, 2 oz outer                                             | Halves the trace width needed for VMOT versus 1 oz. 4 layer would be good for GND plane and 3.3V plane for sensors. |
| Outline                    | <= 160 mm x 120 mm, four M3 holes at 4 mm from the corners                 | Fits the 11.75 in envelope beside the battery (PC-4)                                                                |
| Min trace / space (signal) | 0.20 mm / 0.20 mm                                                          | Standard at every fab for 2 oz; keeps cost at the base price                                                        |
| Via                        | 0.6 mm pad, 0.3 mm drill                                                   | Standard; power stitching uses arrays of these                                                                      |
| VMOT and VBAT copper       | Pours >= 6.5 mm wide on **both** layers, stitched with >= 12 vias per path | Carries 20 A at <= 20 °C rise (Analysis)                                                                            |
| +5V copper                 | >= 1.5 mm traces                                                           | 3 A worst case (OpenMV, Nucleo, PCA9685 logic, LEDs)                                                                |
| Signal traces              | 0.25 mm                                                                    | All under 50 mA                                                                                                     |
| Finish / mask              | HASL lead-free, purple, white silkscreen                                   | Cheapest; lead-free for hand-soldering safety                                                                       |

#### Placement

1. **Power edge.** The XT60 (J1), fuse (F1), the three XT30 driver outputs (J3-J5) and the five motor screw terminals (J30-J34) with their clamp diodes sit along one short edge, nearest the battery bay. The high-current loop stays a few centimeters long and never crosses the logic area.

2. **Logic center.** The Nucleo sockets (J8, J9) take the middle of the board. The 133 mm x 70 mm Nucleo-144 sits on top, so only low-profile parts (resistors, capacitors, under 5 mm) go underneath it.

3. **Connector edges.** JST GH connectors line the two long edges, grouped by subsystem with the group name printed on the silkscreen ("VISION", "RANGING", "ODOM", "DRIVE", "ACTUATORS"). Each connector is labeled with its net names so the board can be wired without the schematic.

4. **Buck module.** The 5 V module mounts on standoffs over its screw terminal (J6) at the corner between the power edge and the logic area.

#### Grounding and noise

- **Star ground.** Motor return current flows from the driver XT30s straight back to J1 through the bottom-layer pour, without passing under the Nucleo. Logic ground joins the power ground at one point beside J1. This follows the grounding and wiring-separation practices the midterm cited for noise control.

- **Bulk capacitors at the load.** C2 and C3 sit within 10 mm of the XT30 driver outputs so motor current pulses are supplied locally.

- **Encoder lines** route as pairs away from VMOT, with their 220 pF filter capacitors placed at the connector.

- **Silkscreen safety markings:** polarity marks on every power connector, "30 V MAX" beside J1, and a high-current warning outline around the VMOT pour.

### Key Components

The main parts on the carrier board are described below. Full part numbers, quantities and the pin assignment for every connector are in the separate pinout and parts workbook.

| Part                                         | What it does on the board                                | Why it was chosen                                                                                     |
|----------------------------------------------|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| Sullins 2x35 female headers (morpho sockets) | Hold the NUCLEO-H753ZI and break out every MCU pin       | The Nucleo can be pulled and swapped in minutes if it is damaged at competition                       |
| XT60 (battery) and XT30 (drivers) connectors | Carry battery and driver current on and off the board    | Keyed so they cannot mate reversed; XT60 is rated about 30 A, XT30 about 15 A per driver              |
| ATO blade fuse and PCB holder                | Overcurrent protection on the battery input              | Automotive fuses are cheap, easy to swap, and come in every rating the power lead may pick            |
| SMBJ16A TVS diode                            | Clamps voltage spikes on VBAT                            | Stands off 16 V, above the 12.6 V full charge, and clamps well below the MDD10A's 30 V limit          |
| SS34 Schottky diodes (20)                    | Flyback clamps, four per motor                           | 3 A / 40 V rating covers stall current with margin; low forward drop beats the driver's body diodes   |
| Volrantise 5 V / 15 A buck module            | Makes the 5 V logic rail from VBAT                       | Switching converter keeps heat low; 15 A covers the Nucleo, OpenMV and servo logic with room to spare |
| LM1117-3.3 LDO                               | 3.3 V sensor and encoder rail                            | Keeps sensor load off the Nucleo's regulator; 800 mA covers every sensor on the robot                 |
| JST GH 1.25 mm connectors                    | Every signal connection to sensors, encoders and drivers | Chosen in the conceptual design: locking, polarized and small enough for 25+ connectors on one board  |

### Analysis

The copper, sense-divider and E-stop calculations below show the board meets PC-1 to PC-3 and PCB-1 to PCB-5 on paper; each is confirmed on the bench before the board is ordered. The motor current figures come from the motor data in Part 2.

#### Current and copper sizing (PC-1, PC-3, PCB-1)

With 1.2 A stall per motor, four stalled drive motors draw under 5 A. The VMOT bus is still designed for 20 A continuous because the exact motor variant on order is unconfirmed (a 10 000 RPM series motor draws more), the scoop motor shares the bus, and each MDD10A can deliver 30 A peaks \[1\]. IPC-2221 for external copper gives:

| Current           | 1 oz, 20 °C rise | 2 oz, 20 °C rise | 2 oz, 10 °C rise |
|-------------------|------------------|------------------|------------------|
| 3 A (+5V)         | 0.90 mm          | 0.45 mm          | 0.68 mm          |
| 10 A              | 4.72 mm          | 2.36 mm          | 3.60 mm          |
| 20 A (VMOT, VBAT) | 12.29 mm         | 6.14 mm          | 9.36 mm          |

A 6.5 mm pour on each of the two layers carries 20 A with each layer alone meeting the 20 °C limit, so splitting the current between layers leaves roughly a 2x margin. The +5V traces at 1.5 mm are over three times the 0.45 mm minimum.

#### Battery sense (PCB-5)

The 100 kohm / 22 kohm divider maps 12.6 V to 2.27 V and 16 V to 2.89 V, both inside the 3.3 V ADC range, and draws 103 µA. One 16-bit ADC count is 0.28 mV of battery voltage, so resolution is not the limit; the two 1 % resistors are (worst case ±2 %, or ±0.25 V at 12.6 V). A one-point calibration against a DMM at power-up testing brings it inside the 0.1 V spec. The 10.0 V cutoff sits above the 9.0 V pack floor implied by IEC 62133-2's 3.0 V per cell \[3\].

#### E-stop timing (PC-2)

The STOP switch opens the battery line directly, so power is gone as soon as its contacts separate (milliseconds), far under the 500 ms limit; the bulk capacitors keep VMOT up for only a few milliseconds more. Because the switch breaks DC motor current, it must carry a DC current rating at least equal to the fuse rating; many mushroom switches list only an AC rating. Pressing STOP also powers down the Nucleo, and on release the firmware boots into DISABLED and only moves after a START press, so releasing STOP cannot restart a motor (ISO 13850 Sec. 4.1.1.2). Both are verified by scope during inspection prep (RS-6).

#### Motor flyback clamps

Each SS34 is rated 3 A continuous and 40 V reverse, against a 1.2 A seller-reference stall current and a 12.6 V maximum bus, so each clamp has more than 2x current and 3x voltage margin. Their 0.5 V forward drop is lower than the roughly 0.8 V body diodes inside the MDD10A, so the external diodes take the kickback current first.

## Part 2 - Motor Control

### Function of the Subsystem

Motor control turns a high-level command such as "strafe left at 0.3 m/s" into four closed-loop wheel speeds, and stops the robot without current spikes whenever an interrupt asks it to.

The robot drives on four mecanum wheels, each turned by a 12 V JGB37-520 gearmotor with an 11 PPR Hall encoder, through two Cytron MDD10A dual-channel drivers. The firmware gives the main state machine a Move class. Move converts a body velocity (forward, sideways, rotation) into four wheel speeds with mecanum inverse kinematics, shapes them with the exponential ramp from the conceptual design, and holds each wheel at its target with its own PID velocity loop running at a fixed 100 Hz from a hardware timer. In the conceptual design's block diagram, this subsystem sits between the master controller and the drivetrain: it receives motion commands from navigation and returns measured wheel speeds to it.

### Specifications and Constraints

#### Constraints

| ID | Constraint | Source and rationale |
| -- | ---------- | -------------------- |
| MC-C1 | PWM frequency shall not exceed 20 kHz. | Cytron MDD10A maximum input PWM frequency \[1\]. |
| MC-C2 | The drive wheels shall stay physically static for at least 5.5 s after START. | GM1 R03 (RS-5). Enforced in the Move arming logic and state machine. |
| MC-C3 | After the E-stop is released, no motor shall move until a separate START command re-arms Move. | **ISO 13850:2015 Sec. 4.1.1.2** (standards constraint), RS-6. |
| MC-C4 | The drive shall stop and refuse commands below 10.0 V battery voltage. | **IEC 62133-2** 3.0 V per cell discharge floor (9.0 V for 3S), with margin (standards constraint). |

#### Specifications

| ID | Constraint | Source and rationale |
| -- | ---------- | -------------------- |
| MC-1 | Each wheel's speed shall reach 90 % of a 0.4 m/s command within 300 ms with less than 10 % overshoot. | Logged step response on blocks, then on the field. |
| MC-2 | Steady-state wheel speed error shall be under 3 % from a full (12.6 V) to a low (10.5 V) battery. | Logged runs at both voltages. |
| MC-3 | The robot shall drive forward, backward, strafe left/right, diagonally, and rotate in place on command. | Each Move primitive on the practice board. |
| MC-4 | A strafe of 0.5 m shall drift less than 3 cm forward or backward. | Tape-measure test, 5 runs. |
| MC-5 | The velocity loop shall run at a fixed 100 Hz with under 1 % period jitter. | Toggle a GPIO in the ISR and measure on a scope. |
| MC-6 | A wheel held stalled for 0.5 s shall be detected and all drive PWM set to 0. | Hold a wheel by hand at high duty. |
| MC-7 | Any stop (SOFT, FAST, or a direction reversal) shall keep each motor's current at or below its stall current (1.2 A seller reference for the assumed variant), and a FAST stop from 0.6 m/s shall bring the robot to rest within 0.25 s. | Clamp meter or 0.01 ohm shunt on one motor lead, scope capture during stops from full speed; stopping time from logged encoder speed. |

### Overview of Proposed Solution

Motor control is firmware on the master controller plus two MDD10A drivers and four encoder gearmotors; the carrier PCB (Part 1) provides their power and connectors.

- **Mecanum drive.** Four JGB37-520 gearmotors (1:30 assumed, 11 PPR Hall encoder) on 80 mm mecanum wheels, driven by two MDD10A boards in sign-magnitude mode: PWM sets speed, DIR sets direction.

- **Move class.** The main state machine calls move.forward(0.4), move.strafeLeft(0.3) and so on. Each call only sets four-wheel targets through mecanum inverse kinematics; a 100 Hz timer interrupt does the ramping and closed-loop control.

- **Wheel loop.** Each wheel runs the exponential ramp from the conceptual design, then a PI controller with battery-compensated feedforward. The derivative term is built in but starts at zero (Analysis explains why).

- **Stopping without overcurrent.** Interrupts never write the PWM registers directly. They post a stop level (SOFT or FAST), and the control loop decelerates under a per-motor current limit estimated from back-EMF, so a stop can never short a spinning motor or reverse it at speed.

- **Arming.** Move ignores commands until a START press calls arm(). A stalled wheel or a battery below 10.0 V forces 0 % duty and must be cleared and re-armed. The E-stop cuts all power, so after it the firmware simply boots into DISABLED.

### Interface with Other Subsystems

Motor control talks to navigation through Move, to the drivers through PWM and direction lines, and to the power subsystem through the battery and E-stop sense lines. MCU pin numbers are in the team pinout.

| Interface           | From -\> To                          | Type                    | Data / signal                                           | Notes                                                                 |
|---------------------|--------------------------------------|-------------------------|---------------------------------------------------------|-----------------------------------------------------------------------|
| Motion commands     | Navigation state machine -\> Move    | Function call           | vx, vy in m/s; ohm in rad/s; or a named primitive         | Non-blocking: sets targets only                                     |
| Motion feedback     | Move -\> navigation                  | Function return         | State, settled flag, wheel speeds (m/s), encoder counts | Robot position comes from the dead-wheel odometry, not drive encoders |
| Stop requests       | Obstacle and pit interrupts -\> Move | Flag set inside the ISR | SOFT or FAST                                            | Acted on at the next 10 ms tick                                       |
| START button        | Front panel -\> MCU                  | GPIO interrupt          | Press = arm                                             | Only way out of DISABLED                                              |
| Drive PWM x 4       | MCU -\> MDD10A x 2                   | 3.3 V PWM, 18 kHz       | Duty = speed magnitude                                  | Through the PCB driver connectors                                     |
| Direction x 4       | MCU -\> MDD10A x 2                   | 3.3 V GPIO              | High = forward                                          | Only when the wheel is near zero speed                                |
| Encoders x 4 (A, B) | Motors -\> MCU                       | 3.3 V quadrature        | 1320 counts per wheel revolution                        | Counted by hardware encoder timers                                    |
| Battery voltage     | Power (via PCB divider) -\> MCU      | Analog                  | 0-2.9 V for 0-16 V                                      | Feedforward scaling and 10.0 V cutoff                                 |

### Pseudocode and Flowchart

The main program only ever talks to one object, move. Commands set wheel targets and return at once; a 100 Hz timer interrupt does all ramping, PID and stopping. Interrupts that need the robot to stop post a request to move instead of touching the PWM outputs, which is what keeps stopping from causing current spikes.

#### Move class

```
class Move:
    state      = DISABLED          # DISABLED, IDLE, MOVING, STOPPING, FAULT
    stopLevel  = NONE              # NONE, SOFT, FAST  (written by ISRs)
    wheel[4]   = FL, FR, RL, RR    # each: target, setpoint, speed, duty, PID

    # ---- motion primitives: speeds in m/s, rate in rad/s ----
    forward(s)       -> drive( +s,  0,  0)
    backward(s)      -> drive( -s,  0,  0)
    strafeLeft(s)    -> drive(  0, +s,  0)
    strafeRight(s)   -> drive(  0, -s,  0)
    diagonal(dir, s) -> drive(±s*0.707, ±s*0.707, 0)
    rotateCCW(r)     -> drive(  0,  0, +r)
    rotateCW(r)      -> drive(  0,  0, -r)
    stop()           -> requestStop(SOFT)

    drive(vx, vy, w):
        if state not in (IDLE, MOVING): return          # not armed, stopping, or faulted
        k = halfWheelbase + halfTrack
        t.FL = vx - vy - k*w
        t.FR = vx + vy + k*w
        t.RL = vx + vy - k*w
        t.RR = vx - vy + k*w
        scale all four down together if any |t| > MAX_WHEEL_SPEED   # keeps the direction
        wheel[i].target = t[i]
        state = MOVING

    arm():                                              # called only by the START button
        if state == FAULT: return false
        reset every wheel (setpoint 0, integrator 0)
        stopLevel = NONE; state = IDLE; return true

    requestStop(level):                                 # safe to call from any ISR
        stopLevel = max(stopLevel, level)               # never downgrades a stop
```

drive() is the only place the mecanum math lives; every named move is a one-line call to it. Rotation in place needs the real wheel spacing in k, which the mechanical team will provide.

#### Wheel directions for each move

With the rollers in the usual "X" pattern seen from above, the mixing gives the following directions (+ forward, - backward, 0 stopped):

| Move                   | FL  | FR  | RL  | RR  |
|------------------------|-----|-----|-----|-----|
| forward                | \+  | \+  | \+  | \+  |
| backward               | -   | -   | -   | -   |
| strafe left            | -   | \+  | \+  | -   |
| strafe right           | \+  | -   | -   | \+  |
| diagonal forward-left  | 0   | \+  | \+  | 0   |
| diagonal forward-right | \+  | 0   | 0   | \+  |
| rotate CCW             | -   | \+  | -   | \+  |
| rotate CW              | \+  | -   | \+  | -   |

A true strafe turns all four wheels, with each diagonal pair opposed. Driving only the FR and RL pair (as in the first draft of the pseudocode) moves the robot diagonally forward-left, so that case is kept as diagonal().

#### 100 Hz control loop (timer interrupt)

```
onControlTick():                                       # every 10 ms
    vbat = readBatteryVoltage()
    for each wheel w:
        w.speed = lowPass( encoderDelta(w) * metersPerCount / Ts )

    if state == DISABLED or state == FAULT:
        for each wheel: duty = 0, reset PID            # DISABLED is also the power-on state
        return
    if vbat < 10.0 V or any wheel stalled > 0.5 s:
        state = FAULT; set all duty = 0; return

    if stopLevel == SOFT or stopLevel == FAST:
        state = STOPPING
        for each wheel: target = 0

    for each wheel w:
        if stopLevel == FAST:
            w.setpoint = moveToward(w.setpoint, 0, DECEL_FAST * Ts)   # 3 m/s^2 slew
        else:
            w.setpoint += K_RAMP * (w.target - w.setpoint)            # exponential ramp

        if w.setpoint == 0 and |w.speed| < 0.05:
            w.duty = 0; reset PID                      # release instead of holding at zero
        else:
            ff     = w.setpoint / freeSpeedAt(vbat)
            duty   = ff + PI(w.setpoint, w.speed)      # see PID section
            w.duty = currentLimit(duty, w.speed, vbat)
        writePWM(w)                                    # DIR + duty, only place PWM is written

    if state == STOPPING and every wheel released:
        state = IDLE; stopLevel = NONE                 # ready for the next command
```

<img width="900" height="1065" alt="image(1)" src="https://github.com/user-attachments/assets/7338f87b-213c-45ff-b0a0-eff0c43fc220" />

Operational flowchart * one 100 Hz control tick

Disabled and fault paths end the tick with 0 % duty (the hardware E-stop removes power before any of this runs); stop requests and the release check both feed back into the single PWM write at the bottom.

#### PID loop

Each wheel runs the same velocity loop. The output is a duty cycle from -1 to +1; the sign becomes the DIR pin and the magnitude becomes the PWM compare value.

```math
d[n] = \underbrace{\frac{v_{sp}[n]}{v_{free}\,(V_{bat}/12\,\mathrm{V})}}_{\text{feedforward}} + K_p\,e[n] + K_i T_s \sum_{k \le n} e[k] - K_d \frac{y[n]-y[n-1]}{T_s}, \qquad e[n] = v_{sp}[n] - y[n]
```

- **Feedforward** supplies the duty that would give the target speed with no load, scaled by the measured battery voltage. It does most of the work, so a 12.6 V and a 10.5 V battery behave the same.

- **Proportional and integral** correct what feedforward misses: friction, the carried tire, a wheel that is slightly weaker than the others. Starting gains are Kp = 1.4 and Ki = 21 (duty per m/s), from pole placement on the motor model (Analysis).

- **Derivative starts at Kd = 0.** One wheel is close to a first-order system, so PI is enough for a fast response without overshoot, and the derivative of a quantized encoder speed is mostly noise. If bench tests show oscillation, D is added on the measurement (as written above) so a setpoint change cannot kick the output.

- **Anti-windup:** the integral term is clamped to ±0.4 duty, and it stops integrating whenever the output is saturated or current-limited. A held wheel therefore cannot store up a lurch for when it is released.

- **Speed measurement:** encoder counts per 10 ms through a first-order low-pass filter (α = 0.5), as defined in the conceptual design. Gains and α are tuned together on the practice board.

#### Stopping safely from interrupts

Interrupts only set stopLevel. Writing PWM from several places at once could reverse a spinning motor in one step, which the motor sees as up to (Vbat + back-EMF) across its winding: about 1.8 x stall current in the simulation. Routing every stop through the control loop prevents that.

| Stop level        | Raised by                                                  | What the loop does                                                                                | Time to stop from 0.6 m/s                                | Peak motor current (sim.) |
|-------------------|------------------------------------------------------------|---------------------------------------------------------------------------------------------------|----------------------------------------------------------|---------------------------|
| SOFT              | move.stop(), pit-box arrival, end of race                  | Exponential ramp to zero, PID stays on                                                            | 240 ms                                                   | 0.54 A                    |
| FAST              | Obstacle closer than the stopping distance, wall too close | Setpoint slews to zero at 3 m/s^2 under the current limit, then releases                           | 180 ms                                                   | 0.48 A                    |
| E-stop (hardware) | STOP switch in the battery line                            | Nothing to do: all power is removed; on release the MCU reboots into DISABLED and waits for START | Wheels coast to rest; flyback diodes absorb the kickback | Bus disconnected          |

**Back-EMF current limit.** Without a current sensor, each motor's current is estimated from its own speed. With R = Vnom / Istall and back-EMF E = Vnom * v / vfree, the duty is clamped so the estimated current never exceeds the stall current:

```math
\frac{E - I_{lim} R}{V_{bat}} \;\le\; d \;\le\; \frac{E + I_{lim} R}{V_{bat}}, \qquad I_{lim} = I_{stall}
```

A motor running forward can still be braked and even driven backward, but only as hard as the limit allows. The 100 Hz control timer has the highest interrupt priority, with the sensor and UART interrupts below it, so a stop request is always acted on within one 10 ms tick.

### Key Components

| Part                                             | What it does                                                         | Why it was chosen                                                                                                                                                  |
|--------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| JGB37-520 12 V gearmotor with Hall encoder (x 4) | Drives each mecanum wheel and reports its rotation                   | Built-in 11 PPR quadrature encoder (1320 counts per wheel revolution at 1:30) gives closed-loop speed without extra parts; 6 mm D-shaft fits standard mecanum hubs |
| Cytron MDD10A dual-channel driver (x 2)          | Turns the MCU's PWM and DIR signals into motor current               | Pre-built and tested (chosen in the conceptual design); 10 A continuous per channel, 3.3 V logic inputs, PWM up to 20 kHz                                          |
| STM32H753 hardware timers                        | Generate four 18 kHz PWM signals and count four encoders in hardware | Encoder mode counts every edge without using CPU time; a separate timer gives the fixed 100 Hz control tick                                                        |

The mecanum wheels come from the mechanical team, and the third MDD10A belongs to the actuator subsystem.

### Analysis

The motor data, encoder resolution and a one-wheel simulation show the control design meets MC-1, MC-2, MC-5 and MC-7 on paper. The simulated numbers rest on seller motor data and an estimated time constant, so they are re-checked on the bench.

#### Motor data used

The seller table for the JGB37-520 12 V "6000 RPM" series lists the 1:30 gearbox at 200 RPM no-load, 160 RPM loaded at 0.2 A, and 1.2 A stall current; the seller labels these as reference values, not test results \[2\]. That gives a terminal resistance of about 10 ohm and, with 80 mm wheels, a free speed of 0.838 m/s. The commanded ceiling is 0.6 m/s (72 % of free speed) so the PID always has duty left to correct with. Even an average of 0.3 m/s covers 48 m in the 160 s target (PT-4), about twice what three laps of a 4 ft x 8 ft board require.

#### Encoder resolution (MC-5)

11 PPR x 4 edges x 30:1 gives 1320 counts per wheel revolution, or 0.19 mm of travel per count. At the 10 ms loop period one count equals 19 mm/s, so a 0.4 m/s wheel produces about 21 counts per tick (about 5 % quantization before filtering). At 1.5 m/s, well past free speed, a wheel makes 79 counts per tick, far below the 32 768 that would break the 16-bit wraparound math.

#### PID tuning and simulated response (MC-1, MC-2)

One wheel is modeled as a first-order plant with gain K = 0.838 m/s per unit duty and an estimated time constant τ = 80 ms. With PI control the closed-loop characteristic equation is τs^2 + (1 + K*Kp)s + K*Ki = 0; placing the poles at ohmn = 15 rad/s, ζ = 0.9 gives Kp = 1.4 and Ki = 21. The simulation includes encoder quantization, the filter, the ramp, clamping and battery-voltage feedforward:

| Case                                       | 90 % rise time    | Overshoot | Steady-state error    | Spec                            |
|--------------------------------------------|-------------------|-----------|-----------------------|---------------------------------|
| 0.4 m/s step, 12.6 V battery               | 190 ms            | 0.5 %     | 0.0 %                 | MC-1 (<= 300 ms, \< 10 %) met   |
| 0.4 m/s step, 10.5 V battery               | 190 ms            | 1.6 %     | 0.1 %                 | MC-2 (\< 3 %) met               |
| Load step at 1.5 s (e.g. pushing the tire) | Dips to 0.343 m/s | -         | Recovers to 0.400 m/s | Integral term removes the error |

The 80 ms time constant is the largest unknown: it depends on robot mass and gearbox friction. It is measured from an open-loop step on the bench, and Kp and Ki are recomputed with the same two formulas before tuning on the field.

#### Stop current (MC-7)

Stopping from 0.6 m/s with the same model:

| Method                                       | Peak motor current | Share of stall current | Time to \< 0.02 m/s          |
|----------------------------------------------|--------------------|------------------------|------------------------------|
| Naive reverse (ISR writes -0.6 m/s directly) | 2.12 A             | 177 %                  | 40 ms (then drives backward) |
| Naive brake (duty set to 0)                  | 0.86 A             | 72 %                   | 280 ms                       |
| SOFT stop (ramp)                             | 0.54 A             | 45 %                   | 240 ms                       |
| FAST stop (slew + current limit)             | 0.48 A             | 40 %                   | 180 ms                       |

The FAST stop is both the gentlest and the quickest, because it brakes actively but within the current limit. When navigation genuinely needs to reverse at speed, the current limit holds the peak at 1.20 A (100 % of stall) and still reaches -0.57 m/s in 160 ms. These figures scale with the real motor's stall current, which is why the limit is written as I_lim = I_stall rather than a fixed number of amps.

The simulation script (stop_sim.py) accompanies this document; rerun it with the measured τ and stall current once the motors arrive.

## Open Items

- Confirm the motor variant on order (gear ratio, no-load RPM, 6000 or 10 000 RPM series) and measure stall current and τ on the bench; update the Analysis numbers.

- Get wheel diameter and wheel spacing (half-track, half-wheelbase) from the mechanical team for the rotation term in drive().

- Confirm with the power subsystem lead that the STOP switch has a DC current rating at least equal to the final fuse rating, and confirm the battery's XT60 gender.

- Agree the FAST-stop trigger distance with the obstacle-detection lead (stopping distance at 0.6 m/s is about 6 cm at 3 m/s^2, plus one 10 ms tick).

- Check the pinout workbook against the CubeMX .ioc before routing.

- Add the full parts list with quoted prices for the final version of this document.

- Winter break: draw the power-side schematic sheet (fuse, TVS, buck module, 3.3 V LDO, motor flyback clamps) and add it to the Buildable Schematic section.

## References

\[1\] Cytron Technologies, "MDD10A 10 Amp 5-30 V Dual Channel DC Motor Driver - Product User's Manual." \[Online\]. Available: https://www.farnell.com/datasheets/4726000.pdf

\[2\] "JGB37-520 DC Gear Motor with Encoder," rcdrone.top product specifications. \[Online\]. Available: https://rcdrone.top/products/jgb37-520-dc-gear-motor-with-encoder

\[3\] IEC 62133-2:2017 + AMD1:2021, *Safety requirements for portable sealed secondary cells and batteries - Lithium systems.*

\[4\] ISO 13850:2015, *Safety of machinery - Emergency stop function - Principles for design.*

\[5\] IPC-2221B, *Generic Standard on Printed Board Design*, IPC, 2012.

\[6\] STMicroelectronics, UM2407, "STM32H7 Nucleo-144 boards (MB1364)." \[Online\]. Available: https://www.st.com/resource/en/user_manual/um2407-stm32h7-nucleo144-boards-mb1363-stmicroelectronics.pdf

\[7\] Ether, "Kinematic Analysis of Four-Wheel Mecanum Vehicle," Chief Delphi, 2010. \[Online\]. Available: https://www.chiefdelphi.com/uploads/default/original/3X/9/3/937da7cbd006480f2b47eb9ee7bd8567b8f22dd9.pdf

\[8\] IEEE, "SoutheastCon 2027 Hardware Competition Stock Car Race - Game Manual 1," Oct. 2026.

\[9\] Fall 2026 Capstone Team 1, "Midterm Design Document," Tennessee Tech ECE, 2026.
