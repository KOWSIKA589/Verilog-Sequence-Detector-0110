# Sequence Detector for Pattern 0110 using Verilog

## Overview
This project implements a serial sequence detector for the binary pattern `0110` using Verilog HDL.

The design uses a Finite State Machine (FSM) to detect the specified sequence from a serial input stream.

## Working Principle
The sequence detector consists of four states:

- **S0:** Initial state; no matching bits detected.
- **S1:** First bit `0` detected.
- **S2:** Sequence `01` detected.
- **S3:** Sequence `011` detected.

When the input `0` arrives in state S3, the complete sequence `0110` is detected and the output `z` becomes 1.

## State Transition Table

| Present State | Input 0 | Input 1 |
|---|---|---|
| S0 | S1 | S0 |
| S1 | S1 | S2 |
| S2 | S1 | S3 |
| S3 | S1, z=1 | S0, z=0 |

## Files Included

| File | Description |
|---|---|
| `seq_detector.v` | Verilog implementation of the sequence detector |
| `test_sequence.v` | Testbench for applying serial input sequences |
| `sequence.vcd` | Waveform file generated during simulation |
| `waveform.png` | Simulation waveform screenshot (if included) |

## Design Details
- **HDL:** Verilog
- **Modeling:** Behavioral Modeling
- **Design Type:** Sequential Circuit
- **Architecture:** Mealy FSM
- **Detected Pattern:** 0110
- **Reset:** Asynchronous active-high reset
- **Clock:** Positive-edge triggered

## Simulation
The testbench generates a clock signal, applies reset and provides different serial input patterns to verify the sequence detector.

## Learning Outcomes
- Understanding FSM-based sequence detection.
- Implementing Mealy state machines using Verilog.
- Understanding present-state and next-state logic.
- Implementing asynchronous reset.
- Writing testbenches and analyzing simulation waveforms.

## Author
Verilog HDL Practice Projects
