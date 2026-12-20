# Rear LDU (Model S/X) — Limits, Current Scaling, ADC Map & Temperature Sensors (Pass 2 Corrected)

**Date:** 20 Dec 2026 (Europe/Dublin) — Pass 2 Verified & Corrected
**Primary firmware:** `DI_26_S-P85D_Master_CFG-1264.hex` (cross-checked against `DI_24_S-85_Single_TeslaTC_CFG-1244.hex`, `ModelS_PT_common.dbc`, and `temp_resistance_ldu.ods`).

---

## 1. Phase-Current Sensing & Scaling (McBSP-A Sigma-Delta) `[C]`

- **Hardware architecture:** Two phase currents (`Ia`, `Ib`) sampled via clocked 1-bit sigma-delta modulators → Actel/Microsemi flash FPGA (exact part number not confirmed from the image header) 3rd-order sinc3 decimator (`R = 37`, `0..50,653`, midpoint `25,326`) → C28x McBSP-A `DRR2`/`DRR1`. Third phase computed as `Ic = -(Ia + Ib)`.
- **Saturation window (`0x3F1F8E–0x3F1FA7`):** `[-27,849, +27,849]` inclusive around midpoint `25,326`.
- **Internal per-unit base:** **`I_base = 1,800.0 A`** in **Q28** (`1.0 p.u. = 2²⁸`), verified across `0x3E87F4` (`0x046500`), `0x3E0C8A` (`0x00E100`), and `0x3E6DA9` (`0x007080`).
- **Runtime FOC gain (`0x3EC226` / `0x3F1FC4`, identical on Base `1244` & Perf `1264`):**
  `I_phase [A] = (raw - 25326) × (trim / 4096) × 0.093898 A/count`
  where `trim` is the per-board SPI EEPROM calibration word (`0x3F8D78` / `0x3F8D79`), validated to lie in `[0x1000, 0x3000]` (`0.0939..0.2817 A/count`) at `0x3E9359`.
- **Offset telemetry (`0x756` mux `0x20` `DI_offsetA` @ `0x3E87D0`):** `0.075119 A/count` (`±1,902.5 A` at `±25,326` counts).

---

## 2. 16-Channel Simultaneous-Sampling ADC Map (`0x3E6E08–0x3E6E3B`) `[C]`

The F2812 ADC runs in **Simultaneous Sampling Mode** (`ADCTRL3 |= 0x0007`, `SMODE_SEL = 1`, `ADCCLK = 25 MHz`), with `ADCMAXCONV = 0x0033` (4 pairs in SEQ1, 4 pairs in SEQ2):

| Sequencer & Rate | Result Regs | F2812 Pins | Firmware Role | Conf |
|---|---|---|---|---|
| **SEQ1** (`9,936.4 Hz`, EVA SOC, `ADCCHSELSEQ1 = 0x6510`) | `ADCRESULT0 / 1` | `ADCINA0 / ADCINB0` | Fast analog pair 0 | `[C]` |
| | `ADCRESULT2 / 3` | `ADCINA1 / ADCINB1` | Fast analog pair 1 | `[C]` |
| | `ADCRESULT4 / 5` | `ADCINA5 / ADCINB5` | Fast analog pair 2 | `[C]` |
| | `ADCRESULT6 / 7` | `ADCINA6 / ADCINB6` | **Dual-range fast sensor** (`0x3F2113–0x3F2185`, hysteresis `0x0300 / -0x0200` → `0x3F87CA`) | `[C]` |
| **SEQ2** (`496.8 Hz`, every 20 PWM cycles, `ADCCHSELSEQ3 = 0x7342`) | `ADCRESULT8 / 9` | `ADCINA2 / ADCINB2` | Slow analog pair (rails / temp mux) | `[C]` |
| | `ADCRESULT10 / 11` | `ADCINA4 / ADCINB4` | **2-point ADC auto-calibration references** (read `@0x3E6E3B`) | `[C]` |
| | `ADCRESULT12 / 13` | `ADCINA3 / ADCINB3` | Slow analog pair (rails / temp mux) | `[C]` |
| | `ADCRESULT14 / 15` | `ADCINA7 / ADCINB7` | Slow analog pair (rails / temp mux) | `[C]` |

