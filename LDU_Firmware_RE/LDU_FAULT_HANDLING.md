# Rear LDU (Model S/X) — Motor-Control Fault Handling in the C28x DSP

**Target firmware:** `DI_26_S-P85D_Master_CFG-1264.hex` (TMS320F2812 / C28x)
**Date:** 20 Dec 2026 (Europe/Dublin)
**Scope:** Functional safety shutdown, PWM gating, current/ADC plausibility, watchdog, and CAN alert bitmaps. Security/immobiliser paths excluded as requested.
**Companion CSV:** `LDU_FAULT_REGISTERS.csv`

**Confidence tags:** `[C]` confirmed from disassembly · `[I]` inferred from control flow · `[H]` hypothesis

---

## 1. Hardware PWM Enable & Emergency Shutdown Path `[C]`

### 1.1 Boot Safe State (`0x3E81EC`)
- `COMCONA` (`0x7411`) is initialized to **`0xA400`** (`CENABLE=1`, `FCMPOE=0`), holding all 6 EVA gate-drive outputs (`PWM1..6`) **hi-Z / disabled** at boot `[C]`.
- `DBTCONA` (`0x7415`) is set to **`0x05F4`** (`1.067 µs` on-chip hardware dead-band across all 3 phases) `[C]`.

### 1.2 PWM Enable Sequence (`0x3E96D3–0x3E9707`)
1. Drives **`GPIOE0` LOW** via `GPECLEAR` (`0x70F2 |= 0x0001`) to release the FPGA/gate-drive hardware inhibit `[C]`.
2. Sets **`COMCONA.FCMPOE`** (`0x7411 |= 0x0200`) to enable `PWM1..6` compare outputs `[C]`.
3. Sets software RUN flag **`0x3F8774 = 1`** (`DP=0xFE1D, @0x34`) `[C]`.

### 1.3 Immediate PWM Shutdown (`0x3EDEEF–0x3EDEFF` & `0x3E9708`)
Whenever a critical fault occurs or drive state exits RUN:
1. Clears **`COMCONA.FCMPOE`** (`0x7411 &= 0xFDFF`) → immediately hi-Z's `PWM1..6` `[C]`.
2. Parks all three compare registers at **50% neutral duty** (`T1PR / 2 = 3,774 = 0x0EBE`):
   - `CMPR1` (`0x7417`) = `0x0EBE`
   - `CMPR2` (`0x7418`) = `0x0EBE`
   - `CMPR3` (`0x7419`) = `0x0EBE`
3. Clears software RUN flag **`0x3F8774 = 0`** and inverter state **`0x3F87AC = 0`** `[C]`.
4. Drives **`GPIOE0` HIGH** via `GPESET` (`0x70F1 |= 0x0001`) to assert hardware gate-drive inhibit `[C]`.

---

## 2. Fast-Loop Sensor Plausibility & Saturation Checks `[C]`

### 2.1 Phase Current Sigma-Delta Range Check (`0x3F1F8E–0x3F1FB0`)
Inside the `9.936 kHz` McBSP-A RX ISR (`MRINTA`):
- After subtracting the midpoint (`25,326 = 0x62EE`) from `DRR2` (Phase A) and `DRR1` (Phase B), both raw signed values are checked against **`[-27,849, +27,850)`** (`-0x6CC9` .. `+0x6CCA`) `[C]`.
- Any sample outside this window sets **bit 0 (Phase A)** or **bit 1 (Phase B)** in RAM fault-status word **`0x3F873C`** (`DP=0xFE1C, @0x3C`) `[C]`.

### 2.2 Watchdog Supervision (`0x3E65A2`, `0x3EE159`, `0x3EE4D9`)
- Boot checks `WDCR.WDFLAG` (`0x7029 bit 7`) at `0x3E65A4`; if a watchdog reset occurred, logs **fault ID `99` (`0x63`)** via `0x3E76EE`, then writes `WDCR = 0x2F` (clears flag, enables watchdog) `[C]`.
- Normal runtime services `WDKEY` (`0x7025`) with `0x55` then `0xAA` at `0x3EE159` `[C]`.
- Intentional software reset loop at `0x3EE4D9` writes `WDCR = 0` (bad check bits → immediate hardware reset) `[C]`.

---

## 3. Central Fault Logger & CAN Alert Matrix (`0x3E76EE`) `[C]`

All runtime diagnostics route through a single central fault logger at **`0x3E76EE(AL=fault_id, AH=detail, XAR4=arg1, XAR5=arg2)`**, called from **146 sites** across the firmware covering **105 unique fault/alert IDs** `[C]`:

| Fault Space | ID Range | RAM Active Bitmap | Bits | CAN Broadcast Messages | Reaction |
|---|---|---|---|---|---|
| **Drive / Critical Faults** | `1..192` (`0x0001..0x00C0`, observed `14..163`) | `0x3F97A9–0x3F97B4` (12 words = 192 bits) | `bit = (id - 1)` | `0x326`, `0x336`, `0x346`, `0x356`, `0x386`, `0x396` (`DI_alertMatrix1..6`) `[C]` | Queries severity via `0x3EC86F`; severity 1 triggers immediate shutdown (`0x3EE3D8`) and queues 4-word event to DSP/BIOS MBX `0x3F99B0` `[C]` |
| **Warnings / Alerts** | `0x2001..0x2040` (observed `0x2001..0x201D`) | `0x3F97B5–0x3F97B8` (4 words = 64 bits) | `bit = (id & 0x1FFF) - 1` | `0x326..0x396` & `0x656` `[C]` | Latched in warning bitmap and queued to MBX `0x3F99B0` `[C]` |

### Notable Confirmed Fault IDs `[C]`
- **`93` (`0x5D`):** eCAN RX mailbox ID mismatch / unexpected frame (`0x3E720C`, `0x3EA8E1`)
- **`95` (`0x5F`):** eCAN TX mailbox busy / transmit timeout (`0x3E2395`, `0x3E8DCA`, `0x3E8E2D`)
- **`99` (`0x63`):** Watchdog reset detected at boot (`0x3E65AA`, `WDCR bit 7`)
- **`74` (`0x4A`), `76` (`0x4C`), `112` (`0x70`), `114` (`0x72`):** Analog / sensor / power plausibility checks
