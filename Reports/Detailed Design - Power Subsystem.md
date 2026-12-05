# Power Subsystem

Author: Hadassah Ranghiuc

The Power Subsystem is responsible for storing, converting, distributing, protecting, and monitoring electrical energy across the autonomous robotic system. It acts as the electrical backbone. The Power Subsystem ensures stable, noise-free voltage regulation for onboard compute, sensing, drive, and electronics under static and heavy dynamic load conditions.

## Key Responsibilities

* **Energy Acceptance & Storage:** This accepts primary DC power from the onboard OVONIC 3S 11.1 V 6500 mAh 120C LiPo battery pack. This battery specifies a 120C discharge rating and an EC5 power Connector [11].
* **Power Conversion & Bus Regulation:** Routes fused, E-stop-switched battery voltage directly to the drivetrain motor drivers (`VBUS_HI`, 9.0 - 12.6 V). This steps down battery voltage using high-efficiency switching buck converters to generate isolated, regulated 5.0 V for compute/camera and 5 V / 6V servo rails. This includes onboard 3.3 V regulation for low-voltage sensors and start button logic [2, 10].
* **Safety & Hardware Isolation:** This integrates an inline primary ATO blade fuse, a DaierTek main power switch, and an industrial Mxuteuk mushroom emergency stop (E-Stop) switch to physically interrupt the high-current paths to the motors, the actuators, and the converters [12, 18, 19].
* **Telemetry & System Health:** This monitors battery voltage, bus current, temperature, and fault conditions (under-voltage sag, over-current, thermal limits). This communicates power-health telemetry to the global controller over the I²C bus.

## Specifications and Constraints

### Electrical Specifications

* **Source:** OVONIC 3S 11.1V 6500 mAh 120C LiPo Battery Pack [11]
  * **Operating Voltage Range:** 9.0 V to 12.6 V
    * The minimum operating voltage threshold must respect the limits of the motor, converter, and battery manufacturer.
  * **Nominal Voltage:** 11.1 V
  * **Continuous Discharge Rating:** 120C
  * **Theoretical Stored Energy:** $E_{\text{bat}} = V_{\text{nom}} \times C = (11.1\text{ V})(6.5\text{ Ah}) = 72.15\text{ Wh}$ [11]
  * **Theoretical Continuous Discharge Capability:** $I_{\text{max}} = C_{\text{Ah}} \times C\text{-rating} = (6.5\text{ Ah})(120) = 780\text{ A}$ [11]
    * This is not the expected robot current draw.
  * **Battery Connector:** EC5
* **Drivetrain Bus (`VBUS_HI` - Raw Fused/Switched Battery)**
  * **Voltage:** 9.0–12.6 V DC
    * This is direct from the protected battery bus.
    * No boost stage required.
  * **Drivetrain Load:** 4x JGB37-520 12 V 333 RPM encoder gearmotors + 1x Greartisan 12 V 550 RPM gearmotor (5 DC motors in total) [17]. All of this is driven via Cytron MDD10A dual-channel drivers (5–30 V input, 10 A continuous / 30 A peak per channel) [5].
* **Compute Rail (`5V_COMP`)**
  * **Conversion:** Switching buck converter stepping battery voltage down to a regulated 5.0 V rail [2]
  * **Loads:** OpenMV N6 camera (5V, 4.7–5.7V range, ~150 mA), microcontroller (STM32H753ZITx / Teensy 4.1), and PCA9685 logic reference [6, 10]
* **Servo Actuation Rail (`5V_SERVO` / `6V_SERVO`)**
  * **Conversion:** Dedicated second switching buck converter (5 V 15 A Volrantise module or adjustable buck set to 6.0 V). It is electrically isolated from the compute rail to prevent brownouts.
  * **Loads:** 3x to 4x Deegoo-FPV MG996R high-torque digital servos via PCA9685 power bus (~1.4–2.5 A stall per servo) [4]