See `LDU_ADC_CHANNEL_MAP.csv` for the machine-readable table.

---

## 3. Temperature Sensors & Bench NTC Data (`temp_resistance_ldu.ods`)

- Per Damien's LDU board documentation (`Tesla-Drive-Unit/README.md`), all LDU temperature thermistors are multiplexed via a **dual 4:1 analog multiplexer** into slow SEQ2 ADC channels, feeding CAN `0x306` (`DI_pcbT`, `DI_inverterT`, `DI_statorT`, `DI_dcCapT`, `DI_heatsinkT`, `DI_inletT`) and `0x556` (`DI_ph1Temp`, `DI_ph2Temp`, `DI_ph3Temp`) `[C]`+`[I]`.
- Bench thermistor measurements from `temp_resistance_ldu.ods`:
  - **Heatsink NTC:** `13.5 °C → 82 kΩ`, `23 °C → 53 kΩ`, `26 °C → 39 kΩ`, `35.5 °C → 29 kΩ`, `43 °C → 22.3 kΩ`, `50 °C → 17.8 kΩ`, `55 °C → 15 kΩ`, `60 °C → 13 kΩ`.
  - **Case / Stator NTC:** `13.5 °C → 17.4 kΩ`, `20 °C → 11.5 kΩ`, `25 °C → 8.5 kΩ`, `31 °C → 5.8 kΩ`, `35 °C → 4.7 kΩ`, `41 °C → 3.7 kΩ`, `44.5 °C → 3.1 kΩ`, `48 °C → 2.7 kΩ`.

---

## 4. Operating Limits Summary (Pass 2 Corrected)

| Quantity | Value / Range | Evidence | Conf |
|---|---|---|---|
| **PWM switching frequency** | **`9,936.4 Hz`** (`T1PR = 7,548`, up-down @ 150 MHz) | `0x3E81C9`, `0x3EB119`, `0x3EDE76` | `[C]` |
| **DSP on-chip EVA dead-band** | **`1.067 µs`** (`DBTCONA = 0x05F4`, lower bound; FPGA/gate-driver may add more) | `0x3E81F6`, TI `SPRU065E` | `[C]` |
| **CAN torque range (`0x106`, `0x136`)** | **`-1,024.0 .. +1,023.75 Nm`** raw 13-bit signed (**`0.25 Nm/LSB`**; normal clip `±750 Nm`, 1.0 p.u. = `800 Nm`) | `0x3E1D4D–0x3E1D9F`, `ModelS_PT_common.dbc` | `[C]` |
| **CAN torque estimate (`0x116`)** | **`-1,024.0 .. +1,023.5 Nm`** raw 12-bit signed (`0.5 Nm/LSB`) | `0x3E3664`, `ModelS_PT_common.dbc` | `[C]` |
| **CAN temperature range (`0x306`, `0x556`)** | **`-40 .. +215 °C`** (`1 °C/LSB, offset -40 °C`; normal DBC ceiling `120–200 °C`) | `0x3E1754`, `ModelS_PT_common.dbc` | `[C]` |
| **CAN `DI_motorCurrent` (`0x126`) / `DI_statorCurrent` (`0x266`)** | **`0 .. 2,047 A`** (11-bit unsigned, `1 A/LSB`) | `ModelS_PT_common.dbc` | `[C]` |
| **CAN `DI_vBat` (`0x126`)** | **`0 .. 511.5 V`** (10-bit unsigned, `0.5 V/LSB`, nominal 280–405 V) | `ModelS_PT_common.dbc` | `[C]` |
| **Speed encoder capture** | EVB `CAP4` & `CAP5` on `T4CNT` (`CAPCONB = 0x36FC`, `T4PR = 0xFFFF`) | `0x3E6C2B`, `0x3D8010` | `[C]` |
