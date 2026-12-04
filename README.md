# Full-Custom D Flip-Flop on 90 nm CMOS

Course project for Digital IC Design (CE222), University of Information Technology (UIT). Instructor: M.Sc. Ngo Hieu Truong. Author: Nguyễn Đình Nhật Nguyên (23521043).

A rising-edge master-slave D flip-flop designed at transistor level, from schematic to layout and post-layout simulation. I built the flip-flop from two D latches and compared three latch designs before choosing one.

The report and slides are in `doc/`.

## Tools

- Schematic and layout: Synopsys Custom Compiler
- DRC and LVS: Hercules (both clean)
- Parasitic extraction: StarRC
- Simulation: HSPICE

## Latch designs compared

1. Transmission gate latch: 3 inverters and 2 transmission gates. The smallest of the three.
2. Static CMOS latch: 1 inverter and 4 NAND2 gates, 18 transistors.
3. NAND-only latch: 4 NAND2 gates without the input inverter, 16 transistors.

The final flip-flop uses the transmission gate latch: 24 transistors, with about 40.6% less area than the NAND-based versions.

## Sizing and layout

- A sweep of Wp/Wn from 0.5 to 10 settled on Wp/Wn = 3. This gave a 49.5% duty cycle at the output and kept the cell small.
- The pMOS transistors are folded into 0.54 µm fingers, and shared diffusion (ordering the transistors along an Euler path) keeps the cell height at 2.5 µm.
- To see timing failures, I added separate delays to the clock sources in HSPICE and ran the flip-flop at very high frequencies, which shows the effect of clock skew and race conditions.

## Post-layout results

After StarRC extraction:

| Metric | Value |
|--------|-------|
| Cell area (bounding box) | 141.955 µm² |
| Clock-to-Q delay | 161 ps |
| Setup time | 16 ps |
| Maximum frequency | 5.65 GHz |

## Files

- `DFF/`, `DLatch/`, `TransmissionGate/`, `NAND2/`, `inv/`: cell libraries with schematic, symbol and layout views
- `EXTRACT_VIEW/`: post-layout netlists with extracted R and C
- `*.gds`: GDSII layouts
- `lib.defs`, `hx2mw.tf`: library definitions and technology file
- `run_hercules.sh`, `run_starrc.sh`: verification and extraction scripts
- `doc/`: report and slides (Vietnamese)

The Synopsys 90 nm PDK (`reference90RF`) is licensed and is not included. To open the libraries, point the `reference90RF` entry in `lib.defs` to your own copy.
