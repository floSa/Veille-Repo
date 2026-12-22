---
schema: 1
depot: Gnucash/gnucash
source_readme_sha: 1de7416b94187615
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Gnucash/gnucash

> **Comptabilité en partie double** pour particuliers et petites entreprises, application de bureau multiplateforme.

## Le problème
Tenir des comptes fiables avec un tableur ne garantit pas l'équilibre des écritures.

## Ce que ça fait vraiment
Gère comptes et transactions avec un moteur en `libgnucash/engine`.
Propose une interface GTK, des rapports Scheme et l'import de fichiers QIF.
Récupère en option les cours d'actions et de devises via Perl.
Des liaisons Python et Guile existent.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["gnucash-cli.cpp"] --> ENG["libgnucash/engine"]
  RPT["gnucash/report"] --> ENG
  IMP["gnucash/import-export"] --> ENG
  BND["bindings python et guile"] --> ENG
  ENG --> BKE["libgnucash/backend"]
```

## Essayer
```bash
gnucash --help
gnc-fq-update
make DESTDIR=/tmp/staging install
```

## Coût et pièges
Binaires disponibles (dont Flatpak) ; la compilation demande CMake, les bibliothèques GNOME, libxml2 et SWIG.
Licence à vérifier.

## Ce que ce n'est pas
Pas un service en ligne ni un logiciel de paie.
Les cours en ligne demandent des modules Perl supplémentaires.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil de gestion financière ; les liaisons Python n'intéressent que l'analyse de tes propres comptes.

