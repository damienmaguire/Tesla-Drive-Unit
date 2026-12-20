# Rear LDU (Model S/X) — Bench CAN Specification

**Target firmware:** `DI_26_S-P85D_Master_CFG-1264.hex` (AWD Master) cross-checked against `DI_26_S-P85_Single_Tesla_TC` & `DI_24_S-85_Single_TeslaTC` (RWD Single)
**Date:** 20 Dec 2026 (Europe/Dublin)
**Scope:** Functional CAN bus physical layer, TX/RX message catalog, confirmed signal layouts/scaling, and bench operation notes. Security/immobiliser/seed-key frames are explicitly excluded.

**Confidence tags:** `[C]` confirmed from firmware eCAN tables & packer disassembly · `[I]` inferred from Tesla S/X Powertrain CAN conventions + firmware usage · `[H]` hypothesis

---

## 1. Physical Layer & Bit Timing (`0x3DECBA–0x3DED13`) `[C]`

- **Controller:** TI F2812 **eCAN-A** (`GPIOF6 = CANTXA`, `GPIOF7 = CANRXA`), standard 11-bit identifiers (CAN 2.0A).
- **Bit rate:** **500 kbps** `[C]`.
- **Confirmed `CANBTC` (`0x6016`):** `0x00130152` → `BRPREG = 19` (`BRP = 20`), `TSEG1REG = 10` (11 TQ), `TSEG2REG = 2` (3 TQ), `SJWREG = 1` (2 TQ), `SAM = 0`. Total = `15 TQ`. With F2812 eCAN clock = `SYSCLKOUT = 150 MHz`: `150 MHz / (20 × 15) = 500,000 bps` exact `[C]`.
- **Mailbox allocation (32 mailboxes):**
  - **MBOX0–MBOX4:** TX mailboxes (MBOX0 = `0x756` debug + dynamic; MBOX1 = `0x616`; MBOX2 = `0x306` / slow table; MBOX3 = `0x256` / medium table; MBOX4 = `0x106` / fast table) `[C]`.
  - **MBOX5–MBOX31 (27 mailboxes):** RX mailboxes initialized from Flash table `0x3F02BA` with Local Acceptance Masks (`LAM`) matching **43 exact RX IDs** on AWD Master (**38 RX IDs** on RWD Single) `[C]`.

---

## 2. Complete TX Message Catalog (Sent by LDU) `[C]`

Extracted directly from the three periodic TX descriptor tables (`0x3F0B04`, `0x3F08D2`, `0x3F04A6`), UDS table (`0x3F1010`), and the four `0x756` debug tables (`0x3F0C86`, `0x3F04FE`, `0x3F09E0`, `0x3F0D1C`):

