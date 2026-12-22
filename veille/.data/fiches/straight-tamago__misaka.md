---
schema: 1
depot: straight-tamago/misaka
source_readme_sha: 137fd86847d3e426
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# straight-tamago/misaka

> **Application iOS** de personnalisation sans jailbreak, distribuée en IPA aux possesseurs d'iPhone.

## Le problème
iOS limite fortement la personnalisation de l'interface sans jailbreak.

## Ce que ça fait vraiment
Propose plus de 24 dépôts de tweaks par défaut et plus de 400 modifications, selon le README.
S'installe via AltStore, Sideloadly ou TrollStore.
D'après le code, ce dépôt ne contient que le site vitrine, pas le code de l'application.

## Comment c'est branché
Le schéma ne couvre que le site web.
```mermaid
flowchart TD
  R1["index.html"] --> S1["Misaka/index.html"]
  S1 --> S2["Misaka/js/main.js"]
  S1 --> S3["Misaka/js/smooth-scroll.js"]
  S1 --> C1["Misaka/css/style.css"]
  C1 --> C2["Misaka/css/bootstrap.min.css"]
```

## Essayer
Aucune commande documentée. Télécharger l'IPA depuis le lien du README.

## Coût et pièges
Gratuit, mais nécessite un outil d'installation hors App Store.
Le binaire n'est pas auditable depuis ce dépôt, et les tweaks viennent de tiers.

## Ce que ce n'est pas
Ce n'est pas un code source ouvert de l'application, malgré la licence MIT du dépôt.
Le dernier push date de septembre 2024.

## Alternatives
Aucune nommée dans le README comme remplacement.

## Pour toi
À ignorer, car le binaire est opaque et le sujet n'a aucun lien avec la data ou l'IA.

