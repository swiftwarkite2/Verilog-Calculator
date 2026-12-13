# 8-bit CPU Calculator on a Basys 3 FPGA (Verilog)

An 8-bit computer (CPU, program ROM, data RAM and memory-mapped I/O) running on a Digilent Basys 3 (Xilinx Artix-7). I extended the CPU's instruction set with multiply and divide, then hand-wrote a 51-byte machine-code program that turns it into a four-function calculator controlled by the board's switches.

Built for EE 435 (Verilog Digital System Modeling), University of Portland.

## Using the calculator
| Switches | Function |
|---|---|
| `sw[15:14]` | Operation select |
| `sw[13:8]` | Operand 1 (6-bit) |
| `sw[7:0]` | Operand 2 (8-bit) |
| `led[7:0]` | Result (truncated to 8 bits) |

| `sw[15:14]` | Operation |
|---|---|
| `00` | Add (Operand 1 + Operand 2) |
| `01` | Subtract (Operand 1 − Operand 2) |
| `10` | Multiply (Operand 1 × Operand 2) |
| `11` | Divide (Operand 1 ÷ Operand 2) |

Press `btnU` to reset.

## What I added to the base computer
The base CPU comes from Chapter 13 of *Introduction to Logic Circuits & Logic Design with Verilog* (3rd ed.) by Brock J. LaMeres. My changes:

- **New instructions:** `MUL_AB` (opcode `0x50`, A ← A × B) and `DIV_AB` (opcode `0x51`, A ← A ÷ B)
- **ALU (`src/ALU.v`):** added multiply and divide operations, with N/Z/V/C flag updates
- **Control unit (`src/Control_Unit.v`):** decodes the new opcodes and adds an execute state for each
- **Program (`src/Program_Memory_ROM.v`):** a 51-byte program (ROM addresses 0–50) that runs in a continuous loop. It reads `sw[15:8]` and adds `0x40`, `0x80` and `0xC0` in turn to test the two select bits for divide, multiply and subtract, branching to the matching routine. If none matches, it does addition. Each routine reads Operand 2 from `sw[7:0]`, computes the result and writes it to `led[7:0]`.
- **Board top level (`src/top.v`):** maps the Basys 3 switches, button and LEDs onto the computer's I/O ports

## Memory-mapped I/O
| Address | Port | Board |
|---|---|---|
| `0xE0` | Output port 0 | `led[7:0]` |
| `0xE1` | Output port 1 | `led[15:8]` |
| `0xF0` | Input port 0 | `sw[7:0]` |
| `0xF1` | Input port 1 | `sw[15:8]` |

## Repository layout
```
src/            Verilog source (top.v is the top module)
sim/            memory_TB.v (memory testbench)
constraints/    Basys3.xdc pin constraints
bitstream/      calculator_top.bit (prebuilt)
```

## How to run
**Quickest:** in Vivado's Hardware Manager, connect the Basys 3 and program it with `bitstream/calculator_top.bit`.

**Build from source:** create a Vivado project for the Basys 3 part (`xc7a35tcpg236-1`), add every file in `src/` plus `constraints/Basys3.xdc`, set `top` as the top module, then run synthesis and implementation and generate the bitstream.

More project details are on my portfolio: https://swiftwarkite2.github.io
