# linux-rdma/rdma-core

> Userspace libraries and daemons for the Linux kernel InfiniBand/RDMA subsystem.

## The problem
RDMA cards expose low-level kernel interfaces.
Without these libraries, an application cannot use them.

## What it actually does
Provides libibverbs, librdmacm and libibumad, with the userspace drivers under providers/ (mlx5, efa, bnxt_re, hns, etc.).
Adds daemons: srp_daemon, iwpmd, ibacm.
Also lets you set up software RDMA with rdma_rxe or siw on an Ethernet interface.

## How it is wired
```mermaid
flowchart TD
  KH["kernel-headers/rdma"] --> VB["libibverbs"]
  VB --> MLX["providers/mlx5"]
  VB --> EFA["providers/efa"]
  CM["librdmacm"] --> VB
  ACM["ibacm"] --> CM
  PYV["pyverbs"] --> VB
```

## Trying it
```bash
bash build.sh
modprobe <DRIVER>
rdma link add <NAME> type <TYPE> netdev <DEVICE>
```

## Cost and gotchas
Build dependencies to install (cmake, libnl, libudev, ninja). The quick build runs in place and is not installed.
A reasonably recent iproute2 is needed for `rdma link add`.

## What it is not
Not the kernel drivers: only the userspace part.
Without RDMA hardware, rxe and siw emulate without the hardware gains.

## Alternatives
None named in the README.

## For you
Worth watching: useful if you run a GPU cluster interconnected over RDMA, otherwise your distribution's packages are enough.
