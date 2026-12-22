---
schema: 1
depot: GuoXiCheng/SKIP
source_readme_sha: 9a72d896941cb6fd
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, matière insuffisante]
verdict: ignorer
---

# GuoXiCheng/SKIP

> **Application Android qui touche automatiquement « passer »** sur les publicités d'ouverture d'applications.

## Le problème
Les publicités de démarrage obligent à viser un petit bouton à chaque lancement.

## Ce que ça fait vraiment
Utilise le service d'accessibilité Android et des règles YAML, avec abonnement à des sources de règles.
Le site de documentation fournit des outils d'inspection d'écran pour écrire de nouvelles règles.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/"] --> APK["apk/"]
  YML["scripts/yaml-check.ts"] --> APP
  REL["scripts/release-file.ts"] --> APK
  IDX["scripts/index.ts"] --> YML
  INSP["docs/inspect"] --> VP["docs/.vitepress"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Le service d'accessibilité voit tout l'écran : à n'accorder qu'en confiance. Certaines coordonnées ne valent que pour la résolution capturée.

## Ce que ce n'est pas
Pas un bloqueur de publicités : la publicité se charge, l'application clique seulement. Documentation en chinois.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utilitaire de téléphone centré sur des applications chinoises, sans apport pour ton métier.

