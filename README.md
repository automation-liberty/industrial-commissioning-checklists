# Industrial Commissioning Checklists & Migration Worksheets

Field-oriented pre-power checklists, physical-layer troubleshooting sheets, and tag-audit templates for industrial controls, motion, and plant-network commissioning.

Maintained by engineers at [Automation Liberty](https://automationliberty.com) for bench verification and cabinet bring-up. No marketing slides, no vendor lock-in assumptions—just the failure modes that repeatedly waste hours on the shop floor.

---

## Repository Contents

| Path | Scope | Typical Use Case |
|---|---|---|
| [`checklists/codesys-ethercat-cia402-commissioning.md`](./checklists/codesys-ethercat-cia402-commissioning.md) | 9-step CODESYS SoftMotion + EtherCAT CiA 402 bring-up order | Eliminating axis jitter, ignored bus enable words (`0x6040`), zero-slave scans, and wrong travel scaling before touching PID gains |
| [`checklists/rs485-modbus-rtu-wiring-termination.md`](./checklists/rs485-modbus-rtu-wiring-termination.md) | 7-point RS-485 physical layer & UART timing inspection | Isolating star-stub reflections, missing 3rd-wire signal ground, double-bias faults, and UART `DE/RE` shift-register CRC clipping |
| [`templates/ebpro-to-kinco-dtools-tag-audit.csv`](./templates/ebpro-to-kinco-dtools-tag-audit.csv) | HMI screen, tag, endianness, recipe & macro inventory CSV | Auditing Weinview / Weintek EBPro projects prior to manual re-implementation or [HMI migration engineering assessment](https://automationliberty.com/tools/hmi-migration/) |

---

## Why Sequence Matters More Than Tuning

Most "unstable servo" or "corrupt Modbus firmware" tickets during machine bring-up trace back to deterministic configuration or physical-layer mismatches:

1. **Drive-vs-master cycle disagreement on EtherCAT:** Changing a drive's sync period without saving to EEPROM and power-cycling leaves the slave executing its previous Distributed Clock cycle while displaying the new parameter—producing periodic jitter on a [`Kinco AK840M-0808DTN`](https://automationliberty.com/products/kinco-ak840/) or [`AK810M-1616DTP`](https://automationliberty.com/products/kinco-ak810/) CODESYS motion segment that mimics mechanical resonance.
2. **Pre-assigned drive DI overriding `0x6040`:** Factory-default `Servo-On` digital input assignments hold the power stage inhibited even while cyclic EtherCAT PDOs exchange without error.
3. **24–60 VDC battery bus headroom illusions on AGV/AMR axes:** On integrated 48 V traction/steering hardware such as the [`Kinco iSWV vertical steering wheel`](https://automationliberty.com/products/kinco-iswv/), nominal `24–60 VDC` input ratings sit below an overvoltage trip of `DC68 V ± 2 V` (`66 V` worst-case lower bound) and separate `12.5–30 VDC` `COMI` digital input limits. See our companion engineering note on [24–60 VDC servo battery bus headroom](https://automationliberty.com/blog/low-voltage-servo-bus-headroom/) and [AGV wheel topology selection](https://automationliberty.com/blog/agv-steering-wheel-vs-differential-hub-drive/).
4. **Half-duplex UART `TX buffer empty` vs. `shift register empty`:** Dropping RS-485 Driver Enable (`DE`) when the last byte enters the UART shift register truncates the trailing CRC bits at 115200 bps while passing on slow 9600 bps bench tests.

---

## Companion Long-Form Engineering Notes

Each checklist in this repository is distilled from a full technical article with wiring diagrams and boundary notes:

- [Commissioning EtherCAT Servo Axes in CODESYS: The Order That Matters](https://automationliberty.com/blog/codesys-ethercat-servo-commissioning/)
- [How to Wire and Terminate Modbus RTU on RS-485: 7 Checks](https://automationliberty.com/blog/modbus-rtu-rs485-wiring-termination/)
- [Modbus TCP Gateway Selection for Serial Instruments](https://automationliberty.com/blog/modbus-tcp-gateway-selection/)
- [CODESYS Migration Workflow](https://automationliberty.com/blog/codesys-migration-workflow/)
- [HMI Migration Assessment (Weinview/Weintek EBPro → Kinco DTools Pro)](https://automationliberty.com/tools/hmi-migration/)

---

## Quick Push / Local Fork Usage

Print individual Markdown checklists for cabinet folders, or copy `templates/ebpro-to-kinco-dtools-tag-audit.csv` into Excel / LibreOffice Calc when scoping a panel retrofit.

If you are publishing this repository to the `automation-liberty` GitHub organization from your workstation:

```bash
cd 03-GITHUB-OPENSOURCE-MAGNET-REPO
git init -b main
git add .
git commit -m "Initial release: CODESYS EtherCAT, RS-485 Modbus RTU, and HMI tag audit checklists"
git remote add origin git@github.com:automation-liberty/industrial-commissioning-checklists.git
git push -u origin main
```

---

## Engineering & Safety Disclaimer

- These checklists are general commissioning aids. Always defer to the exact manufacturer hardware manual, ESI XML revision, and local electrical codes for the equipment in front of you.
- Machine risk assessment, hardwired emergency stops, Safe Torque Off (`STO`), and functional safety validation remain the sole responsibility of the OEM or system integrator. Standard cyclic fieldbus logic is not a safety channel unless certified safety hardware (e.g., `FSoE`) is explicitly engineered and validated.
- Where cross-brand hardware is evaluated during a retrofit, any alternative part is strictly a **candidate replacement — subject to engineering review**.

## License

Released under the [MIT License](./LICENSE) by Automation Liberty Limited. You are free to copy, adapt, and bundle these checklists into internal plant commissioning binders with attribution.
