---
schema: 1
depot: cncf/gitdm
source_readme_sha: e2dfc978f2ee1fe7
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence non déclarée]
verdict: surveiller
---

# cncf/gitdm

> **Affiliations de développeurs** et scripts CNCF pour attribuer les contributions git aux entreprises.

## Le problème
Un journal git donne des adresses e-mail, pas les employeurs des auteurs.

## Ce que ça fait vraiment
Fichiers d'affiliations édités à la main, listes par entreprise dérivées, table d'e-mails.
Le moteur lit un `git log` et produit des statistiques par dépôt et par version.
Alimente DevStats environ toutes les quatre semaines.
Des outils Clearbit, FullContact et GitHub complètent les affiliations inconnues.

## Comment c'est branché
```mermaid
flowchart TD
DEV["developers_affiliations"] --> SRC["src"]
EM["cncf-config email-map"] --> SRC
SH["gitdm / gitdm.ps1"] --> SRC
SRC --> CO["company_developers"]
SRC --> REP["src/report"]
```

## Essayer
```bash
./rerun_data.sh
./import_affs.sh
```

## Coût et pièges
Python 2 ou PyPy et Ruby ; chemins en dur dans `~/dev/`.
Contient des e-mails de personnes (RGPD) ; aucune licence ; l'enrichissement Clearbit est payant.

## Ce que ce n'est pas
Pas un jeu de données à réutiliser librement.
Affiliations parfois incertaines, listées dans `uncertain.csv`.

## Alternatives
Aucune nommée ; c'est un fork de gitdm de Jon Corbet et Greg KH.

## Pour toi
Surveiller pour des analyses d'écosystème open source, en vérifiant d'abord le droit d'usage des données personnelles.

