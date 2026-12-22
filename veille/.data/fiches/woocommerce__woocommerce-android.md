---
schema: 1
depot: woocommerce/woocommerce-android
source_readme_sha: 00efdf3f56328817
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# woocommerce/woocommerce-android

> **Application Android de gestion d'une boutique WooCommerce, pour marchands et contributeurs.**

## Le problème
Un marchand doit suivre et gérer sa boutique depuis son téléphone, sans passer par l'administration web.

## Ce que ça fait vraiment
Code de l'application mobile et d'une version montre. L'accès à l'API passe par la bibliothèque interne FluxC ; un design system et un module d'assistant IA complètent `libs/`. Build, tests d'interface et publication sont outillés avec Buildkite, Maestro et fastlane.

## Comment c'est branché
```mermaid
flowchart TD
  WOO["WooCommerce/src"] --> FLX["libs/fluxc"]
  WOO --> DS["libs/store-design-system"]
  WOO --> AI["libs/ai-assistant"]
  WEAR["WooCommerce-Wear/src"] --> FLX
  BK[".buildkite"] --> WOO
  FL["fastlane"] --> WOO
```

## Essayer
```bash
git clone https://github.com/woocommerce/woocommerce-android.git
cd woocommerce-android
./gradlew assembleVanillaDebug
./gradlew :WooCommerce:testVanillaDebugUnitTest
```

## Coût et pièges
Android Studio, un fichier de secrets à remplir et des jetons OAuth2 de développeur. Des bibliothèques propriétaires comme ML Kit sont utilisées.

## Ce que ce n'est pas
Ce n'est pas WooCommerce lui-même ni un gabarit d'application marchande pour les acheteurs.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est un client mobile métier sous GPL, sans composant data ou IA réutilisable hors de son contexte.

