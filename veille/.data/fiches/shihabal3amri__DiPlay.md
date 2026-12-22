---
schema: 1
depot: shihabal3amri/DiPlay
source_readme_sha: 5a9e76fc0bee0250
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# shihabal3amri/DiPlay

> **Application CarPlay** non certifiée pour autoradios Android de voitures BYD.

## Le problème
Certains autoradios BYD sous Android ne proposent pas CarPlay.

## Ce que ça fait vraiment
CarPlay filaire ou sans fil, installé sur la voiture, avec navigation sur l'affichage tête haute pour certains firmwares.
Réglages d'affichage et export local de diagnostics.
L'APK embarque une identité d'accessoire expérimentale récupérée dans un firmware public.

## Comment c'est branché
```mermaid
flowchart TD
  MOB["mobile/"] --> COM["common/src"]
  AUTO["automotive/"] --> COM
  COM --> SHA["shared/src"]
  SAMP["samples/maphost"] --> SHA
  SCR["scripts/"] --> SITE["site/"]
  DOC["docs/"] --> SITE
```

## Essayer
Aucune commande documentée : installer l'APK sur la voiture.

## Coût et pièges
Android 7.0 ou plus. Identité MFi non officielle et clé privée extractible : acceptation future par iOS non garantie, question juridique ouverte.

## Ce que ce n'est pas
Pas un produit certifié par Apple ni affilié à BYD.
Les autres marques ne sont pas prises en charge ; il s'agit d'une préversion publique.

## Alternatives
Aucune nommée comme alternative dans le README.

## Pour toi
À ignorer : niche automobile, avec un contournement d'authentification Apple qui interdit tout usage professionnel.

