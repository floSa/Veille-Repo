# ARM-software/CMSIS-DSP

> An optimised compute library for Cortex-M and Cortex-A processors, for embedded developers.

## The problem
Hand-writing filters, FFTs or matrix maths on a microcontroller yields slow code that is hard to port from one core to another. The Helium and Neon vector extensions require specific kernels.

## What it actually does
It provides kernels for algebra, filtering, transforms (FFT, MFCC, DCT), statistics and classical ML (SVM, distances), in floating and fixed point. An optional C++ API (DSP++) fuses loops. A NumPy-compatible Python wrapper lets you prototype before porting to C. An automatic differentiation extension is announced as experimental.

## How it is wired
```mermaid
flowchart TD
  INC["Include/dsp"] --> SRC["Source - noyaux"]
  PRIV["PrivateInclude"] --> SRC
  INC --> CPP["dsppp/Include"]
  INC --> PY["PythonWrapper/cmsisdsp_pkg"]
  TST["Testing/Source"] --> SRC
  PAT["Testing/Patterns"] --> TST
  EX["Examples/ARM"] --> INC
```

## Trying it
```bash
pip install cmsisdsp
```

## Cost and gotchas
Free. You must compile with `-O3 -ffast-math`; `-fno-builtin` severely degrades performance. For Neon, enable `-DARM_MATH_NEON` by hand. DSP++ is not supported with Neon enabled.

## What it is not
Neither an ML framework nor a neural network inference engine: the autodiff targets embedded fine-tuning and remains experimental. GCC gives poor performance when targeting Helium.

## Alternatives
None named in the README.

## For you
Watch it if you port signal features (MFCC, filters) to a microcontroller: the Python wrapper is used to validate the computation before the C.
