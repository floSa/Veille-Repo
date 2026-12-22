---
schema: 1
depot: bluesky-social/social-app
source_readme_sha: fa0af8ab66520166
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# bluesky-social/social-app

> **Code de l'application Bluesky** (web, iOS, Android), client du réseau social décentralisé AT Protocol.

## Le problème
Sans code de référence, construire un client social complet sur AT Protocol demande de tout redécouvrir.

## Ce que ça fait vraiment
Application React Native en TypeScript : `src/App.tsx` monte la navigation, qui affiche les écrans alimentés par l'état et les bibliothèques.
Les appels suivent les schémas de lexicons `app.bsky.*`.
Des modules natifs étendent iOS et Android.
Des services annexes servent le web (en Go), les liens, les cartes d'aperçu et l'intégration embarquée.

## Comment c'est branché
```mermaid
flowchart TD
  APP["src/App.tsx"] --> NAV["src/Navigation.tsx"]
  NAV --> SCR["src/screens"]
  SCR --> COM["src/components"]
  SCR --> STA["src/state"]
  STA --> LIB["src/lib"]
  LIB --> LEX["lexicons/app"]
  WEBS["bskyweb : serveur Go"] --> APP
```

## Essayer
Aucune commande documentée dans le README ; il renvoie aux instructions de build.

## Coût et pièges
Code gratuit sous MIT, mais illustrations, icônes et marque ne le sont pas : lire ASSETS.md avant tout fork. Aucun support de build.

## Ce que ce n'est pas
Pas le serveur ni le protocole : ceux-ci vivent dans d'autres dépôts (`atproto`).
Les contributions peuvent rester sans réponse.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour la data ou le MLOps, car c'est une application grand public ; utile seulement pour étudier une grosse base React Native ou les schémas AT Protocol.

