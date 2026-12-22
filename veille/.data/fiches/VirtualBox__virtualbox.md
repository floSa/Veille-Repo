---
schema: 1
depot: VirtualBox/virtualbox
source_readme_sha: f5cb94f35e66b5ef
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# VirtualBox/virtualbox

> **Virtualisation complète d'Oracle**, pour faire tourner plusieurs systèmes sur une même machine.

## Le problème
Tester un logiciel sur un autre système exige sinon une seconde machine.

## Ce que ça fait vraiment
Virtualise du matériel x86_64, et macOS sur Arm depuis la version 7.1, avec interface graphique et réseau configurable. Fonctionne sous Linux, Windows, macOS et Solaris.

## Comment c'est branché
```mermaid
flowchart TD
  CF["configure.py"] --> MK["Makefile.kmk"]
  MK --> V["src/VBox/"]
  L["src/libs/"] --> V
  I["include/iprt/"] --> V
  V --> D["debian/"]
  M["doc/manual/"] --> D
```

## Essayer
Aucune commande documentée : le README renvoie vers la page d'instructions de compilation et le guide utilisateur.

## Coût et pièges
Gratuit sous GPL-3.0 pour ce dépôt. La compilation a de nombreuses dépendances. Le support Oracle est réservé aux clients sous contrat. 521 issues ouvertes.

## Ce que ce n'est pas
Pas un moteur de conteneurs. Le README ne traite pas du passage de GPU ni du calcul accéléré.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile pour isoler un essai ou reproduire un autre système, mais un conteneur suffit à la plupart des travaux MLOps.

