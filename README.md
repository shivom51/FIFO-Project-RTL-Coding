# Parameterized Synchronous FIFO (RTL Design & Verification)

A parameterized, single-clock **Synchronous First-In First-Out (FIFO)** memory buffer implemented in Verilog/SystemVerilog. The design uses an extra-MSB pointer wrap-around scheme to accurately generate `full` and `empty` status flags, along with a self-checking testbench to verify strict FIFO data ordering and boundary conditions.

---

## Block Diagram

```text
                    +-------------------+
       clk -------->|                   |
     rst_n -------->|                   |-------> data_out [DATA_WIDTH-1:0]
        cs -------->|     fifo_sync     |-------> full
     wr_en -------->|  (Depth x Width)  |-------> empty
     rd_en -------->|                   |
   data_in -------->|                   |
  [DATA_WIDTH-1:0]  +-------------------+
