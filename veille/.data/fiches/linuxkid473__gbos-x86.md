---
schema: 1
depot: linuxkid473/gbos-x86
source_readme_sha: a9c8239217c47771
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [Docker, version de Python, compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# linuxkid473/gbos-x86

> **Portage de Googlebook OS** sur portables x86 ordinaires, depuis clé USB ou disque interne.

## Le problème
Ce système Android de bureau vise le matériel de Google et exige des instructions absentes des anciens processeurs.

## Ce que ça fait vraiment
Télécharge l'image de récupération officielle et construit une clé amorçable avec un noyau adapté.
Émule les instructions manquantes dans le noyau et remplace les bibliothèques les plus sollicitées.
Contourne les services liés à la puce de sécurité absente et intègre KernelSU.
Sur quarante et une machines essayées, dix-neuf fonctionnent entièrement.

## Comment c'est branché
```mermaid
flowchart TD
  SH["build.sh"] --> TOO["tools"]
  SH --> KER["kernel"]
  ISA["isa-emu"] --> KER
  TOO --> USB["usb"]
  KER --> USB
  GK["gatekeeper/soft_gk.c"] --> USB
  USB --> INS["usb/installer"]
```

## Essayer
```bash
git clone https://github.com/linuxkid473/gbos-x86 && cd gbos-x86
./build.sh
./build.sh --dry-run
```

## Coût et pièges
Docker, Python et environ 35 Go libres ; Secure Boot à désactiver. Certaines instructions restent émulées, donc lent.
Contient des bibliothèques propriétaires de Google modifiées ; SELinux reste permissif, KernelSU donne le root.

## Ce que ce n'est pas
Pas un produit Google ni un système sûr pour des données sensibles.
L'IA embarquée de Google et les mises à jour OTA ne fonctionnent pas.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : bricolage système à risque, sans apport pour un travail data ou IA malgré un travail d'ingénierie documenté.

