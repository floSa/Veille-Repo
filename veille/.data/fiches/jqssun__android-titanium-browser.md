---
schema: 1
depot: jqssun/android-titanium-browser
source_readme_sha: ca32a30bdc783923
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

# jqssun/android-titanium-browser

> **Navigateur Android basé sur Chromium et Vanadium, avec prise en charge des extensions.**

## Le problème
Chrome sur Android ne permet pas d'installer des extensions.

## Ce que ça fait vraiment
Il applique les patchs Vanadium et des patchs supplémentaires à Chromium.
Il installe des extensions du Chrome Web Store, d'Opera, d'Edge ou en CRX local.
Il permet de régler la politique WebRTC.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur Android"] --> UI["Interface"]
  UI --> ENG["Moteur Chromium"]
  UI --> MAN["Gestion des extensions"]
  MAN --> SAF["Sélecteur SAF"]
  MAN --> RUN["Exécution des extensions"]
  RUN --> ENG
```

## Essayer
```bash
gh attestation verify *.apk -R jqssun/android-titanium-browser
```

## Coût et pièges
Gratuit ; compiler exige des secrets de signature et une machine Ubuntu ou un runner.
Les extensions ajoutent leur propre risque.

## Ce que ce n'est pas
Pas aussi durci que GrapheneOS avec Vanadium, le README le dit. Non affilié au projet Helium de bureau.

## Alternatives
- Vanadium avec GrapheneOS : protection plus forte au niveau du système.

## Pour toi
À ignorer côté travail, c'est un choix personnel de navigateur mobile.

