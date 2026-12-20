# Rear LDU MCU Pinout — TMS320F2812 (C28x) from `DI_26_S-P85D_Master_CFG-1264`

**Target:** `DI_26_S-P85D_Master_CFG-1264.hex` (TMS320F2812, 176-pin LQFP PGF / 179-BGA)
**Date:** 20 Dec 2026 (Europe/Dublin)
**Scope:** Functional GPIO mux, direction, and peripheral mapping only. Flash `0x3F7FF8–0x3F7FFF` skipped.
**Companion CSV:** `LDU_MCU_PINOUT.csv`

**Confidence:** `[C]` mux/direction bits in firmware · `[I]` inferred board role from runtime handlers · `[H]` hypothesis · `[X]` TI TMS320F2812 datasheet (SPRS174)

---

## 1. Summary of Configured Peripheral Muxes (`0x70C0–0x70D9`) `[C]`

| Port | MUX Reg | MUX Value | DIR Reg | DIR Value (1=Out, 0=In) | Active Peripheral Functions |
|---|---|---|---|---|---|
| **Port A** | `GPAMUX` (`0x70C0`) | **`0x00FF`** | `GPADIR` (`0x70C1`) | **`0x02FF`** | `PWM1–PWM6` (A0–A5), `T1PWM` (A6), `T2PWM` (A7); A9 GPIO Out; A8, A10–A15 GPIO In |
| **Port B** | `GPBMUX` (`0x70C4`) | **`0x007E`** | `GPBDIR` (`0x70C5`) | **`0x38C0`** | `PWM8–PWM12` (B1–B5), `T3PWM` (B6), `GPBQUAL=0x0007` (`CAP4/5/6`); B11–B13 GPIO Out (boot HIGH) |
| **Port D** | `GPDMUX` (`0x70CC`) | **`0x0002`** | `GPDDIR` (`0x70CD`) | **`0x0062`** | `T2CTRIP_SOCA` (D1); D0 GPIO In; D5–D6 GPIO Out (D5 toggled at `0x3ED0F4`) |
| **Port E** | `GPEMUX` (`0x70D0`) | **`0x0000`** | `GPEDIR` (`0x70D1`) | **`0x0007`** | All GPIO Out: **`GPIOE0` = FPGA gate-enable (active-low)**, E1–E2 GPIO Out |
| **Port F** | `GPFMUX` (`0x70D4`) | **`0x35C7`** | `GPFDIR` (`0x70D5`) | **`0x5F7D`** | **SPI-A** (`F0..F2`), **eCAN-A** (`F6..F7`), **McBSP-A** (`F8, F10, F12, F13` → FPGA sigma-delta); `F3, F11` SPI CS Out; `F4` ISR timing Out |
| **Port G** | `GPGMUX` (`0x70D8`) | **`0x0000`** | `GPGDIR` (`0x70D9`) | **`0x0020`** | `GPIOG4` GPIO In; **`GPIOG5` = SPI CS2 Out** (SCI-B unused) |

---

## 2. Key Functional Pin Groups (176-PGF Reference) `[C]`+`[X]`

### 2.1 IGBT Gate-Drive PWM & Enable (EVA + GPIOE0)
- **`GPIOA0–GPIOA5` (`PWM1–PWM6`)**: 3-phase complementary high/low IGBT gate-drive PWM (`9,936.4 Hz`, `1.067 µs` on-chip dead-band) `[C]`.
- **`GPIOA6–GPIOA7` (`T1PWM`, `T2PWM`)**: EVA timer compare outputs (sync/clock to FPGA or gate-drive supervisor) `[C]`+`[I]`.
- **`GPIOE0` (GPIO Out)**: Hardware gate-drive / FPGA enable — driven LOW via `GPECLEAR` (`0x3E96DD`) when enabling PWM, driven HIGH via `GPESET` (`0x3E970A`) on shutdown `[C]`.

### 2.2 FPGA Sigma-Delta Current Serial Link (McBSP-A)
- **`GPIOF8` (`MCLKXA`)**: Synchronous serial clock output (DSP → FPGA) `[C]`.
- **`GPIOF10` (`MFSXA`)**: Frame sync output (DSP → FPGA) `[C]`.
- **`GPIOF12` (`MDXA`)**: Serial data out (DSP → FPGA, clocks 32-bit zero trigger) `[C]`.
- **`GPIOF13` (`MDRA`)**: Serial data in (FPGA → DSP, streams 2 × 16-bit sigma-delta phase currents `Ia`, `Ib`) `[C]`.

