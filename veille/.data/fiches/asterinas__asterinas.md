---
schema: 1
depot: asterinas/asterinas
source_readme_sha: b735bf72ee9c20b2
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [Docker]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# asterinas/asterinas

> **Noyau en Rust** compatible avec Linux, conçu pour la sûreté mémoire, en cours de maturation.

## Le problème
Le noyau Linux en C garde des failles mémoire, et l'intégration progressive de Rust reste contrainte.

## Ce que ça fait vraiment
Architecture « framekernel » : le code `unsafe` est confiné dans OSTD, le reste du noyau est en Rust sûr.
Prend en charge plus de 240 appels système Linux et quatre architectures.
L'outil OSDK construit, lance et teste des noyaux.
Une distribution Asterinas NixOS expérimentale est fournie.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["kernel/core"] --> OSTD["ostd/src"]
  COMPS["kernel/comps"] --> OSTD
  OSDK["osdk/src"] --> OSTD
  DIST["distro NixOS"] --> CORE
  TEST["test/initramfs"] --> CORE
  BOOK["book/src"] --> CORE
```

## Essayer
```bash
git clone https://github.com/asterinas/asterinas
docker run -it --privileged --network=host -v /dev:/dev -v $(pwd)/asterinas:/root/asterinas asterinas/dev:0.19.0-20261012
make kernel
make run_kernel
```

## Coût et pièges
Gratuit, sous MPL-2.0. Il faut un Linux x86-64 ou ARM64 et Docker lancé en mode privilégié. La priorité 2026 vise les machines virtuelles x86-64.

## Ce que ce n'est pas
Ce n'est pas un remplaçant de Linux prêt pour la production. Ce n'est pas un projet officiel NixOS.

## Alternatives
Aucune alternative nommée avec son dépôt dans le README, qui compare à Linux et à Rust for Linux.

## Pour toi
À surveiller de loin : les machines confidentielles pourraient un jour concerner l'inférence sensible, mais rien n'est exploitable aujourd'hui.

