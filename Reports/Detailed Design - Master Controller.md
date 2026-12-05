# Master Controller Detailed Design

Author: Tuan Kiet Le

## Function of Master Controller

The Master Control System is the central data collection and controller of the robot. Built around a microcontroller board, it receives input from the robot’s sensors and cameras and processes that data to execute high-level control functions, including navigation, object detection, and decision-making. Based on the results, this system issues interrupt flags and commands to the motors and actuators that carry out the robot’s actions. In addition, the subsystem monitors elapsed course time and lap count, relaying this information to the appropriate actuators.

## Specification and Constraints

The IEEE SECON rules handbook contains the specifications and constraints for the robot's operation and function. [1] These specifications and constraints are listed below.

1.  The robot shall complete all game tasks autonomously, with no human input following the start command.

2.  The robot shall complete its full task sequence within the 180s match period.

    1.  The robot shall have the ability to quickly process sensor data and internal timer.

        1.  The robot shall not contact any of the course walls.

        2.  The robot shall not contact any of the course of obstacles.

        3.  The robot shall be in the assigned pit stop at the end of the race more than 75% of the pit stop.

        4.  The robot shall automatically stop after 3 minutes of racing.

    2.  The robot shall have the ability to make decisions and communicate with the camera subsystem.

        1.  The robot shall receive the Apriltag number from the camera subsystem.

        2.  The robot shall receive an object detection flag from the camera subsystem.

3.  The robot shall start with two options:

    1.  Detect the green flag being raised.

    2.  Push buttons start for secondary.

4.  The robot shall keep count of the number of laps and stop between lap 1 and 2 or between lap 2 and 3.

    1.  The robot also shall raise the school flag during the final lap.

5.  The robot shall control the actuators system:

    1.  Dropping the Red tire in the Assigned Pit Box.

    2.  Picking up a fresh Blue tire from the Assigned Pit Box and retaining it for the rest of the race.

### Specification table

| **ID**                     | **Requirement**                                                                                                                | **Source**          | **Rationale**                                                                                                | **Verification method**                                                   |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------|---------------------|--------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| **Timing and control**     |                                                                                                                                |                     |                                                                                                              |                                                                           |
| **MC-01**                  | The robot shall complete 3 laps, one pit stop, and parking in ≤ 160s.                                                          | Spec 2              | SECON 165 s for bonus point and 5s margin.                                                                   | Timed full-course runs, 10 consecutive trials.                            |
| **MC-02**                  | A hardware timer shall cut motor output at 180 s ± 0.1 s, independent of the state machine.                                    | Spec 2.a.iv         | Required automatic stop; protects against software hangs.                                                    | Start a run and measure time from start to PWM = 0 with a logic analyzer. |
| **MC-03**                  | The inner wheel-speed PID shall run at 1 kHz from a timer interrupt.                                                           | Derived             | At least 10× the motor's mechanical bandwidth.                                                               | Toggle a GPIO in the ISR; measure the period (±1%).                       |
| **Sensing**                |                                                                                                                                |                     |                                                                                                              |                                                                           |
| **MC-04**                  | Distance sensors shall be sampled at ≥ 232 Hz.                                                                                 | Derived             | VL6180X default timing budget is about 4.3 ms. [2]                                                         | Log timestamps over 60 s.                                                 |
| **MC-05**                  | Obstacles shall be detected at distance d ≥ v<sub>max</sub>·(t<sub>sensor</sub> + t<sub>latency</sub>) + d<sub>maneuver</sub>. | Spec 2.a.ii, 2.b.ii | The lane change must begin before the robot reaches the obstacle.                                            | Place obstacle; record detection distance over 10 trials.                 |
| **MC-06**                  | AS5600 shall be read at ≥ 500 Hz.                                                                                              | Derived             | A dead wheel must turn less than half a revolution between samples, or the 0/4095 wrap handling fails. [3] | Drive a measured 3 m line and compare counts.                             |
| **Communication**          |                                                                                                                                |                     |                                                                                                              |                                                                           |
| **MC-07**                  | Camera UART shall run at 115200 baud, 8N1, with packets of ≤ 8 bytes plus checksum.                                            | Spec 2.b.i          | A packet takes about 0.7 ms (87 µs per byte), far below the camera frame period.                             | Configuration in both devices                                             |
| **MC-08**                  | The master shall store the AprilTag ID (1–3) and send an ACK within 100 ms of receiving a valid packet.                        | Spec 2.b.i          | Stops the camera from resending indefinitely (loop in the flowchart).                                        | Timestamp test with the OpenMV.                                           |
| **MC-09**                  | If no valid tag is received within 2s, the master shall flag a fault.                                                          | Derived             | The flowchart currently waits forever.                                                                       | Unplug the camera and observe the fault.                                  |
| **MC-10**                  | I2C buses 1, 2, and 4 shall run at 400 kHz and bus 3 at 1 MHz, with rise times ≤ 300 ns and ≤ 120 ns respectively.             | UM10204             | Fast-mode and Fast-mode Plus limits; see Section 2.1. [4]                                                  | Oscilloscope on SDA and SCL.                                              |
| **Start, stop, and tasks** |                                                                                                                                |                     |                                                                                                              |                                                                           |
| **MC-11**                  | The robot shall start moving ≤ 100 ms after the start button press or green-flag message.                                      | Spec 3              | Start options required by the rules.                                                                         | Logic analyzer or Oscilloscope testing.                                   |
| **MC-12**                  | The lap counter shall be correct in 10 of 10 runs, with the pit stop between laps 1–2 or 2–3.                                  | Spec 4              | Lap counting drives the pit stop and the finish.                                                             | Run logs.                                                                 |
| **MC-13**                  | The flag command shall be issued exactly once, during lap 3.                                                                   | Spec 4.a            | Rules require raising the school flag in the final lap.                                                      | Log the flag-command count.                                               |
| **MC-14**                  | The robot shall finish with ≥ 75% of its footprint inside the assigned pit box in ≥ 9 of 10 trials.                            | Spec 2.a.iii        | Rule requirement.                                                                                            | Final-position checks.                                                    |
| **MC-15**                  | Contact with walls and obstacles shall be zero in all test runs.                                                               | Spec 2.a.i, 2.a.ii  | Rules prohibit contact.                                                                                      | Observed runs.                                                            |
| **Fault handling**         |                                                                                                                                |                     |                                                                                                              |                                                                           |
| **MC-16**                  | The independent watchdog shall reset or stop the robot if the main loop stalls for > 100 ms.                                  | Derived             | Safety fail-safe.                                                                                            | Inject an infinite loop.                                                  |
| **MC-17**                  | On a sensor or I2C timeout > 100 ms, the master shall stop the motors or enter a safe fallback.                               | Derived             | Prevents driving blind.                                                                                      | Disconnect each sensor in turn.                                           |

