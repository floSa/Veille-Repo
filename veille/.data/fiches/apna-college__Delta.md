---
schema: 1
depot: apna-college/Delta
source_readme_sha: 71fd429c036c5792
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# apna-college/Delta

> **Codes de départ** d'un cours de développement web, pour les élèves de la formation Delta.

## Le problème
Les élèves ont besoin des fichiers initiaux de chaque séance.

## Ce que ça fait vraiment
D'après le code, les dossiers sont rangés par thème : chapitres CSS, JavaScript avec un Simon Says, puis Node avec SQL et EJS.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> CSS["CSS/Chapter2"]
  CSS --> BOX["CSS/Chapter3"]
  BOX --> SIM["JS/Simon Says"]
  SIM --> SQL["SQL/NodeSQL index.js"]
  SQL --> SCH["schema.sql"]
  SQL --> EJS["EJS/data.json"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, sans licence déclarée : la réutilisation n'est pas autorisée explicitement.

## Ce que ce n'est pas
Pas un cours autonome : il n'y a ni explications ni corrigés décrits.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car ce sont des fichiers d'exercices web pour débutants, sans data ni IA.

