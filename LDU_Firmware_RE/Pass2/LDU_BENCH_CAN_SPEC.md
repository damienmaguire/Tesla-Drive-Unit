# Rear LDU (Model S/X) — Bench CAN Specification (Pass 2 Corrected)

**Target firmware:** `DI_26_S-P85D_Master_CFG-1264.hex` (AWD Master, Model S) cross-checked against `DI_26_X-P90D_Master_L405_CFG-1266.hex` (AWD Master, Model X), `DI_26_S-P85_Single_Tesla_TC_CFG-1265.hex` (Perf RWD), `DI_24_S-85_Single_TeslaTC_CFG-1244.hex` (Base RWD), and `ModelS_PT_common.dbc`.
**Date:** 20 Dec 2026 (Europe/Dublin) — Pass 2 Verified & Corrected
**Scope:** Functional CAN bus physical layer, TX/RX catalog, verified signal layouts/scaling, counters/checksums, and bench notes. Security/immobiliser/authenticity (`0x276`) excluded.

**Confidence tags:** `[C]` confirmed from firmware bytes + `ModelS_PT_common.dbc` · `[I]` inferred · `[H]` hypothesis

---

## 1. Physical Layer & Bit Timing (`0x3DECBA–0x3DED13`) `[C]`

- **Controller:** TI F2812 **eCAN-A** (`GPIOF6 = CANTXA`, `GPIOF7 = CANRXA`), standard 11-bit IDs (CAN 2.0A).
- **Bit rate:** **500 kbps** exact.
- **`CANBTC` (`0x6016`):** `0x00130152` → `BRPREG=19` (`BRP=20`), `TSEG1REG=10` (11 TQ), `TSEG2REG=2` (3 TQ), `SJWREG=1` (2 TQ), `SAM=0` → `15 TQ`. F2812 eCAN clock = `SYSCLKOUT = 150 MHz` (`tms320f2812.txt`): `150 MHz / (20 × 15) = 500,000 bps`.
- **Tesla 8-bit checksum formula (`@0x3E1DE3–0x3E1DF0`):** `checksum = (ID_low + ID_high + sum(payload_bytes_except_checksum)) & 0xFF`. For `0x106`: `0x06 + 0x01 = 0x07` (confirmed via `ADD AL, #0x107` at `0x3E1DE8`).

---

## 2. Complete TX Message Catalog (Sent by LDU) `[C]`

24 periodic/event TX IDs + `0x616` UDS on AWD Master (23 + `0x616` on RWD Single, which omits `0x136`):

