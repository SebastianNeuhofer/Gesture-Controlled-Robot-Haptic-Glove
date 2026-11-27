# Gesture-Controlled Mobile Robot with Haptic Feedback Glove

Diploma thesis project (*Diplomarbeit*) at the **Higher Technical College (HTL) Salzburg, Department of Electrical Engineering**, school year 2019/20, completed in April 2020. **B&R Industrial Automation** was the cooperation partner. A team of four students built it.

The goal was a **teleoperation system**: a mobile robot with a 5-axis arm and a bionic five-finger gripper. The operator controls it with a **sensor glove** in real time:
- When the operator moves their hand, the arm or the chassis follows.
- When the operator bends a finger, the matching gripper finger follows.
- When the gripper closes around an object, the glove gives **haptic feedback**: the fingertips vibrate, and electrostatic brakes stop the operator's fingers from closing any further.

The motivation was remote handling in places that are dangerous for people.

## Video

<p align="center">
  <a href="https://www.youtube.com/watch?v=JQKarlmI2rI">
    <img src="https://img.youtube.com/vi/JQKarlmI2rI/maxresdefault.jpg" width="80%" alt="Video: the robot gripper being controlled with the haptic glove">
  </a>
  <br>
  <b>▶ <a href="https://www.youtube.com/watch?v=JQKarlmI2rI">Watch the project video on YouTube</a></b> (German, produced by TÜV AUSTRIA for the TÜV AUSTRIA Science Award)
</p>

<p align="center">
  <img src="images/system_cad.jpg" height="380" alt="CAD model of the complete system: mobile robot with arm and gripper, and the haptic glove">
  <img src="images/glove_flex_sensors.jpg" height="300" alt="Glove back plate with flex sensors">
</p>

## My role: the glove (mechanics, hardware, haptic feedback)

The project had four parts: robot, power supply, remote control (glove) and software. I was responsible for the **remote-control glove**:

- **Mechanical design** of the glove in Solid Edge. It is mostly 3D-printed in flexible filament and designed to fit different hand sizes.
- **Hardware concept and PCB design:** two stacked boards, a low-voltage logic board and a 1.5 kV high-voltage board, including sensor circuits, actuator drivers and a regulated HV supply.
- **Haptic feedback:**
  - *Tactile:* vibration motors in every fingertip.
  - *Kinesthetic:* home-made electrostatic brakes, inspired by research on wearable electrostatic brakes ("DextrES"), that lock each finger.
- With the team: project definition and planning, the submission documents, the final presentation and the written thesis.

The rest of the team did:
- the robot chassis and the receiver board,
- the battery system and electrical installation,
- all firmware and PLC software, including the glove firmware.

![System architecture](images/architecture.png)

## How the system works

| Subsystem | Implementation |
|---|---|
| **Glove controller** | Adafruit Feather M0 Bluefruit LE (ARM Cortex-M0+, nRF51822 BLE, LiPo charger), 3.7 V / 1200 mAh LiPo |
| **Hand motion** | Bosch BNO055 9-axis IMU (I²C) for hand orientation |
| **Finger angles** | 5 flex sensors in voltage dividers, read by an external 12-bit ADC (MCP3208, SPI) |
| **Release sensors** | 5 force-sensing resistors on top of the fingertips, read by the MCU's internal ADC |
| **User interface** | 2.4" TFT with resistive touch. Three tabs: *Info*, *Drive* (hand moves the chassis) and *Grip* (hand moves the arm, fingers move the gripper) |
| **Link** | Bluetooth Low Energy between the glove and the robot's receiver (ESP32) |
| **Robot** | B&R X20 Compact-S PLC, connected to the receiver over RS232. Four permanent-magnet synchronous motors with mecanum wheels on B&R ACOPOSmicro inverters. igus robolink 5-DOF arm on X20 stepper modules |
| **Gripper and sensing** | Bionic five-finger gripper driven by the receiver. 14 ultrasonic sensors (HC-SR04) around the chassis |
| **Power (robot)** | Li-ion battery pack with a BMS on the CAN bus |

## Glove mechanics

The glove is made of three assemblies:
- the **back plate**, which carries everything,
- the **electronics box**,
- the **fingertips**.

They are designed in Solid Edge and 3D-printed.

**Printing the thumb flat.** The back plate has to cover the top of every finger and of the thumb. The thumb, however, does not lie in the same plane as the fingers. I therefore designed a flat **unfolding of the thumb segment**, so that the whole back plate prints in one piece. Because the filament is flexible, the thumb can then be bent into its real position. I tuned the dimensions with **paper prototypes**: I printed the outline on paper and tried it on before printing.

<p align="center">
  <img src="images/thumb_unfolding.jpg" height="250" alt="Flat unfolding of the thumb segment (green: back plate, red: thumb top side)">
  <img src="images/paper_prototype.jpg" height="250" alt="Paper prototype used to fit the dimensions">
</p>

**Fitting different hand sizes.** Each finger strip contains a row of **X-shaped flexures**. When a finger bends, the strip has to get longer or shorter along the finger, and the flexures let it do that. This also helps the same glove fit different hand sizes.

