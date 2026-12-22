---
schema: 1
depot: software-mansion/react-native-bottom-sheet
source_readme_sha: f1c5f418af1d433e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# software-mansion/react-native-bottom-sheet

> **Composants de panneau glissant depuis le bas pour applications React Native.**

## Le problème
Un panneau coulissant fluide, avec gestes et points d'arrêt, est délicat à écrire pour iOS, Android et web.

## Ce que ça fait vraiment
Fournit `BottomSheet` et `ModalBottomSheet`.
Le rendu natif passe par un composant Fabric avec un nœud C++ partagé entre iOS et Android.
Une variante web réimplémente gestes et points d'arrêt en TypeScript.

## Comment c'est branché
```mermaid
flowchart TD
  BS["BottomSheet.tsx"] --> NC["BottomSheetNativeComponent.ts"]
  MBS["ModalBottomSheet.tsx"] --> NC
  NC --> CPP["BottomSheetViewShadowNode.cpp"]
  CPP --> IOS["ios/HostingView"]
  CPP --> AND["android host"]
  BS --> WEB["src/web"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation.

## Coût et pièges
Gratuit, sous licence MIT.
Le README ne précise ni versions requises ni installation.

## Ce que ce n'est pas
Pas un kit d'interface complet.
Sans intérêt hors d'une application React Native.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : composant mobile, sans rapport avec la data ou l'IA.

