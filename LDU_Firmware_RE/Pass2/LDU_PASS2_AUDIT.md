# Tesla Model S/X Large Rear Drive Unit (LDU) — Pass 2 Independent Audit

**Date:** 20 Dec 2026 (Europe/Dublin)
**Primary firmware checked (raw Intel HEX):**
- `DI_26_S-P85D_Master_CFG-1264.hex` (Performance LDU, AWD Master, Model S)
- `DI_26_X-P90D_Master_L405_CFG-1266.hex` (Performance LDU, AWD Master, Model X)
- `DI_26_S-P85_Single_Tesla_TC_CFG-1265.hex` (Performance LDU, RWD Single, Model S)
- `DI_24_S-85_Single_TeslaTC_CFG-1244.hex` (Base LDU, RWD Single, Model S)
- `DI_13-35-0_S-85D_Master_CFG-33506.hex` (SDU Rear Master) & `DIS_13-35-1_ModelS_Slave_CFG-33510.hex` (SDU Front Slave)
- All 4 LDU FPGA images (`subcomponent-id_33`, `34`, `50`, `51_difpga.hex`) + SDU FPGA (`id_58`)

**Independent cross-checks used:**
- TI TMS320F2812 datasheet (`tms320f2812.txt`, SPRS174) and TI TMS320x281x Event Manager Reference Guide (`SPRU065E`, Figure 5-15, p. 5-24)
- `ModelS_PT_common.dbc` (from Damien's desktop)
- Damien's `Tesla-Drive-Unit` public repo (`AMPSEAL_PINOUT_NEW_V2.ods`, `temp_resistance_ldu.ods`, `README.md`, `CAN_MSG_Formats_v1.odt`)

**Scope:** Functional motor control, hardware interface, pinout, CAN protocol, limits/sensors, and DBC only. Immobiliser, security access, seed-key, authenticity (`0x276`), and flash password regions (`0x3F7FF8–0x3F7FFF`) were excluded.

**Confidence tags:** `[C]` confirmed from firmware bytes / TI docs · `[I]` inferred from hardware architecture & cross-checks · `[H]` hypothesis

---

## 1. Claim-by-Claim Verdict Summary

| # | First-Pass Claim | Verdict | Pass 2 Finding & Evidence | Conf |
|---|---|---|---|---|
| 1 | `DBTCONA` is at `0x7415` (not `0x7414`) | **CONFIRMED** | Verified in TI `SPRS174` (`tms320f2812.txt` line 6204) and `SPRU065E` Fig 5-15 (p. 5-24): `0x7411 COMCONA`, `0x7413 ACTRA`, `0x7415 DBTCONA`, `0x7417..19 CMPR1..3`. | `[C]` |
| 2 | LDU writes `DBTCONA = 0x05F4` (`1.067 µs`), SDU writes `0x03F4` (`0.640 µs`), all 3 dead-band timers enabled | **CONFIRMED (with caveat)** | Raw HEX verified: LDU `1264` (`@0x3E81F6`) & Base `1244` (`@0x3E68EA`) write `0x05F4`; SDU Rear `33506` (`@0x3E81EA`) & Front `33510` (`@0x3DFB10`) write `0x03F4`. Per `SPRU065E`: `DBT[11:8]=5` (or `3`), `EDBT3..1[7:5]=111` (**all 3 enabled**), `DBTPS[4:2]=101` (`/32`), `HISPCP=0` (`HSPCLK=150 MHz`) → `5×32/150 = 1.0667 µs` (LDU) and `3×32/150 = 0.6400 µs` (SDU). **Caveat:** Because `PWM1..6` pass through the Actel FPGA and IGBT gate-driver hardware, **`1.067 µs` is the confirmed DSP on-chip EVA dead time** (a lower bound); additional hardware dead time or shoot-through interlock in the FPGA/gate drivers cannot be ruled out from DSP firmware alone. | `[C]` |
| 3 | PWM frequency is `9,936.4 Hz` (`T1PR = 0x1D7C = 7,548`) | **CONFIRMED** | Raw HEX verified: `PLLCR = 0x000A` (`@0x3EB119`, 150 MHz), `HISPCP = 0` (`@0x3EDE76`), `T1PR = 0x1D7C` (`@0x3E81C9`), `T1CON = 0xC802` (continuous up-down, TPS=/1). `150,000,000 / (2 × 7,548) = 9,936.407 Hz`. | `[C]` |
| 4 | McBSP-A sigma-delta midpoint `25,326` (`0x9D12 = -25326`), saturation `[-27,849, +27,850)`, Phase B inverted, `Ic = -(Ia + Ib)` | **CONFIRMED (+ root cause)** | Raw HEX at `0x3F1F6D..0x3F1FEC` verified word-for-word. `DRR2 + 0x9D12` (Phase A), `-(DRR1 + 0x9D12)` (Phase B), bounds `-0x6CC9` (`-27,849`) to `< +0x6CCA` (`+27,849` inclusive). **Root cause:** `37³ = 50,653`, and `50,653 / 2 = 25,326.5` — this matches a 3rd-order sinc3 sigma-delta decimator with decimation ratio `R = 37`. | `[C]` |
| 5 | eCAN-A bitrate is `500 kbps` (`CANBTC = 0x00130152`) | **CONFIRMED** | Verified `BRPREG=19` (`BRP=20`), `TSEG1REG=10` (11 TQ), `TSEG2REG=2` (3 TQ), `SJWREG=1` (2 TQ) → 15 TQ. TI `tms320f2812.txt` confirms F2812 eCAN clock = `SYSCLKOUT` (150 MHz): `150 MHz / (20 × 15) = 500,000 bps` exact. | `[C]` |
| 6 | `0x106` (`DI_torque1`) torque scaling `0.5 Nm/LSB` (`-2048..+2047.5 Nm`), 4-bit counter & 4-bit checksum in byte 7 | **CORRECTED** | **Major error in Pass 1.** Both `0x3E1D2F` disassembly and `ModelS_PT_common.dbc` confirm: `DI_torqueDriver` (bits 0..12) and `DI_torqueMotor` (bits 16..28) are **`0.25 Nm/LSB`** (raw 13-bit signed `-1,024.0..+1,023.75 Nm`, normal clip `±750 Nm`), `DI_torque1Counter` is **3-bit at bits 13..15** (`@0x3E1DBD: << #0xd`), `DI_soptState` is 3-bit at bits 29..31, and `DI_torque1Checksum` is a **full 8-bit checksum in byte 7 (bits 56..63)** computed as `(ID_lo + ID_hi + sum(byte[0..6])) & 0xFF` (`@0x3E1DE3..0x3E1DF0`). | `[C]` |
| 7 | `0x136` (`DI_torque3`) torque scaling `0.5 Nm/LSB` & counter at bits 56..59 | **CORRECTED** | Per `ModelS_PT_common.dbc`, `0x136` is `DI_slaveCommand`: `DI_slaveTorqueCmd` (bits 0..12) and `DI_slaveTcLimit` (bits 16..28) are **`0.25 Nm/LSB`**, `DI_slaveCommandCounter` is bits 44..47, `DI_slaveCommandChecksum` is bits 56..63. Confirmed **AWD Master-only** (absent in RWD Single `1265`/`1244`). | `[C]` |
| 8 | `0x306` (`DI_temperature`) byte order & signals | **CORRECTED** | Pass 1 swapped Byte 0 and Byte 5 and omitted Bytes 6–7. Confirmed by `0x3E1754` + `ModelS_PT_common.dbc`: **Byte 0 = `DI_pcbT`**, Byte 1 = `DI_inverterT`, Byte 2 = `DI_statorT`, Byte 3 = `DI_dcCapT`, Byte 4 = `DI_heatsinkT`, **Byte 5 = `DI_inletT`** (all `1 °C/LSB, offset -40`), **Byte 6 = `DI_inverterTpct`** (`0.4%/LSB`), **Byte 7 = `DI_statorTpct`** (`0.4%/LSB`). | `[C]` |
| 9 | Message names/layouts for `0x126`, `0x256`, `0x266`, `0x267`, `0x276`, `0x286`, `0x316`, `0x346`, `0x356`, `0x366`, `0x526`, `0x556`, `0x656` | **CORRECTED** | Pass 1 inferred several names incorrectly. Corrected against `ModelS_PT_common.dbc` + firmware tables: `0x126 = DI_motorControl`, `0x256 = DI_state` (corrected bitfields), `0x266 = DI_power` (corrected bitfields: `aps12V`, `dissipation`, `mechPower`, `statorCurrent`, `drivePowerMax`, `regenPowerMax`), `0x267 = DI_vehicleEstimates`, `0x276 = DI_authenticityMsg` (**excluded from functional DBC** per immobiliser exclusion), `0x286 = DI_crossCheck`, `0x316 = DI_maxT`, `0x346/0x356/0x396` = warning bitmaps (`DI_w001..w192`), `0x366 = DI_alertMatrix5` (user alerts, not traction), `0x526 = DI_alertLog`, `0x556 = DI_temperature2` (`ph1..3Temp`), `0x656 = DI_info`. | `[C]` |
| 10 | Complete TX ID catalog (21 periodic + UDS + `0x756`) | **CORRECTED (+2 IDs)** | Full Flash scan of `1264`/`1265`/`1244`/`1266` found **two additional TX IDs** at `0x3F0D8E`: **`0x206`** (DLC 8, fn `0x3E2DAB`) and **`0x236`** (DLC 5, fn `0x3E12F0`). Total = **24 TX IDs + `0x616` UDS** on AWD Master (**23 + `0x616`** on RWD Single, omitting `0x136`). | `[C]` |
| 11 | RX ID catalog: 43 AWD Master vs 38 RWD Single | **CONFIRMED (+ Model X diff)** | Exact 38 RWD IDs and 43 AWD IDs verified across `1244`, `1265`, `1264`, `1266`. AWD adds `0x115`, `0x155`, `0x2D5`, `0x2E5`, `0x332`. **New find:** Model X (`1266`) replaces Model S's `0x5A8` with `0x5F8`. | `[C]` |
| 12 | `GPIOB0` mux/direction in `LDU_MCU_PINOUT.csv` | **CORRECTED** | Pass 1 listed `GPIOB0` as `mux_bit=0, GPIO_IN`. Raw HEX at `0x3E5A24` executes `OR GPBMUX, #0x0001`, setting `GPIOB0` to peripheral function **`PWM7`** (matching `GPIOB1..5 = PWM8..12`). | `[C]` |
| 13 | `CAN_MSG_Formats_v1.odt` in Damien's repo | **CHECKED (note)** | `CAN_MSG_Formats_v1.odt` documents the open-source `stm32-sine` CANOpen/cantx protocol (not Tesla OEM CAN), so `ModelS_PT_common.dbc` + LDU firmware disassembly were used for OEM CAN cross-checks. | `[C]` |

---

## 2. Progress on Pass 1 Open Items

### 2.1 Exact FPGA Part Number — **UNRESOLVED** (header value confirmed, part number not)
- All 4 LDU FPGA hex files (`subcomponent-id_33`, `34`, `50`, `51_difpga.hex`) and SDU `id_58` are Actel DirectC `.dat` images (`259,392 bytes`, header `Designer 9.1.0.18` on LDU, `9.1.5.1` on SDU).
- Bytes `0x001F-0x0022` hold `CF 21 A1 03`, a little-endian 32-bit value `0x03A121CF` whose low 12 bits give manufacturer `0x0E7` (Actel/Microsemi) `[C]`. Offset `0x003E` holds `0x04DC` (1,244) `[C]`; its meaning is not confirmed.
- **The exact Actel/Microsemi FPGA part number remains unresolved.** It is not confirmed from the image header. ProASIC3 `A3P125` is a hypothesis only `[I]`: the value was not matched against a vendor IDCODE table, and Actel reuses IDCODEs across ProASIC3/IGLOO parts. Reading the part marking on the board would settle it.
- Decoding note: the `.hex` records hold 16 data bytes but advance the address by 8 (word addressing). Placing records at literal byte addresses overlaps them and gives a corrupted header (`Designer8`, `21 a1 03 01` at `0x10`), which is why a byte-addressed check does not find this value.

### 2.2 Phase-Current Gain (Amps per Count) — **RESOLVED TO FIRMWARE EQUATIONS `[C]`**
- Internal per-unit (p.u.) base current is confirmed as **`I_base = 1,800.0 A`** in **Q28** (`1.0 p.u. = 2²⁸`), cross-checked identically across three independent scaling constants:
  - `0x3E87F4` (`0x756` mux `0x20` `DI_motorIA/IB/IC`, `0.1 A/LSB`): `0x046500` (`288,000`) → `288,000 >> 4 = 18,000` = `1,800.0 A`.
  - `0x3E0C8A`: `0x00E100` (`57,600` = `288,000 / 5`).
  - `0x3E6DA9`: `0x007080` (`28,800` = `288,000 / 10`).
- **Runtime FOC gain (`0x3EC226` & `0x3F1FC4`):** Identical in both Performance (`1264`) and Base (`1244`) LDU firmware:
  - `gain = ((trim << 16) × 0x01B599) >> 28` (where `0x01B599 = 112,025`, and `trim` is the per-board EEPROM word at `0x3F8D78` / `0x3F8D79`, validated in `0x3E9359..0x3E9375` to lie in **`[0x1000, 0x3000]`**).
  - `Ia_Q28 = (((raw - 25326) << 13) - Ia_offset) × gain >> 16`.
  - In Amps: **`I_phase [A] = (raw - 25326) × (trim / 4096) × 0.093898 A/count`** (`0.0939..0.2817 A/count` across the valid EEPROM trim range).
- **Offset telemetry (`0x756` mux `0x20` `DI_offsetA` @ `0x3E87D0`):** Uses fixed constant `0x0C04DE00` (`201,645,568 ≈ 1,800 × 0x01B599`) to convert raw `Ia_offset` to `0.1 A/LSB`, giving **`0.075119 A/count`** (`±1,902.5 A` at `±25,326` counts). Because the per-board `trim` value lives in external SPI EEPROM, exact amps/count on a specific physical LDU board is `0.093898 × (EEPROM_trim / 4096) A/count`.

### 2.3 ADC Channel Assignments & Temperature Sensors — **PARTIALLY RESOLVED `[C]`+`[I]`**
- **Hardware ADC sequencer map decoded completely `[C]`** from `0x3E6E08–0x3E6E1E`:
  - `ADCTRL3 |= 0x0007` → **Simultaneous Sampling Mode (`SMODE_SEL = 1`)**, `ADCCLK = 25 MHz`.
  - `ADCMAXCONV = 0x0033` (4 pairs in SEQ1 = 8 results; 4 pairs in SEQ2 = 8 results).
  - **SEQ1 (`9,936.4 Hz`, `ADCCHSELSEQ1 = 0x6510`):** `ADCRESULT0/1 = A0/B0`, `2/3 = A1/B1`, `4/5 = A5/B5`, `6/7 = A6/B6` (**dual-range fast sensor pair**).
  - **SEQ2 (`496.8 Hz` = every 20 PWM cycles, `ADCCHSELSEQ3 = 0x7342`):** `ADCRESULT8/9 = A2/B2`, `10/11 = A4/B4` (**2-point auto-calibration references** read at `0x3E6E3B`), `12/13 = A3/B3`, `14/15 = A7/B7`.
- **Temperature sensor multiplexing `[I]`:** Per Damien's LDU hardware documentation (`README.md`), all temperature thermistors on the LDU logic board are read through a **dual 4:1 analog multiplexer** into two slow SEQ2 ADC channels, feeding `0x306` (`pcbT`, `inverterT`, `statorT`, `dcCapT`, `heatsinkT`, `inletT`) and `0x556` (`ph1Temp`, `ph2Temp`, `ph3Temp`). Damien's bench measurements (`temp_resistance_ldu.ods`) confirm two distinct NTC curves: Heatsink (`82 kΩ @ 13.5 °C` → `13 kΩ @ 60 °C`) and Case/Stator (`17.4 kΩ @ 13.5 °C` → `2.7 kΩ @ 48 °C`). Which exact SEQ2 pin (`A2/B2/A3/B3/A7/B7`) maps to each individual voltage rail / mux output remains to be traced through the RAM-resident ADC ISR (`0x0090EE` / `0x008813`).

---

## 3. Base LDU vs Performance LDU & RWD vs AWD Master (Bench Relevance) `[C]`

- **Hardware control loop (identical across all 4 checked LDU builds `1244`, `1265`, `1264`, `1266`):** Same `T1PR = 0x1D7C` (`9,936.4 Hz`), `DBTCONA = 0x05F4` (`1.067 µs`), `ACTRA = 0x0999`, McBSP-A midpoint `25,326`, gain base `0x01B599`, and `500 kbps` CAN.
- **RWD Single (`1244` Base S-85, `1265` Perf P85) vs AWD Master (`1264` P85D, `1266` X-P90D):**
  - RWD Single omits TX `0x136` (`DI_slaveCommand`) and listens for **5 fewer RX IDs** (38 vs 43 — drops Front SDU `0x115`, `0x155`, `0x2D5`, `0x2E5` and `0x332`). For standalone bench use with stock firmware, RWD Single builds have fewer CAN dependencies.
  - Model X (`1266`) replaces Model S RX `0x5A8` with `0x5F8`.
- **Base S-85 (`1244`) vs Performance P85 (`1265`):** Identical TX/RX CAN ID lists (23 TX + UDS, 38 RX). Differences are in Flash calibration tables and FPGA pairing (`id_33/50` for Base S-85 vs `id_34/51` for Performance P85/P85D/P90D).

---

## 4. Pinout Cross-Check (MCU vs Ampseal V2 Connector)

- `AMPSEAL_PINOUT_NEW_V2.ods` confirms the OEM 23-pin external interface: `IGN +12V` (Pin 1), `BRAKE ON N.O.` / `BRAKE OFF N.C.` (Pins 2–3), `CAN H/L` (Pins 4–5, bridged to 19–20 → F2812 `GPIOF6/F7`), `CHG PROXIMITY` (Pin 6), `HVIL IN/OUT` (Pins 7–8), `ENC +5V/A/B/GND` (Pins 9, 10, 16, 17 → F2812 EVB `CAP4/CAP5` on `GPIOB8/B9`), `ACCEL 1 & 2` (Pins 12–15, 21–22 → F2812 ADC), `12V T30` (Pin 23).
- Corrected `GPIOB0` in `LDU_MCU_PINOUT.csv`/`.md` to `GPBMUX = 1` (`PWM7`, confirmed `@0x3E5A24`).