### 2.3 Vehicle Powertrain CAN (eCAN-A)
- **`GPIOF6` (`CANTXA`)** & **`GPIOF7` (`CANRXA`)**: 500 kbps CAN 2.0A (`CANBTC = 0x00130152`) `[C]`.

### 2.4 Auxiliary SPI Bus (SPI-A + 3 Manual Chip Selects)
- **`GPIOF0` (`SPISIMOA`)**, **`GPIOF1` (`SPISOMIA`)**, **`GPIOF2` (`SPICLKA`)**: SPI-A master bus `[C]`.
- **`GPIOF3`**, **`GPIOF11`**, **`GPIOG5`**: Manual active-low SPI chip-select outputs (`SPIA_GPIO_3EDA90`, `0x3EBAFB`) `[C]`.

### 2.5 Speed Encoder & Capture (EVB)
- **`GPIOB1–GPIOB6` (`PWM8–PWM12`, `T3PWM`)** and **`CAP4/CAP5`** (`CAPCONB = 0x36FC`, `GPBQUAL = 0x0007`, ISRs at `0x009071` and `0x009316`) `[C]`.

### 2.6 On-Chip 12-Bit ADC (16 Channels, Simultaneous Sampling Mode)
- `ADCTRL3 = 0x01E7` (`SMODE_SEL = 1`), `ADCMAXCONV = 0x0033` (4 pairs SEQ1 + 4 pairs SEQ2 = all 16 channels `ADCINA0..7` & `ADCINB0..7`) `[C]`:
  - **SEQ1 (`ADCCHSELSEQ1 = 0x6510`, 9.936 kHz):** Pairs `0, 1, 5, 6` → `ADCRESULT0..7` (includes dual-range DC bus voltage/current on `ADCRESULT6/7` `[C]`).
  - **SEQ2 (`ADCCHSELSEQ3 = 0x7342`, ~497 Hz):** Pairs `2, 4, 3, 7` → `ADCRESULT8..15` (includes continuous 2-point auto-calibration references on `ADCRESULT10/11` and thermal/supply/pedal analog sensors `[C]`).

### 2.7 External Memory Bus (XINTF Zone 6)
- `XTIMING6 = 0x9224` configured at `0x3EC051` (requires 176-PGF or 179-BGA F2812 package with XINTF pins) `[C]`.


---

## Pass 2 Corrections & Ampseal 23-Pin Connector Cross-Reference

- **Correction (`GPIOB0`):** Raw HEX at `0x3E5A24` executes `OR GPBMUX, #0x0001`, configuring `GPIOB0` (176-PGF pin 50) as peripheral output **`PWM7`** (not `GPIO_IN`), matching `GPIOB1..5` (`PWM8..12`) `[C]`.
- **OEM 23-Pin Ampseal Connector (`AMPSEAL_PINOUT_NEW_V2.ods`) → F2812 Mapping:**
  - Pins 4 & 5 (linked to 19 & 20): **CAN High / CAN Low** → `GPIOF6` (`CANTXA`) / `GPIOF7` (`CANRXA`) `[C]`
  - Pins 9, 10, 16, 17, 18: **Encoder +5V / ENC A / ENC B / GND / Shield** → EVB `CAP4` / `CAP5` (`GPIOB8 / GPIOB9`) `[C]`+`[I]`
  - Pins 1, 23: **IGN +12V / 12V Always T30** → logic board power & 12V sense ADC (`DI_aps12V` on `0x266`) `[I]`
  - Pins 2, 3: **BRAKE ON N.O. / BRAKE OFF N.C.** → discrete GPIO inputs `[I]`
  - Pins 6, 7, 8: **CHG PROXIMITY / HVIL IN / HVIL OUT** → discrete GPIO / hardware safety chain `[I]`
  - Pins 12–15, 21–22: **ACCEL 1 & ACCEL 2 (+5V / Signal / GND)** → F2812 ADC channels `[I]`
