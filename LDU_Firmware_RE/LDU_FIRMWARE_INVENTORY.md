# Tesla Model S/X Large Rear Drive Unit (LDU) — Firmware Inventory & Classification

**Source package:** `/home/damien/Drive2/Downloads/2019.12.1.1.mcu1` (extracted read-only on box at `/workspace/tesla_sx_ice/mcu1_2019.12.1.1/seed_artifacts_v2/di/`)
**Date:** 20 Dec 2026 (Europe/Dublin)
**Scope:** Functional drive-inverter firmware classification only. Security, immobiliser, seed-key, and flash password region (`0x3F7FF8–0x3F7FFF`) are excluded as requested.

**Confidence tags:** `[C]` confirmed from binary bytes / `version_map2.tsv` · `[I]` inferred from binary structure + Tesla S/X platform architecture · `[H]` hypothesis

---

## 1. Executive Classification Verdict

All **91** files under `seed_artifacts_v2/di/` (47 DSP Intel HEX images + 44 FPGA Intel HEX files) divide cleanly into **five** hardware families `[C]`:

| Family | Hardware IDs (`version_map2.tsv`) | MCU | Flash Region | Paired FPGA(s) | Count (DSP / FPGA) | Classification |
|---|---|---|---|---|---|---|
| **Base LDU (Rear RWD)** | `di:8`, `di:20`, `di:22`, `di:24` | TI TMS320F2812 `[C]` | `0x3D8000–0x3F1693` + RAM `0x9000–0x9631` | `id_33` (ESP1), `id_50` (ESP2/TC) — *Designer 9.1.0.18* | 11 DSP / 11 FPGA | **Large Rear Drive Unit (Base, `performance=1`, `4wd=0`)** `[C]` |
| **Performance LDU (Rear RWD & AWD Master)** | `di:10`, `di:13`, `di:21`, `di:23`, `di:25`, `di:26` | TI TMS320F2812 `[C]` | `0x3D8000–0x3F3C4B` + RAM `0x9000–0x9631` | `id_34` (ESP1), `id_51` (ESP2/TC/Master) — *Designer 9.1.0.18* | 24 DSP / 24 FPGA | **Large Rear Drive Unit (Performance, `performance=2`, `4wd=0/1`)** `[C]` |
| **Small Rear Drive Unit (SDU Rear Master, Gen-1)** | `di:220397568` (`13-35-0`) | TI TMS320F2812 `[C]` | `0x3D8000–0x3F34DF` + RAM `0x9000–0x9631` | `id_58` — *Designer 9.1.5.1* (byte-identical to front `id_1058`) | 6 DSP / 6 FPGA | **Small Rear Drive Unit (non-Performance AWD: 70D/75D/85D/90D)** `[C]` |
| **Front SDU (Slave, Gen-1)** | `dis:220397569` (`13-35-1`), `dis:220594177` (`13-38-1`) | TI TMS320F2812 `[C]` | `0x3D8000–0x3E5DAB` + RAM `0x9000–0x9631` | `id_1058` — *Designer 9.1.5.1* (byte-identical to `id_58`) | 3 DSP / 3 FPGA | **Front Small Drive Unit (Slave)** `[C]` |
| **Gen-2 SDU (Rear Master & Front Slave)** | `di:287506432` (`17-35-0`), `dis:287506433` (`17-35-1`) | TI TMS320F2837x `[C]` | `0x082000+` | None in `di/` | 3 DSP / 0 FPGA | **Gen-2 Small Drive Unit (F2837x)** `[C]` |

