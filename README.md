# Lab 6 – Stopwatch

**Course:** ECE 2300L – Digital Logic Design Laboratory
**Board:** Nexys A7-100T
**Tools:** Verilog, Xilinx Vivado

## Files

| File | Description |
|---|---|
| [`stopwatch.v`](verilog/design/stopwatch.v) | Top module: BTNC start/pause/continue, CPU reset, MM.SS.FF display |
| [`stopwatch_counter.v`](verilog/design/stopwatch_counter.v) | Cascaded MM.SS.FF counter chain (00.00.00 to 59.59.99) |
| [`btn_debounce.v`](verilog/design/btn_debounce.v) | Button synchronizer, 5 ms debouncer, and single-pulse output |
| [`sseg_driver.v`](verilog/design/sseg_driver.v) | Lab 5: time-multiplexed 8-digit seven-segment driver |
| [`mux_8x1_6bit.v`](verilog/design/mux_8x1_6bit.v) | Lab 5: 8x1 multiplexer, 6-bit words |
| [`decoder_generic.v`](verilog/design/decoder_generic.v) | Lab 5: parameterized decoder with enable |
| [`hex2sseg.v`](verilog/design/hex2sseg.v) | Lab 5: hex to active-low seven-segment converter |
| [`BCD_counter.v`](verilog/design/BCD_counter.v) | Starter: BCD (mod-10) counter |
| [`mod_counter_input.v`](verilog/design/mod_counter_input.v) | Starter: modulus counter with input final value |
| [`timer_parameter.v`](verilog/design/timer_parameter.v) | Starter: parameterized timer |
| [`udl_counter.v`](verilog/design/udl_counter.v) | Starter: up/down/load counter |
| [`button.v`](verilog/design/button.v) | Starter: button rising-edge detector |
| [`tb_stopwatch_counter.v`](verilog/sim/tb_stopwatch_counter.v) | Counter chain testbench (carry, 59.59.99 wrap, hold) |
| [`tb_stopwatch.v`](verilog/sim/tb_stopwatch.v) | Top-module testbench (start, pause, continue, reset) |
| [`stopwatch.xdc`](verilog/constraints/stopwatch.xdc) | Board constraints, Nexys A7-100T |

## Stopwatch

A stopwatch that shows MM.SS.FF on the seven-segment display, with decimal points as separators. BTNC starts, pauses, and continues the count, and CPU reset clears it to 00.00.00. A 10 ms timer drives a chain of BCD and mod-6 counters. Two self-checking testbenches verified the counter chain (including the 59.59.99 wrap) and the start/pause/continue/reset behavior of the top module.

**Simulation screenshot:**

![Simulation waveform](screenshots/part1_waveform.png)

**Block diagram:**

![Block diagram](screenshots/part1_blockdiagram.png)

**Demo video:**

[![Demo Video](screenshots/part1_demo_thumbnail.png)](https://github.com/user-attachments/assets/51731145-1fc1-49e5-9efc-d3803ee5e452)
