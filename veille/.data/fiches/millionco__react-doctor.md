---
schema: 1
depot: millionco/react-doctor
source_readme_sha: c2d10733dcc19e86
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# millionco/react-doctor

> **Diagnostic de code React** en ligne de commande, fondé sur des règles oxlint.

## Le problème
Du code React, notamment écrit par des agents, accumule des erreurs d'usage non détectées.

## Ce que ça fait vraiment
D'après l'architecture : un CLI s'appuie sur un moteur d'analyse et un plugin oxlint de règles React.
Des paquets d'évaluation et de fuzz mesurent les règles ; un dossier `skills/` expose l'outil aux agents.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["packages/react-doctor"] --> CORE["packages/core"]
  CORE --> OX["oxlint-plugin-react-doctor"]
  EV["packages/evals"] --> CLI
  SK["skills/"] --> CLI
  ACT["action.yml"] --> CLI
```

## Essayer
Aucune commande documentée : le README racine ne contient qu'un renvoi vers `packages/react-doctor/README.md`.

## Coût et pièges
Projet Node. Plus de 500 issues ouvertes. Licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas un analyseur de code généraliste : il vise React.
Le contenu des règles n'est pas documenté ici.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utile seulement sur un front React, et la matière fournie ne permet pas d'en juger.