In addition to the listed specifications and constrains, socio-economic and ethecal contraints will be implemented.

### Socio-Economic

In order to ensure that the project remains on budget and does not produce unnecessary waste, priority will be placed on using parts that can be salvaged from previous SECON robots. Reusing previous parts will allow the team to cut down on parts cost.

### Ethical

As well as using salvaged parts, the team shall utilize salvaged programs and utilizes predeveloped tools to aid in the programing of robot. It is the team's priority to ensure proper licensing of used software and to disclose when such resources are used.

## Overview of Proposed Solution

The master control system is divided into different major components: The master controller, the sensors that it relies on to collect the data the robot needs to make decisions including the signal from the OpenMV camera.

<img width="1679" height="1022" alt="image" src="https://github.com/user-attachments/assets/dd96b666-18cf-47ba-95bf-46762caa54ba" />


*Figure 1. System Block Diagram*

Since the OpenMV camera has the capability of computational image processing, the master controller will be used for processing data and making decisions based on that data. The master controller will be the device to control the motors with PID loop and various method of motor control. It will also be the host for object detection and navigation. Based on the data that it's received from various sensors, it will make decisions for the actuators of the robot. The robot shall use the Nucleo - H753ZI for this task. This microcontroller has up to 4 different I2C buses as well as 8 communications ports for serials. This Nucleo board was designed to efficiently run discrete time controller for the motor controller as well as exceptionally large size of free Flash and RAM for RTOS applications. [5]

The master control also sends signals to various sensors accordingly that will allow the robot to locate its position on the gameboard. The robot will also have a manual start button as a secondary option. The robot will have a camera that will send out calculated data over UART communication. The robot will also send out signals to actuators for different tasks during the competition.

## Interface with Other Subsystems

The Nucleo – H753ZI has communication protocols such as: I2C, USART/ UART, SPI,... as well as ADC/ DAC, GPIO ports for input and output pins. Furthermore, it also has PWM pins for motor control applications. With the total of 144 pins, the pins for output/ input to interface with other subsystems are described as followed with the notation x as the port number to be determined.

### Testing Port

The UART3 communication interface will serve as the primary testing and debugging port between the microcontroller and the main PC. This interface will allow real-time transmission of system data to the PC for monitoring, troubleshooting, and performance evaluation during development and testing. By using a serial communication terminal such as PuTTY, developers can observe transmitted data, verify system operation, identify potential errors, and monitor important system parameters. This testing interface provides an accessible method for diagnosing issues and validating system functionality without interfering with the microcontroller's primary operation.

