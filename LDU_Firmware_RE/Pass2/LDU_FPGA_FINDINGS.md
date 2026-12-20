# Rear LDU (Model S/X) — C28x ↔ FPGA, McBSP-A, PWM & ADC Interface Findings (Pass 2 Corrected)

**Primary firmware:** `DI_26_S-P85D_Master_CFG-1264.hex` (TMS320F2812 / C28x)
**Primary FPGA image:** `subcomponent-id_51_difpga.hex` (Actel/Microsemi flash FPGA, `Designer 9.1.0.18`, `259,392 bytes`) `[C]`; header bytes `0x001F-0x0022` read `CF 21 A1 03`, a little-endian 32-bit value `0x03A121CF` with the Actel manufacturer code `0x0E7` `[C]`. **The exact Actel/Microsemi FPGA part number is not confirmed from the image header**; reading it as a ProASIC3 `A3P125` is a hypothesis `[I]`, because the value was not matched against a vendor IDCODE table and Actel shares IDCODEs across ProASIC3/IGLOO devices of similar size.
**Date:** 20 Dec 2026 (Europe/Dublin) — Pass 2 Verified & Corrected
**Scope:** Functional motor-control and hardware interface only. Flash password region `0x3F7FF8–0x3F7FFF` and immobiliser/auth excluded.

**Confidence tags:** `[C]` confirmed from firmware bytes / TI docs · `[I]` inferred from hardware registers + architecture · `[H]` hypothesis

---

## 0. Executive Summary (Plain Language)

