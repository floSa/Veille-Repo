# YosysHQ/yosys

> **Open source RTL logic synthesis** for FPGA and ASIC circuit designers working in Verilog.

## The problem
Circuit synthesis depends on proprietary tools that are hard to script.

## What it actually does
Reads Verilog and a subset of SystemVerilog, converts to the RTLIL representation, applies optimisation and mapping passes, then writes Verilog, SMT2 or CXXRTL.

## How it is wired
```mermaid
flowchart TD
  F["frontends"] --> K["kernel RTLIL"]
  K --> P["passes"]
  P --> L["libs"]
  P --> T["techlibs"]
  T --> B["backends"]
  Y["pyosys"] --> K
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/YosysHQ/yosys.git
cd yosys
cmake --preset default
cmake --build build --parallel $(nproc)
./build/yosys
```

## Cost and gotchas
Free under ISC; industrial SystemVerilog and VHDL parsing goes through the licensed Tabby CAD Suite. Compiling requires many dependencies; OSS CAD Suite avoids that.

## What it is not
Not a place-and-route tool nor a syntax checker: the README recommends Verilator for linting.

## Alternatives
- YosysHQ/sby: complementary formal verification front end.

## For you
Skip it unless you have an FPGA accelerator project: this is hardware design.