### Starting Push Button

Even though our main objective is using the camera to detect the raising flag action from the starting point. However, having a backup plan as starting push button is needed for security that the robot can start with another external interrupt. Therefore, we will use PB13 to be EXTI pin to boot the robot as a secondary plan.

### Vision Input and Processing Subsystem

- Input: UART2 RX - PA3

- Output: UART2 TX - PA2

PCB Design: the way we set up each pin for the master control will affect how the PCB is designed.

### Actuators Subsystem

Since we need one servo for raising flag action and the combination of 2 servos and 1 motor for picking/ dropping tire action, we will need total of 4 different PWM channels and 1 direction pin

- Raising Flag Servo: 1 PWM channel (PC6)

- Picking/ Dropping Tire Servo: 2 PWM channel (PC7 & PC8)

- Picking/ Dropping Tire Motor: 1 PWM channel + 1 Direction Pin (PB14 & PA9)

### Motor Control Subsystem

Controlling speed of motors are mandatory per MC-1 therefore we will also use the built-in encoder in each motor to read back step count in order to calculate the rpm of each motor. Therefore, for each motor we will need 1 PWM channel, 1 Direction channel, and 1 Timer with dual channels. In summary for the interconnection with this subsystem, we will need total of 4 PWM channels, 4 Direction channels, and 4 Timers with dual channels.

| Motor Position | PWM Channel | Direction Pin | Encoder Connection |
|----------------|-------------|---------------|--------------------|
| Left Front     | PA6         | PD6           | PE9 and PE11       |
| Right Front    | PA7         | PD5           | PA5 and PB3        |
| Left Back      | PB0         | PD4           | PD13 and PD12      |
| Right Back     | PB1         | PD3           | PA0 and PA1        |

### Obstacle and Boundary Detection Subsystem

| I2C buses | Pins (SCL/SDA) | Devices #No (Default Address)                         |
|-----------|----------------|--------------------------------------------------------|
| I2C1      | PB6/PB7        | AS5600 #1 (0x36) + VL6180X #1 (0x29)                 |
| I2C2      | PF1/PF0        | AS5600 #2 (0x36) + VL6180X #2 (0x29)                 |
| I2C3      | PA8/PC9        | VL53L7CX (0x29)                                        |
| I2C4      | PF14/PF15      | AS5600 #3 (0x36) + BNO085 (0x4A) + VL6180X #3 (0x29) |

- BNO085

  - INT pin: PB12 (EXTI input, active low)

  - RST pin: PB2 (Reset pin).

<img width="507" height="672" alt="image" src="https://github.com/user-attachments/assets/f7bde841-467d-4e90-bcd8-7af4d5007561" />

*Figure 2. Pins layout for NUCLEO - H753ZI*

<img width="960" height="720" alt="image" src="https://github.com/user-attachments/assets/4a48b19d-662a-4f4c-8add-31786c0a7f10" />

*Figure 3. ZIO Header of the top left side of the NUCLEO - H753ZI*

<img width="960" height="720" alt="image" src="https://github.com/user-attachments/assets/597b433d-f60c-47c8-b13c-01a3150a3796" />

*Figure 4. ZIO Header of the top right side of the NUCLEO - H753ZI*

<img width="960" height="720" alt="image" src="https://github.com/user-attachments/assets/6f7c29bf-a70c-43ac-8959-aef937d609b8" />

*Figure 5. CN Header of the top left side of the NUCLEO – H753ZI*

<img width="960" height="720" alt="image" src="https://github.com/user-attachments/assets/dcb48be2-6b77-48ee-b446-27bd405857dd" />

*Figure 6. CN Header of the top right side of the NUCLEO – H753ZI*

## Summary of Inputs/Outputs

### Inputs to Master Controller

