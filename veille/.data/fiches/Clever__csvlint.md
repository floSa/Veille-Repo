---
schema: 1
depot: Clever/csvlint
source_readme_sha: 908575340b9f84da
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: surveiller
---

# Clever/csvlint

> **Vérificateur en ligne de commande de la conformité d'un CSV à la RFC 4180.**

## Le problème
Un CSV mal formé casse un pipeline loin de sa source.
L'erreur est difficile à localiser.

## Ce que ça fait vraiment
Signale les erreurs par numéro d'enregistrement : guillemets, nombre de champs.
Délimiteur configurable et option `lazyquotes`.
Codes de sortie distincts pour valide, illisible ou non conforme. Utilisable aussi comme bibliothèque Go.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["cmd/csvlint/main.go"] --> LINT["linter.go"]
  TEST["linter_test.go"] --> LINT
  DATA["test_data"] --> TEST
  CI[".circleci/config.yml"] --> MK["Makefile"]
  MK --> MAIN
```

## Essayer
```bash
go get github.com/Clever/csvlint/cmd/csvlint
csvlint --lazyquotes bad_quote.csv
csvlint --delimiter='\t' mult_long_columns_tabs.csv
```

## Coût et pièges
Gratuit, binaires disponibles en releases. Le fichier doit avoir un en-tête ; `lazyquotes` peut valider un fichier qui sera mal lu.

## Ce que ce n'est pas
Ce n'est pas une validation de schéma ni de types.
Changer les réglages ne garantit plus la conformité RFC.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller comme contrôle simple en entrée de pipeline ou en CI ; il ne remplace pas une validation de contenu.

