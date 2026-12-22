---
schema: 1
depot: Dar9586/NClientV2
source_readme_sha: 2e398e7145953f72
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# Dar9586/NClientV2

> **Client** Android non officiel pour le site pour adultes NHentai.

## Le problème
La navigation sur le site depuis un mobile est peu pratique : ni favoris locaux ni verrouillage.

## Ce que ça fait vraiment
Parcourt et recherche des galeries par tags, avec inclusion ou exclusion.
Télécharge, gère favoris et signets, masque les tags exclus et protège l'accès par code PIN.
Fonctionne à partir d'Android 4.0.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle"] --> BG["build.gradle"]
  BG --> AB["app/build.gradle"]
  AB --> SRC["app/src"]
  TAGS["data/tags.json"] --> SRC
  FL["fastlane/metadata"] --> SRC
```

## Essayer
Aucune commande documentée. Installer l'APK depuis les versions publiées.

## Coût et pièges
Gratuit. Dépend entièrement d'un site tiers, qui peut changer et casser l'application.
Sans push depuis juillet 2024.

## Ce que ce n'est pas
Pas une application officielle.
Contenu réservé aux adultes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : application de contenu pour adultes, non maintenue et sans rapport avec ton métier.

