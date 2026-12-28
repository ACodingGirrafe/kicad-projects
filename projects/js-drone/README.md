# JS_Drone

A flight controller for a small quadcopter with brushed motors and a 1S LiPo battery. One 42 × 42 mm board holds the processor, motion sensor, motor drivers, power supply and USB.

![Top of the board](outputs/renders/js-drone-top.png)

| | |
|---|---|
| **Board** | `js_drone_fc_rev_a`, rev A, 42 × 42 mm, 2 layers, 1.6 mm FR4 |
| **Status** | Designed, routed and ready to order; not yet built or tested |
| **MCU** | STM32F411CEU6 (Cortex-M4F, up to 100 MHz) with a 25 MHz crystal |
| **IMU** | MPU-6050, 3-axis gyro and 3-axis accelerometer, on I2C |
| **Motors** | 4 × 8520 brushed coreless |
| **Battery** | 1S LiPo (3.0–4.2 V), JST-PH 2.0 mm connector |
| **USB** | USB-C, for flashing and serial |
| **Mounting** | 4 × M2 holes on a 36 × 36 mm square |
| **Firmware** | Planned in Rust; not in this repo yet |

## How it works

```
1S LiPo ──┬────────────────────────► motors 1–4 ──► AO3400A MOSFETs ──► GND
          │                                              ▲
          └─► Schottky ─┐                                │ PWM (TIM3)
                        ├─► 3.3 V regulator ──► STM32F411 ┤
USB-C ─────► Schottky ──┘                        ▲  ▲  ▲  └─► status LED
                                                 │  │  │
                               MPU-6050 (I2C) ───┘  │  └─── battery voltage (ADC)
                               receiver (UART) ─────┘
```

The controller repeats one loop while flying:

1. Read rotation rate and acceleration from the MPU-6050. Its interrupt pin signals when a new sample is ready.
2. Read the pilot's stick commands from the receiver over the UART.
3. Compare the drone's actual motion with what the pilot asked for, and work out a correction for each axis.
4. Mix the corrections into four motor speeds and update the four PWM outputs.

It also measures the battery voltage, so the firmware can warn or land before the cell is over-discharged.

## Connections

The front of the drone is the edge with the receiver pads. Left and right are as seen from above.

### Motors

| Motor | Position | Pads | MCU pin | Timer |
|---|---|---|---|---|
| M1 | Rear right | J3 | PA6 | TIM3_CH1 |
| M2 | Front right | J4 | PA7 | TIM3_CH2 |
| M3 | Rear left | J5 | PB0 | TIM3_CH3 |
| M4 | Front left | J6 | PB1 | TIM3_CH4 |

Each motor has a `+` and a `−` pad. Swap a motor's two wires to reverse its direction. Diagonal motors should spin the same way, and neighbouring motors opposite ways.

### Everything else

| Connector | Signals |
|---|---|
| J1 battery | `+` and `−`. **Check polarity against the board markings before plugging in**: JST-PH leads are sold wired both ways round, and there is no reverse-polarity protection. |
| J2 USB-C | USB 2.0 on PA11 (D−) and PA12 (D+) |
| J7 SWD | 3V3, DIO (PA13), CLK (PA14), GND, RST |
| J8 receiver | 3V3, GND, T1 (PA9, board transmits), R1 (PA10, board receives) |

| Other MCU signal | Pin |
|---|---|
| IMU clock, data, interrupt | PB6, PB7, PB5 |
| Battery voltage (half the real voltage) | PA0 |
| Status LED (on when low) | PC13 |

## Using the board

**First power-up, without propellers or motors**

1. With nothing connected, check that +BATT and 3V3 are not shorted to GND, using the test points on the back.
2. Connect USB. The power LED should light, and TP2 should read 3.3 V.
3. Flash the firmware and check that the IMU responds.
4. Connect the battery and test one motor at a time. **Keep the propellers off** until the motor order and directions are confirmed.

**Flashing over USB**

1. Hold **BOOT**, tap **RST**, then release **BOOT**.
2. The STM32 appears as a DFU device. Flash it with `dfu-util` or STM32CubeProgrammer.
3. Tap **RST** to run the firmware.

An ST-Link or similar probe on the SWD header can flash and debug without the buttons.

**Receiver:** 3.3 V serial receivers that use a normal, non-inverted UART, such as ExpressLRS/CRSF, connect directly. SBUS is inverted, and the STM32F411's UART can't invert it, so SBUS needs an external inverter.

## Components

| Part | Used for | Why this one |
|---|---|---|
| STM32F411CEU6 | Main processor | Hardware floating point for the control loop, built-in USB and a USB bootloader, enough timers, and good Rust support |
| MPU-6050 | Motion sensing | Gyro and accelerometer in one very well documented part |
| AO3400A × 4 | Motor switches | Turns on fully from a 3.3 V signal, with low resistance |
| SS14 × 4 | Motor flyback diodes | Absorb the voltage spike each time a motor switches off |
| AP2112K-3.3 | 3.3 V supply | Low dropout, needed to get 3.3 V from a single cell; 600 mA |
| SS14 and B5819W | Battery and USB power inputs | Let either source power the board without feeding into the other |
| USBLC6-2SC6 | USB protection | Protects the data lines from static |
| YXC X322525MOB4SI | 25 MHz crystal | Accurate clock, which USB requires |

