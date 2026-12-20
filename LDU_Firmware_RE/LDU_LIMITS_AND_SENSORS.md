# Rear LDU (Model S/X) — Operating Limits & Sensor Scaling

**Target firmware:** `DI_26_S-P85D_Master_CFG-1264.hex` (TMS320F2812)
**Date:** 20 Dec 2026 (Europe/Dublin)
**Scope:** Confirmed sensor interfaces, calibration math, saturation bounds, and physical limits. Security regions excluded.

**Confidence tags:** `[C]` confirmed from firmware disassembly/constants · `[I]` inferred from scaling & Tesla LDU hardware · `[H]` hypothesis

---

## 1. Phase Current Sensing (FPGA 1-Bit Sigma-Delta → McBSP-A) `[C]`

| Parameter | Confirmed Value | Firmware Evidence |
|---|---|---|
| Sensor topology | 2× clocked 1-bit sigma-delta modulators (Phase A, Phase B) → Actel FPGA CIC/sinc filter → McBSP-A 32-bit serial readback | `0x3EAAC6`, `0x3F221B`, `0x3F1F6D` `[C]` |
| Sample rate | **`9,936.4 Hz`** (synchronous with EVA `T1PR = 7,548` PWM carrier) | `0x3E81C9`, `0x3F221B` `[C]` |
| Zero-current midpoint | **`25,326` (`0x62EE`)** — firmware adds `0x9D12` (`-25,326`) to both `DRR2` (Ia) and `DRR1` (Ib) | `0x3F1F73`, `0x3F1F77` `[C]` |
| Phase B polarity | Sign-inverted (`NEG AL`) after midpoint subtraction | `0x3F1F7B` `[C]` |
| Saturation / plausibility window | **`[-27,849, +27,850)`** (`-0x6CC9` .. `+0x6CCA`) raw counts; violation latches `0x3F873C` bit 0 (Ia) / bit 1 (Ib) | `0x3F1F8E–0x3F1FB0` `[C]` |
| Idle zero-offset calibration | Automatic idle offset tracking (`0x3ED099`) when `0x3F872C bit 0 == 0`; stored in `0x3F8728` (Ia) & `0x3F872A` (Ib) | `0x3F1FB1–0x3F1FC6` `[C]` |
| Per-phase gain scaling | 32-bit Q16 multiply by `0x3F8D7C` (Ia) and `0x3F8D7E` (Ib) | `0x3F1FCC`, `0x3F1FDC` `[C]` |
| Phase C reconstruction | Kirchhoff's law: **`Ic = -(Ia + Ib)`** stored at `0x3F873A` | `0x3F1FEA–0x3F1FEC` `[C]` |

---

## 2. On-Chip 12-Bit ADC Auto-Calibration & Channel Scaling (`0x7100`) `[C]`

### 2.1 Continuous 2-Point Reference Auto-Calibration (`0x3E6E3B`, `0x3DD9CF`)
- **Mode:** Simultaneous sampling (`ADCTRL3 = 0x01E7`, `SMODE_SEL=1`), 16 total channels (`ADCMAXCONV = 0x0033`).
- **SEQ1 (`0x6510`, 9.936 kHz):** Pairs `0, 1, 5, 6` → `ADCRESULT0..7`.
- **SEQ2 (`0x7342`, 496.8 Hz = every 20 PWM cycles):** Pairs `2, 4, 3, 7` → `ADCRESULT8..15`.
- **Auto-cal math (`0x3DD9CF–0x3DDA32`):**
  - Low reference = `ADCRESULT10` (`@0x12`), high reference = `ADCRESULT11` (`@0x13`), both 1/64-EMA filtered (`0x3F8748`, `0x3F874A`).
  - `gain = (0x39AE << 15) / (ref_hi - ref_lo)` stored at `0x3F874E`; `offset = gain * ref_lo` stored at `0x3F8750`.
  - Every other ADC channel is calibrated as `cal = clamp((raw * gain - offset) >> 15 + 0x8000)` `[C]`.

### 2.2 Dual-Range High-Speed Sensor (`ADCRESULT6/7`, `0x3F2113–0x3F2185`) `[C]`
- Reads calibrated `ADCRESULT6` (`@0x0E`) and `ADCRESULT7` (`@0x0F`) every PWM cycle.
- Switches automatically between low-range and high-range channels with hysteresis at raw thresholds **`0x0300`** and **`0xFE00`** (`-0x0200`), tracked in `0x3F87D5 bit 0`.
- Applies Q20 linear scale + offset:
  - Low range: `(raw << 12 + 0x005B0B71) × 0x083B80D0`
  - High range: `(raw << 12 + 0x1404C1C0) × 0x068AD608`
- Stores result to `0x3F87CA` (DC bus voltage or dual-gain current/voltage sense `[I]`).

---

## 3. Thermal, Speed, Torque & Electrical Operating Limits

| Quantity | Value / Range | Evidence / Basis | Conf |
|---|---|---|---|
| **PWM switching frequency** | **`9,936.4 Hz`** (`T1PR = 7,548`, symmetric up-down @ 150 MHz) | `0x3E81C9`, `0x3EB119`, `0x3EDE74` | `[C]` |
| **IGBT hardware dead-band** | **`1.067 µs`** (`DBTCONA = 0x05F4`, all LDU variants) | `0x3E81F6` | `[C]` |
| **CAN torque reporting range (`0x106`)** | **`-2,048.0 .. +2,047.5 Nm`** (13-bit signed, `0.5 Nm/LSB`) | `0x3E1D4D–0x3E1D9F` | `[C]` |
| **CAN temperature reporting range (`0x306`)** | **`-40 .. +215 °C`** (8-bit unsigned, `1 °C/LSB, offset -40 °C`) | `0x3E1770–0x3E17DA` | `[C]` |
| **Speed encoder capture** | EVB `CAP4` & `CAP5` on `T4CNT` (`CAPCONB = 0x36FC`, `T4PR = 0xFFFF`, ISRs `0x9071`, `0x9316`) | `0x3E6C2B`, `0x3D8010` | `[C]` |
| **Nominal HV DC bus** | `280–405 V DC` (Model S/X 85/90 kWh pack) | Platform spec | `[I]` |
| **Base vs Performance LDU peak phase current** | Base LDU (`S-85`, FPGA `id_33/50`) lower peak current than Performance LDU (`S-P85/P85D/X-P90D`, FPGA `id_34/51`); exact per-variant amp cap resides in Flash calibration tables (`0x3EFxxx–0x3F0xxx`) | `version_map2.tsv` + FPGA pairing | `[I]` |
