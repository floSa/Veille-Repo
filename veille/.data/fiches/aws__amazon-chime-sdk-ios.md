---
schema: 1
depot: aws/amazon-chime-sdk-ios
source_readme_sha: f60a98e69930500f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# aws/amazon-chime-sdk-ios

> **SDK iOS d'AWS** pour ajouter appels audio, vidéo et partage d'écran à une application.

## Le problème
Construire soi-même la visioconférence mobile demande un serveur média et une gestion fine des périphériques.

## Ce que ça fait vraiment
Se connecte à des sessions de réunion créées dans ton compte AWS.
Gère micro, caméra, haut-parleurs, mute, locuteur actif et partage de contenu.
Propose un module de flou et de remplacement d'arrière-plan, et des métriques.
S'installe par CocoaPods, SPM ou binaires.

## Comment c'est branché
```mermaid
flowchart TD
  POD["AmazonChimeSDK.podspec"] --> CORE["AmazonChimeSDK sources"]
  ML["modèle tflite"] --> CORE
  TST["AmazonChimeSDKTests"] --> CORE
  DEMO["AmazonChimeSDKDemo"] --> CORE
  BRD["DemoBroadcast"] --> DEMO
  CORE --> DOC["docs"]
```

## Essayer
```bash
git clone git@github.com:aws/amazon-chime-sdk-ios.git
pod install --repo-update
```

## Coût et pièges
Compte AWS et infrastructure de réunion facturée ; la démo demande de déployer le serverless du SDK JS.
La branche `development` peut ne pas compiler.

## Ce que ce n'est pas
Pas une application de réunion prête à l'emploi ni autonome.
Pas utilisable sans le service Amazon Chime.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : SDK mobile de visio lié à AWS, sans rapport avec un travail data.

