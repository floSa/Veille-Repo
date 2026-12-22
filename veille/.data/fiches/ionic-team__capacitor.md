---
schema: 1
depot: ionic-team/capacitor
source_readme_sha: 06f7914772c24e8d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# ionic-team/capacitor

> **Passerelle native** pour faire tourner une application web sur iOS, Android et le web.

## Le problème
Publier une application web dans les stores demande sinon d'écrire une application native.

## Ce que ça fait vraiment
Exécute le web dans une WebView et relaie les appels vers des plugins Swift, Kotlin ou Java.
La CLI crée les projets natifs depuis des gabarits et y synchronise le build web.
Compatible avec la plupart des plugins Cordova.

## Comment c'est branché
```mermaid
flowchart TD
  CR["core/src/runtime.ts"] --> NB["core/native-bridge.ts"]
  NB --> CB["CapacitorBridge.swift"]
  NB --> BR["Bridge.java"]
  CLI["cli/src/tasks/sync.ts"] --> TPL["gabarits natifs"]
  BR --> PL["Plugin.java"]
```

## Essayer
```bash
npm install @capacitor/core @capacitor/cli
npx cap init
npm install @capacitor/android
npx cap add android
```

## Coût et pièges
Gratuit, MIT. Il faut les outils Android ou Xcode, et les comptes des stores pour publier.

## Ce que ce n'est pas
Pas un framework d'interface : sans Ionic, l'UI native reste à faire.
Pas de rendu natif des composants.

## Alternatives
- Cordova : proche dans l'esprit, si le projet en dépend déjà.

## Pour toi
À ignorer, sauf besoin d'une démo mobile d'un modèle, car le développement mobile n'est pas ton métier.

