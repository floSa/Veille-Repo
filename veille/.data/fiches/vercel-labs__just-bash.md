---
schema: 1
depot: vercel-labs/just-bash
source_readme_sha: 9dc4189fe59bc767
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, matière insuffisante]
verdict: surveiller
---

# vercel-labs/just-bash

> **Environnement bash simulé** avec système de fichiers virtuel, destiné aux agents IA.

## Le problème
Donner un vrai shell à un agent expose la machine à des commandes non maîtrisées.

## Ce que ça fait vraiment
Le paquet `just-bash` simule bash sur un système de fichiers virtuel.
Le monorepo pnpm contient aussi des exemples : agent bash, consommateur CJS, site web.
Un exécuteur `just-bash-executor` ajoute l'exécution d'outils d'après l'architecture du code.
Un fichier `THREAT_MODEL.md` encadre la sécurité.

## Comment c'est branché
```mermaid
flowchart TD
  WS["pnpm-workspace.yaml"] --> JB["packages/just-bash"]
  EXE["packages/just-bash-executor"] --> JB
  AGT["examples/bash-agent"] --> JB
  WEB["examples/website"] --> JB
  SC["scripts/ sécurité"] --> JB
  TM["THREAT_MODEL.md"] --> JB
```

## Essayer
Aucune commande documentée dans ce README ; voir celui du paquet `packages/just-bash`.

## Coût et pièges
Aucune licence détectée par GitHub : vérifier avant tout usage.
352 issues ouvertes.

## Ce que ce n'est pas
Pas un vrai bash : c'est une simulation.
Le README racine ne documente ni les commandes prises en charge ni les limites d'isolation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : un shell simulé est une option intéressante pour outiller un agent sans conteneur, à valider après lecture du modèle de menace.