| CAN ID | Name | DLC | Rate Group | Packer Fn | Counter RAM | Key Contents | Conf |
|---|---|---|---|---|---|---|---|
| **`0x106`** | `DI_torque1` | 8 | Fast (10 ms) | `0x3E1D2F` | `0x3F9690` | Driver torque cmd (13-bit signed, 0.5 Nm/LSB), actual motor torque (13-bit signed, 0.5 Nm/LSB), motor RPM, pedal pos (byte 6, 0.4%/LSB), rolling counter + checksum | `[C]` |
| **`0x116`** | `DI_torque2` | 6 | Fast (10 ms) | `0x3E3664` | `0x3F968F` | Axle/wheel speed (12-bit), gear state (3-bit), torque estimate (12-bit), rolling counter + checksum | `[C]` |
| **`0x136`** | `DI_torque3` | 8 | Fast (10 ms) | `0x3DF591` | `0x3F9691` | AWD Master-to-Slave front torque command & coordination (AWD Master builds) | `[C]`+`[I]` |
| **`0x526`** | `DI_status_fast` | 8 | Fast (10 ms) | `0x3EC2D0` | — | High-rate traction / AWD / inverter status | `[C]`+`[I]` |
| **`0x256`** | `DI_state` | 8 | Medium (100 ms) | `0x3E14B9` | `0x3F968E` | Drive state machine, gear, cruise/regen state, fault/limp flags, counter | `[C]`+`[I]` |
| **`0x266`** | `DI_power` | 8 | Medium (100 ms) | `0x3DD18B` | — | Inverter power, DC bus voltage/current estimates, mechanical/regen power limits | `[C]` |
| **`0x276`** | `DI_esp_status` | 8 | Medium (100 ms) | `0x3EE59A` | — | ESP2 / stability control feedback | `[C]`+`[I]` |
| **`0x286`** | `DI_awd_status` | 8 | Medium (100 ms) | `0x3E6397` | `0x3F968D` | AWD Master/Slave coordination status + counter | `[C]`+`[I]` |
| **`0x366`** | `DI_traction` | 8 | Medium (100 ms) | `0x3ECBE5` | — | Traction control / wheel slip status | `[C]`+`[I]` |
| **`0x126`** | `DI_torque_misc` | 8 | Medium (100 ms) | `0x3DE31A` | — | Secondary torque / limit telemetry | `[C]`+`[I]` |
| **`0x306`** | `DI_temperature` | 8 | Slow (100 ms–1 s) | `0x3E1754` | — | Inverter/IGBT temp, stator temp, coolant/PCB/heatsink temps (`1 °C/LSB, offset -40 °C`) | `[C]` |
| **`0x316`** | `DI_fault_info` | 6 | Slow | `0x3E2E6C` | — | Active fault / diagnostic detail | `[C]`+`[I]` |
| **`0x326`–`0x356`**, **`0x386`**, **`0x396`** | `DI_alertMatrix1..6` | 8 | Slow | `0x3EE4DF..FD` | — | 192-bit active drive fault bitmap (`0x3F97A9..B4`) + 64-bit warning bitmap (`0x3F97B5..B8`) | `[C]` |
| **`0x267`** | `DI_bms_cmd` | 8 | Slow | `0x3E2074` | `0x3F9684` | Drive inverter → BMS / thermal power request + counter | `[C]`+`[I]` |
| **`0x556`** | `DI_info` | 8 | Slow | `0x3E1B8A` | — | Firmware / hardware config metadata | `[C]`+`[I]` |
| **`0x656`** | `DI_alerts_summary` | 8 | Slow | `0x3EBE93` | — | Fault / alert summary frame | `[C]`+`[I]` |
| **`0x616`** | `DI_uds_tx` | 8 | On-demand | — | — | ISO-TP / UDS diagnostic response (to RX `0x606`) | `[C]` |
| **`0x756`** | `DI_debug` | 8 | 4 rate tables | 27 mux packers | — | 27 multiplexed internal telemetry frames (byte 0 = mux ID, e.g. `0x00`, `0x20`, etc.) | `[C]` |

---

## 3. Complete RX Message Catalog (Received by LDU) `[C]`

From Flash ID table `0x3EF6AC` (43 IDs on AWD Master; 38 IDs on RWD Single):

- **Core vehicle / control inputs (all LDU builds — 38 IDs):**
  - **BMS / HV battery:** `0x102` (`BMS_hvBusStatus` — pack voltage/current), `0x202` (`BMS_powerLimits` — discharge/charge limits), `0x212` (`BMS_status`), `0x232` (`BMS_maxPower`), `0x302` (`BMS_socStatus`), `0x312` (`BMS_thermalStatus`), `0x412` (`BMS_info`) `[C]`+`[I]`
  - **Gear / Pedal / Brake / Steering / ESP:** `0x00E` (steering angle), `0x108` / `0x148` (ESP/wheel torque), `0x138` (ESP status), `0x154` (gear / pedal / drive mode), `0x178` / `0x1F8` (ESP wheel speeds), `0x185` / `0x385` (gear stalk / park / cruise), `0x218` / `0x21C` (brake / EPB), `0x228` / `0x22D` (ESP2), `0x238` / `0x278` (body/chassis), `0x2BF` / `0x3BF`, `0x2C8`, `0x30A` / `0x31A`, `0x324`, `0x358` / `0x35A`, `0x368`, `0x398`, `0x428` / `0x528` / `0x5A8` `[C]`+`[I]`
  - **Diagnostics:** `0x606` (UDS physical RX), `0x706` (UDS functional/debug RX), `0x608` `[C]`
