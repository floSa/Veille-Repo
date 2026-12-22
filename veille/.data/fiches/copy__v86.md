---
schema: 1
depot: copy/v86
source_readme_sha: 3b580d883b88ad6c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# copy/v86

> **Émulateur x86 dans le navigateur**, traduisant le code machine en WebAssembly, pour démos et bacs à sable.

## Le problème
Exécuter un vieux système ou un Linux dans une page web demande un émulateur complet côté client.

## Ce que ça fait vraiment
Il émule un processeur de niveau Pentium 4 et ses périphériques : disques, VGA, réseau, son, virtio.
Il fait tourner Linux, FreeDOS, Windows anciens, ReactOS, BSD.
Une API JavaScript (`V86`) configure BIOS, images et écran, avec sauvegarde d'état.

## Comment c'est branché
```mermaid
flowchart TD
  H["index.html"] --> S["browser/starter.js"]
  S --> C["cpu.js"]
  C --> R["Rust paging.rs et regs.rs"]
  C --> B["bus.js"]
  B --> V["vga.js"]
  B --> N["browser/network.js"]
  S --> I["ide.js"]
```

## Essayer
```bash
npm install v86
docker build -f tools/docker/exec/Dockerfile -t v86:alpine-3.19 .
docker run -it -p 8000:8000 v86:alpine-3.19
```

## Coût et pièges
Pas de noyaux 64 bits ni de multicœur. Compiler soi-même demande make, Rust wasm32, clang, Java et Node.
Images disque à fournir ; les PR écrites avec une IA générative sont refusées.

## Ce que ce n'est pas
Pas une virtualisation native ni un environnement pour charges lourdes.
Plan 9 et OS/2 ne fonctionnent pas.

## Alternatives
- humphd/browser-vm : scripts pour construire une image Buildroot.

## Pour toi
À surveiller : pratique pour un bac à sable Linux 32 bits dans une démo web, pas pour du calcul.

