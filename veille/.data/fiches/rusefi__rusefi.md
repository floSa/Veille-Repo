---
schema: 1
depot: rusefi/rusefi
source_readme_sha: 08cb7586c4fcb94f
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# rusefi/rusefi

> **Calculateur moteur** open source sur STM32, pour préparateurs et passionnés d'électronique automobile.

## Le problème
Les calculateurs d'origine sont fermés et ne permettent pas d'adapter librement la gestion d'un moteur.
Développer un tel système exige matériel, firmware et logiciel de réglage.

## Ce que ça fait vraiment
Le dépôt réunit le firmware pour puces STM32, les fichiers KiCad d'anciennes cartes et un logiciel de réglage en Java.
Un simulateur Windows ou POSIX permet d'explorer sans matériel.
La configuration est générée par des outils Java, et des tests unitaires couvrent le firmware.

## Comment c'est branché
```mermaid
flowchart TD
  CD["java_tools/configuration_definition"] --> CONF["firmware/config"]
  CONF --> CTRL["firmware/controllers"]
  CTRL --> HW["firmware/hw_layer"]
  CTRL --> CON["firmware/console"]
  CON --> JC["java_console"]
  SIM["simulator"] --> CTRL
  UT["unit_tests"] --> CTRL
```

## Essayer
```bash
git clone https://github.com/rusefi/rusefi.git
git submodule update --init
```

## Coût et pièges
Les sources sont gratuites, les cartes s'achètent ou se fabriquent. Il faut une chaîne GCC à la version recommandée et les sous-modules git.

## Ce que ce n'est pas
Pas un produit prêt à brancher sur n'importe quelle voiture. Un réglage moteur erroné peut causer des dégâts.
La licence exacte est à lire, GitHub ne l'identifie pas.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour un profil data ou IA : c'est de l'embarqué automobile, utile seulement si tu t'intéresses au contrôle moteur.

