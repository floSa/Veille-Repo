---
schema: 1
depot: 2hacc/TVBox
source_readme_sha: 9ba3556b789d117c
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# 2hacc/TVBox

> **Fichier de configuration** de sources vidéo et chaînes pour lecteurs de type TVBox.

## Le problème
Un lecteur TVBox est vide sans liste de sources.

## Ce que ça fait vraiment
Publie oktv.json, qui référence sources, scripts et chaînes en direct, via plusieurs miroirs.
Le README annonce que l'interface ne prend plus en charge TVBox et renvoie vers OK影视.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> O["oktv.json"]
  O --> H["h/h.json"]
  O --> D["drpy/"]
  O --> L["live/live.txt"]
  O --> J["jar"]
```

## Essayer
Aucune commande : coller l'URL d'un miroir dans le lecteur.

## Coût et pièges
Charge un moteur jar et des scripts tiers via des miroirs non maîtrisés.
La licéité des sources n'est pas documentée.

## Ce que ce n'est pas
Ni une application ni un service de diffusion.
Dernier push en décembre 2024, et l'auteur abandonne TVBox.

## Alternatives
non documenté dans le README en dehors d'OK影视, sans dépôt nommé.

## Pour toi
À ignorer : abandonné, contenu au statut légal inconnu et code tiers exécuté.

