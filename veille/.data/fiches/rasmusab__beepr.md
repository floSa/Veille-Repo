---
schema: 1
depot: rasmusab/beepr
source_readme_sha: 716e28f0d125239c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# rasmusab/beepr

> **Paquet R** qui joue un son de notification, pour qui lance de longs calculs.

## Le problème
On ne sait pas quand une analyse longue se termine sans regarder l'écran.

## Ce que ça fait vraiment
`beep()` joue un des sons intégrés ou un fichier wav.
`beep_on_error()` ne sonne qu'en cas d'erreur.
`BEEPR_ENABLED=false` coupe le son.

## Comment c'est branché
```mermaid
flowchart TD
  A["DESCRIPTION"] --> B["NAMESPACE"]
  B --> C["R/beepr.R"]
  C --> D["inst/sounds"]
  E["test-beepr.R"] --> C
  F["man/beep.Rd"] --> C
```

## Essayer
```bash
# dans R, pas dans un shell
install.packages("beepr")
beep("fanfare")
```

## Coût et pièges
Gratuit. Sous Linux, il faut `paplay`, `aplay` ou VLC ; lecture limitée à 15 secondes. Licence non déclarée au catalogue.

## Ce que ce n'est pas
Ce n'est pas une notification à distance : aucun son sur un serveur sans carte audio.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu travailles en R en local, car il évite de surveiller les calculs longs, mais il n'aide pas sur serveur.

