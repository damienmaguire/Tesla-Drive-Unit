# Rear LDU — Multi-Variant Firmware Consistency Audit

**Date:** 20 Dec 2026 (Europe/Dublin)
**Scope:** Cross-check of 9 representative LDU DSP images (Base, Performance RWD, Performance AWD Master, ESP1/ESP2/TeslaTC, Model S & Model X) plus 1 SDU Rear Master (`DI_13-35-0`) and 1 Front SDU Slave (`DIS_13-35-1`).

---

## 1. Cross-Variant Hardware & Control Matrix `[C]`

| Firmware Image | Role | `T1PR` | `DBTCONA` | `ACTRA` | `XTIMING6` | McBSP-A | `0x9D12` Midpoint | `CANBTC` (500k) | RX CAN IDs |
|---|---|---|---|---|---|---|---|---|---|
| `DI_26_S-P85D_Master_CFG-1264` | Perf AWD Master (S) | `0x1D7C` | **`0x05F4`** | `0x0999` | `0x9224` | Yes (5) | Yes (3) | `0013/0152` | **43** |
| `DI_25_S-P85D_Master_CFG-1254` | Perf AWD Master (S) | `0x1D7C` | **`0x05F4`** | `0x0999` | `0x9224` | Yes (5) | Yes (3) | `0013/0152` | **43** |
| `DI_23_S-P85D_Master_CFG-1234` | Perf AWD Master (S) | `0x1D7C` | **`0x05F4`** | `0x0999` | `0x9224` | Yes (5) | Yes (3) | `0013/0152` | **43** |
| `DI_26_X-P90D_Master_L405_CFG-1266` | Perf AWD Master (X) | `0x1D7C` | **`0x05F4`** | `0x0999` | `0x9224` | Yes (5) | Yes (3) | `0013/0152` | **43** |
| `DI_26_S-P85_Single_Tesla_TC_CFG-1265` | Perf RWD TC (S) | `0x1D7C` | **`0x05F4`** | `0x0999` | `0x9224` | Yes (5) | Yes (4) | `0013/0152` | **38** |
| `DI_26_S-P85_Single_ESP2_CFG-1263` | Perf RWD ESP2 (S) | `0x1D7C` | **`0x05F4`** | `0x0999` | `0x9224` | Yes (5) | Yes (2) | `0013/0152` | **38** |
| `uds_DI_26_S-P85_Single_CFG-1260` | Perf RWD ESP1 (S) | `0x1D7C` | **`0x05F4`** | `0x0999` | — | Yes (6) | Yes (3) | `0013/0152` | ESP1 |
| `DI_24_S-85_Single_TeslaTC_CFG-1244` | Base RWD TC (S) | `0x1D7C` | **`0x05F4`** | `0x0999` | `0x9224` | Yes (5) | Yes (4) | `0013/0152` | **38** |
| `DI_24_S-85_Single_ESP2_CFG-1243` | Base RWD ESP2 (S) | `0x1D7C` | **`0x05F4`** | `0x0999` | `0x9224` | Yes (5) | Yes (2) | `0013/0152` | **38** |
| `DI_13-35-0_S-85D_Master_CFG-33506` | **SDU Rear Master** | `0x1D7C` | **`0x03F4`** | `0x0999` | `0x9224` | Yes (4) | Yes (1) | `0013/0152` | **43** |
| `DIS_13-35-1_ModelS_Slave_CFG-33510` | **SDU Front Slave** | `0x1D7C` | **`0x03F4`** | `0x0999` | `0x9224` | No | No | `0013/0152` | Slave |

---

## 2. Key Audit Conclusions `[C]`

1. **100% consistent LDU hardware layer:** Every LDU variant (Base `S-85`, Performance `S-P85`, `S-P85D`, `X-P90D`, ESP1/ESP2/TeslaTC) shares the exact same PWM carrier (`9,936.4 Hz`), on-chip IGBT dead-band (`DBTCONA = 0x05F4 = 1.067 µs`), complementary `ACTRA = 0x0999`, McBSP-A sigma-delta midpoint (`0x9D12 = -25,326`), `500 kbps` CAN bit timing (`CANBTC = 0x00130152`), and byte-identical `0x9000–0x9631` RAM trampoline.
2. **Clean LDU vs SDU binary separator:** `DBTCONA = 0x05F4` (LDU) vs `0x03F4` (SDU Rear & Front) + FPGA `Designer 9.1.0.18` (`id_33/34/50/51`) vs `Designer 9.1.5.1` (`id_58/1058`) separates LDU from SDU with zero ambiguity.
3. **Hardware-revision builds (`DI_23/25/26`) are identical code:** Only 10 words differ between `DI_23`, `DI_25`, and `DI_26` `S-P85D_Master` (config ID, hardware ID, ASCII revision, and 32-bit CRC).
4. **RWD Single vs AWD Master CAN delta:** RWD Single builds (`S-P85_Single` and `S-85_Single`) share an identical 38-ID RX list; AWD Master adds exactly 5 Front-SDU Slave RX IDs (`0x115`, `0x155`, `0x2D5`, `0x2E5`, `0x332`).
5. **Open items / gaps (explicitly flagged):**
   - Exact physical current-per-count scaling constant for `0x3F8D7C/7E` (in Amps/LSB) is initialized dynamically from Flash calibration tables and not yet traced to a single bench-calibrated Amps number.
   - Exact mapping of the 14 slower SEQ2 ADC channels (`ADCRESULT0..5, 8..9, 12..15`) to individual board thermistors/rails requires schematic or bench probe correlation.
   - Exact Actel/Microsemi FPGA part number inside the `Designer 9.1.0.18` bitstream header is not decoded.