- **AWD Master-only additions (+5 IDs from Front SDU Slave `DIS`):**
  - **`0x115`**, **`0x155`**, **`0x2D5`**, **`0x2E5`**, **`0x332`** `[C]` (absent on RWD `S-P85_Single` and `S-85_Single` builds — confirms RWD Single firmware is simpler for standalone EV conversion bench use if using stock firmware!).

---

## 4. Confirmed Key TX Signal Layouts `[C]`

### `0x106` (`DI_torque1`, DLC 8, 10 ms) — from `0x3E1D2F`
- **Bits 0..12 (13-bit signed, Intel LE):** `DI_torqueDriver` — scale `0.5 Nm/LSB`, range `-2048..+2047.5 Nm` `[C]`.
- **Bits 16..28 (13-bit signed, Intel LE):** `DI_torqueMotor` — scale `0.5 Nm/LSB`, forced to `0` when drive state (`0x3F936A`) `!= 4` `[C]`.
- **Bits 32..47 (16-bit signed, Intel LE):** `DI_motorRPM` — scale `1 rpm/LSB` `[I]`.
- **Bits 48..55 (Byte 6, 8-bit unsigned):** `DI_pedalPos` — scale `0.4 %/LSB` (`0..102%`) `[C]`.
- **Byte 7:** Rolling counter (4-bit) + 8-bit additive checksum (`counter RAM 0x3F9690`) `[C]`+`[I]`.

### `0x306` (`DI_temperature`, DLC 8, 100 ms–1 s) — from `0x3E1754`
- **Byte 0:** `DI_inverterT_raw` / coolant inlet (8-bit unsigned) `[C]`.
- **Byte 1:** `DI_inverterT` — 8-bit unsigned, **`1 °C/LSB, offset -40 °C`** (`-40..+215 °C`) `[C]`.
- **Byte 2:** `DI_statorT` — 8-bit unsigned, **`1 °C/LSB, offset -40 °C`** (`-40..+215 °C`) `[C]`.
- **Byte 3:** `DI_dcCapT` / coolant — 8-bit unsigned, **`1 °C/LSB, offset -40 °C`** `[C]`.
- **Byte 4:** `DI_heatsinkT` — 8-bit unsigned, **`1 °C/LSB, offset -40 °C`** `[C]`.
- **Byte 5:** `DI_pcbT` — 8-bit unsigned, **`1 °C/LSB, offset -40 °C`** `[C]`.

---

## 5. Bench Bring-Up Notes (Functional Only, No Security/Auth Bypass) `[I]`

1. **Power & Bus:** 12 V logic supply + 500 kbps CAN with 120 Ω termination on `CANTXA/CANRXA`. On power-up, the LDU will immediately begin transmitting periodic TX frames (`0x106`, `0x116`, `0x256`, `0x266`, `0x306`, `0x326..0x396`).
2. **Minimum functional RX set to clear comms timeouts:** Provide valid BMS bus status/limits (`0x102`, `0x202`, `0x212`, `0x232`, `0x302`), gear/drive state (`0x154`, `0x185`), and ESP/brake/wheel speed frames (`0x108`, `0x138`, `0x178`, `0x218`). On AWD Master builds, the LDU also listens for Front SDU frames (`0x115`, `0x155`, `0x2D5`, `0x2E5`, `0x332`); RWD Single builds (`DI_26_S-P85_Single_Tesla_TC` or `DI_24_S-85_Single_TeslaTC`) do not expect a front unit.
3. **Note on custom open-source firmware:** Because the hardware interface (EVA PWM + `DBTCONA=0x05F4`, `GPIOE0` enable, McBSP-A FPGA sigma-delta current readback, EVB `CAP4/5` speed encoder, and 16-channel ADC) is now mapped, custom EV-conversion firmware on the C28x can drive the LDU hardware directly without any stock vehicle CAN emulation.
