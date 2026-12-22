# lammps/lammps

> Parallel classical molecular dynamics simulator, for physicists, chemists and materials science.

## The problem
Simulating the motion of a very large number of atoms requires code that scales.

## What it actually does
It runs molecular dynamics simulations on parallel machines.
Optional packages target KOKKOS, OpenMP, GPU or Intel.
It provides potentials, examples, benchmark sets and Python and Fortran interfaces.

## How it is wired
```mermaid
flowchart TD
  cm["cmake"] --> src["src"]
  src --> lib["lib"]
  src --> pot["potentials"]
  ex["examples"] --> src
  py["python"] --> src
  ut["unittest"] --> src
```

## Trying it
```bash
cd doc
make html
```

## Cost and gotchas
Free under GPL-2.0; compilation and package selection are described in the online manual.

## What it is not
Not a machine learning or quantum chemistry tool.
The README does not explain getting started, which is in the manual.

## Alternatives
None named in the README.

## For you
Worth watching only if you produce simulation data for materials models; otherwise out of scope.
