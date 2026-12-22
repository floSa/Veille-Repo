---
schema: 1
depot: libkrun/libkrun
source_readme_sha: 8c665a986b9cbefc
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# libkrun/libkrun

> **Bibliothèque de micro-VM pour exécuter des processus isolés, intégrable en Rust ou C.**

## Le problème
Un conteneur partage le noyau de l'hôte, ce qui isole peu du code non fiable.
Gérer une machine virtuelle complète est lourd.

## Ce que ça fait vraiment
Elle embarque un moniteur de VM avec un minimum de périphériques virtio, sur KVM ou HVF.
Elle charge un noyau et lance un init invité en PID 1.
Réseau par détournement de sockets (TSI) ou virtio-net ; variantes AMD SEV et Intel TDX.
Utilisée par crun (Podman), krunkit et muvm.

## Comment c'est branché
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

## Essayer
```bash
make -j11 BLK=1 NET=1 VHOST_USER=1
make -j11 BLK=1 NET=1 VHOST_USER=1 PREFIX="$HOME/.local" install
cd examples
make rootfs
LD_LIBRARY_PATH="$HOME/.local/lib64" ./chroot_vm ./rootfs_fedora /bin/sh
```
La compilation de `chroot_vm` avec gcc (voir README) précède la dernière commande.

## Coût et pièges
Il faut la virtualisation matérielle, libkrunfw et Podman pour l'exemple.
La branche main est la 2.0, incompatible avec la 1.x : prendre une branche `stable-*`.

## Ce que ce n'est pas
La VM ne limite pas les ressources exposées par les périphériques ; TSI utilise le réseau du processus hôte.
Windows (WHP) n'est qu'annoncé.

## Alternatives
Le README cite Firecracker et Cloud-Hypervisor comme sources de code, sans les comparer.

## Pour toi
À surveiller pour exécuter du code généré par des agents : essaie-le d'abord via `podman --runtime=krun`, sans écrire de Rust.

