---
schema: 1
depot: mrmlnc/fast-glob
source_readme_sha: bd3f2511f6157d80
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# mrmlnc/fast-glob

> **Recherche de fichiers par motifs glob pour développeurs Node.js.**

## Le problème
Parcourir une arborescence et filtrer par motifs à la main est lent et source d'erreurs.
Les différences entre Windows et Posix compliquent les chemins.

## Ce que ça fait vraiment
API promesse, synchrone et flux, avec motifs multiples et négatifs.
Correspondance via micromatch, ordre des résultats arbitraire.
Options de profondeur, liens symboliques, annulation et mode objet.

## Comment c'est branché
```mermaid
flowchart TD
  idx["src/index.ts"] --> set["src/settings.ts"]
  idx --> prov["src/providers"]
  prov --> read["src/readers"]
  prov --> util["src/utils"]
  tests["src/tests"] --> idx
```

## Essayer
```bash
npm install fast-glob
```

## Coût et pièges
Gratuit ; toujours utiliser des barres obliques dans les motifs, même sous Windows.
L'ordre des motifs n'est pas respecté.

## Ce que ce n'est pas
Ce n'est pas un remplacement exact de node-glob : `root`, `nosort` et `realpath` manquent.
Ce n'est pas un outil en ligne de commande.

## Alternatives
- node-glob : comparé dans le README, avec ses options propres.

## Pour toi
À ignorer comme sujet de veille : dépendance utilitaire Node, que tu prendras le moment venu dans un script JavaScript.

