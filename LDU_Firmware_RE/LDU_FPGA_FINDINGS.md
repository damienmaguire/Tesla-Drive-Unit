# Rear LDU (Model S/X) — C28x ↔ FPGA, McBSP-A, PWM & ADC Interface Findings

**Primary firmware:** `DI_26_S-P85D_Master_CFG-1264.hex` (TMS320F2812 / C28x)
**Primary FPGA image:** `subcomponent-id_51_difpga.hex` (MD5 `0d5588e2d581d94379830d16b08af784`)
**Date:** 20 Dec 2026 (Europe/Dublin)
**Scope:** Functional motor-control and hardware interface only. Flash password region `0x3F7FF8–0x3F7FFF` skipped. Owned files, read-only.

**Confidence tags:** `[C]` confirmed from firmware disassembly/bytes · `[I]` inferred from hardware registers + architecture · `[H]` hypothesis · `[O]` owner statement · `[X]` TI TMS320F2812 datasheet/TRM (SPRS174 / SPRU065 / SPRU061)

---

## 0. Executive Summary (Plain Language)

Unlike the Front SDU (which reads analog Hall phase currents through the C28x's on-chip ADC), the **Rear LDU reads its two phase currents synchronously from the Actel/Microsemi FPGA over McBSP-A (`0x7800`)** `[C]`.

How the LDU hardware loop runs every **100.64 µs (`9,936.4 Hz`)** `[C]`:
1. **EVA Timer 1 (`T1PR = 0x1D7C = 7,548`, up-down @ 150 MHz)** generates all 6 complementary IGBT gate-drive PWM signals (`PWM1..6`) **on-chip** with **on-chip dead-band enabled (`DBTCONA = 0x05F4 → 1.067 µs`)**, and triggers ADC SEQ1 (`EVA_SOC_SEQ1`).
2. When ADC SEQ1 completes, the **`ADCINT` ISR (`0x3F21FA`)** reads the fast analog channels (including dual-range DC bus voltage/current) and **kicks McBSP-A** by resetting the RX FIFO (`MFFRX`) and writing `0x00000000` to `DXR2:DXR1`.
3. That 32-bit synchronous serial transfer clocks two 16-bit **decimated 1-bit sigma-delta phase current words** out of the FPGA into McBSP-A's **`DRR2` (Phase A)** and **`DRR1` (Phase B)**.
4. McBSP-A fires **`MRINTA` (`0x3F1F6D`)**, which subtracts the sigma-delta midpoint (`25,326 = 0x62EE`), checks sensor saturation (`±27,849`), applies idle-calibrated zero offsets and per-phase gains, reconstructs **`Ic = -(Ia + Ib)`**, and executes the RAM-resident FOC current loop.
5. **`GPIOE0`** acts as the hardware **FPGA gate-drive enable/reset** line (cleared LOW on PWM enable, set HIGH on shutdown), while **`COMCONA.FCMPOE` (bit 9)** enables or hi-Z's the 6 EVA PWM outputs.

---

## 1. Front SDU vs Rear LDU Hardware Interface Comparison `[C]`

| Subsystem | Front SDU (`DIS_13-35-1`, CFG-33510) | Rear LDU (`DI_26_S-P85D_Master`, CFG-1264) | Conf |
|---|---|---|---|
| FPGA toolchain | Actel/Microsemi `Designer 9.1.5.1` (`id_1058`) | Actel/Microsemi `Designer 9.1.0.18` (`id_51`, also `33/34/50`) | `[C]` |
| Phase current sensors | Analog Melexis MLX Hall → C28x on-chip ADC `0x7100` | Clocked 1-bit sigma-delta → FPGA CIC/sinc → **McBSP-A `0x7800`** | `[C]`+`[O]` |
| PWM generation | On-chip EVA (`T1PR = 0x1D7C`, `9,936.4 Hz`, `ACTRA = 0x0999`) | On-chip EVA (`T1PR = 0x1D7C`, `9,936.4 Hz`, `ACTRA = 0x0999`) | `[C]` |
| On-chip EVA dead-band (`DBTCONA` @ `0x7415`) | **`0x03F4`** (`DBT=3`, `DBTPS=5 (/32)` → **`0.640 µs`**) | **`0x05F4`** (`DBT=5`, `DBTPS=5 (/32)` → **`1.067 µs`**) | `[C]` |
| XINTF Zone 6 timing (`XTIMING6` @ `0x0B2C`) | `0x9224` (active, timed) | `0x9224` (identical init at `0x3EC039`) | `[C]` |
| RAM trampoline (`0x9000–0x9631`) | 1,586 words | **Byte-for-byte identical** (0 bytes differ) | `[C]` |
| Speed encoder capture | EVB `CAP4/5` (`CAPCONB = 0x36FC`) | EVB `CAP4/5` (`CAPCONB = 0x36FC`, ISRs `0x9071`, `0x9316`) | `[C]` |

*(Note: Corrects an earlier SDU note — TI SPRS174 / SPRU065 maps `DBTCONA` at `0x7415` and `CMPR1..3` at `0x7417..0x7419`. Both SDU and LDU enable on-chip EVA dead-band, with LDU using `1.067 µs` vs SDU `0.640 µs`.)*

---

## 2. McBSP-A ↔ FPGA Sigma-Delta Current Interface (`0x7800`) `[C]`

### 2.1 Initialization (`0x3EAAC6–0x3EAB0C`)
- **Clock:** `PCLKCR` (`0x701C`) |= `0x1000` (`MCBSPENCLK`).
- **Pin mux:** `GPFMUX` (`0x70D4`) |= `0x3500` → `GPIOF8` (`MCLKXA`), `GPIOF10` (`MFSXA`), `GPIOF12` (`MDXA`), `GPIOF13` (`MDRA`).
- **McBSP-A registers (`0x7800` base):**
  - `SPCR2` (`+0x05`) = `0x1000` (then `|= 0x0001` `XRST=1`)
  - `SPCR1` (`+0x04`) = `0x0000` (then `|= 0x0040`, `|= 0x0001` `RRST=1`)
  - `MFFTX` (`+0x20`) = `0x4040 | 0x2000 = 0x6040` (TX FIFO enabled)
  - `MFFRX` (`+0x21`) = `0x4061 | 0x2000 = 0x6061` (RX FIFO enabled, `RXFFIL=1`, `RXFFIENA=1`)
  - `RCR2` (`+0x06`) = `0x0005`, `RCR1` (`+0x07`) = `0x00A0` (**32-bit receive word** — 2 × 16-bit phase current words in `DRR2:DRR1`)
  - `XCR2` (`+0x08`) = `0x0005`, `XCR1` (`+0x09`) = `0x00A0` (**32-bit transmit word**)
  - `SRGR2` (`+0x0A`) = `0x2000` (`CLKSM=1` CPU clock), `SRGR1` (`+0x0B`) = `0x0001` (`CLKGDV=1`)
  - `PCR` (`+0x12`) = `0x0A08` (`FSXM=1`, `CLKXM=1`, `FSXP=1` — C28x drives serial clock and frame sync to FPGA!)

### 2.2 Per-PWM-Cycle Transaction (`0x3F221B` → `0x3F1F6D`)
1. **Trigger (`ADCINT` ISR @ `0x3F221B`):**
   - Resets RX FIFO (`MFFRX &= ~0x2000; MFFRX |= 0x2000`).
   - Writes `DXR2 = 0` (`0x7802`), `DXR1 = 0` (`0x7803`) to clock out 32 bits on `MCLKXA/MFSXA`.
2. **Readback (`MRINTA` ISR @ `0x3F1F6D`):**
   - Reads `DRR2` (`0x7800`) → adds `0x9D12` (`-25,326`, i.e., subtracts midpoint `25,326 = 0x62EE`) → signed 16-bit `Ia_raw`.
   - Reads `DRR1` (`0x7801`) → adds `0x9D12` (`-25,326`), then `NEG` (sign inversion) → signed 16-bit `Ib_raw`.
   - **Range / saturation check:** Both `Ia_raw` and `Ib_raw` must lie inside **`[-27,849, +27,850)`** (`-0x6CC9` .. `+0x6CCA`). Violations set bit 0 (Phase A) or bit 1 (Phase B) in RAM word `0x3F873C`.
   - **Scaling & Kirchhoff:** Subtracts idle-calibrated offsets (`0x3F8728`, `0x3F872A`), multiplies by per-phase Q16 gains (`0x3F8D7C`, `0x3F8D7E`), stores `Ia` (`0x3F8736`), `Ib` (`0x3F8738`), and computes `Ic = -(Ia + Ib)` (`0x3F873A`).

---

## 3. Clock Chain, EVA/EVB PWM & Dead-Band `[C]`

| Register | Address | Value | Meaning |
|---|---|---|---|
| `PLLCR` | `0x7021` | `0x000A` | `SYSCLKOUT = 30 MHz × 10 / 2 = 150 MHz` `[C]`+`[I]` |
| `HISPCP` | `0x701A` | `0x0000` | `HSPCLK = SYSCLKOUT / 1 = 150 MHz` `[C]` |
| `LOSPCP` | `0x701B` | `0x0003` | `LSPCLK = SYSCLKOUT / 6 = 25 MHz` `[C]` |
| `PCLKCR` | `0x701C` | `0x510B` | Enables EVA, EVB, ADC, SPI-A, McBSP-A, eCAN-A (no SCI) `[C]` |
| `EVA T1PR` | `0x7403` | `0x1D7C` (7,548) | Symmetric up-down PWM carrier = **`9,936.4 Hz`** (`100.64 µs`) `[C]` |
| `EVA T1CON` | `0x7404` | `0xC802 | 0x40` | Continuous up-down, `TPS=/1`, timer enabled `[C]` |
| `EVA ACTRA` | `0x7413` | `0x0999` | Complementary active-high/low compare actions `[C]` |
| `EVA DBTCONA` | `0x7415` | **`0x05F4`** | `DBT=5`, `EDBT3:1=111`, `DBTPS=5 (/32)` → **`1.067 µs`** dead-band `[C]` |
| `EVA COMCONA` | `0x7411` | `0xA400` (init) | `CENABLE=1`, `FCMPOE=0` (boot hi-Z); `|=0x0200` on enable `[C]` |
| `EVA CMPR1..3` | `0x7417–7419` | `0x0EBE` (park) | `3,774 = T1PR/2` (50% neutral duty parked on shutdown) `[C]` |
| `EVB T3PR` | `0x7503` | `0x1388` (5,000) | Secondary timebase (`T3CMPR = 0x09C4 = 2,500`, 50% duty) `[C]` |
| `CAPCONA / B` | `0x7420 / 7520` | `0x30FC / 0x36FC` | Capture units enabled for speed encoder (`CAP4/5` ISRs) `[C]` |

---

## 4. XINTF Zone 6 & SPI-A Secondary Interfaces `[C]`

- **XINTF (`0x3EC039–0x3EC06C`):** `XINTCNF2` (`0x0B34`) configured with `XTIMCLK = SYSCLKOUT/1`, `CLKMODE = /2`. `XTIMING6` (`0x0B2C`) = `0x9224` (Zone 6 `0x100000` timed identically to SDU). No runtime pointer dereference to `0x100000–0x17FFFF` was observed in the main control ISRs; Zone 6 timing is retained across F2812 builds `[C]`.
- **SPI-A (`0x7040`, init `0x3EB580`, ISR `0x3F2518`):** Supports **3 SPI peripheral profiles** (`AL = 0, 1, 2`) using manual chip-selects on **`GPIOF3`**, **`GPIOF11`**, and **`GPIOG5`** `[C]` (likely external EEPROM / gate-driver or FPGA config / supervisor IC `[I]`).
- **Discrete FPGA control:** **`GPIOE0`** (`GPECLEAR` bit 0 @ `0x3E96DD` on PWM enable; `GPESET` bit 0 @ `0x3E970A` on shutdown) acts as active-low gate-drive enable / FPGA fault-clear `[C]`+`[I]`.
