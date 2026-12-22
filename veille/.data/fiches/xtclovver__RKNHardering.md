---
schema: 1
depot: xtclovver/RKNHardering
source_readme_sha: bcbc50ea81742597
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# xtclovver/RKNHardering

> **Application Android d'autodiagnostic** : votre VPN ou proxy est-il détectable par la censure russe ?

## Le problème
Un utilisateur de VPN ignore quels signaux de son téléphone le trahissent, dans un pays qui filtre ces outils.

## Ce que ça fait vraiment
Lance des contrôles en parallèle : GeoIP, comparaison d'IP, capacités réseau, interfaces, routes, DNS, proxies et API locales ouverts, signaux natifs et de localisation. `VerdictEngine` en tire un verdict. Implémente la méthodologie attribuée au régulateur russe.

## Comment c'est branché
```mermaid
flowchart TD
  R["VpnCheckRunner"] --> G["GeoIpChecker"]
  R --> D["DirectSignsChecker"]
  R --> B["BypassChecker"]
  R --> N["NativeSignsChecker"]
  G --> V["VerdictEngine"]
  D --> V
  B --> V
  N --> V
```

## Essayer
Aucune commande documentée : téléchargement depuis GitHub ou F-Droid.

## Coût et pièges
Android 8.0 minimum. Des services tiers reçoivent votre adresse IP. Certaines options demandent la localisation précise. Une option teste des identifiants faibles sur les proxies locaux. Documentation en russe.

## Ce que ce n'est pas
Pas un VPN ni un outil de contournement. Un verdict négatif ne garantit pas l'invisibilité, et plusieurs contrôles sont en bêta ou limités sans root.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : sujet de vie privée mobile, sans apport pour un travail data ou MLOps.

