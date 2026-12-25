# RS-485 Modbus RTU Physical Wiring & Termination Checklist (7 Field Checks)

> **Purpose:** Isolate physical-layer faults—star stubs, missing signal reference ground, polarity label swaps, extra mid-span terminators, floating idle bias, and UART `DE/RE` tail clipping—before rewriting PLC Modbus polling logic.
> **Full engineering background:** [How to Wire and Terminate Modbus RTU on RS-485: 7 Checks](https://automationliberty.com/blog/modbus-rtu-rs485-wiring-termination/)

**Segment / Trunk ID:** `____________________` · **Baud / Format:** `______ bps, 8-__-__` · **Node Count:** `____`

---

## Quick Multimeter & Symptom Triage

| Field Symptom | First Measurement / Check | Likely Physical Fault |
|---|---|---|
| Near slaves reply; far slaves drop CRC or stay silent | Trace pulled cable path (**Check 1**) | Star wiring from cabinet terminal block or long unterminated drop cable |
| Bus fails only when a nearby VFD or another cabinet starts | Check 3rd wire & isolation (**Check 2 & 7**) | No dedicated `GND`/`SG` reference conductor, shield carrying ground loop current, or non-isolated RS-232/485 port |
| Single newly added slave or USB dongle sees zero valid frames | Measure idle DC voltage polarity (**Check 3 & 5**) | Vendor `A/B` vs. `D+/D-` silk inversion on that device |
| Bus worked with 3 nodes, collapsed after enabling DIP switches | Power down, measure `A-to-B` resistance (**Check 4**) | `120 Ω` termination switched ON at mid-span nodes (`R << 60 Ω`) |
| Random garbage bytes / framing errors while master is not polling | Measure `A-to-B` DC voltage during bus idle (**Check 5**) | Idle differential voltage hovering near `0 V` (missing fail-safe bias) |
| USB laptop tool polls cleanly at `115200 bps`; PLC master gets CRC errors | Scope `DE` pin vs. `TX` pin (**Check 6**) | Firmware drops `DE` on `TX buffer empty` instead of `shift register empty`, clipping final CRC bits |

---

## The 7 Pre-Energization Checks

### [ ] Check 1 — Daisy-Chain Topology Only (Eliminate Stars & Parked Drops)
- Verify the physical cable runs from **Physical End 1 → Node 2 → Node 3 → ... → Physical End N** as a single continuous trunk.
- Keep stub drops at terminal blocks as short as physically possible; land inbound and outbound conductors together on each slave's terminal pair.
- Disconnect any "spare for future equipment" drop cables left hanging off a central marshalling block.
- If plant geometry forces a branch, split it into a separate electrical segment using an active repeater or a serial-to-fiber link (such as [`3onedata MODEL277`](https://automationliberty.com/products/3onedata-model277/)).

### [ ] Check 2 — Twisted Pair + Dedicated Signal Ground (`3 Conductors + Shield`)
- Confirm "two-wire RS-485" is **not** wired with unshielded two-core bell wire:
  - `1 × twisted pair` for differential `A/B` (`D+/D-`).
  - `1 × dedicated third conductor` tying signal reference (`GND` / `SG` / `COM`) across transceivers so common-mode voltage does not drift beyond transceiver limits.
  - `Overall cable shield` bonded per site EMC plan (typically single-end cabinet earth so shield braid never carries building-to-building return current; shield ≠ signal ground).

### [ ] Check 3 — Document a Single `Non-Inverting / Inverting` Polarity Convention
- Never trust letter matching across mixed brands (`A` on one meter may equal `B` or `D-` on a VFD; e.g., [`SW485A`](https://automationliberty.com/products/3onedata-sw485a/) prints `D+ / D- / GND` whereas `TLC485` prints `485+ / 485- / GND`).
- Write the wire insulation color mapping on the schematic (e.g., `White = D+ / Non-inverting`, `Blue = D- / Inverting`, `Black = SG`).
- Verify USB-to-RS485 test dongles against this exact polarity before blaming slave firmware.

### [ ] Check 4 — End-Only Termination & Powered-Down Ohmmeter Verification
- Fit termination resistors (commonly `120 Ω` nominal to match twisted-pair characteristic impedance; verify against cable/transceiver datasheet) **strictly at the two physical ends of the pulled cable**.
- Set built-in `120 Ω` DIP switches / jumpers to **OFF** on every intermediate node—even if the PLC master physically sits in the middle of the trunk.
- *Field ohmmeter sanity check (all nodes powered OFF, bus quiescent):*
  - `~60 Ω` across `A` and `B`: expected ballpark for two `120 Ω` end resistors in parallel.
  - `~120 Ω`: only one end terminated (or open trunk break).
  - `< 40 Ω`: multiple mid-span DIP terminators accidentally left ON, or partial short.

### [ ] Check 5 — Single Fail-Safe Bias Network & Idle Differential Offset
- Ensure exactly **one** fail-safe bias network holds the bus in a defined mark state when all drivers are tri-stated (stacking bias resistors at multiple nodes overloads drivers).
- With polling paused and power ON, measure DC differential voltage between `D+` and `D-` at **both** the master and the farthest slave:
  - Stable non-zero DC offset of consistent sign → bias present and polarity consistent.
  - Near `0.00 V` or wandering with VFD load → missing fail-safe bias, shorted pair, or stuck transceiver.

### [ ] Check 6 — UART `DE/RE` Turnaround Timing & Port-Powered Converter Budget
- If custom MCU/PLC logic toggles RS-485 Driver Enable (`DE`): confirm `DE` stays asserted until the **UART transmit shift register complete** flag fires (after the final stop bit leaves the pin), **not** when the TX FIFO buffer empties.
- Confirm `DE` releases promptly before the fastest slave's minimum response turnaround delay.
- If using a compact RS-232 port-powered converter (drawing power from `TXD / RTS / DTR`), verify the host RS-232 port actually asserts `RTS/DTR` voltage under load—otherwise switch to an externally powered isolated unit.

### [ ] Check 7 — Galvanic Isolation, Baud-vs-Distance Ceiling & Unit Loads
- Where the RS-485 cable leaves an equipotential cabinet or runs alongside power drives, verify actual published galvanic isolation rather than assuming it (for example, [`3onedata MODEL485P`](https://automationliberty.com/products/3onedata-model485p/) publishes `2500 V` photoelectric isolation and `1500 W` surge protection, whereas port-powered `SW485A` does not publish galvanic isolation).
- Check device-specific baud ceilings (e.g., `SW485WA` caps at `38400 bps`). As a diagnostic, drop bus speed from `115200 bps` to `19200 bps`: if CRC errors vanish, the root cause is physical reflection, capacitance, or `DE` timing—not register addressing.
- Where dozens of serial trunks converge onto Ethernet, separate physical RS-485 health from TCP polling/caching behavior (see [`3onedata NP5100`](https://automationliberty.com/products/3onedata-np5100/) and [Modbus TCP Gateway Selection](https://automationliberty.com/blog/modbus-tcp-gateway-selection/)).

---

## Engineering Boundary
- Industry rules of thumb (`120 Ω`, `~60 Ω` parallel DC check, `32` unit loads, `1,200 m` reach) do not override manufacturer transceiver datasheets or actual cable impedance specifications. All component selections remain **subject to engineering review** on the installed bus.
