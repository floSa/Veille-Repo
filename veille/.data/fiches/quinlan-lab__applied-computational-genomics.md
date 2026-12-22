---
schema: 1
depot: quinlan-lab/applied-computational-genomics
source_readme_sha: 8f3bd49e30466333
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien]
verdict: surveiller
---

# quinlan-lab/applied-computational-genomics

> **Cours de génomique computationnelle** de l'université de l'Utah, pour étudiants et analystes débutants.

## Le problème
Analyser des données de séquençage demande des bases en Unix, formats, statistiques et biologie.
Ces savoirs sont rarement réunis.

## Ce que ça fait vraiment
Le README sert de syllabus avec diapositives, vidéos et devoirs.
Il couvre Unix, FASTQ, alignement, SAM/BAM, variants VCF, bedtools, RNA-seq et statistiques, dont les modèles linéaires généralisés.
Des éditions de 2020 et 2022 restent en référence.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> SL["slides/applied_comp_gen.html"]
  RD --> TD["Todo.md"]
  LIC["LICENSE"] --> RD
  RD --> VID["Vidéos YouTube"]
  RD --> HW["Devoirs"]
```

## Essayer
Aucune commande d'installation : suivre les liens du syllabus. La version HTML des diapositives se télécharge depuis GitHub.

## Coût et pièges
Gratuit, sous CC BY-SA 4.0. Certaines ressources visent les inscrits (serveur, Slack, dépôt des devoirs), et une partie du contenu est signalée obsolète.

## Ce que ce n'est pas
Pas un logiciel ni un cours à jour : dernière édition au printemps 2024.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu touches à la bio-informatique, comme entrée structurée vers les formats et outils de génomique.

