---
schema: 1
depot: Xilinx/Vitis_Accel_Examples
source_readme_sha: b737aae6824a24a8
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Xilinx/Vitis_Accel_Examples

> **Exemples d'accélération** sur cartes Alveo avec les outils Vitis, pour développeurs FPGA.

## Le problème
Écrire le code hôte et les noyaux matériels sans modèle de référence est difficile.

## Ce que ça fait vraiment
Propose de petits exemples fonctionnels : API XRT, performance mémoire et transferts, noyaux RTL et HLS, multi-cartes.
Chaque exemple associe un hôte C++ et un noyau.
Les Makefile sont générés depuis `description.json`.

## Comment c'est branché
```mermaid
flowchart TD
  HX["host_xrt"] --> H["host.cpp"]
  PF["performance"] --> H
  H --> V["vadd.cpp"]
  H --> X["xcl2.cpp"]
  DJ["description.json"] --> MG["makegen.py"]
  MG --> MK["Makefile"]
```

## Essayer
```bash
export VPPDISABLEDRC=--drc.disable=IP-LOCK-01
```
Cette commande ne fait que supprimer un avertissement ; aucune commande de build n'est dans le README.

## Coût et pièges
Demande les outils Vitis et une carte Alveo. Suppose les tutoriels HLS déjà suivis.

## Ce que ce n'est pas
Pas un tutoriel pour débutant ni une bibliothèque d'accélération. Aucun modèle d'IA prêt à l'emploi.

## Alternatives
- Vitis HLS Introductory Examples : à suivre avant.
- Vitis Tutorials : pour les bases des outils.

## Pour toi
Ignorer : sauf si tu dois accélérer de l'inférence sur FPGA Alveo, le GPU reste plus direct.

