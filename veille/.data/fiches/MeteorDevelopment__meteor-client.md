---
schema: 1
depot: MeteorDevelopment/meteor-client
source_readme_sha: 7496151227ef1f3d
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# MeteorDevelopment/meteor-client

> Mod Fabric utilitaire pour les serveurs Minecraft dits anarchiques.

## Le problème
Ces serveurs sans règles poussent les joueurs à s'équiper d'automatisations et d'aides visuelles.

## Ce que ça fait vraiment
Modules activables qui réagissent aux événements du jeu et modifient le comportement ou le rendu.
Commandes, interface, HUD, points de repère, comptes, proxys, déplacement via Baritone.
Des addons étendent le client.

## Comment c'est branché
```mermaid
flowchart TD
  M["MeteorClient.java"] --> A["AddonManager.java"]
  M --> S["System.java"]
  M --> MO["Modules.java"]
  C["Commands.java"] -.-> MO
  G["GuiTheme.java"] -.-> MO
  P["PathManagers.java"] --> B["Baritone adapter"]
```

## Essayer
```bash
./gradlew build
```

## Coût et pièges
Gratuit, GPL-3.0 ; dons avec avantages. Ce type d'aide est généralement interdit sur les serveurs ordinaires.

## Ce que ce n'est pas
Pas un mod destiné à tous les serveurs.
Pas réutilisable dans un projet fermé.

## Alternatives
- Baritone : pour le seul déplacement automatique, cité dans les crédits.

## Pour toi
À ignorer : triche de jeu vidéo, sans intérêt professionnel.

