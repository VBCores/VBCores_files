[**English**](README.md) | [Русский](README.ru.md)

# VBCores PowerBoard 30A v0.5

## Overview

The VBCores PowerBoard 30A distributes power from two hot-swappable battery inputs to a robot's main loads and onboard computer. The board gives priority to `IN_1` and can switch automatically to `IN_2`. A hardware emergency stop disconnects the main loads while keeping the computer powered.

The board can operate without a controller in hardware mode. In firmware mode, a [VB32G4 module](../01-VB-Core32G4/README.md) selects the active input. The module can also monitor voltage and current on both inputs, read the emergency stop state, and communicate over CAN / CAN FD.

### Pinout

![PowerBoard 30A v0.5 connector pinout, solder jumpers, and operating modes](vb-powerboard-30a-v0_5-pinout.png)

[Download the pinout (PDF)](vb-powerboard-30a-v0_5-pinout.pdf)

## Main Specifications

| Parameter | Value |
| --- | --- |
| Input voltage | 7–50.4 V DC (up to 12S at 4.2 V per cell) |
| Maximum continuous board current | 30 A |
| Power inputs | 2 hot-swappable inputs with automatic switchover |
| Power outputs | MAIN OUT and PC OUT, both at unregulated battery voltage |
| Protection | Reverse polarity, overcurrent, short circuit, and selectable undervoltage cutoff |
| Controller | VB32G4 with STM32G474RE, optional in hardware mode |
| Monitoring | Voltage and current on each input |
| User interfaces | 2 RGB buttons, onboard buzzer, external buzzer connector |
| Communication | 2 parallel CAN / CAN FD connectors, I2C3 with selectable pull-ups |

### Dimensions

- Board size — 61 × 71 mm
- Mounting hole spacing — 55 × 65 mm
- Four mounting holes — 3 mm nominal on the pinout, 3.2 mm drill diameter in the v0.5 PCB layout

### Schematic

[![PowerBoard 30A v0.5 electrical schematic](vb-powerboard-30a-v0_5-schematic.png)](vb-powerboard-30a-v0_5-schematic.pdf)

[Download the schematic (PDF)](vb-powerboard-30a-v0_5-schematic.pdf)

## Power Connections

| Reference | Board marking | Connector | Function |
| --- | --- | --- | --- |
| X1 | `IN_1` | XT60PW-M | Primary battery input |
| X2 | `IN_2` | XT60PW-M | Backup battery input |
| X4 | `PC_OUT` | XT30PW-F | Auxiliary output for the onboard computer |
| X5 | `MAIN_OUT` | XT60PW-F | Main load output controlled by the emergency stop |

The board selects one battery at a time. Both outputs receive the selected battery's unregulated voltage. Only the path to X5 passes through the emergency stop switch circuit. All power and signal connectors share a common ground.

### Before Connecting Power

