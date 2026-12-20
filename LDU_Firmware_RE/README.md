# Tesla Model S/X Large Rear Drive Unit (LDU) — Firmware Reverse-Engineering Package

**Date:** 20 Dec 2026 (Europe/Dublin)
**Source:** Plaintext Intel HEX files from `2019.12.1.1.mcu1` (`seed_artifacts_v2/di/`), read-only analysis on owned firmware.
**Primary target:** `DI_26_S-P85D_Master_CFG-1264.hex` (TI TMS320F2812 C28x DSP) + `subcomponent-id_51_difpga.hex` (Actel/Microsemi FPGA).
**Scope:** Functional motor-control, hardware interface, pinout, fault handling, CAN protocol, limits/sensors, and DBC for EV conversion work. Immobiliser, security access, seed-key, and flash password regions (`0x3F7FF8–0x3F7FFF`) were skipped as requested.

## Files in This Folder

| File | Description |
|---|---|
| `LDU_FIRMWARE_INVENTORY.md` | Complete classification of all 91 `di/` files (35 LDU DSP + 4 unique LDU FPGAs separated from SDU Rear & Front). |
| `LDU_FPGA_FINDINGS.md` | C28x ↔ FPGA McBSP-A sigma-delta phase-current protocol, EVA PWM (`9,936.4 Hz`), `D`CONA = 0x05F4` (`1.067 µs`), XINTF Zone 6, SPI-A. |
| `LDU_FPGA_REGISTER_MAP.csv` | Machine-readable register map for McBSP-A, EVA, EVB, XINTF, SYSCTRL, SPI-A, and GPIOE0. |
| `LDU_MCU_PINOUT.md` | TMS320F2812 GPIO mux/direction pinout breakdown (176-PGF reference). |
| `LDU_MCU_PINOUT.csv` | Machine-readable per-pin GPIO mux, direction, peripheral function, and evidence addresses. |
| `LDU_FAULT_HANDLING.md` | PWM enable/shutdown sequence, sigma-delta saturation checks, watchdog, and central fault logger (`0x3E76EE`). |
| `LDU_FAULT_REGISTERS.csv` | Machine-readable fault registers, RAM bitmaps, and confirmed fault IDs. |
| `LDU_BENCH_CAN_SPEC.md` | 500 kbps eCAN-A timing, complete TX (23 IDs + 27 `0x756` muxes) and RX (43 AWD / 38 RWD IDs) catalog, signal layouts, and bench bring-up notes. |
| `LDU_LIMITS_AND_SENSORS.md` | Sigma-delta current math, 16-channel ADC 2-point auto-calibration, dual-range fast channel, and operating limits. |
| `tesla_sx_ldu.dbc` | `cantools`-validated CAN database covering the confirmed LDU TX & key RX messages. |
| `LDU_AUDIT.md` | Multi-variant consistency audit across 9 LDU builds vs SDU Rear & Front. |

## Pass 2

`Pass2/` contains the second-pass audit (`LDU_PASS2_AUDIT.md`) and corrected CAN spec, DBC, MCU pinout, ADC channel map, FPGA findings and limits/sensors files. Where they differ from the first-pass files in this folder, Pass2 supersedes the first pass.