<p align="center">
  <img src="images/length_compensation.jpg" width="70%" alt="X-pattern flexure for length compensation">
</p>

**Electronics box.** Both PCBs, the battery, the power switch and the 2.4" display are stacked into a compact box on the back of the hand.

<p align="center">
  <img src="images/electronics_box_exploded.jpg" height="330" alt="Electronics box – exploded view">
  <img src="images/electronics_box_section.jpg" height="330" alt="Electronics box – section view">
</p>

**Fingertips.** Each fingertip has two parts:
- an inner cap that holds the finger and contains the vibration motor,
- an outer cover that hides the wiring for the motor, the sensor and the brake electrode.

Each fingertip is wired to a 4-pin connector.

<p align="center">
  <img src="images/fingertip_exploded.jpg" height="280" alt="Fingertip – exploded view with vibration motor">
  <img src="images/fingertip_wiring.jpg" height="280" alt="Fingertip wiring">
</p>

## Haptic feedback

### Tactile: vibration motors
Each fingertip holds a 10 mm coin vibration motor (3 V, < 80 mA). A **ULN2803A** Darlington array drives the motors from an **MCP23017** I²C GPIO expander. The motors vibrate when the gripper reports contact with an object.

### Kinesthetic: electrostatic brakes (ES brakes)
Each finger has a thin steel-foil strip, the *finger strip*, which slides over a fixed strip on the back of the hand, the *hand strip*. A 13 µm polyimide film between the two strips acts as the dielectric. When about **1.5 kV** is applied, the two strips attract each other electrostatically. The friction this creates locks the finger in place.

I chose a **DC** design so that the brakes can be switched with MOSFETs:
- A boost converter raises the 3.7 V battery voltage to 5 V.
- An unregulated DC-DC module (XP Power A20P-5) converts 5 V to 1.5 kV.
- Unloaded, this module would overshoot far beyond 1.5 kV. An **op-amp feedback loop** therefore regulates its input, so the output stays at about 1.5 kV under any load. I simulated the regulation in SPICE.
- A 1 MΩ series resistor limits the current, and bleeder resistors discharge each brake when it is switched off.
- Each brake is switched by an **optocoupler and a MOSFET**, which keeps the MCU galvanically isolated from the HV side.

**Releasing the brake.** The brake blocks the finger in both directions, so it would also stop the operator from opening their hand. A force-sensing resistor on top of each fingertip solves this: when the operator pushes against the locked finger to open it, the sensor detects the push and the brake releases.

**Design insight: the gap is everything.** The holding force falls with the square of the electrode gap. In the model, I required at least about 20 N of holding force. At 1.3 kV and 10 cm² of overlap, that force is only reached up to a *total* gap of about 27 µm. Since the dielectric itself is 12.7 µm thick, the strips may sit at most about 14 µm further apart. Steel-foil edges also have to be cut burr-free, or they pierce the polyimide film and short the brake.

![ES brake force vs. electrode gap](images/es_brake_force.png)

## PCB design

The 1.5 kV section needs much larger clearances than the logic, so I split the electronics into **two boards** and stacked them as a "piggyback" pair behind the display. The microcontroller plugs directly onto the display's header. A second, parallel header row passes every MCU pin through to the boards below.

| Board | Contents |
|---|---|
| **LV board** | MCU header, MCP3208 ADC, MCP23017 I/O expander, flex-sensor and FSR dividers, ULN2803A vibration drivers, 5 V boost converter, sensor and motor connectors |
| **HV board** | 1.5 kV converter, op-amp regulation, 5 optocoupler and MOSFET channels, bleeder resistors, brake connector. Wide spacing between parts and traces, no copper pours, and HV-rated parts such as 2010-size high-voltage resistors |

<p align="center">
  <img src="images/pcb_lv_layout.png" width="52%" alt="LV board layout – top and bottom">
  <img src="images/pcb_hv_layout.png" width="46%" alt="HV board layout – top and bottom">
</p>

<p align="center">
  <img src="images/pcb_stack.jpg" height="300" alt="Stacked boards with MCU and display">
  <img src="images/pcb_stack_exploded.jpg" height="300" alt="Stacked boards – exploded view">
</p>

## Results

When the thesis was handed in, the robot and the glove were working prototypes:
- The glove's hand and finger motion was interpreted correctly and carried out by the chassis (*Drive* mode) or by the arm and gripper (*Grip* mode).
- Referencing and calibration of both systems ran fully automatically.
- Tactile feedback worked.
- The **kinesthetic ES brakes** were still in development, because building them to micrometre tolerances is very time-consuming.

## Tech stack

`Solid Edge` · `3D printing (flexible filament)` · `PCB design` · `High-voltage electronics` · `SPICE simulation` · `Adafruit Feather M0 BLE` · `BNO055 IMU` · `Flex sensors / FSR` · `SPI / I²C / BLE / RS232 / CAN` · `B&R X20 PLC` · `igus robolink`

> The full thesis (in German, 276 pages) is not published here. This repository describes my part of the project.