1. Disconnect both batteries before changing any [solder jumpers](#operating-modes).
2. Check that each battery stays within **7–50.4 V** throughout its operating range. A fully charged 12S pack at 4.2 V per cell reaches the **50.4 V** upper limit.
3. Check polarity at X1 and X2. Fit a separate fuse in each positive lead close to the battery.
4. Check that each load accepts the voltage range of **both** batteries. Use a DC-DC converter for loads that require a regulated supply.

The board does not charge batteries or balance individual cells.

### Power Switch and Emergency Stop

Use dry contacts for both switches. Keep X6 pin 4 (`EN`) connected to pin 5 (`GND`) for as long as the board should stay on. Opening this contact switches the board off.

Connect the emergency stop switch across X3 pin 2 (`MAIN_OUT_OFF`) and pin 1 (`GND`). X3 carries a control signal. **Do not route load current through X3.**

| X3 contact with the board enabled | MAIN OUT | PC OUT |
| --- | --- | --- |
| Open | On | On |
| Closed | Off | On |

**PC OUT remains live when the emergency stop is pressed.** The stop circuit acts directly on MAIN OUT in both operating modes, even without the controller module. When fitted, the controller reads HIGH on PB6 while the stop contact is closed.

### Status LEDs

| Location | Indication |
| --- | --- |
| Next to each input | Green indicates an enabled input. Red indicates reverse polarity. |
| Next to each output | The LED shows when that output is powered. |
| Underside of the board | A red fault LED identifies the affected input channel. |

## Operating Modes

Set the solder jumpers on the underside of the board before applying power.

| Jumper | Hardware mode | Firmware mode |
| --- | --- | --- |
| `FW_CTRL1` and `FW_CTRL2` | Leave both open | Close both |
| `3S`–`12S` cutoff banks | Close one jumper per input | Leave both banks entirely open |
| `CORE POWER` | The controller module is optional | Bridge `VCC_CORE` to `EN_MODE` |

### Hardware Mode

When both inputs are available, the board selects `IN_1`. If its voltage falls below its cutoff, the board switches to `IN_2` if that input is available. Each input has its own cutoff setting.

The table lists nominal undervoltage cutoffs. The `3S`–`12S` labels assume a full charge of 4.2 V per cell. For other battery chemistries, choose the cutoff by voltage. The jumper setting does not change the 7–50.4 V input range.

| Jumper | Cutoff voltage |
| --- | --- |
| 3S | 8.6 V |
| 4S | 11.5 V |
| 5S | 14.5 V |
| 6S | 17.5 V |
| 7S | 20.3 V |
| 8S | 23.3 V |
| 9S | 26.3 V |
| 10S | 29.3 V |
| 11S | 32.3 V |
| 12S | 34.8 V |

### Firmware Mode

Configure PA8 and PB11 as digital outputs. The table shows the requested input selection with both sources present and no active faults. When PA8 is LOW, `IN_1` takes priority regardless of the state of PB11.

| PA8 | PB11 | IN_1 | IN_2 |
| --- | --- | --- | --- |
| LOW | LOW or HIGH | On | Off |
| HIGH | LOW | Off | On |
| HIGH | HIGH | Off | Off |

## Voltage and Current Monitoring

| Signal | MCU pin | ADC channel | Measurement |
| --- | --- | --- | --- |
| `VIN_1` | PC0 | ADC12_IN6 | Primary input voltage |
| `VIN_2` | PC1 | ADC12_IN7 | Backup input voltage |
| `IMON_1` | PC2 | ADC12_IN8 | Primary input current |
| `IMON_2` | PC3 | ADC12_IN9 | Backup input current |

Configure PC0–PC3 as analog inputs with pull-ups and pull-downs disabled. Convert the ADC reading to volts using the ADC reference voltage before applying the formulas below. `Vpin` is the voltage at the MCU pin.

| MCU pins | Nominal conversion | Example |
| --- | --- | --- |
| PC0, PC1 | `VIN = 16 × Vpin` | 1.50 V corresponds to 24.0 V |
| PC2, PC3 | `I = Vpin / (0.10872 V/A)` | 1.0872 V corresponds to 10.0 A |

The 150 kΩ and 10 kΩ resistors form a 1:16 voltage divider. Each [LM74900-Q1 current monitor](https://www.ti.com/lit/ds/symlink/lm74900-q1.pdf#page=32) uses a 1 mΩ shunt, a 50 Ω set resistor, and a 6.04 kΩ monitor resistor. At 30 A, the nominal monitor voltage is 3.262 V, leaving about 38 mV of headroom with a 3.3 V ADC reference.

## User and Communication Connectors

### X6 and X7 — RGB Buttons

The `BUTTONS` solder jumper selects a 5 V or 12 V LED supply for both buttons. Match the setting to the LED rating.

| Pin | X6 — Power button | X7 — User button |
| --- | --- | --- |
| 1 | PA6 — Blue | PB2 — Blue |
| 2 | PA7 — Green | PB1 — Green |
| 3 | PC5 — Red | PB0 — Red |
| 4 | EN — Board enable | PA4 — User input |
| 5 | GND | GND |

Wire the user switch between X7 pins 4 and 5. PA4 connects directly to the MCU. Use 3.3 V logic on PA4 regardless of the `BUTTONS` setting.

### X8 — I2C3 and GPIO

The `I2C3` solder jumper selects 3.3 V or 5 V for both the connector supply and the 10 kΩ pull-ups on SDA and SCL.

| Pin | Signal | MCU pin |
| --- | --- | --- |
| 1 | GND | — |
| 2 | VCC | — |
| 3 | I2C3 SDA | PC9 |
| 4 | I2C3 SCL | PC8 |
| 5 | GPIO | PC7 |

Configure PC9 and PC8 as open-drain I2C signals. Pin 5 connects directly to PC7 and uses 3.3 V logic even when the jumper selects 5 V for VCC and the I2C pull-ups.

### X11 — External Buzzer

| Pin | Signal | MCU pin |
| --- | --- | --- |
| 1 | BUZ− | PB10 |
| 2 | +12 V | — |

Connect the positive buzzer lead to pin 2 and the negative lead to pin 1. PB10 controls the transistor that switches the negative lead. PB12 controls the onboard buzzer independently.

### X9 and X10 — CAN / CAN FD

Both connectors share one bus and have the same pinout. Use one 120 Ω terminator at each physical end of the bus. Close the `TERM` jumper on the VB32G4 module only if the board is at an end that has no other terminator.

| Pin | Signal |
| --- | --- |
| 1 | GND |
| 2 | CANL |
| 3 | CANH |

## Development Resources

- [VB32G4 controller documentation and SWD connector pinout](../01-VB-Core32G4/README.md#swd-interface)
- [VB32G4 v1.3 pinout (PDF)](../01-VB-Core32G4/vbcore32g4-v1_3-pinout.pdf)

### Photos

The photographed board is marked v0.4. Use the [v0.5 pinout](#pinout) above for connector and jumper locations.

<p float="left">
<img src="vb-powerboard-30a-v0_5-01.jpg" alt="PowerBoard component side with the VB32G4 module" width="300">
<img src="vb-powerboard-30a-v0_5-02.jpg" alt="PowerBoard underside with power connectors and cutoff jumpers" width="300">
</p>

### 3D Models and Textures

- [STEP model](vb-powerboard-30a.stp)
- [Top texture](vb-powerboard-30a-v0_5-texture-top.png)
- [Bottom texture](vb-powerboard-30a-v0_5-texture-bottom.png)

<p float="left">
<img src="vb-powerboard-30a-v0_5-render-1.png" alt="PowerBoard v0.5 top view" width="300">
<img src="vb-powerboard-30a-v0_5-render-2.png" alt="PowerBoard v0.5 bottom view" width="300">
</p>
