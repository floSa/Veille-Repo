---
schema: 1
depot: linux-surface/linux-surface
source_readme_sha: b42ce896da5a9315
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# linux-surface/linux-surface

> **Noyau Linux patché et paquets associés pour faire fonctionner les appareils Microsoft Surface.**

## Le problème
Certains composants des Surface (clavier, tactile, stylet, caméra) ne sont pas pris en charge par le noyau standard.

## Ce que ça fait vraiment
Maintient des correctifs et des configurations par version de noyau.
Fournit des dépôts de paquets pour Arch, Debian et Fedora.
Sert aussi à tester les correctifs avant de les proposer en amont.

## Comment c'est branché
```mermaid
flowchart TD
  U["Upstream Kernel"] --> config["configs"]
  config --> patches["patches"]
  patches --> custom["Custom Kernel Build"]
  custom --> arch["pkg/arch"]
  custom --> debian["pkg/debian"]
  custom --> fedora["pkg/fedora"]
  ghw["GitHub Workflows"] --> config
```

## Essayer
Aucune commande documentée dans le README : l'installation est décrite dans le wiki du projet.

## Coût et pièges
Gratuit ; aucune licence déclarée au catalogue.
Le README conseille d'essayer d'abord le noyau de ta distribution ; les tests portent surtout sur la Surface Book 2.

## Ce que ce n'est pas
Pas une distribution Linux.
La caméra n'est pas prise en charge sur tous les appareils et le disque chiffré demande des précautions.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu travailles sur une Surface : c'est un dépôt matériel, pas un outil de ton métier.

