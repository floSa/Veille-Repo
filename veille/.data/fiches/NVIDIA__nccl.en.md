# NVIDIA/nccl

> **Collective communications between GPUs** for distributed training and computing.

## The problem
Synchronizing gradients across several GPUs and machines quickly becomes the bottleneck.

## What it actually does
all-reduce, all-gather, reduce, broadcast, reduce-scatter and point-to-point sends.
Optimized over PCIe, NVLink, NVSwitch, InfiniBand and TCP/IP.
Works on one node or several, in one or several processes.

## How it is wired
```mermaid
flowchart TD
  api["core.h"] --> enq["enqueue.cc"]
  enq --> topo["graph/search.cc"]
  enq --> sched["task_sched.cc"]
  sched --> coll["collectives.cc"]
  coll --> kern["prims_simple.h"]
  enq --> trans["transport.cc"]
  trans --> net["transport/net.cc"]
```

## Trying it
```bash
make -j src.build
git clone https://github.com/NVIDIA/nccl-tests.git
./build/all_reduce_perf -b 8 -e 256M -f 2 -g <ngpus>
```

## Cost and gotchas
NVIDIA GPU and CUDA mandatory. Official builds avoid compiling; license to be read.

## What it is not
It is not a distributed training framework.
The performance tests live in a separate repository.

## Alternatives
None named in the README.

## For you
Adopt it as soon as you train on several NVIDIA GPUs: knowing how to measure it with nccl-tests helps diagnose a slow cluster.
