---
schema: 1
depot: aws-amplify/amplify-flutter
source_readme_sha: 15c8eaf78ef53941
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [Node, service tiers, compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# aws-amplify/amplify-flutter

> **Bibliothèques Flutter** pour brancher une application sur les services cloud AWS Amplify.

## Le problème
Câbler authentification, stockage et API AWS dans une application Flutter demande beaucoup de code répétitif.

## Ce que ça fait vraiment
Fournit des paquets pour l'authentification, le stockage, les données, les API et l'analytique.
Composant Authenticator prêt à l'emploi et bac à sable cloud par développeur.
Six plateformes Flutter visées.

## Comment c'est branché
```mermaid
flowchart TD
  AUTH["packages/auth"] --> CORE["amplify_core"]
  STO["packages/storage"] --> CORE
  AUTH --> SMI["packages/smithy"]
  STO --> SMI
  INFRA["infra/ CDK"] --> CAN["canaries/"]
  CAN --> AUTH
```

## Essayer
```bash
npm create amplify@latest -y
flutter pub get
npx ampx sandbox --outputs-format dart --outputs-out-dir lib
flutter run
```

## Coût et pièges
Compte AWS nécessaire, facturation à l'usage des services.
La v1 est obsolète depuis avril 2025 : utiliser la Gen 2.

## Ce que ce n'est pas
Ce n'est pas un backend : il s'appuie sur AWS par défaut.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car le développement mobile Flutter sur AWS ne recoupe pas un travail data ou IA.

