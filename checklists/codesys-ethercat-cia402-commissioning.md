# CODESYS SoftMotion + EtherCAT CiA 402 Servo Commissioning Checklist (9 Steps)

> **Purpose:** Prevent configuration-order faults—periodic bus jitter, ignored `0x6040` enable commands, zero-slave scans, and scaling errors—before touching servo loop gains.
> **Full engineering background:** [Commissioning EtherCAT Servo Axes in CODESYS: The Order That Matters](https://automationliberty.com/blog/codesys-ethercat-servo-commissioning/)

**Machine / Cell ID:** `____________________` · **Controller (e.g., [AK840M-0808DTN](https://automationliberty.com/products/kinco-ak840/)):** `____________________` · **Target Bus Cycle:** `___ ms`

---

## Pre-Motion Symptom Map

| Observed Fault | Check Step First | Root Cause Most Frequently Missed |
|---|---|---|
| Bus runs error-free, `MC_Power` requested, drive stays disabled | **Step 1** | Factory-default physical DI assigned to `Servo-On` / mode select overrides bus control word `0x6040` |
| Constant-velocity move jitters periodically like resonance | **Step 2 & Step 5** | Drive sync period not saved + power-cycled, or does not identically match master task cycle |
| Device tree exposes raw PDO words only; PLCopen blocks fail to bind | **Step 3** | Plain `EtherCAT Master` inserted instead of `EtherCAT Master SoftMotion` |
| Position jumps unexpectedly after 360° or multi-turn travel | **Step 4** | Rotary modulo vs. linear axis mode misdeclared on the CiA 402 axis object |
| Master compiles and downloads cleanly, scans `0` slaves | **Step 5** | Master bound to the TCP/IP HMI Ethernet MAC instead of the deterministic EtherCAT NIC |
| 16–32+ axis bus drops frames at `1 ms` cycle | **Step 6** | Default bloated PDO mappings copy unused torque/probe objects every cycle |
| Commanded `100.0 mm` jog moves `10.0 mm` or `127.3 mm` | **Step 7** | Encoder increments / gear ratio / leadscrew pitch mismatch in CiA 402 scaling tab |
| `MC_GroupEnable` errors out immediately on startup | **Step 8** | Group enable triggered before all member `MC_Power.Status` outputs report `TRUE` |

---

## The 9-Step Bring-Up Sequence

### [ ] Step 1 — Clear Conflicting Terminal Digital Inputs on Each Drive
- Connect to each servo drive via its vendor commissioning port **before** starting cyclic EtherCAT control.
- Unmap factory-assigned digital inputs (`Servo-On`, `Operation Mode Switch`, `Fault Reset` if bus-driven) that will come from CiA 402 `0x6040`.
- Retain only physical signals actually wired in the cabinet (hardware positive/negative overtravel limits, home switch, hardwired `STO`).

### [ ] Step 2 — Set Drive Synchronization Period, Save to EEPROM & Power-Cycle
- Configure the drive's Distributed Clock (`DC`) / synchronization cycle period (typically `1 ms`, `2 ms`, or `4 ms`).
- Write parameters to non-volatile memory **and physically power-cycle the drive** (including `24 VDC` control logic supply).
- Verify after reboot that the active synchronization parameter matches your recorded value.

### [ ] Step 3 — Insert `EtherCAT Master SoftMotion` (Not Plain Master)
- In the CODESYS device tree, confirm the master object is **`EtherCAT Master SoftMotion`** whenever single-axis PLCopen (`MC_MoveAbsolute`), camming, or coordinated robotics/CNC groups are required.
- Leave the auto-generated `EtherCAT_Task` priority at its deterministic high-priority slot unless a documented system architecture requires adjustment.

### [ ] Step 4 — Install Verified ESI XML & Declare CiA 402 Axes Deliberately
- Match the manufacturer's `ESI (.xml)` file revision to the firmware revision printed on or read from the drive.
- Add the `SM_Drive_ETC_...` / CiA 402 axis object beneath each slave and rename it functionally (e.g., `Axis_Infeed_X`, not `SM_Drive_GenericDSP402`).
- Explicitly select **Linear** (finite travel, software limits) vs. **Rotary / Modulo** (rollover period).
- *Optional bench safeguard:* Create a `Virtual` master axis to dry-run state machines and cam tables before energizing real mechanics.

### [ ] Step 5 — Bind the Dedicated EtherCAT NIC MAC & Match Cycle Time Identically
- On multi-port controllers (such as dual-Ethernet + dedicated EtherCAT units), browse the live target and bind the master strictly to the **dedicated EtherCAT hardware MAC**.
- Enter the **exact same cycle time** recorded in Step 2 (e.g., `2000 µs` = `2 ms`).
- Monitor CPU load and EtherCAT frame loss counters under full PLC + HMI communication load; a rock-solid `2 ms` cycle outperforms an overloaded `1 ms` task.

### [ ] Step 6 — Trim Unconsumed Cyclic PDO Mappings
- Open the slave `Process Data` tab on buses exceeding ~8 axes or running at `1 ms`.
- Keep objects actually consumed by SoftMotion and application diagnostics (`0x6040` Controlword, `0x6041` Statusword, target/actual position/velocity, `0x603F` Error code).
- Remove unreferenced auxiliary torque, touch-probe, or secondary encoder PDOs to shrink Ethernet frame payload and per-cycle copy time.

### [ ] Step 7 — Verify Encoder-to-Engineering-Unit Scaling Uncoupled or at Creep Speed
- Enter exact motor encoder increments per revolution (e.g., `16#10000` for 16-bit or `16#800000` for 23-bit), gearbox numerator/denominator, and mechanical feed constant (ballscrew pitch in `mm/rev` or pulley pitch circumference).
- Uncouple the load where hazardous, jog a small known increment at low velocity/torque limit, and verify physical displacement with calipers or a scale **before** running automatic positioning.

### [ ] Step 8 — Sequence `MC_Power` Before `MC_GroupEnable`
- For coordinated multi-axis groups, keep power stage activation and group trajectory ownership in separate state-machine steps:
  1. Assert `MC_Power` (`Enable := TRUE`, `bRegulatorOn := TRUE`, `bDriveStart := TRUE`) on every member axis.
  2. Gate `MC_GroupEnable.Execute` on the logical `AND` of `MC_Power.Status = TRUE` and `Axis.Error = FALSE` across all member axes.

### [ ] Step 9 — Confirm Path Guarantee (`Direct` vs. `Linear`) & CNC Compile Mode
- Verify PLCopen Part 4 block semantics against mechanical interferences:
  - `MC_MoveDirectAbsolute`: synchronizes time only; tool center point does **not** follow a straight line.
  - `MC_MoveLinearAbsolute` / `MC_MoveCircularAbsolute`: enforces spatial path geometry, velocity, and acceleration—mandatory around tooling obstacles, dispensing, or cutting.
- If using DIN 66025 G-code tables in CODESYS CNC: choose `SMC_CNC_REF` (supports runtime PLC variables in coordinates) rather than fixed `OutQueue` whenever recipes parameterize positions.

---

## Safety & Review Boundary
- Cyclic EtherCAT commands (`0x6040` disable, software limits, `MC_Stop`) are **functional control only**—never rely on them for personnel protection unless certified `FSoE` (Safety over EtherCAT) hardware and safety PLCs are validated per ISO 13849-1 / IEC 62061.
- Cross-brand controller or servo selections during retrofits are **candidate replacements — subject to engineering review**.