* **3.3 V Logic & Sensor Rail (`3V3_LOGIC`)**
  * **Conversion:** Regulated 3.3 V output from the microcontroller's onboard linear regulators (within Teensy 4.1's 230 mA external limit), or a dedicated 3.3 V buck stage [7].
  * **Loads:** BNO085 IMU, AS5600 magnetic encoders, VL6180X / VL53L7CX ToF distance sensors, `START_PB` push button, and 3.3 V GPIO/I²C pull-ups [8, 9].
* **Distribution Voltage Limit:** All onboard power distribution rails operate at $\le 30\text{ V}$ DC.

### Safety, Standards, & Ethical Constraints

* **Over-Current Protection:** Uses inline primary ATO blade fuses, with fuse holders placed immediately after the battery positive terminal. They are sized to protect wiring harnesses and downstream circuitry from fault currents [18, 19].
* **Emergency Stop Isolation:** Uses the Mxuteuk mushroom E-Stop switch, which must physically interrupt the main current path here. It cuts power to all motors, actuators, and power converters. Resetting the E-Stop does not restart the actuators [12, 13].
* **Battery Safety:** Must use a safety-design reference for a sealed secondary lithium system [15]. Charging occurs in an open, well-ventilated area within a $0\text{–}45^\circ\text{C}$ temperature range using an approved balance charger. Remove the battery from the robot whenever practical and when robot operation is disabled [12].
* **IEEE Code of Ethics:** Designed in accordance with the IEEE Code of Ethics for operator safety and to transparently distinguish between manufacturer specifications, theoretical calculations, and estimates [14].

### Physical & Integration Constraints

* **Thermal & Ampacity Margins:** Wire gauges (AWG), copper traces, and connector pins must exceed the calculated continuous and peak current, with a minimum of 20% thermal margin [19].
* **Starting Volume Envelope:** The entire robot, including the power subsystem, must fit within the $12\text{ in} \times 12\text{ in} \times 12\text{ in}$ competition starting cube [13]. The target layout is $11.75\text{ in} \times 11.75\text{ in} \times 11.75\text{ in}$, which provides a 0.25 in mechanical margin and supports tool-free battery replacement in $< 60\text{ s}$.
* **Robot Mass Limit:** The total robot mass must remain below 12 kg [12].

## Overview of Proposed Solution

The power architecture routes energy from the OVONIC 3S LiPo battery through the inline primary ATO blade fuse, DaierTek main power switch, and Mxuteuk mushroom E-Stop switch onto the protected main power bus (`VBUS_HI`, 9.0–12.6 V). From this bus, power splits into three isolated functional branches:

