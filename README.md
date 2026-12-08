# nand2tetris

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

My work through [nand2tetris](https://www.nand2tetris.org/), the course from the book *The Elements of
Computing Systems: Building a Modern Computer from First Principles* (Nisan and Schocken). Starting from a
single NAND gate, each project builds the next layer of a working computer.

## Progress

| Project | What it builds | Status |
|---|---|---|
| 01 | Boolean logic: Not, And, Or, Xor, Mux, DMux and their 16-bit and multi-way versions | Done |
| 02 | Boolean arithmetic: HalfAdder, FullAdder, Add16, Inc16 and the ALU | Done |
| 03–12 | Memory, machine language, CPU, assembler, VM, compiler and OS | Not started (course starter files) |

## How to test a chip

1. Download the [Nand2Tetris Software Suite](https://www.nand2tetris.org/software).
2. Open the Hardware Simulator and load a test script, for example `projects/02/ALU.tst`.
3. Run it. The simulator compares the chip's output with `ALU.cmp` and reports
   "End of script - Comparison ended successfully" when every row matches.

## License

My solutions are licensed under [GPL-3.0](LICENSE). The test scripts and starter files come from the
nand2tetris course.