### Proof that `di:8..26` are LDU and `di:13-35-0` are SDU Rear `[C]`
1. **On-chip IGBT dead-band (`DBTCONA` @ `0x7415`):** Every single `di:8..26` image (Base, Performance, RWD, AWD Master, ESP1, ESP2, TeslaTC) writes **`0x05F4`** (`DBT=5`, `1.067 µs` dead-band for the larger LDU IGBT modules). Both `DI_13-35-0` (SDU Rear Master) and `DIS_13-35-1` (Front SDU Slave) write **`0x03F4`** (`DBT=3`, `0.640 µs` dead-band) `[C]`.
2. **FPGA toolchain & bitstream pairing:** All 4 LDU FPGA bitstreams (`id_33`, `id_34`, `id_50`, `id_51`) carry Actel/Microsemi header `Designer 9.1.0.18`. Both `DI_13-35-0` (`id_58`) and `DIS_13-35-1` (`id_1058`) carry `Designer 9.1.5.1` and are **byte-for-byte identical** (MD5 `6bf7270f734c96f39321cf79306c693f`) `[C]`.
3. **Vehicle configuration tags (`version_map2.tsv`):**
   - `performance=1, 4wd=0` → Base RWD LDU (`S-85_Single`, `di:8/20/22/24`)
   - `performance=2, 4wd=0` → Performance RWD LDU (`S-P85_Single`, `di:10/13/21/23/25/26`)
   - `performance=2, 4wd=1` → Performance AWD Rear LDU Master (`S-P85D_Master`, `X-P90D_Master`, `di:21/23/25/26`)
   - `performance=1|3, 4wd=1` → Non-Performance AWD Rear SDU Master (`S-70D`, `S-85D`, `X-75D`, `X-90D`, `di:13-35-0`)

---

## 2. Unique FPGA Images in `di/` `[C]`

All 6 FPGA subcomponent files are 259,392 raw HEX-payload bytes (129,704 stripped Actel/Microsemi flash configuration bytes, address range `0x000000–0x01FAA7`):

| Filename | MD5 | SHA-256 (prefix) | Designer Header | Paired Units | Role |
|---|---|---|---|---|---|
| `subcomponent-id_33_difpga.hex` | `2056c6c2c512744b3ccce1b519e7efb0` | `666621da74ef` | `Designer 9.1.0.18` | `DI_8/20/22/24 S-85_Single` (`esp=1`) | Base LDU (ESP1) |
| `subcomponent-id_50_difpga.hex` | `fa0361400ce5594878568e262ec067b4` | `192f7cd3bbd4` | `Designer 9.1.0.18` | `DI_8/20/22/24 S-85_Single` (`esp=2`) | Base LDU (ESP2 / TeslaTC) |
| `subcomponent-id_34_difpga.hex` | `258bf123aabdf193c4010d0689acaf75` | `445ef6d0f367` | `Designer 9.1.0.18` | `DI_10/13/21/23/25/26 S-P85_Single` (`esp=1`) | Performance LDU (ESP1) |
| `subcomponent-id_51_difpga.hex` | `0d5588e2d581d94379830d16b08af784` | `2dc4389596fd` | `Designer 9.1.0.18` | `DI_13/21/23/25/26 S-P85/P85D/X-P90D` (`esp=2`) | **Performance LDU (ESP2 / TC / AWD Master — primary target)** |
| `subcomponent-id_58_difpga.hex` | `6bf7270f734c96f39321cf79306c693f` | `eaa3196b412a` | `Designer 9.1.5.1` | `DI_13-35-0` (70D/75D/85D/90D Master) | SDU Rear (not LDU) |
| `subcomponent-id_1058_disfpga.hex` | `6bf7270f734c96f39321cf79306c693f` | `eaa3196b412a` | `Designer 9.1.5.1` | `DIS_13-35-1 / 13-38-1` (Front Slave) | SDU Front (byte-identical to `id_58`) |

---

## 3. Complete LDU DSP Image Catalog (35 Images) `[C]`

