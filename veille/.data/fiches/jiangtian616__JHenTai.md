---
schema: 1
depot: jiangtian616/JHenTai
source_readme_sha: 3bcc26517f02c6dc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# jiangtian616/JHenTai

> **Lecteur de mangas** Flutter pour le site E-Hentai, sur mobile et bureau.

## Le problème
Les applications existantes pour ce site avaient des bugs, selon l'auteur.

## Ce que ça fait vraiment
Recherche, lecture en ligne, téléchargement avec reprise, lecture locale, favoris et notes.
Trois dispositions d'écran et déverrouillage par empreinte.
Construit avec GetX, Dio et Drift.

## Comment c'est branché
```mermaid
flowchart TD
  P["Pages"] --> S["Services"]
  S --> N["Network"]
  S --> D["Database"]
  D --> DAO["DAO"]
  ST["Settings"] --> L["Local Storage"]
```

## Essayer
```bash
sudo dnf install -y jhentai
```
Après ajout du dépôt RPM indiqué dans le README ; sinon télécharger l'APK, l'IPA ou le zip des releases.

## Coût et pièges
Gratuit, Apache-2.0. Versions macOS et Linux non maintenues ; iOS demande une signature manuelle.

## Ce que ce n'est pas
Pas un lecteur générique : il vise un site à contenu pour adultes.
Projet d'apprentissage Flutter à l'origine, encore en développement.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : application de contenu pour adultes sans rapport avec ton métier.

