# JS_Drone

Flight controller schematic and PCB for a small brushed-motor quadcopter.

## Current board: `js_drone_fc_rev_a` (STM32F411)

- **MCU:** STM32F411CEU6 (QFN-48), firmware in Rust
- **IMU:** MPU-6050 (I2C)
- **Power:** 1S LiPo on a JST-PH 2.0 connector, or USB-C; Schottky OR-ing into an AP2112K-3.3 LDO
- **USB:** USB-C (GCT USB4105) with USBLC6-2SC6 ESD protection; flashing over the STM32 DFU bootloader
- **Motors:** 4× 8520 brushed coreless, each switched by an AO3400A MOSFET with a flyback diode

### Schematic progress

- [x] Power: battery, USB, OR-ing diodes, regulator, power LED
- [x] USB data: CC resistors, ESD protection, D+/D− to PA11/PA12
- [x] STM32 power pins and decoupling
- [x] Crystal (25 MHz, YXC X322525MOB4SI) and 15 pF load capacitors
- [x] BOOT0 and reset buttons (BOOT0 pull-down, NRST filter cap)
- [x] SWD debug header (SWDIO, SWCLK, NRST)
- [x] IMU: MPU-6050 on I2C1 (PB6 SCL, PB7 SDA), INT on PB5
- [x] Motor drivers ×4 on TIM3 (M1–M4 = PA6, PA7, PB0, PB1)
- [x] Receiver UART on USART1 (PA9 TX, PA10 RX), 3.3 V, solder pads
- [x] Battery voltage sense (10k/10k divider to PA0) and status LED (PC13, active low)
- [x] Test points (+BATT, +3V3, GND, VBUS, I2C) and 4× M2 mounting holes
- [ ] ERC clean, then PCB layout

### Schematic sheets

The schematic uses KiCad 10 top-level sheets:

- `js_drone_fc_rev_a.kicad_sch`: Main (power, STM32, crystal, buttons, receiver, battery sense, status LED, test points)
- `usb-c.kicad_sch`: USB-C connector, CC resistors, ESD protection
- `misc.kicad_sch`: IMU
- `motor_channel.kicad_sch`: the four motor channels and the SWD header

### Schematic images

SVG exports of each sheet, in `outputs/schematic/` (click a sheet to open it full size). Re-export them after schematic changes.

**Main:** power, STM32, crystal, buttons, receiver, battery sense, status LED, test points

[![Main sheet](outputs/schematic/1-main.svg)](outputs/schematic/1-main.svg)

**USB-C**

[![USB-C sheet](outputs/schematic/2-usb-c.svg)](outputs/schematic/2-usb-c.svg)

**IMU**

[![IMU sheet](outputs/schematic/3-imu.svg)](outputs/schematic/3-imu.svg)

**Motor channels and SWD**

[![Motor channels sheet](outputs/schematic/4-motors-swd.svg)](outputs/schematic/4-motors-swd.svg)

Custom footprints are in `lib/JS_Drone.pretty`, registered with a `${KIPRJMOD}` path.

## Older design

`js_drone_pcb_rev_b_9_21.kicad_sch` is the earlier ESP32-based schematic, kept for reference.
