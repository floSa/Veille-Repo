# SpinalHDL/SpinalHDL

> Scala-based **language** for describing digital hardware and generating VHDL or Verilog.

## The problem
VHDL and Verilog are verbose and offer little abstraction for parameterising a circuit.

## What it actually does
Describes components at RTL level with Scala's object-oriented and functional programming.
Elaborates an internal representation then emits VHDL or Verilog usable by EDA tools.
Provides a library of buses, streams and peripherals, simulation and formal verification.

## How it is wired
```mermaid
flowchart TD
  API["Spinal.scala"] --> CM["Component.scala"]
  CM --> EL["Phase.scala"]
  EL --> IR["Expression.scala"]
  IR --> EM["Emetteurs VHDL et Verilog"]
  LIB["spinal.lib (Stream, Pipeline)"] --> CM
  SIM["SimManager.scala"] --> CM
```

## Trying it
No command documented. Add the dependencies to an SBT project:
```bash
libraryDependencies ++= Seq("com.github.spinalhdl" % "spinalhdl-core_2.12" % "latest.release")
```

## Cost and gotchas
Free. Java and Scala are necessary; the line above goes into `build.sbt`.
FPGA synthesis depends on EDA tools that you must provide.

## What it is not
Not a high-level synthesis (HLS) tool nor a compiler of ML models to FPGA.

## Alternatives
None named in the README apart from VHDL, Verilog and SystemVerilog.

## For you
Skip unless you design hardware accelerators: it is a circuit design job, not ML.