Unlike the Front SDU (which reads analog Hall phase currents through the C28x's on-chip ADC), the **Rear LDU reads its two phase currents synchronously from the Actel/Microsemi FPGA (exact part unconfirmed) over McBSP-A (`0x7800`)** `[C]`.

How the LDU hardware loop runs every **100.64 µs (`9,936.4 Hz`)** `[C]`:
1. **EVA Timer 1 (`T1PR = 0x1D7C = 7,548`, up-down @ 150 MHz)** generates all 6 complementary IGBT gate-drive PWM signals (`PWM1..6`) on-chip with **on-chip EVA dead-band enabled (`DBTCONA = 0x05F4 → 1.067 µs`, `EDBT3..1 = 111`)**, and triggers ADC SEQ1 (`EVA_SOC_SEQ1`).
   - *Pass 2 caveat:* Because `PWM1..6` pass through the FPGA and gate-driver hardware before reaching the IGBT gates, **`1.067 µs` is the confirmed DSP on-chip EVA dead time (lower bound)**; additional hardware dead time or shoot-through interlock in the FPGA or gate-driver stage cannot be ruled out from DSP firmware alone `[C]`.
2. When ADC SEQ1 completes, the **`ADCINT` ISR (`0x3F21FA`)** reads the fast simultaneous-sampled analog channels (`ADCRESULT0..7`, including dual-range `ADCINA6/B6`) and **kicks McBSP-A** by resetting the RX FIFO (`MFFRX`) and writing `0x00000000` to `DXR2:DXR1`.
3. That 32-bit synchronous serial transfer clocks two 16-bit **decimated 1-bit sigma-delta phase current words** out of the FPGA into McBSP-A's **`DRR2` (Phase A)** and **`DRR1` (Phase B)**.
4. McBSP-A fires **`MRINTA` (`0x3F1F6D`)**, which subtracts the sigma-delta midpoint (**`25,326 = 0x62EE`**, matching a 3rd-order sinc3 decimator with `R = 37`, since `37³ / 2 = 25,326.5`), checks sensor saturation (`[-27,849, +27,849]` inclusive), inverts Phase B, applies idle-calibrated zero offsets and EEPROM-trimmed per-phase gains, reconstructs **`Ic = -(Ia + Ib)`**, and executes the RAM-resident FOC current loop.
5. **`GPIOE0`** acts as the hardware **FPGA gate-drive enable/reset** line (cleared LOW on PWM enable, set HIGH on shutdown), while **`COMCONA.FCMPOE` (bit 9)** enables or hi-Z's the 6 EVA PWM outputs.

---

## 1. Front SDU vs Rear LDU Hardware Interface Comparison `[C]`

| Subsystem | Front SDU (`DIS_13-35-1`, CFG-33510) | Rear LDU (`DI_26_S-P85D_Master`, CFG-1264) | Conf |
|---|---|---|---|
| FPGA device & toolchain | Actel/Microsemi, header value `0x03A121CF`, `Designer 9.1.5.1` | Actel/Microsemi, header value `0x03A121CF`, `Designer 9.1.0.18` (`id_33/34/50/51`) | `[C]` toolchain and header value; exact part number not confirmed (A3P125 is `[I]`) |
| Phase current sensors | Analog Hall → C28x on-chip ADC `0x7100` | Clocked 1-bit sigma-delta → FPGA sinc3 (`R=37`) → **McBSP-A `0x7800`** | `[C]` |
| PWM generation | On-chip EVA (`T1PR = 0x1D7C`, `9,936.4 Hz`, `ACTRA = 0x0999`) | On-chip EVA (`T1PR = 0x1D7C`, `9,936.4 Hz`, `ACTRA = 0x0999`) | `[C]` |
| On-chip EVA dead-band (`DBTCONA` @ `0x7415`) | **`0x03F4`** (`DBT=3`, `EDBT3..1=111`, `DBTPS=5 (/32)` → **`0.640 µs`**) | **`0x05F4`** (`DBT=5`, `EDBT3..1=111`, `DBTPS=5 (/32)` → **`1.067 µs`**) | `[C]` |
| XINTF Zone 6 timing (`XTIMING6` @ `0x0B2C`) | `0x9224` | `0x9224` (identical init at `0x3EC039`) | `[C]` |
| Speed encoder capture | EVB `CAP4/5` (`CAPCONB = 0x36FC`) | EVB `CAP4/5` (`CAPCONB = 0x36FC`, ISRs `0x9071`, `0x9316`) | `[C]` |

---

## 2. `DBTCONA` (`0x7415`) Bit-Level Verification (TI `SPRS174` & `SPRU065E` Fig 5-15) `[C]`

- **Register address:** `0x7415` (not `0x7414`). Verified in `tms320f2812.txt` (line 6204) and `SPRU065E` p. 5-24.
- **Clock base:** `PLLCR = 0x000A` (`@0x3EB119` → 150 MHz `SYSCLKOUT`), `HISPCP = 0x0000` (`@0x3EDE76` → `HSPCLK = 150 MHz`).
- **Bit decode:**
  - Bits `15:12`: Reserved (`0000`)
  - Bits `11:8`: `DBT[3:0]` = `5` (LDU `0x05F4`) or `3` (SDU `0x03F4`)
  - Bits `7:5`: `EDBT3, EDBT2, EDBT1` = `111` (**all three compare-unit dead-band timers enabled**)
  - Bits `4:2`: `DBTPS[2:0]` = `101` (`x/32` prescaler)
  - Bits `1:0`: Reserved (`00`)
- **Resulting on-chip EVA dead time:** `5 × 32 / 150 MHz = 1.0667 µs` (LDU, confirmed across `1264` and Base `1244`) vs `3 × 32 / 150 MHz = 0.6400 µs` (SDU, confirmed across Rear `33506` and Front `33510`).

---

## 3. McBSP-A Sigma-Delta Protocol & Phase-Current Scaling (`0x3F1F6D`, `0x3EC226`, `0x3E87D0`) `[C]`

- **Midpoint & Polarity:** `DRR2` (`0x7800`) + `0x9D12` (`-25,326`) = Phase A signed count; `-(DRR1 + 0x9D12)` = Phase B signed count (inverted); `Ic = -(Ia + Ib)`.
- **Sinc3 origin:** `37³ = 50,653`, half-scale = `25,326.5` → 3rd-order sinc3 decimator with `R = 37` `[I]`.
- **Saturation check (`0x3F1F8E–0x3F1FA7`):** Valid range is `[-27,849, +27,849]` inclusive (`-0x6CC9 <= count < +0x6CCA`); out-of-range latches `0x3F873C` bit 0 (Phase A) / bit 1 (Phase B).
- **Per-unit base & Amps/count (`[C]`):**
  - Internal FOC current base is **`I_base = 1,800.0 A`** in **Q28** (`1.0 p.u. = 2²⁸`), verified via `0x3E87F4` (`0x046500` → `18,000 × 0.1 A/LSB`), `0x3E0C8A` (`0x00E100`), and `0x3E6DA9` (`0x007080`).
  - **Runtime FOC gain (`0x3EC226` / `0x3F1FC4`, identical on Base `1244` & Perf `1264`):** `gain = ((trim << 16) × 0x01B599) >> 28`, where `trim` is the per-board EEPROM calibration word (`0x3F8D78/79`, validated in `[0x1000, 0x3000]` at `0x3E9359`). This gives **`I_phase [A] = (raw - 25326) × (trim / 4096) × 0.093898 A/count`**.
  - **Offset telemetry (`0x756` mux `0x20` `DI_offsetA` @ `0x3E87D0`):** Uses `0x0C04DE00` (`≈ 1,800 × 0x01B599`) at `0.1 A/LSB`, giving **`0.075119 A/count`** (`±1,902.5 A` at `±25,326` counts).
