---
schema: 1
depot: RinDig/icm-architect
source_readme_sha: c5dd20a5e01f003e
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# RinDig/icm-architect

> **Skill d'agent qui conçoit ou restructure des dossiers servant d'architecture à un agent.**

## Le problème
Les flux multi-agents deviennent opaques : on ne voit ni l'état ni le contexte chargé à chaque étape.

## Ce que ça fait vraiment
Propose une méthode où dossiers numérotés donnent la séquence, la hiérarchie borne le contexte et le Markdown porte l'état. Deux modes : construire un espace ou restructurer l'existant avec plan de migration soumis à validation. Des scripts Python vérifient liens et citations.

## Comment c'est branché
```mermaid
flowchart TD
  SK["SKILL.md"] --> CORE["references/core.md"]
  SK --> FORMS["references/forms.md"]
  FORMS --> B["bundle-from-sources.md"]
  B --> Q["scripts/quotes.py"]
  CORE --> L["scripts/links.py"]
  SK --> IDX["scripts/index.py"]
```

## Essayer
Aucune commande shell documentée : copier le dossier `icm-architect/` dans `~/.claude/skills/` puis demander « ICM this ».

## Coût et pièges
Gratuit ; la consommation du modèle reste à votre charge. Le nom du dossier doit rester `icm-architect`.

## Ce que ce n'est pas
Pas un orchestrateur exécutable. Aucune mesure comparative face à un cadre multi-agents n'est donnée dans le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Vaut un essai sur un pipeline documentaire : la structure en fichiers est inspectable et sans dépendance, mais non évaluée.

