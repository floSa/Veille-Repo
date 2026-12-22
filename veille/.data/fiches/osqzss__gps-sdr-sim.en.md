# osqzss/gps-sdr-sim

> Simulated GPS signal generator for testing receivers with a software-defined radio.

## The problem
Testing a GPS receiver on precise routes is impossible without a controlled signal.

## What it actually does
Computes pseudoranges and Doppler from ephemerides and a position or trajectory.
Produces I/Q samples in a file, in 1, 8 or 16 bits.
Players replay the file on bladeRF, HackRF, Pluto, LimeSDR or USRP.

## How it is wired
```mermaid
flowchart TD
  EPH["brdc0010.22n"] --> SIM["gpssim.c"]
  TRAJ["circle.csv"] --> SIM
  SIM --> BL["bladeplayer.c"]
  SIM --> PL["plutoplayer.c"]
  SIM --> UHD["gps-sdr-sim-uhd.py"]
```

## Trying it
```bash
gcc gpssim.c -lm -O3 -o gps-sdr-sim
gps-sdr-sim -e brdc3540.14n -l 30.286502,120.032669,100
```

## Cost and gotchas
Radio hardware to buy, and free registration for the ephemerides.
Connect by cable with an attenuator: transmitting fake GPS over the air is illegal in many countries.

## What it is not
Not a GPS receiver or a positioning tool.
Dynamic mode is limited to 300 seconds by default.

## Alternatives
No alternative named in the README.

## For you
Skip: a specialised radio test bench, archived and to be handled with legal caution.
