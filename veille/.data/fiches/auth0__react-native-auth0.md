---
schema: 1
depot: auth0/react-native-auth0
source_readme_sha: fd67b10ac13e2e34
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node, compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# auth0/react-native-auth0

> SDK d'authentification Auth0 pour applications React Native et Expo.

## Le problème
Coder l'authentification mobile (redirections, jetons, stockage sécurisé) est délicat.

## Ce que ça fait vraiment
Connexion et déconnexion par Universal Login, avec le hook `useAuth0` ou la classe `Auth0`.
Stocke les identifiants chiffrés (Keychain, Shared Preferences) et les renouvelle.
Ajoute au besoin la biométrie, avec un adaptateur natif ou web.

## Comment c'est branché
```mermaid
flowchart TD
  HK["Auth0Provider.tsx"] --> FA["Auth0ClientFactory.ts"]
  FA --> NA["NativeAuth0Client.ts"]
  FA --> WA["WebAuth0Client.ts"]
  NA --> NB["NativeBridgeManager.ts"]
  NB --> AND["A0Auth0Module.kt"]
  NB --> IOS["NativeBridge.swift"]
```

## Essayer
```bash
npm install react-native-auth0 --save
cd ios && pod install
```

## Coût et pièges
Compte Auth0 requis ; la v5 exige React 19, React Native 0.78 ou Expo 53, et ne marche pas avec Expo Go. Les Universal Links demandent un compte Apple payant.

## Ce que ce n'est pas
Ce n'est pas un serveur d'identité : tout passe par le service Auth0.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : SDK mobile, à retenir seulement si une application React Native expose tes modèles derrière Auth0.

