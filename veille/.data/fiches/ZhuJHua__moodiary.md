---
schema: 1
depot: ZhuJHua/moodiary
source_readme_sha: 1a3db39da4731c28
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# ZhuJHua/moodiary

> **Journal** intime en Flutter, utilisable hors ligne, avec synchronisation chiffrée et assistant optionnel.

## Le problème
Les journaux en ligne confient des écrits très personnels à un tiers.

## Ce que ça fait vraiment
Texte riche avec images, audio et vidéo, recherche plein texte, catégories et verrouillage biométrique.
Exporte en Markdown, Word ou PDF ; synchronise par WebDAV ou S3, avec chiffrement de bout en bout optionnel.
Un assistant se branche sur un fournisseur compatible OpenAI ou Anthropic.

## Comment c'est branché
```mermaid
flowchart TD
  ML["mobile/lib/main.dart"] --> PF["packages/feature"]
  PF --> PB["packages/feature_base"]
  PB --> PC["packages/core"]
  PC --> PN["packages/foundation"]
  PN --> SQ["third_party/sqlite3"]
  TC["tool/check_layers.dart"] --> PF
```

## Essayer
Aucune commande documentée. Télécharger un installateur dans les Releases.

## Coût et pièges
Gratuit. L'assistant utilise ta clé d'API et envoie alors le contenu du journal au fournisseur choisi.

## Ce que ce n'est pas
Pas un service hébergé : la sauvegarde et la synchronisation sont à configurer soi-même.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer côté travail : application personnelle ; son découpage en couches vérifié par script reste une idée à noter.

