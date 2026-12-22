# quantumlib/Cirq

> **Python library** for writing, transforming and simulating quantum circuits, backed by Google.

## The problem
On noisy quantum machines, hardware details matter. Too high an abstraction hides them.

## What it actually does
Defines gates and parameterized circuits.
Compiles and optimizes circuits, models hardware and noise.
Simulates internally, or with qsim for performance.
Separate packages target Google, IonQ, Pasqal and AQT.

## How it is wired
```mermaid
flowchart TD
  G["cirq-google"] --> CORE["cirq-core/cirq"]
  I["cirq-ionq"] --> CORE
  P["cirq-pasqal"] --> CORE
  A["cirq-aqt"] --> CORE
  W["cirq-web"] --> CORE
  EX["examples"] --> CORE
```

## Trying it
```bash
pip install cirq
```

## Cost and gotchas
Python 3.11 or later. Simulation is free but quickly gets expensive in memory as the number of qubits grows. Access to a real quantum processor goes through the providers, on their terms.

## What it is not
It is not a product officially supported by Google. It is not direct access to hardware.

## Alternatives
- quantumlib/qsim: for simulating large circuits.
- quantumlib/Stim: for error correction and Clifford circuits.
- tensorflow/quantum: for quantum machine learning.

## For you
Keep an eye on it out of curiosity: quantum computing does not yet touch common data or AI pipelines, outside quantum learning research.
