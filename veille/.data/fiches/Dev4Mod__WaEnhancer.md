---
schema: 1
depot: Dev4Mod/WaEnhancer
source_readme_sha: bedb382888d5f308
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Dev4Mod/WaEnhancer

> **Module Xposed** qui ajoute des options à WhatsApp sur Android rooté.

## Le problème
WhatsApp offre peu de réglages de confidentialité, d'apparence et de médias.

## Ce que ça fait vraiment
Modifie l'application en mémoire sans toucher à son paquet : masquer accusés de lecture et saisie, conserver les messages supprimés, télécharger les statuts, personnaliser couleurs et thèmes, transcrire l'audio.

## Comment c'est branché
```mermaid
flowchart TD
  A["libs.versions.toml"] --> B["app/build.gradle.kts"]
  C["build.gradle.kts"] --> B
  B --> D["app/src hooks"]
  B --> E["proguard-rules.pro"]
  F["crowdin.yml"] --> D
```

## Essayer
Aucune commande documentée : APK pris dans les Actions, puis activation dans Vector ou LSPosed.

## Coût et pièges
Root et cadre Xposed obligatoires. Risque de bannissement du compte et violation des conditions de WhatsApp. Certaines options conservent des messages que l'expéditeur voulait effacer.

## Ce que ce n'est pas
Pas un client WhatsApp ni un produit officiel ; le projet se dit éducatif et ne distribue pas d'APK modifié.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : root, risque de compte et questions de vie privée, pour aucun gain professionnel.

