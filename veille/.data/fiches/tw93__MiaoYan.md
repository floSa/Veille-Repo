---
schema: 1
depot: tw93/MiaoYan
source_readme_sha: ec1b9b0692141c7e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# tw93/MiaoYan

> **Éditeur de notes Markdown natif pour macOS, local, avec aperçu et ligne de commande.**

## Le problème
Les applications de notes à base web sont lourdes et enferment les données dans un compte.
Un agent ou un script y accède mal.

## Ce que ça fait vraiment
Édite un dossier de fichiers Markdown avec aperçu côte à côte, liens wiki, LaTeX, Mermaid et mode présentation.
Historique des versions.
La commande `miao` cherche, crée et affiche des notes ; une compétence pour agents est fournie.

## Comment c'est branché
```mermaid
flowchart TD
  VC["ViewController.swift"] --> ED["EditTextView.swift"]
  ED --> NOTE["Note.swift"]
  NOTE --> STO["Storage.swift"]
  VC --> PRV["MPreviewView.swift"]
  PRV --> WEB["DownView.bundle"]
  NOTE --> CORE["MiaoYanCore"]
```

## Essayer
```bash
brew install --cask miaoyan
miao search <query>
npx skills add tw93/MiaoYan/skills/miaoyan -g
```

## Coût et pièges
Payant sur le Mac App Store, gratuit par Homebrew ou DMG ; macOS 12 minimum.
La synchronisation dépend de ton propre client cloud.

## Ce que ce n'est pas
Pas d'édition WYSIWYG.
Pas disponible sur Linux ou Windows.

## Alternatives
Aucune citée comme choix concurrent ; fsnotes a servi de référence de structure.

## Pour toi
À surveiller si tu travailles sur Mac : des notes en fichiers lisibles par un agent valent mieux qu'une base fermée.

