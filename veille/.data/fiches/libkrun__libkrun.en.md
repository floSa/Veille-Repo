# libkrun/libkrun

> **Micro-VM library for running isolated processes, embeddable in Rust or C.**

## The problem
A container shares the host kernel, which isolates untrusted code poorly.
Managing a full virtual machine is heavy.

## What it actually does
It embeds a VM monitor with a minimum of virtio devices, on KVM or HVF.
It loads a kernel and launches a guest init as PID 1.
Networking by socket hijacking (TSI) or virtio-net; AMD SEV and Intel TDX variants.
Used by crun (Podman), krunkit and muvm.

## How it is wired
```mermaid
flowchart TD
  hdr["include/libkrun.h"] --> lk["libkrun/src/lib.rs"]
  lk --> vb["vmm/builder.rs"]
  vb --> kvm["linux/vstate.rs : KVM"]
  vb --> hvf["macos/vstate.rs : HVF"]
  vb --> vsk["virtio/vsock : TSI"]
  vb --> vfs["virtio/fs"]
  vb --> ini["init-binary : PID 1"]
```

## Trying it
```bash
make -j11 BLK=1 NET=1 VHOST_USER=1
make -j11 BLK=1 NET=1 VHOST_USER=1 PREFIX="$HOME/.local" install
cd examples
make rootfs
LD_LIBRARY_PATH="$HOME/.local/lib64" ./chroot_vm ./rootfs_fedora /bin/sh
```
Compiling `chroot_vm` with gcc (see README) comes before the last command.

## Cost and gotchas
You need hardware virtualization, libkrunfw and Podman for the example.
The main branch is 2.0, incompatible with 1.x: take a `stable-*` branch.

## What it is not
The VM does not limit the resources exposed by the devices; TSI uses the host process's network.
Windows (WHP) is only announced.

## Alternatives
The README cites Firecracker and Cloud-Hypervisor as sources of code, without comparing them.

## For you
Worth watching for running agent-generated code: try it first through `podman --runtime=krun`, without writing any Rust.
