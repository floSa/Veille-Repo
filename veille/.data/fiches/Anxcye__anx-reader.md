---
schema: 1
depot: Anxcye/anx-reader
source_readme_sha: 8c800c30471e14c1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# Anxcye/anx-reader

> **Liseuse multiplateforme avec assistant IA, pour lecteurs qui annotent leurs livres numériques.**

## Le problème
Les liseuses courantes séparent lecture, notes et questions à une IA, et synchronisent mal entre appareils.
On copie des passages à la main.

## Ce que ça fait vraiment
Lit EPUB, MOBI, AZW3, FB2, TXT et PDF, et synchronise livres, notes et progression par WebDAV.
L'assistant IA résume, traduit, produit des cartes mentales ; le code vise OpenAI, Claude, Gemini et DeepSeek.
Notes exportables en TXT, Markdown et CSV ; synthèse vocale et statistiques de lecture.

## Comment c'est branché
```mermaid
flowchart TD
  UI["lib/page et lib/widgets"] --> PRO["lib/providers"]
  PRO --> AI["lib/service/ai"]
  PRO --> BOOK["lib/service/book"]
  PRO --> TRA["lib/service/translate"]
  BOOK --> DAO["lib/dao"]
  BOOK --> DAV["lib/utils/webdav"]
  BOOK --> JS["assets/foliate-js"]
```

## Essayer
```bash
flutter pub get
flutter gen-l10n
dart run build_runner build --delete-conflicting-outputs
flutter run
```

## Coût et pièges
L'IA suppose ta propre clé chez un fournisseur, avec la facture associée ; la synchronisation demande un serveur WebDAV.
La compilation depuis les sources exige Flutter, avec des incompatibilités de version possibles.

## Ce que ce n'est pas
Pas un service en ligne ni une bibliothèque de livres.
Le catalogue OPDS est encore en cours de développement.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu lis beaucoup d'articles et de livres techniques : l'export Markdown des notes s'insère dans une base de connaissances.