| Signal                                           | Pin(s)              | Interface               | Source                          |
|--------------------------------------------------|---------------------|-------------------------|---------------------------------|
| Camera data (AprilTag ID, object detection flag) | UART2 RX — PA3      | UART                    | OpenMV camera                   |
| Backup start                                     | PB13                | GPIO(EXTI)              | Manual Push Button              |
| Left Front encoder A/B                           | PE9, PE11           | Encoder (TIM1)          | Left Front motor                |
| Right Front encoder A/B                          | PA5, PB3            | Encoder (TIM2)          | Right Front motor               |
| Left Back encoder A/B                            | PD13, PD12          | Encoder (TIM4)          | Left Back motor                 |
| Right Back encoder A/B                           | PA0, PA1            | Encoder (TIM5)          | Right Back motor                |
| Angle/distance data, Bus 1                       | PB6/PB7 (SCL/SDA)   | I2C1 (400 kHz)          | AS5600 #1, VL6180X #1         |
| Angle/distance data, Bus 2                       | PF1/PF0 (SCL/SDA)   | I2C2 (400 kHz)          | AS5600 #2, VL6180X #2         |
| Multizone ranging data, Bus 3                    | PA8/PC9 (SCL/SDA)   | I2C3 (1 MHz)            | VL53L7CX                        |
| Angle/heading data, Bus 4                        | PF14/PF15 (SCL/SDA) | I2C4 (400 kHz)          | AS5600 #3, BNO085, VL6180X #3 |
| IMU data-ready interrupt                         | PB12                | GPIO (EXTI, active-low) | BNO085                          |
| Debug/test commands from PC                      | UART3               | UART                    | PuTTY / test PC                 |

### Output from Master Controller

| Signal                              | Pin(s)                | Interface          | Destination          |
|-------------------------------------|-----------------------|--------------------|----------------------|
| Tag ID ACK / commands to camera     | UART2 TX — PA2        | UART               | OpenMV camera        |
| Telemetry / status to PC            | UART3                 | UART               | PuTTY / test PC      |
| Left Front motor PWM + direction    | PA6 (PWM), PD6 (DIR)  | PWM + GPIO         | Motor driver         |
| Right Front motor PWM + direction   | PA7 (PWM), PD5 (DIR)  | PWM + GPIO         | Motor driver         |
| Left Back motor PWM + direction     | PB0 (PWM), PD4 (DIR)  | PWM + GPIO         | Motor driver         |
| Right Back motor PWM + direction    | PB1 (PWM), PD3 (DIR)  | PWM + GPIO         | Motor driver         |
| Flag-raising servo command          | PC6                   | PWM (TIM8, 50 Hz)  | Flag servo           |
| Tire-handling servo commands ×2     | PC7, PC8              | PWM (TIM8, 50 Hz)  | Tire-changing servos |
| Tire-handling motor PWM + direction | PB14 (PWM), PA9 (DIR) | PWM (TIM12) + GPIO | Tire motor driver    |
| IMU reset                           | PG1                   | GPIO               | BNO085               |

## Buildable Schematic (Ty Input)

### Flowchart

#### High level flowchart

<img width="723" height="893" alt="image" src="https://github.com/user-attachments/assets/155f25cf-68ef-4bfc-9391-3def4393cf79" />

*Figure 7. High Level Flowchart*
#### Read AprilTag Detection Low Level Logic

<img width="672" height="801" alt="image" src="https://github.com/user-attachments/assets/86caf93c-61ad-4c99-9045-d33cbaa4cc48" />

*Figure 8. Apriltag Detection Flowchart*
#### Drive Lap Low Level Logic

We will wait for prototyping. This flowchart will be completed as soon as possible.

#### Avoid Obstacle Low Level Logic

<img width="237" height="541" alt="image" src="https://github.com/user-attachments/assets/19685f7d-cdde-4cd4-a171-2ab8398d1598" />

*Figure 9. Avoid Obstacle Flowchart*

## High Level Pseudocode

