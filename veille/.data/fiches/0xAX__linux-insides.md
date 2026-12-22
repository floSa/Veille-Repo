---
schema: 1
depot: 0xAX/linux-insides
source_readme_sha: a6b91f0dd907877c
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# 0xAX/linux-insides

> **Livre** en cours sur le fonctionnement interne du noyau Linux, pour lecteurs connaissant C et assembleur.

## Le problème
Le noyau se comprend mal à partir du code seul.
Un fil de lecture du démarrage aux mécanismes internes manque souvent.

## Ce que ça fait vraiment
Des chapitres Markdown : démarrage, initialisation, interruptions, appels système, minuteries, synchronisation, mémoire, cgroups.
`SUMMARY.md` ordonne la lecture et des scripts vérifient les extraits de code.
Des traductions existent, qui peuvent diverger de l'original.
La mise à jour vers les noyaux récents est en cours : seul le démarrage est à jour (v7.2.0).

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> S["SUMMARY.md"]
  S --> B["Booting"]
  B --> I["Initialization"]
  I --> IT["Interrupts"]
  I --> MM["MM"]
  C["check_code_snippets.py"] --> S
```

## Essayer
Aucune commande documentée : on lit les chapitres depuis la table des matières.

## Coût et pièges
Gratuit. Connaissance de l'assembleur et du C nécessaire.
Licence non reconnue par GitHub : à vérifier avant de republier des extraits.

## Ce que ce n'est pas
Pas une référence à jour : la plupart des chapitres attendent une relecture, la série ayant démarré au noyau 3.18.
Pas un cours d'administration Linux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À consulter pour comprendre cgroups ou la mémoire quand un conteneur d'entraînement se comporte mal, en gardant en tête la date des chapitres.

