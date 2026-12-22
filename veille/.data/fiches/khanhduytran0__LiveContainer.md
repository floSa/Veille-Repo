---
schema: 1
depot: khanhduytran0/LiveContainer
source_readme_sha: fd23479a4a222944
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# khanhduytran0/LiveContainer

> **Lanceur iOS** qui exécute d'autres applications dans une seule, pour utilisateurs de sideloading.

## Le problème
Un compte développeur gratuit limite à trois applications et dix identifiants installés par sideloading.

## Ce que ça fait vraiment
On importe des fichiers IPA ; l'application invitée est signée avec le même certificat ou chargée avec JIT.
Le binaire est modifié puis ouvert avec `dlopen` dans le processus hôte.
Plusieurs conteneurs de données par application et un multitâche en fenêtres sont proposés.
`TweakLoader` injecte des tweaks dans les applications invitées.

## Comment c'est branché
```mermaid
flowchart TD
  UI["LCAppListView.swift"] --> BT["LCBootstrap.m"]
  UI --> ZS["ZSign/signing.cpp"]
  BT --> DY["Tweaks/Dyld.m"]
  BT --> TL["TweakLoader.m"]
  UI --> MT["MultitaskManager.swift"]
  MT --> LP["LiveProcess/main.m"]
```

## Essayer
Aucune commande documentée : installation selon le guide en ligne, compilation dans Xcode après réglage de `DEVELOPMENT_TEAM`.

## Coût et pièges
iOS 15+ et AltStore ou SideStore. Les conteneurs invités ne sont pas isolés entre eux.
Le README avertit que des versions tierces fermées ont accès au trousseau et aux identifiants.

## Ce que ce n'est pas
Ni émulateur ni hyperviseur. Toutes les applications ne fonctionnent pas, et les notifications distantes sont absentes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : c'est un outil de sideloading iOS sans lien avec ton métier, et les données des invités sont exposées entre elles.