```
BEGIN Start (Match Begins)

    // --- GLOBAL / SHARED STATE (volatile, monitored by ISRs) ---
    volatile matchTimeExpired = FALSE
    volatile obstacleFlag      = FALSE
    volatile lapCompleteFlag   = FALSE
    volatile pitStopDue        = FALSE
    volatile raiseFlagDue      = FALSE

    // --- INITIALIZATION ---
    Initialize_Sensors(IMU, ToF, Encoders, LapGate)
    pitBoxID   = Read_AprilTag()        // Assigned Pit Box 1-3
    flagRaised = FALSE
    pitDone    = FALSE
    lapCount   = 0

    // --- WAIT FOR START SIGNAL ---
    WHILE (Start_Triggered() == FALSE)
        WAIT
    END WHILE

    // --- ARM INTERRUPTS ---
    Start_Hardware_Timer(180)
    ATTACH_INTERRUPT(TIMER_180S, Timer_180s_ISR)      // fires once at 180s
    ATTACH_INTERRUPT(TOF_THRESHOLD, Obstacle_ISR)     // fires on proximity trigger
    ATTACH_INTERRUPT(LAP_GATE, LapComplete_ISR)       // fires on finish-line crossing

    // --- MAIN LAP LOOP (priority order: time > lap-event > obstacle > normal drive) ---
    LOOP
        // Priority 1: match timer — absolute override
        IF matchTimeExpired == TRUE THEN
            BREAK
        END IF

        // Priority 2: lap-boundary events (pit stop / flag raise) — outweigh obstacle handling
        IF pitStopDue == TRUE THEN
            pitStopDue = FALSE
            Navigate_To_Assigned_Pit_Box(pitBoxID)
            Drop_Red_Tire()
            Pick_Up_Different_Blue_Tire()
            Exit_Pit()
            pitDone = TRUE
            CONTINUE
        END IF

        IF raiseFlagDue == TRUE THEN
            raiseFlagDue = FALSE
            Raise_Flag()
            flagRaised = TRUE
            CONTINUE
        END IF

        // Priority 3: obstacle avoidance
        IF obstacleFlag == TRUE THEN
            obstacleFlag = FALSE
            Avoid_Obstacle_Maneuver()
            CONTINUE
        END IF

        // Priority 4: normal driving
        IF lapCompleteFlag == TRUE THEN
            lapCompleteFlag = FALSE
            IF 3_Laps_Complete(lapCount) == TRUE THEN
                BREAK
            END IF
        END IF

        Drive_Lap()
        CONTINUE

    END LOOP

    // --- FINISH SEQUENCE (only reached via normal 3-laps BREAK) ---
    IF matchTimeExpired == FALSE THEN
        Park_In_Assigned_Pit_Box()
    END IF

    Motors_OFF(PWM = 0)
    Stop_All_Actuators()

END Stop (Match Complete)


=====================================================
  INTERRUPT SERVICE ROUTINES (short, non-blocking, set flags only)
=====================================================
ON Timer_180s_ISR():
    matchTimeExpired = TRUE
END ISR

ON Obstacle_ISR():
    obstacleFlag = TRUE
END ISR

ON LapComplete_ISR():
    lapCount = lapCount + 1
    lapCompleteFlag = TRUE

    IF (lapCount == 1 OR lapCount == 2) AND (pitDone == FALSE) THEN
        pitStopDue = TRUE
    END IF

    IF (lapCount == 3) AND (flagRaised == FALSE) THEN
        raiseFlagDue = TRUE
    END IF
END ISR
```

## BOM

