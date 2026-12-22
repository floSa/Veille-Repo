---
schema: 1
depot: freebsd/freebsd-ports
source_readme_sha: ae11a628ebfe4ac1
ecrite_le: 2026-12-22
nature: liste
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# freebsd/freebsd-ports

> **Les recettes de compilation des logiciels tiers pour FreeBSD.**

## Le problème
Compiler et installer à la main des logiciels tiers sur FreeBSD est répétitif et fragile.

## Ce que ça fait vraiment
Classe des milliers de ports par catégorie.
Chaque port fournit sa recette, ses sommes de contrôle et sa description.
`make search` retrouve un port par nom ou mot clé.
Une interface web existe sur ports.FreeBSD.org.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> D["devel"]
  MK --> W["www"]
  MK --> N["net"]
  D --> P["port : Makefile, distinfo, pkg-descr"]
  W --> P
  N --> P
  U["UPDATING et MOVED"] --> P
```

## Essayer
```bash
make search name=""
make search key=""
make search name="gtk*"
```

## Coût et pièges
L'arbre grossit beaucoup à l'usage : penser à `make clean` et purger `distfiles`.

## Ce que ce n'est pas
Ce n'est pas le système FreeBSD lui-même, ni un gestionnaire de paquets binaires.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf serveur FreeBSD, car les piles data et IA tournent surtout sous Linux.

