---
schema: 1
depot: jonkykong/SideMenu
source_readme_sha: 2882ad5cdbb08d56
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# jonkykong/SideMenu

> **Menu latéral Swift** pour applications iOS, configurable au storyboard sans écrire de code.

## Le problème
Construire un menu latéral avec transitions et gestes demande beaucoup de code de présentation personnalisé.

## Ce que ça fait vraiment
Présente le menu comme un contrôleur ordinaire, avec huit styles d'animation, gestes à gauche et à droite, gestion de la rotation et configuration globale. Plusieurs styles de navigation entre écrans, et styles personnalisés par sous-classe.

## Comment c'est branché
```mermaid
flowchart TD
  mgr["SideMenuManager.swift"] --> nav["SideMenuNavigationController.swift"]
  style["SideMenuPresentationStyle.swift"] --> nav
  nav --> trans["SideMenuTransitionController.swift"]
  trans --> anim["SideMenuAnimationController.swift"]
  trans --> inter["SideMenuInteractionController.swift"]
  nav --> push["SideMenuPushCoordinator.swift"]
```

## Essayer
```bash
gem install cocoapods
pod install
```
Ajouter `pod 'SideMenu'` au Podfile au préalable.

## Coût et pièges
Gratuit. Prérequis annoncés anciens (Xcode 11, Swift 5, iOS 10) ; dernier push en février 2023.

## Ce que ce n'est pas
Pas un composant SwiftUI documenté. Afficher des menus directement les uns sur les autres n'est pas pris en charge.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : interface iOS sans rapport avec ton métier, et dépôt peu actif.

