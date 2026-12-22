---
schema: 1
depot: adr/madr
source_readme_sha: 075685b90e5367fb
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: adopter
---

# adr/madr

> **Gabarits Markdown** pour consigner les décisions d'architecture d'un projet, avec leur justification.

## Le problème
Les choix techniques se prennent en réunion puis se perdent.
Six mois plus tard, personne ne sait pourquoi une option a été écartée.

## Ce que ça fait vraiment
Quatre gabarits : complet ou minimal, avec ou sans explications.
On en copie un dans `docs/decisions`, un fichier `nnnn-titre.md` par décision.
Le dépôt fournit des exemples et un guide, publiés avec Jekyll, sans logiciel à exécuter.

## Comment c'est branché
```mermaid
flowchart TD
  U(("Auteur")) --> F["adr-template.md"]
  U --> N["adr-template-minimal.md"]
  F --> D["docs/decisions"]
  N --> D
  J["Jekyll"] --> D
  J --> E["examples.md"]
```

## Essayer
Copier `adr-template.md` dans `docs/decisions` ; aucune commande n'est nécessaire.
Pour prévisualiser la documentation du dépôt :
```bash
bundle install
jekyll serve --livereload
```

## Coût et pièges
Gratuit ; la discipline d'écriture est le seul coût réel.
La licence n'est pas identifiée par GitHub.

## Ce que ce n'est pas
Ce n'est pas un outil de gestion : ni index automatique, ni contrôle imposé.
La valeur dépend de la régularité avec laquelle l'équipe les remplit.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter : tracer pourquoi tel modèle, telle métrique ou tel stockage a été retenu aide toute reprise de projet IA.

