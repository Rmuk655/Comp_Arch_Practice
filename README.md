# RISC-V Assembly and Computer Architecture Practice

RISC-V assembly programs covering integer arithmetic, GCD, factorial, matrix multiplication, memory
access patterns, memory-mapped LED control, instruction encoding and software floating-point arithmetic,
plus a small C program on floating-point rounding. The programs are written for the
[Ripes](https://github.com/mortbopet/Ripes) RISC-V simulator and use the 64-bit base ISA (`ld`, `sd`, `.dword`).

## Contents

| Folder | Files | What the code does |
|---|---|---|
| `riscv-assembly/basics/` | `add10_sub5_registers.s`, `add10_sub5_memory.s`, `add10_sub5_memory_draft.s` | Adds ten values and subtracts five, first with register immediates, then with fifteen `.dword` values loaded from the data segment |
| `riscv-assembly/multiplication/` | `signed_multiply.s`, `signed_multiply_negative_inputs.s` | Multiplies two signed 64-bit values by repeated addition: sign bits taken with `srli 63`, operands made positive, sign fixed at the end, zero inputs handled separately (same program, two input sets) |
| `riscv-assembly/factorial/` | `factorial_repeated_addition.s` | Computes `n!` without a multiply instruction, using nested addition loops; `0!` and `1!` handled as special cases |
| `riscv-assembly/gcd/` | `gcd_pairs.s`, `gcd_pairs_v2.s`, `gcd_pairs_draft.s` | GCD of several input pairs by repeated subtraction, results written to memory at `0x10000200`; `gcd_pairs_v2.s` uses a `jal`/`jalr` subroutine; the draft is an early version that does not terminate |
| `riscv-assembly/matrix-multiplication/` | `matrix_multiplication.s` | `C = A * B` for row-major integer matrices (`m x n` times `n x p`) |
| `riscv-assembly/cache-access-patterns/` | `row_major_read.s`, `column_major_write.s`, `row_major_read_offset_1024.s` | Traverse a 2D `.dword` array row by row, column by column, and with a second load 1024 bytes away, to compare cache behaviour in the Ripes cache simulator |
| `riscv-assembly/led-blink/` | `led_blink.s` | Blinks an LED through a memory-mapped store, with on/off delay counts and blink count loaded from memory (written with a lab partner) |
| `riscv-assembly/instruction-encoding/` | `encoding_examples.s` | Assorted instructions and pseudo-instructions (`li` with large constants, branches, `jal`, `sd` with negative offsets) for checking their machine encodings |
| `riscv-assembly/floating-point/` | `fp_arithmetic.s` | Software floating-point addition and multiplication on IEEE-754 bit patterns with configurable exponent and mantissa widths (11 and 52 for double precision); results stored from `0x10000200` |
| `c/` | `float_precision.c` | Shows rounding error in `float` arithmetic (`x + x - x`, `x * x / x` with `x = 0.1f`) printed to 20 digits |

## Running

Open any `.s` file in Ripes (desktop app or the [web version](https://ripes.me/)), assemble it, and step or
run. Registers and memory update as the program executes; the processor model can be switched between
single-cycle and pipelined to see hazards, and the cache view shows hits and misses for the
access-pattern programs.

Headless runs also work with the Ripes CLI, which reports cycles, retired instructions and registers:

```bash
Ripes --mode cli --src riscv-assembly/gcd/gcd_pairs.s -t asm --proc RV64_SS --cycles --iret --regs
```

For the C program:

```bash
gcc c/float_precision.c -o float_precision && ./float_precision   # prints y = 0.10000000149011611938, z = 0.10000000894069671631
```

## License

MIT, see [LICENSE](LICENSE).
