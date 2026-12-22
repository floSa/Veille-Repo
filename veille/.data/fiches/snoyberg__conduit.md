---
schema: 1
depot: snoyberg/conduit
source_readme_sha: d76b7f0ce1dae13e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# snoyberg/conduit

> **Bibliothèque Haskell** de traitement en flux, à mémoire constante, pour fichiers et réseau.

## Le problème
Les listes paresseuses gèrent mal les effets et la libération des ressources sur de gros volumes.

## Ce que ça fait vraiment
On compose des sources, transformations et puits avec l'opérateur `.|`. Les éléments traversent la chaîne un à un, à la demande du consommateur. Des paquets annexes ajoutent fichiers, compression, réseau et processus. Le README sert de tutoriel.

## Comment c'est branché
```mermaid
flowchart TD
  PI["Internal/Pipe.hs"] --> IC["Internal/Conduit.hs"]
  IC --> FU["Fusion.hs"]
  FU --> CB["Combinators.hs"]
  CB --> CD["Conduit.hs"]
  CD --> EX["conduit-extra"]
  CD --> RT["resourcet"]
```

## Essayer
```bash
#!/usr/bin/env stack
-- stack script --resolver lts-12.21
```

## Coût et pièges
Demande Haskell et Stack. Les exemples ciblent la version 1.3 et LTS 12, anciens. Aucune licence détectée, à vérifier avant usage.

## Ce que ce n'est pas
Pas un moteur de flux distribué : tout tourne dans un seul programme.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf en projet Haskell ; l'idée de flux piloté par le consommateur reste une bonne lecture.

