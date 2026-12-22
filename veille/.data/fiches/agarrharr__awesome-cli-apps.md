---
schema: 1
depot: agarrharr/awesome-cli-apps
source_readme_sha: a7154c0f35b9cad9
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, archivé]
verdict: surveiller
---

# agarrharr/awesome-cli-apps

> **Liste classée d'applications en ligne de commande**, pour qui cherche un outil de terminal.

## Le problème
Trouver l'utilitaire de terminal adapté à une tâche demande de fouiller beaucoup de dépôts épars.

## Ce que ça fait vraiment
Range des outils par catégorie dans `readme.md` : développement, devops, bases de données, manipulation de données, fichiers, recherche, réseau, productivité. Un script `check-for-deprecation.sh` repère les entrées obsolètes.

## Comment c'est branché
Schéma simplifié tiré du dépôt de cinq fichiers.
```mermaid
flowchart TD
  CT["contributing.md"] --> RM["readme.md"]
  AG["AGENTS.md"] --> RM
  DEP["check-for-deprecation.sh"] --> RM
  CL["auto-close-prs"] --> CT
```

## Essayer
Aucune commande documentée : la liste se lit directement.

## Coût et pièges
Gratuit à consulter. Aucune licence déclarée et dépôt marqué archivé : plus de nouvelles entrées à attendre. Chaque outil listé a sa propre licence.

## Ce que ce n'est pas
Pas un gestionnaire de paquets ni un comparatif : une ligne par outil, sans évaluation. La présence dans la liste ne dit rien de la maintenance.

## Alternatives
Non documenté.

## Pour toi
À parcourir une fois pour les sections données et recherche (visidata, jq, ripgrep), sans suivi puisque le dépôt est archivé.

