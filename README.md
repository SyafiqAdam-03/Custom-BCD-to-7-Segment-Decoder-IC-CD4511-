# Custom BCD-to-7-Segment Decoder (IC 4511 Equivalent) using Basic Logic Gates (v2)

## Project Overview & Objective
- Design and simulate a combinational logic circuit in Logisim that replicates the functional behavior of a standard CMOS IC CD4511 BCD-to-7-Segment Decoder/Driver.
- Convert a 4-bit Binary Coded Decimal (BCD) input (weighted `8, 4, 2, 1`) into active-high segment outputs (`A` through `G`) across dual 7-segment display layouts, complete with power gating, lamp-test override, and invalid-state handling (inputs `10–15`).

## What's New in v2
- **Power & Lamp-Test Controls:** Added dedicated `POWER` (master enable) and `TEST` pins with input-gating AND/XOR logic to simulate real-world IC control pins.
- **Full 4-Bit Minterm Decoding (0–15):** Expanded the decoding array from 10 to 16 AND gates (`0` through `15`) to explicitly handle non-BCD states (`1010` to `1111`).
- **Dual 7-Segment Display Driver:** Added a secondary bank of 7 OR gates (`A` through `G`) to drive two independent 7-segment display layouts simultaneously.

## Hardware / Component Architecture (Logisim v2.7.1)
- **Inputs:** 4 binary data pins (`8, 4, 2, 1`), 1 `TEST` pin, and 1 `POWER` enable pin, routed through input-gating AND gates, NOT gate buffers, and XOR logic to supply true, complemented, and test-overridden rails.
- **Decoding Logic:** A bank of 16 4-input AND gates (labeled `0` through `15`) configured to detect every minterm in the 4-bit input space, paired with a 10-input OR gate (`0`) for valid BCD detection (`0–9`).
- **Output Drivers:** Two banks of 7 OR gates (labeled `A` through `G`) connected to the appropriate minterms to drive each segment of the dual 7-segment displays.
- **Outputs:** 14 active-high output indicator pins (two sets of `A` through `G`).

### Circuit Implementation (Logic Gates v2)
![Logic Gates Design v2](docs/Logic%20Gates%20v2.png)

## How to Test and Run the Simulation
1. Open `program/LogiSim-IC 4511.circ` in Logisim (v2.7.1).
2. Navigate to the **"Test"** circuit containing the `IC 4511` custom subcircuit block.
3. Use the **Poke Tool** to set `POWER` to `1` to enable the chip.
4. Toggle the 4 BCD input pins (`8, 4, 2, 1`) between `0` and `1` to verify segment activation across both 7-segment displays for digits `0` through `9` (as well as invalid input behavior for `10–15`).
5. Toggle `TEST` to `1` to verify the lamp-test override behavior across the display segments.

### Simulation Test Bench (v2)
![Logic Test Bench v2](docs/Logic%20Test%20v2.png)
