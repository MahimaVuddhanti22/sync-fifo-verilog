# sync-fifo-verilog
## Description
A synchronous FIFO (First-In First-Out) buffer, 16 locations deep and 8 bits wide, written in Verilog. It uses a write pointer, a read pointer and a count register to generate the full and empty flags. Writes when full and reads when empty are ignored. DATA_W and DEPTH are parameters, so the size can be changed easily.

## Tools Used
Verilog HDL, Xilinx Vivado 2024.1

## Ports
| Port | Direction | Description |
|---|---|---|
| clk | input | Clock |
| rst | input | Synchronous reset |
| wr_en | input | Write enable |
| rd_en | input | Read enable |
| din | input | 8-bit data in |
| dout | output | 8-bit data out |
| full | output | High when FIFO is full |
| empty | output | High when FIFO is empty |