1. **Drivetrain Branch (`VBUS_HI` $\rightarrow$ Cytron MDD10A Drivers $\rightarrow$ 5 DC Motors):** Directly from the battery voltage, it feeds the Cytron MDD10A motor drivers (5–30 V input). It eliminates unnecessary boost conversion losses [5].
2. **Compute & Vision Branch (`VBUS_HI` $\rightarrow$ Buck Converter #1 $\rightarrow$ `5V_COMP` $\rightarrow$ `3V3_LOGIC`):** Steps the battery voltage down to a clean, low-noise 5.0 V bus for the OpenMV N6 camera and Teensy 4.1 [2, 6, 7]. The onboard 3.3 V regulators supply the 3.3 V sensors and start pushbutton.
3. **Servo Actuation Branch (`VBUS_HI` $\rightarrow$ Buck Converter #2 $\rightarrow$ `5V_SERVO` / `6V_SERVO`):** Dedicated switching buck converter supply for the MG996R servos via the PCA9685 rail. This isolates high-torque servo transient spikes from the 5 V compute and 3.3 V sensor rails [10].

![Power Subsystem Block Diagram](../assets/Block%20Diagram.png)

## Interface with Other Subsystems

### Power Interfaces

* **Battery:** High-current connector (EC5/XT60)
* **Drivetrain Power:** High-current screw terminal connection feeding the Cytron MDD10A motor drivers with local bulk decoupling capacitors ($470\,\mu\text{F}$) for back-EMF and PWM noise suppression
* **Compute Power:** Regulated low-noise 5 V rail supplying the Teensy 4.1 and OpenMV Cam, with 3.3 V local rails powering sensors and push-button logic
* **Actuation/Servo Power:** Dedicated 5 V or 6 V buck converter outputting power to feed the PCA9685 servo power rail for the pit-stop tire exchange and flag-raising MG996R servos

### Control & Telemetry Interfaces

* **E-Stop Loop:** Hardwired safety loop that physically disconnects the positive power bus and disables the converter/actuator outputs, paired with a latched fault state requiring a manual reset
* **Power Status / Rail Lines:** Open-drain status lines routed to the microcontroller to confirm rail stability before arming actuators
* **Telemetry ($\text{I}^2\text{C}$ Bus):** Reports battery voltage, bus current, temperature, and active fault flags to the global controller

## Buildable Schematic

The schematic shows all connection paths, wire gauges, component identifiers, fuse ratings, and test point screw terminals:

![Buildable Schematic](../assets/Buildable%20Diagram.png)

### Component Reference & Measurement Values

* **BT1:** OVONIC 3S 11.1V 6500 mAh 120C LiPo Battery
* **F1:** Primary Inline ATO Blade Fuse & Holder
* **SW1:** DaierTek Main Power Switch
* **SW2:** Mxuteuk Mushroom Emergency Stop Switch
* **U1:** Volrantise DC 12V / 24V $\rightarrow$ 5 V 15 A Switching Buck Converter
* **U2:** Dedicated Switching Buck Converter (5 V 15 A Volrantise or 6.0 V adjustable buck)
* **U3–U5:** Cytron MDD10A Dual-Channel DC Motor Drivers
* **U6:** PCA9685 16-Channel PWM Servo Driver
* **C1–C6:** $470\,\mu\text{F}$ low-ESR ceramic/electrolytic bypass capacitors across motor driver inputs, servo rail, and buck converter outputs for PWM noise suppression
* **TP1–TP4:** Screw-terminal / pin-header test points for `BAT+`, `VBUS_HI`, `5V_COMP`, `5V/6V_SERVO`, `3V3_LOGIC`, and `GND`

## Wiring & Harness Layout

![Circuit Diagram](../assets/Circuit2.0.png)

* **Wire Sizing & No Breadboards:** Wire gauges (AWG) and connectors must handle continuous and peak currents with at least a 20% thermal margin. Do not route high-current motor or servo power through a solderless breadboard.
* **Grounding Strategy:** Tie the battery negative, buck converter grounds, motor driver grounds, and microcontroller/sensor grounds to a clean common ground reference so high-current motor/servo return paths do not disturb 3.3 V sensor and logic signals.
* **Thermal & Labeling:** Keep buck converters and power terminals ventilated/mounted with adequate thermal clearance. Converter heat dissipation follows $P_{\text{loss}} = P_{\text{in}} - P_{\text{out}}$ (for example, at 30 W output and 85% efficiency, $P_{\text{loss}} \approx 5.29\text{ W}$). Clearly label all switches, fuses, voltage rails, and screw-terminal test points.

## Operational Flowchart

![Operational Flowchart](../assets/flowchart2.0.png)

### Bill of Materials (BOM)

| Item # | Part Name | Qty | Unit Cost ($) | Extended Cost ($) |
| :--- | :--- | :---: | ---: | ---: |
| 1 | DC 12/24V to 5V 15 A Step Down Converter | 2 | $10.99 | $21.98 |
| 2 | 3S LiPo (OVONIC 3S 11.1V 6500 mAh 12C) | 1 | $68.99 | $68.99 |
| 3 | Switch (DaierTek Main Power Switch) | 1 | $6.39 | $6.39 |
| 4 | E-Stop (Mxuteuk Mushroom E-Stop Switch) | 1 | $11.99 | $11.99 |
| 5 | Inline Fuse and Holder (30A) | 3 | $7.79 | $23.37 |
| **Subtotal** | - | - | - | **$132.72** |

## Analysis of Crucial Design Decisions

### 1. Battery Capacity & Energy Assessment

* **Energy Capacity:** OVONIC 3S 11.1V 6500 mAh LiPo packs are used:
  $$E_{\text{bat}} = 11.1\text{ V} \times 6.5\text{ Ah} = 72.15\text{ Wh}$$
* **Runtime Calculation:** An estimated average operational power draw of around 120 W across the drivetrain motors, compute hardware, and auxiliary sensors is used, assuming an 85% converter efficiency:
  $$\text{Runtime} = \frac{72.15\text{ Wh} \times 0.85}{120\text{ W}} = 0.511\text{ hours} = 30.66\text{ minutes}$$
* **Discharge Rating Verdict:** With a 120C discharge rating, the pack provides up to $780\text{ A}$ continuous headroom ($6.5\text{ Ah} \times 120\text{C}$) to minimize voltage sag [11].

### 2. Switching vs. Linear Converters & Microcontroller / Camera / Servo Rails

* **Efficiency & Thermal Dissipation:** Stepping down from a 9.0 V to 12.6 V 3S LiPo to 5 V for the 5 V microcontroller, 5 V OpenMV N6 camera, and servos allows a switching buck converter to operate at 85% to 95% efficiency, preserving battery runtime and minimizing heat. By contrast, a linear regulator wastes $(V_{\text{in}} - V_{\text{out}}) \times I$ as heat, which would overheat the enclosure [1, 2, 19].
* **Logic Protection:** Using a switching buck converter to feed the microcontroller's 5 V input and the OpenMV N6 camera—while using local/onboard 3.3 V regulation within current limits for 3.3 V sensors and the start pushbutton—maintains high efficiency while protecting 3.3 V-only GPIO pins from 5 V levels.
* **Transient & Brownout Prevention:** Keeping high-current motor drivers (such as the Cytron MDD10A across 5 motors) and 3 MG996R servos on dedicated power paths/converters with bypass capacitors prevents servo or motor current spikes from causing brownouts on the microcontroller or camera.

![Switching vs Linear Converters](../assets/Switching%20vs%20Linear.png)

> **Figure #1:**  
> The graphs paint a visual picture of the difference between using a switching and linear converter [1].

### 3. Ethics & Safety

* **Balanced Charging:** Mandatory balanced charging within safe temperature limits ($0\text{–}45^\circ\text{C}$ temperature window), with the battery removed from the robot and operation disabled during charging [12].
* **Over-Current Protection:** Inline primary fuses and thermal-margin wiring/traces across battery branches prevent harness melting/overheating or thermal runaway during fault conditions.
* **Rail Isolation & Brownout Prevention:** Separating `VBUS_HI`, `5V_COMP`, and `5V/6V_SERVO` onto independent conversion branches with local $470\,\mu\text{F}$ bypass capacitors prevents high-current motor stall and servo actuation transients from browning out the microcontroller or camera [4, 5].
* **Clear Physical Labeling:** High-visibility labeling on the Mxuteuk E-Stop switch, main power switch, fuses, rails, and test point screw terminals ensures safety for operators and maintainers.

---

## References

[1] Renesas Electronics, "Linear vs. Switching Regulators: Unlocking the Best Power Solution for Your Design," *Renesas Power Management*. [Online]. Available: https://www.renesas.com/en/products/power-management/linear-vs-switching-regulators. [Accessed: Nov. 20, 2026].

[2] Texas Instruments, "Basic Calculation of a Buck Converter's Power Stage," Appl. Rep. SLVA477C. [Online]. Available: https://www.ti.com/lit/an/slva477c/slva477c.pdf. [Accessed: Nov. 20, 2026].

[3] CQRobot, "30:1 Metal DC Geared-Down Motor 37Dx49.8L mm 6V or 12V, with Mounting Bracket." [Online]. Available: https://cqrobot.com/product/CQR37D12V-D. [Accessed: Nov. 20, 2026].

[4] Handson Technology, "MG996R Metal Gear Servo Motor User Guide." [Online]. Available: https://www.handsontec.com/dataspecs/motor_fan/MG996R.pdf. [Accessed: Nov. 20, 2026].

[5] Cytron Technologies, "10Amp 5V–30V DC Motor Driver, 2 Channels (MDD10A) User's Manual," Rev. 2.0. [Online]. Available: https://my.cytron.io/c-industry/c-dc-motor-drivers/p-10amp-5v-30v-dc-motor-driver-2-channels. [Accessed: Nov. 20, 2026].

[6] OpenMV, "OpenMV N6 Product Specifications." [Online]. Available: https://openmv.io/products/openmv-n6. [Accessed: Nov. 20, 2026].

[7] PJRC, "Teensy 4.1 Development Board." [Online]. Available: https://www.pjrc.com/store/teensy41.html. [Accessed: Nov. 20, 2026].

[8] STMicroelectronics, *VL6180X Proximity and Ambient Light Sensing Module Datasheet*. [Online]. Available: https://www.st.com/en/datasheet/vl6180x.pdf. [Accessed: Nov. 20, 2026].

[9] STMicroelectronics, *VL53L5CX Time-of-Flight 8×8 Multizone Ranging Sensor Datasheet*. [Online]. Available: https://www.st.com/resource/en/datasheet/vl5315cx.pdf. [Accessed: Nov. 20, 2026].

[10] NXP Semiconductors, *PCA9685 16-Channel, 12-Bit PWM Fm+ I²C-Bus LED Controller Datasheet*. [Online]. Available: https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf. [Accessed: Nov. 20, 2026].

[11] OVONIC, "3S 11.1 V 6500 mAh 120C LiPo Battery with EC5 Connector." [Online]. Available: https://www.ovonicshop.com/products/ovonic-120c-3s-6500mah-11-1v-lipo-battery-for-arrma-ec5-plug. [Accessed: Nov. 20, 2026].

[12] IEEE Region 3 SoutheastCon Game Design Committee, *IEEE SoutheastCon 2027 Hardware Competition Stock Car Race — Game Manual 1*, Rev. 3.0, Sep. 18, 2026.

[13] IEEE Region 3 SoutheastCon Game Design Committee, *IEEE SoutheastCon 2027 Hardware Competition Stock Car Race — Game Manual 2*, Rev. 3.0, Oct. 4, 2026.

[14] IEEE, "IEEE Code of Ethics," *IEEE Policies*, Sec. 7.8. [Online]. Available: https://www.ieee.org/about/corporate/governance/p7-8. [Accessed: Nov. 23, 2026].

[15] International Electrotechnical Commission, *IEC 62133-2:2017+AMD1:2021, Secondary Cells and Batteries Containing Alkaline or Other Non-Acid Electrolytes — Safety Requirements for Portable Sealed Secondary Lithium Cells and for Batteries Made From Them, for Use in Portable Applications — Part 2: Lithium Systems*. [Online]. Available: https://webstore.iec.ch/en/publication/70017. [Accessed: Nov. 20, 2026].

[16] International Organization for Standardization, *ISO 13849-1:2023, Safety of Machinery — Safety-Related Parts of Control Systems — Part 1: General Principles for Design*. [Online]. Available: https://www.iso.org/standard/73481.html. [Accessed: Nov. 20, 2026].

[17] Greartisan, "DC 12 V 550 RPM Gear Motor, High Torque Electric Micro Speed Reduction Geared Motor." [Online]. Available: https://underyours.com/products/greartisan-dc-12v-550rpm-gear-motor-high-torque-electric-micro-speed-reduction-geared-motor-centric-output-shaft-37mm-diameter-gearbox. [Accessed: Nov. 20, 2026].

[18] DAIER Switches, "Waterproof 12V 12AWG ATO/ATC In-line Blade Fuse Holder," *DAIER Switches Product Catalog*, 2025. [Online]. Available: https://www.daierswitches.com/products/waterproof-12v-12awg-ato-atc-in-line-blade-fuse-holder?variant=42527516590273. [Accessed: Nov. 22, 2026].

[19] WinWinChip, "Robotic Power & Protection Design Guide: PMIC Selection, Thermal & Safety," *WinWinChip Blog*, Jun. 17, 2026. [Online]. Available: https://www.winwinchip.com/blog/detail/robotic-power-protection-design-guide-pmic-selection-thermal-safety-2026/89.html. [Accessed: Nov. 20, 2026].