### 3.1 Base LDU (`performance=1`, `4wd=0`, Model S 85 RWD — 11 images)
- `di/1080/uds_DI_8_S-85_Single_CFG-1080.hex` (`di:8`, ESP1, FPGA `id_33`, 69,102 words)
- `di/1083/DI_8_S-85_Single_ESP2_CFG-1083.hex` (`di:8`, ESP2, FPGA `id_50`, 103,031 words)
- `di/1200/uds_DI_20_S-85_Single_CFG-1200.hex` (`di:20`, ESP1, FPGA `id_33`, 69,102 words)
- `di/1203/DI_20_S-85_Single_ESP2_CFG-1203.hex` (`di:20`, ESP2, FPGA `id_50`, 103,031 words)
- `di/1204/DI_20_S-85_Single_TeslaTC_CFG-1204.hex` (`di:20`, ESP2+TeslaTC, FPGA `id_50`, 105,357 words)
- `di/1220/uds_DI_22_S-85_Single_CFG-1220.hex` (`di:22`, ESP1, FPGA `id_33`, 69,102 words)
- `di/1223/DI_22_S-85_Single_ESP2_CFG-1223.hex` (`di:22`, ESP2, FPGA `id_50`, 103,462 words)
- `di/1224/DI_22_S-85_Single_TeslaTC_CFG-1224.hex` (`di:22`, ESP2+TeslaTC, FPGA `id_50`, 105,670 words)
- `di/1240/uds_DI_24_S-85_Single_CFG-1240.hex` (`di:24`, ESP1, FPGA `id_33`, 69,102 words)
- `di/1243/DI_24_S-85_Single_ESP2_CFG-1243.hex` (`di:24`, ESP2, FPGA `id_50`, 103,462 words)
- `di/1244/DI_24_S-85_Single_TeslaTC_CFG-1244.hex` (`di:24`, ESP2+TeslaTC, FPGA `id_50`, 105,670 words)

### 3.2 Performance LDU (`performance=2`, Model S P85 / P85D & Model X P90D — 24 images)
- **ESP1 (`uds_DI`, FPGA `id_34`, 69,098 words):** `1100` (`di:10`), `1130` (`di:13`), `1210` (`di:21`), `1230` (`di:23`), `1250` (`di:25`), `1260` (`di:26`) — all `S-P85_Single`
- **ESP2 RWD (FPGA `id_51`, 102,813 words):** `1133` (`di:13`), `1213` (`di:21`), `1233` (`di:23`), `1253` (`di:25`), `1263` (`di:26`) — all `S-P85_Single_ESP2`
- **TeslaTC RWD (FPGA `id_51`, 105,765 words):** `1235` (`di:23`), `1255` (`di:25`), `1265` (`di:26`) — all `S-P85_Single_Tesla_TC`
- **AWD Master Model S (FPGA `id_51`, 113,094–113,582 words):** `1214` (`di:21`), `1234` (`di:23`), `1254` (`di:25`), **`1264` (`di:26`, primary target)** — all `S-P85D_Master`
- **AWD Master Model X (FPGA `id_51`, 115,325–115,338 words):** `1232/1252/1262` (`X-P90D_Master_VGR66`), `1236/1256/1266` (`X-P90D_Master_L405`)

---

## 4. Selected Primary Target & Hardware-ID Diff Proof `[C]`

- **Primary DSP:** `di/1264/DI_26_S-P85D_Master_CFG-1264.hex` (113,582 words, boot vector `0x3F7FF6 → LB 0x3EDF33`, TI DSP/BIOS RTOS with `Event_1ms`, `Event_10ms`, `Event_100ms`, `Event_1s`).
- **Primary FPGA:** `di/1264/subcomponent-id_51_difpga.hex` (MD5 `0d5588e2d581d94379830d16b08af784`).
- **Key discovery:** `DI_23`, `DI_25`, and `DI_26` `S-P85D_Master` (`CFG-1234/1254/1264`) are **identical code** — only **10 words** out of 113,582 differ: the config ID (`0x04D2=1234`, `0x04E6=1254`, `0x04F0=1264` at `0x3EE38A`), hardware ID (`0x17=23`, `0x19=25`, `0x1A=26` at `0x3EE38C/3EE395`), ASCII part revision (`0x3D8003`, `0x3EE29E`), and 32-bit image CRC (`0x3F357A..B`) `[C]`.
