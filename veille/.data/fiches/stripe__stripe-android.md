---
schema: 1
depot: stripe/stripe-android
source_readme_sha: f585a3d5c7ce1989
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, clé d'API]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# stripe/stripe-android

> **SDK officiel de Stripe** pour encaisser des paiements dans une application Android.

## Le problème
Collecter une carte bancaire soi-même expose à la conformité PCI et à l'authentification 3D Secure. Tout recoder est long et risqué.

## Ce que ça fait vraiment
Fournit une feuille de paiement prête à l'emploi (PaymentSheet) et les API bas niveau pour une interface sur mesure. Les données de carte partent directement chez Stripe. Le 3D Secure natif est géré. Des modules séparés couvrent l'identité, les connexions financières, l'onramp et Connect.

## Comment c'est branché
```mermaid
flowchart TD
  SC["stripe-core/src"] --> PC["payments-core/src API Stripe"]
  UIC["stripe-ui-core/src"] --> PUI["payments-ui-core/src"]
  PUI --> PS["paymentsheet/src"]
  PC --> PS
  D3["3ds2sdk/src 3D Secure"] --> PC
  PS --> EXA["paymentsheet-example"]
```

## Essayer
Aucune commande documentée. L'installation passe par une ligne de `build.gradle` :
```bash
implementation 'com.stripe:stripe-android:23.25.2'
```

## Coût et pièges
Il faut un compte Stripe et ses clés ; les paiements sont facturés par le service. Android 6.0 minimum, `compileSdkVersion` 36, Kotlin 2.3.10, et une version de Compose UI compatible avec celle du SDK.

## Ce que ce n'est pas
Pas un moyen de paiement indépendant : sans Stripe, le SDK ne sert à rien. Il ne couvre pas iOS. La mise à jour mensuelle des dépendances peut entrer en conflit avec les vôtres.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : c'est un SDK de paiement mobile, sans lien avec un travail data ou MLOps, sauf si vous vendez dans une application Android.

