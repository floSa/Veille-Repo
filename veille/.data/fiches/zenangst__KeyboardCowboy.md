---
schema: 1
depot: zenangst/KeyboardCowboy
source_readme_sha: 88e465c03c89d0b3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# zenangst/KeyboardCowboy

> **Automatisation au clavier** pour macOS, destinée aux utilisateurs qui veulent des workflows sans souris.

## Le problème
Les actions répétitives sur Mac obligent à passer par la souris et les menus.

## Ce que ça fait vraiment
Associe raccourcis, séquences leader ou ouverture d'applications à des workflows.
Les commandes lancent applications et scripts, ouvrent des URL, tapent du texte, pilotent menus et fenêtres.
Données stockées localement, sans collecte selon le README.

## Comment c'est branché
```mermaid
flowchart TD
  TUIST["Project.swift et Tuist"] --> APP["App/Sources"]
  APP --> XPC["XPC/Sources"]
  LASSO["LassoService"] --> XPC
  WF["v4/WorkflowEditor"] --> FEAT["v4/Features"]
  FEAT --> SERV["v4/Service"]
  TRIG["v4/Triggers"] --> SERV
```

## Essayer
```bash
brew install tuist
tuist install
tuist generate
```

## Coût et pièges
macOS 13 ou plus. La compilation demande un fichier `.env` avec un identifiant d'équipe Apple. Le prix de l'application n'est pas documenté dans le README.

## Ce que ce n'est pas
Pas multiplateforme.
Inactif dans les champs de mot de passe et en saisie sécurisée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : productivité de poste macOS, sans apport pour un travail data ou MLOps.

