---
schema: 1
depot: expo/expo
source_readme_sha: 46237db375a6e1e4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# expo/expo

> **Une plateforme pour créer des applications Android, iOS et web en React et JavaScript.**

## Le problème
Développer séparément pour chaque plateforme multiplie le code et les réglages natifs.
Accéder aux fonctions de l'appareil demande souvent du Swift ou du Kotlin.

## Ce que ça fait vraiment
On part d'un gabarit, on définit la navigation avec Expo Router et on lance l'application dans Expo Go.
Le SDK et l'API Modules donnent accès aux fonctions natives.
Le dépôt contient aussi la ligne de commande et la documentation. EAS propose des services hébergés de build et de livraison.

## Comment c'est branché
```mermaid
flowchart TD
  T["templates"] --> APP["Application universelle"]
  APP --> R["packages/expo-router"]
  APP --> SDK["Expo SDK (packages)"]
  SDK --> M["expo-modules-core"]
  GO["apps/expo-go"] --> APP
  DEV["Développeur"] --> EAS["EAS services"]
```

## Essayer
```bash
npx create-expo-app
```

## Coût et pièges
Le code est open source ; EAS est un ensemble de services hébergés dont les tarifs ne figurent pas dans le README.
Contribuer au client iOS demande Xcode et CocoaPods.

## Ce que ce n'est pas
Ce n'est pas un simple composant d'interface : c'est toute une chaîne de développement mobile.
Expo Go sert à essayer, pas à distribuer une application finale.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : développement mobile, utile seulement si un produit IA doit avoir sa propre application sur téléphone.

