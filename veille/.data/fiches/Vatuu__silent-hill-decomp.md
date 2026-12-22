---
schema: 1
depot: Vatuu/silent-hill-decomp
source_readme_sha: 185c6737af62dba9
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Vatuu/silent-hill-decomp

> **Décompilation** en cours du code C de Silent Hill sur PlayStation, pour passionnés de rétro-ingénierie.

## Le problème
Le code source du jeu n'est pas disponible, ce qui limite la compréhension et les mods.

## Ce que ça fait vraiment
Reconstruit du C qui recompile à l'identique du binaire d'origine.
Découpe la ROM par version, compile avec les outils d'époque et vérifie avec objdiff.
Le travail est humain ; le nommage et la documentation restent à faire.

## Comment c'est branché
```mermaid
flowchart TD
  ROM["rom/image"] --> CFG["configs"]
  CFG --> NJ["ninja_config.py"]
  NJ --> TOOLS["tools gcc 2.8.1 objdiff"]
  TOOLS --> BODY["src/bodyprog"]
  TOOLS --> MAPS["src/maps"]
```

## Essayer
Aucune commande documentée dans le README fourni.

## Coût et pièges
Il faut une image du jeu obtenue légalement. La licence n'est pas reconnue : à vérifier avant réutilisation.

## Ce que ce n'est pas
Pas un portage PC et il n'en produira pas.
Le code n'est pas prêt à être porté : documentation et structure changent encore.

## Alternatives
Non documenté.

## Pour toi
À ignorer : curiosité de rétro-ingénierie sans lien avec la data ou l'IA.

