# Memory Controller (Verilog)

A parameterised synchronous memory controller in Verilog: 64 × 32-bit storage with registered reads, a `read_valid` strobe and a `busy` flag.

## Features

- Parameters: `ADDR_WIDTH` (6), `DATA_WIDTH` (32), `DEPTH` (64); out-of-range accesses are ignored and do not assert `read_valid`
- Synchronous write on `write_en`
- Registered read on `read_en`, with `read_valid` high for one cycle
- Synchronous active-high reset

## Files

| File | Description |
|---|---|
| `advanced_memory_controller.v` | RTL |
| `tb_advanced_memory_controller.v` | Self-checking testbench (valid reads and out-of-range access handling) |
| `advanced_memory_controller_synth.v` | Yosys netlist |
| `advanced_memory_controller_schematic.png` | RTL schematic |

## Run it

```bash
iverilog -g2012 -o advanced_memory_sim advanced_memory_controller.v tb_advanced_memory_controller.v
vvp advanced_memory_sim
gtkwave advanced_memory_controller.vcd
```

Expected output:

```text
READ 1  Address = 10  Data = deadbeef  READ 1 TEST: PASS
READ 2  Address = 25  Data = 12345678  READ 2 TEST: PASS
```

## Synthesis (Yosys)

0 problems reported by `check`. 16 cells: 3 `$dff`, 1 `$mem_v2`, 12 `$mux`.

![RTL schematic](advanced_memory_controller_schematic.png)

## Tools

Verilog, Icarus Verilog, GTKWave, Yosys, Graphviz

## Author

**Rahul Dayanand Gunari**, B.E. Electronics & Communication, Sri Venkateshwara College of Engineering, Bengaluru
[GitHub](https://github.com/gunarirahuld-afk) · gunarirahuld@gmail.com