| CAN ID | Name (`ModelS_PT_common.dbc`) | FW DLC | Rate Group | Packer Fn | Key Confirmed Signals & Scaling | Conf |
|---|---|---|---|---|---|---|
| **`0x106`** | `DI_torque1` | 8 | Fast (10 ms) | `0x3E1D2F` | `DI_torqueDriver` (0\|13s, **`0.25 Nm/LSB`**), `DI_torque1Counter` (**13\|3u**), `DI_torqueMotor` (16\|13s, **`0.25 Nm/LSB`**), `DI_soptState` (29\|3u), `DI_motorRPM` (32\|16s, `1 rpm`), `DI_pedalPos` (48\|8u, `0.4%`), `DI_torque1Checksum` (**56\|8u**) | `[C]` |
| **`0x116`** | `DI_torque2` | 6 | Fast (10 ms) | `0x3E3664` | `DI_torqueEstimate` (0\|12s, `0.5 Nm`), `DI_gear` (12\|3u), `DI_brakePedal` (15\|1u), `DI_vehicleSpeed` (16\|12u, `0.05 mph, -25`), `DI_gearRequest` (28\|3u), `DI_torque2Counter` (32\|4u), `DI_torque2Checksum` (40\|8u) | `[C]` |
| **`0x136`** | `DI_slaveCommand` | 8 | Fast (10 ms, **AWD only**) | `0x3DF591` | `DI_slaveTorqueCmd` (0\|13s, **`0.25 Nm/LSB`**), `DI_enableDriveUnit` (15\|1u), `DI_slaveTcLimit` (16\|13s, `0.25 Nm`), `DI_slavePowerLimit` (32\|11u, `0.25 kW`), `DI_slaveCommandCounter` (44\|4u), `DI_slaveCommandChecksum` (56\|8u) | `[C]` |
| **`0x526`** | `DI_alertLog` | 8 | Fast (10 ms) | `0x3EC2D0` | Muxed event alert log (`DI_alertID` 0\|15u, `DI_alertType` 15\|1u, 3×16-bit data words) | `[C]` |
| **`0x126`** | `DI_motorControl` | 8 | Med (100 ms) | `0x3DE31A` | `DI_vBat` (0\|10u, `0.5 V`), `DI_motorCurrent` (16\|11u, `1 A`), 10+ active limit flags (bits 32..41+) | `[C]` |
| **`0x256`** | `DI_state` | 8 | Med (100 ms) | `0x3E14B9` | `DI_systemState` (0\|3u), `DI_vehicleHoldState` (3\|3u), `DI_proximity` (6\|1u), `DI_driveReady` (7\|1u), `DI_regenLight` (8\|1u), `DI_state` (9\|3u), `DI_cruiseState` (12\|4u), `DI_analogSpeed` (16\|12u, `0.1`) | `[C]` |
| **`0x266`** | `DI_power` | 8 | Med (100 ms) | `0x3DD18B` | `DI_aps12V` (0\|8u, `0.1 V`), `DI_dissipation` (8\|8u, `125 W`), `DI_mechPower` (16\|11s, `0.5 kW`), `DI_statorCurrent` (32\|11u, `1 A`), `DI_drivePowerMax` (43\|10u, `1 kW`), `DI_regenPowerMax` (54\|10u, `1 kW, -200`) | `[C]` |
| **`0x276`** | `DI_authenticityMsg` | 8 | Med (100 ms) | `0x3EE59A` | *Excluded from functional DBC / analysis (immobiliser/authenticity out of scope).* | `[C]` |
| **`0x286`** | `DI_crossCheck` | 8 | Med (100 ms) | `0x3E6397` | `DI_sysPedalTorqueMin` (0\|12u, `0.25, -750`), `DI_crossCheckCounter` (12\|3u), `DI_sysPedalTorqueMax` (16\|12u, `0.25`), `DI_crossCheckChecksum` (32\|8u) | `[C]` |
| **`0x366`** | `DI_alertMatrix5` | 8 | Med (100 ms) | `0x3ECBE5` | User alert bitmap (`DI_u001_brakeShiftReq`, `DI_u002_shiftDenied`, `DI_u003_unparkReq`, ...) | `[C]` |
| **`0x306`** | `DI_temperature` | 8 | Slow (1 s) | `0x3E1754` | **B0=`DI_pcbT`**, B1=`DI_inverterT`, B2=`DI_statorT`, B3=`DI_dcCapT`, B4=`DI_heatsinkT`, **B5=`DI_inletT`** (all `1 °C, -40`), **B6=`DI_inverterTpct`** (`0.4%`), **B7=`DI_statorTpct`** (`0.4%`) | `[C]` |
| **`0x316`** | `DI_maxT` | 6 | Slow (1 s) | `0x3E2E6C` | `DI_inletPassiveTargetT` (0\|7u), `DI_noFlowNeeded` (7\|1u), `DI_inverterTMax` (B1), `DI_statorTMax` (B2), `DI_dcCapTMax` (B3), `DI_pcbTMax` (B5) | `[C]` |
| **`0x326`/`0x336`/`0x386`** | `DI_alertMatrix1/2/6` | 8 | Slow (1 s) | `0x3EE4DF/E5/F7` | Active **fault** bitmaps: `f001..f064`, `f065..f128`, `f129..f192` | `[C]` |
| **`0x346`/`0x356`/`0x396`** | `DI_alertMatrix3/4/7` | 8 | Slow (1 s) | `0x3EE4EB/F1/FD` | Active **warning** bitmaps: `w001..w064`, `w065..w128`, `w129..w192` | `[C]` |
| **`0x267`** | `DI_vehicleEstimates` | 8 | Slow (1 s) | `0x3E2074` | `DI_mass` (0\|12u, `+1800 kg`), `DI_trailerDetected` (12\|1u), counter (13\|3u), `DI_tireCrr` (B2), `DI_aeroCdA` (B3), checksum (B4) | `[C]` |
| **`0x556`** | `DI_temperature2` | 8 | Slow (1 s) | `0x3E1B8A` | Per-phase IGBT temps: `DI_ph1Temp` (B0), `DI_ph2Temp` (B1), `DI_ph3Temp` (B2) (`1 °C, -40`) | `[C]` |
| **`0x656`** | `DI_info` | 8 | Slow (1 s) | `0x3EBE93` | Muxed build/config metadata (`DI_infoIndex` B0) | `[C]` |
| **`0x206`**, **`0x236`** | `DI_tx206`, `DI_tx236` | 8, 5 | Aux/Event table (`0x3F0D8E`) | `0x3E2DAB`, `0x3E12F0` | Additional TX descriptors present in all LDU builds (`1244/1264/1265/1266`); not in `ModelS_PT_common.dbc` | `[C]` |
| **`0x616`** | `DI_uds_tx` | 8 | On-demand | — | UDS/ISO-TP diagnostic response (to RX `0x606`) | `[C]` |
| **`0x756`** | `DI_debug` | 8 | 4 rate tables (27 muxes) | 27 packers | Internal debug telemetry (e.g. `m32` @`0x3E87D0`: `DI_offsetA`, `DI_motorIA/IB/IC` at `0.1 A/LSB`) | `[C]` |

---

## 3. Complete RX Message Catalog (38 RWD / 43 AWD) `[C]`

- **All LDU builds (38 IDs, identical on Base `1244` and Perf RWD `1265`):**
  `0x00E`, `0x102`, `0x108`, `0x138`, `0x148`, `0x154` (`PM_state`), `0x178`, `0x185`, `0x1F8`, `0x202` (`BMS_driveLimits`), `0x212` (`BMS_status`), `0x218` (`MCU_driverLimits`), `0x21C` (`CHG_status`), `0x228` (`SBW_RQ_SCCM`), `0x22D`, `0x232` (`BMS_powerAvailable`), `0x238` (`STW_ACTN_RQ`), `0x278` (`EPB_status`), `0x2BF`, `0x2C8`, `0x302` (`BMS_socStatus`), `0x30A`, `0x312` (`BMS_thermalStatus`), `0x31A`, `0x324`, `0x358`, `0x35A`, `0x368`, `0x385`, `0x398`, `0x3BF`, `0x412` (`BMS_ctrStatus`), `0x428`, `0x528`, `0x5A8` (Model S; replaced by **`0x5F8`** on Model X `1266`), `0x606` (`UDS_diRequest`), `0x608`, `0x706` (`DBG_xcpDICommand`).
- **AWD Master-only additions (+5 IDs on `1264` & `1266`):** **`0x115`**, **`0x155`** (`DIS_torque2`), **`0x2D5`** (`DIS_state`), **`0x2E5`** (`DIS_power`), **`0x332`** (`BMS_bmbMinMax`).
