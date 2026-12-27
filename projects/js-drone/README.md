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
- [ ] BOOT0 and reset
- [ ] SWD debug header
- [ ] IMU
- [ ] Motor drivers ×4
- [ ] Receiver UART, test points, mounting holes
- [ ] ERC clean, then PCB layout

Custom footprints are in `lib/JS_Drone.pretty`, registered with a `${KIPRJMOD}` path.

## Older design

`js_drone_pcb_rev_b_9_21.kicad_sch` is the earlier ESP32-based schematic, kept for reference.
