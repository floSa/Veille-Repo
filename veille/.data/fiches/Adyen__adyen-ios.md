---
schema: 1
depot: Adyen/adyen-ios
source_readme_sha: 738e540b27589318
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, clé d'API]
cout: payant
maturite: expérimental
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# Adyen/adyen-ios

> **SDK iOS de paiement Adyen ; la branche documentée, v6, est en alpha.**

## Le problème
Intégrer plusieurs moyens de paiement dans une application iOS est complexe et sensible.

## Ce que ça fait vraiment
Fournit un composant par moyen de paiement, avec flux par session ou avancé.
Chiffre les données de carte et gère les actions d'authentification.
Seuls carte, Apple Pay, BLIK, ACH et instantanés sont disponibles en v6.

## Comment c'est branché
```mermaid
flowchart TD
  CHK["AdyenCheckout"] --> CORE["Adyen/Core"]
  CHK --> CARD["AdyenCard"]
  CHK --> COMP["AdyenComponents"]
  CHK --> ACT["AdyenActions"]
  CARD --> UI["AdyenUI"]
  CARD --> ENC["AdyenEncryption"]
  DEMO["Demo"] --> CHK
```

## Essayer
```bash
pod install
```
Après ajout de `pod 'Adyen'`, ou via Swift Package Manager.

## Coût et pièges
Compte marchand Adyen et serveur à toi ; ne pas utiliser `ADYEN_SERVER_API_KEY` en production côté client.
iOS 16+ ; pour la production, prendre la branche v5.

## Ce que ce n'est pas
Pas de Drop-in en v6, et l'API peut encore changer.
La licence MIT ne rend pas le service gratuit.

## Alternatives
- Adyen/adyen-ios, branche `v5` : la version stable recommandée.

## Pour toi
Ignorer : SDK de paiement mobile, hors champ data et IA.