| Part            | **Manufacturer**       | **Part Number** | **Distributor** | **Distributo Part Number** | **Quantity** | **Price**   | **Total Price** | **Website URL**                                                                                                                                                            |
|-----------------|------------------------|-----------------|-----------------|----------------------------|--------------|-------------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nucleo – H753ZI | **STMicroelectronics** | **STM32H753ZI** | **Digitkey**    | **497-NUCLEO-H753ZI-ND**   | **2**        | **$40.81** | **$81.62**     | [NUCLEO-H753ZI STMicroelectronics \| Embedded MCU, DSP Evaluation Boards \| DigiKey](https://www.digikey.com/en/products/detail/stmicroelectronics/NUCLEO-H753ZI/21348937) |

## Analysis

### Coding Architecture Analysis

The specification table drives a hybrid architecture rather than a purely polled or purely interrupt-driven design. Several requirements demand a hard real-time guarantee independent of program state (MC02, MC16), several demand high-rate periodic execution (MC03, MC06), one demands rapid response to an asynchronous physical event (MC05), and two demand asynchronous handling of external serial communication (MC08, MC09). No single architecture satisfies all of these cleanly, so the coding architecture was evaluated against these specific requirements before a design choice was made.

An all-polling architecture, in which every sensor check, timer check, and obstacle check is evaluated sequentially inside one main loop, is the simplest to reason about and debug, since its behavior can be traced step by step with a logic analyzer or a PuTTY terminal, and it introduces no shared-state race conditions between concurrent contexts. However, this simplicity comes at the cost of determinism. Because the loop's effective period is the sum of whatever blocking operations run before each check, a long-running call such as Drive_Lap() or a tire-change sequence can delay the evaluation of the 180 s cutoff (MC02) or the 1 kHz PID update (MC03) by an unpredictable amount. This same property undermines MC16, since a watchdog requires an independent mechanism to detect a stalled main loop, and a purely polled loop has no path parallel to the one it is meant to supervise.

An all-interrupt-driven architecture, in which the timer tick, obstacle trigger, encoder edges, and lap-gate crossing each fire an interrupt service routine (ISR) that performs the corresponding action directly, resolves the timing problem: because ISRs preempt the main context immediately upon the hardware event, MC02, MC03, and MC06 are satisfied by construction. The drawback is that this pushes multi-step logic, including navigation to the pit box, PID computation, and I2C transactions, into interrupt context, which violates standard ISR design practice. I2C and UART calls inside an ISR can block for milliseconds, which corrupts the timing guarantees of any other interrupt that needs to fire during that window, a form of priority inversion.

The architecture adopted for this design is a combination of the two: interrupts are reserved for conditions that are genuinely asynchronous and timing-critical, specifically the 180 s match timer, the obstacle-proximity trigger, the lap-gate crossing, encoder ticks, and the IMU data-ready signal, and each of these ISRs does nothing more than set a flag or increment a counter. The main loop then polls these flags in a fixed priority order and carries out the corresponding multi-step logic (navigation, servo sequencing, maneuver execution) outside of interrupt context.

| **Criterion**                                                                            | **All Polling**                       | **All Interrupt**                                               | **Combined (ISR flags + main loop)**                                                                         |
|------------------------------------------------------------------------------------------|---------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| Meets MC02 (180 s ± 0.1 s cutoff)                                                        | Fails — loop period not bounded       | Meets                                                           | Meets                                                                                                        |
| Meets MC03 (1 kHz PID)                                                                   | Fails without a dedicated timer       | Meets                                                           | Meets (via TIM6 ISR)                                                                                         |
| Meets MC05 (obstacle detection before collision)                                         | Marginal — latency equals loop period | Meets, but risks ISR overrun if maneuver logic lives in the ISR | Meets — flag set in ISR, maneuver executed in main loop                                                      |
| Meets MC06 (AS5600 ≥ 500 Hz, no missed wrap)                                             | Marginal                              | Meets                                                           | Meets                                                                                                        |
| Meets MC08/MC09 (camera ACK ≤ 100 ms / 2 s timeout)                                      | Workable if loop is fast enough       | Workable, but a blocking ACK write inside a UART ISR is risky   | Meets — UART RX ISR sets a flag, timeout counted in main loop                                                |
| Debuggability                                                                            | Easiest                               | Hardest                                                         | Moderate — requires tracing flag state across the ISR/loop boundary                                          |
| CPU utilization while idle                                                               | Wastes cycles busy-waiting            | Efficient                                                       | Efficient                                                                                                    |
| Use of STM32H7 capabilities (NVIC priority levels, free RAM/Flash for RTOS-style design) | Underuses the hardware                | Overuses the interrupt controller, inviting priority inversion  | Matches intended use — NVIC priority levels map directly to the logical priority order used in the main loop |

### I2C bus analysis

#### Bus Assignment

| **Bus** | **3 – Bus Option**                                       | **4 – Bus Option**              |
|---------|----------------------------------------------------------|---------------------------------|
| I2C1    | **AS5600#1, VL6180X#1, BNO085**                          | **AS5600#1, VL6180X#1**         |
| I2C2    | **AS5600#2, VL6180X#2, VL53L7CX (re-addressed to 0x30)** | **AS5600#2, VL6180X#2**         |
| I2C3    | **AS5600#3, VL6180X#3**                                  | **VL53L7CX at 1MHz**            |
| I2C4    | **Not used**                                             | **AS5600#3, BNO085, VL6180X#3** |

All three AS5600 encoders run at 400 kHz in both options, so the choice of bus count does not change the encoder speed. The main speed difference is for the VL53L7CX, which can run at up to 1 MHz. [7]

The 3-bus option uses fewer pins and fewer I2C peripherals, and it makes routing and layout simpler. However, it has several drawbacks. The BNO085 [6] and the VL6180X [2] support a maximum of 400 kHz, so the VL53L7CX has to run at 400 kHz when it shares a bus with them. This slows down its 8x8 data readout. It also loads about 84 KB of firmware at startup. At 400 kHz this takes a couple of seconds, and the bus cannot be used by other devices during that time. In addition, the three AS5600 encoders share one address, the two VL6180X sensors share another, and the VL53L7CX defaults to the same address as the VL6180X, so the VL53L7CX must be re-addressed. This requires extra GPIOs and a fixed boot order. A multiplexer could be used instead, but it adds another component and another software layer.

The 4-bus option avoids these problems. Each bus has at most one device at any address, so no re-addressing, extra GPIOs, or boot sequencing is needed. The VL53L7CX is placed alone on I2C3, so it can run at 1 MHz, which suits its 8x8 data output, and its firmware upload cannot delay any other device. AS5600 #1 and #2 each share a bus only with a VL6180X, so a slow IMU read cannot delay them. AS5600 #3 shares I2C4 with the BNO085, so it does not have this protection. A slow IMU read can delay it, and if the BNO085 holds the clock line low, both devices on I2C4 are lost. Each bus can be tested separately, which makes a faulty device easier to find. The cost of this option is higher pin usage, more peripheral instances, and more layout work.

This benefit depends on using DMA or interrupt-driven I2C. With blocking HAL calls, the CPU waits for every transaction, including the 84 KB upload, so the extra buses provide little improvement.

#### Decision Matrix

| Criterion                                               | 3-Bus Option                                                                               | 4-Bus Option                                                                           |
|---------------------------------------------------------|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| Pin and peripheral usage                                | Lower                                                                                      | Higher                                                                                 |
| Layout and routing                                      | Lower                                                                                      | Higher                                                                                 |
| Address conflicts                                       | Present. The VL53L7CX must be readdressed to 0x30                                          | None                                                                                   |
| Extra GPIOs (XSHUT/LPn) and boot sequencing             | Required                                                                                   | Not required                                                                           |
| Bus speed                                               | All buses run at 400 kHz. The VL53L7CX shares I2C2 with a VL6180X, so it cannot use 1 MHz. | The VL53L7CX has its own bus (I2C3) and runs at 1 MHz. All other buses run at 400 kHz. |
| VL53L7CX firmware upload (about 84 KB)                  | Takes a couple of seconds at 400 kHz and blocks I2C2.                                      | Blocks only I2C3, and takes less time at 1 MHz.                                        |
| Encoder reads during a slow IMU read or firmware upload | AS5600 #1 and #2 may be delayed.                                                         | AS5600 #1 and #2 are not affected. AS5600 #3 can be delayed by the BNO085.          |
| A device holding the clock line low                     | May disable other devices on the same bus                                                  | AS5600 #3 and the BNO085 are lost together on I2C4. Other buses are not affected.     |
| Debugging                                               | Harder to locate a faulty device                                                           | One bus can be probed at a time                                                        |

#### Timer Resource Allocation

The master controller must allocate hardware timers for motor PWM generation, encoder feedback, servo control, and periodic control-loop execution. The current firmware references TIM1, TIM2, TIM3, TIM4, TIM5, TIM6, TIM8, and TIM12. Since multiple subsystems require hardware timers, their assignments must be reviewed to avoid peripheral conflicts.

The following table summarizes the timer resources currently identified for the motor and actuator subsystems.

| **Timer** | **Intended application** | **Design consideration**                |
|-----------|--------------------------|-----------------------------------------|
| TIM1      | Encoder Motor 1 feedback | Encoder Timer Overflow Analysis Section |
| TIM2      | Encoder Motor 2 feedback | Encoder Timer Overflow Analysis Section |
| TIM3      | Motor 1-4                | Verify encoder interface configuration  |
| TIM4      | Encoder Motor 3 feedback | Encoder Timer Overflow Analysis Section |
| TIM5      | Encoder Motor 4 feedback | Encoder Timer Overflow Analysis Section |
| TIM6      | PID control interrupt    | Configure for 1 kHz                     |
| TIM8      | Servo PWM                | Configure for 50Hz [8], [9]         |
| TIM12     | Tire Actuators PWM       | Verify available PWM channels           |

### Servo PWM Timing Rationale (TIM8)

The MG996R used for the flag-raising and tire-handling actuators belongs to the same analog servo family as the MG995 and MG997, and all three share an identical control interface: position control via pulse-width modulation at 50 Hz, a 20 ms period, with the commanded angle encoded in a pulse width of roughly 1000–2000 µs [8]. Unlike a motor-driver PWM signal, where the duty cycle sets average output voltage, this is a pulse-position protocol — a 1.5 ms pulse sets the neutral position, 1.0 ms drives the servo to one mechanical limit, and 2.0 ms drives it to the other. The 20 ms frame rate carries no information itself; it exists purely as the refresh interval that the servo's internal analog controller is built to expect, which is why it is fixed across the entire MG99x product line rather than being a parameter the designer can tune for the application.

The 50 Hz requirement is dictated by the servo's internal electronics rather than its mechanics, and deviating from it causes functional failure rather than a mere efficiency loss: operating the servo at any frequency other than 50 Hz leads to malfunction [8], since the servo's analog comparator circuit — which continuously matches the commanded pulse width against feedback from the internal potentiometer — is tuned to settle within that ~20 ms window. Driving the timer faster risks the comparator receiving a new command pulse before the prior correction cycle has settled, producing jitter, audible buzzing, and excess driver-stage heating, while driving it slower delays position correction enough that the servo holds its commanded angle weakly under load. For this reason, TIM8's auto-reload register is fixed to produce an unconditional 20 ms period, with only the compare register varied across the calibrated pulse-width range (typically 1000–2000 µs, extendable toward 500–2500 µs for the MG996R [9]) to span the servo's full mechanical travel without driving it into its end stops.

### Encoder Timer Overflow Analysis

Another consideration when selecting the encoder timers is the counter resolution. A 16-bit timer can count from 0 to 65,535 before overflowing. If the encoder count difference is calculated using a signed 16-bit difference, the maximum unambiguous change between samples is approximately 32,767 counts.

At a 100 Hz sampling frequency, the encoder accumulates more counts between updates than it would at 1 kHz. Increasing the sampling frequency to 1 kHz reduces the number of counts accumulated during each update by a factor of ten for the same motor speed. Therefore, the higher sampling frequency provides a larger safety margin against timer overflow and makes encoder displacement calculations more reliable. Proper rollover handling must still be implemented in the firmware.

### Back up start Button Debounce

Because PB13 is configured as an EXTI interrupt source, the backup start button requires a debounce strategy before its raw signal can be trusted by Start_Triggered(). The recommended approach is a software debounce window: the EXTI ISR performs no decision logic and instead only records that an edge occurred, setting a raw flag and capturing the current tick count [10]. A periodic task, either the 1 kHz control loop or a SysTick handler, then confirms that the pin has remained in its new state continuously for a minimum stability window, commonly in the 20–50 ms range, before the transition is accepted as a valid button press. This approach is necessary because mechanical switch contacts do not transition cleanly; measured bounce behavior shows several milliseconds of unsettled high/low transitions before a switch fully settles into its new state, and bounce duration varies across individual switches of the same type, so a conservative fixed window is preferable to tuning the delay to a single tested unit. This keeps the ISR simple — it only sets a flag, while the actual check happens outside the interrupt, matching the same ISR design used elsewhere in this project. A 50 ms debounce window is also short enough to leave plenty of room under the 100 ms start-response limit required by MC11.

## Prototype Result

<img width="636" height="675" alt="image" src="https://github.com/user-attachments/assets/cfa25121-d772-4b2c-8178-56f860358e8d" />

*Figure 10. Prototyping Data Collection*

<img width="1045" height="695" alt="image" src="https://github.com/user-attachments/assets/e225ea6e-0c49-4f56-b6b1-8ab1f724d84c" />

*Figure 11. Prototyping Set up*

Demo video link: https://www.youtube.com/watch?v=2XbI__R7x2Y for reference
## References

[1] "2027 IEEE SECON Game Manual V3, "- September. 2026. Available: https://ieeesoutheastcon.org/student-competitions/ 

[2] STMicroelectronics, "VL6180X — Proximity and ambient light sensing (ALS) module," Datasheet, Mar. 2016. Available: https://www.st.com/resource/en/datasheet/vl6180x.pdf

[3] ams OSRAM, "AS5600 — 12-Bit Programmable Contactless Potentiometer," Datasheet, Rev. 1-06, 2018. Available: https://www.mouser.com/datasheet/2/588/AS5600_DS000365_5-00-1877365.pdf

[4] NXP Semiconductors, "UM10204: I2C-bus specification and user manual," Rev. 7.0, Oct. 2021. Available: https://www.nxp.com/docs/en/user-guide/UM10204.pdf

[5] STMicroelectronics, ["STM32H7 Nucleo-144 boards (MB1364) - User manual"](https://www.st.com/resource/en/user_manual/um2407-stm32h7-nucleo144-boards-mb1364-stmicroelectronics.pdf), UM2407, STMicroelectronics, 2019.

[6] CEVA, Inc., "BNO08X Datasheet," Rev. 1.17, 2023. Available: https://www.ceva-ip.com/wp-content/uploads/BNO080_085-Datasheet.pdf

[7] STMicroelectronics, "VL53L7CX — Time-of-Flight 8x8 multizone ranging sensor," Datasheet, 2024. Available: https://www.st.com/resource/en/datasheet/vl53l7cx.pdf

[8] "MG995 Servo Motor: Pinout, Interfacing with Arduino, Features, Examples," microcontrollerslab.com. Available: https://microcontrollerslab.com/mg995-servo-motor-pinout-interfacing-with-arduino-features-examples/ (accessed Nov. 22, 2025).

[9] "How to Use MG996R: Pinouts, Specs, and Examples," Cirkit Designer Docs. Available: https://docs.cirkitdesigner.com/component/932f05c8-58a4-4a5e-97ac-f4170a031f4e/mg996r (accessed Nov. 22, 2025).

[10] J. G. Ganssle, "A Guide to Debouncing," The Ganssle Group, Rev. 3, June 2008. Available: <https://www.ganssle.com/debouncing.htm>