The board uses 58 parts in 25 different types. The full list is in the [bill of materials](outputs/fab/js_drone_fc_rev_a_bom.csv).

## Design decisions

**Brushed motors and 1S.** One small MOSFET per motor is enough, so the drivers fit on the flight controller and no separate ESCs are needed. The cost is less thrust and motors that wear out sooner than brushless ones.

**All four motors on one timer.** TIM3 drives every motor, so the outputs share one PWM frequency and stay in step.

**Motors stay off during boot.** Each MOSFET gate has a 10 kΩ pull-down, so the motors can't spin while the STM32 is starting or being flashed. A 100 Ω series resistor on each gate limits the switching current.

**Motors run straight from the battery.** Only the logic goes through the regulator, which keeps motor current out of the 3.3 V supply. USB can power the logic but never the motors, so the board is safe to program on a desk.

**Battery sensing by a simple divider.** Two 10 kΩ resistors halve the voltage, so a full 4.2 V cell reads 2.1 V, inside the ADC's range. A 100 nF capacitor smooths motor noise.

![Bottom of the board](outputs/renders/js-drone-bottom.png)

**Layout**

- The IMU is on the centreline and away from the motor drivers, with no copper beneath it on the top layer.
- Each motor's MOSFET, diode and pads sit together in the corner nearest that motor, which keeps the high-current loops short.
- Motor power travels on a wide track around the bottom of the board. The middle of the bottom layer is left as ground.
- The crystal and the decoupling capacitors sit next to the pins they serve.
- All surface-mount parts, including both buttons, are on the top, so only one side needs assembly.

## Known limits of rev A

- **Battery connector current.** JST-PH contacts are rated for about 2 A, and four 8520 motors at full throttle can draw several times that. It suits bench tests and gentle flying. For hard flying, solder the battery leads directly or change the connector in rev B.
- **Low battery.** The input diode and regulator each drop some voltage, so the 3.3 V rail starts to sag as the cell gets low. Land at about 3.5 V.
- **No reverse-polarity protection** on the battery input.
- **Obsolete IMU.** The MPU-6050 is discontinued and costs about $20 at JLCPCB (December 2026). It stays in rev A because the newer sensors checked can't use JLCPCB's Economic assembly, and their Standard assembly needs a board of at least 70 × 70 mm. A finished layout with the LSM6DSV16X is in the Git history (commit `04f910c`) as a starting point for rev B.
- **No barometer, GPS or flight log memory.** The board stabilises the drone but can't hold altitude or position.

## Manufacturing

To order from JLCPCB, upload the three files in [`outputs/jlcpcb-order/`](outputs/jlcpcb-order/), in this order:

| File | For |
|---|---|
| `1-gerbers.zip` | Board fabrication: Gerbers and drill files (works with any board maker) |
| `2-bom.csv` | Assembly: parts list with JLCPCB part numbers |
| `3-cpl.csv` | Assembly: positions, with rotations corrected for JLCPCB's parts library |

Reference files, not for the JLCPCB order, are in [`outputs/fab/`](outputs/fab/):

| File | For |
|---|---|
| `js_drone_fc_rev_a_bom.csv` | Parts list |
| `js_drone_fc_rev_a_positions.csv` | Pick-and-place positions, with KiCad's rotations |
| `drc_report.txt` | Final design rule check |

Order settings: 2 layers, 42 × 42 mm, 1.6 mm, 1 oz copper, any solder mask colour. The tightest features are 0.2 mm tracks, 0.15 mm gaps and 0.3 mm drilled holes, which standard board services handle.

For JLCPCB assembly, choose Economic and top side, then upload `2-bom.csv` and `3-cpl.csv`. J2 and Y1 may start unticked because JLCPCB rates them difficult to place; tick them by hand. D1 is ordered as a B5819W, which has the same 40 V, 1 A rating as the SS14 in the schematic and fits its SOD-123 footprint. Check the placement preview before paying.

## Schematic

The schematic uses KiCad 10 top-level sheets, so open the `.kicad_pro` file rather than a single sheet. SVG exports are in `outputs/schematic/`; click one to see it full size.

**Main** (`js_drone_fc_rev_a.kicad_sch`): power, STM32, crystal, buttons, receiver, battery sense, status LED, test points

[![Main sheet](outputs/schematic/1-main.svg)](outputs/schematic/1-main.svg)

**USB-C** (`usb-c.kicad_sch`): connector, CC resistors, ESD protection

[![USB-C sheet](outputs/schematic/2-usb-c.svg)](outputs/schematic/2-usb-c.svg)

**IMU** (`misc.kicad_sch`)

[![IMU sheet](outputs/schematic/3-imu.svg)](outputs/schematic/3-imu.svg)

**Motor channels and SWD** (`motor_channel.kicad_sch`)

[![Motor channels sheet](outputs/schematic/4-motors-swd.svg)](outputs/schematic/4-motors-swd.svg)

## Progress

- [x] Schematic
- [x] Component placement
- [x] Routing and design rule check
- [x] Fabrication files
- [ ] Order and assemble
- [ ] Bring-up
- [ ] Rust firmware
- [ ] First flight

Custom footprints are in `lib/JS_Drone.pretty`, registered with a `${KIPRJMOD}` path.

## Older design

`js_drone_pcb_rev_b_9_21.kicad_sch` is an earlier ESP32-based schematic, kept for reference.
