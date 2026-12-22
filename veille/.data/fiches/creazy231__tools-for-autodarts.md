---
schema: 1
depot: creazy231/tools-for-autodarts
source_readme_sha: acffdb88eca0b978
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# creazy231/tools-for-autodarts

> **Extension navigateur** qui ajoute des fonctions à autodarts.com pour les joueurs de fléchettes.

## Le problème
L'interface officielle manque de confort : équipes, personnalisation, diffusion, annonces.

## Ce que ça fait vraiment
Ajoute démarrage automatique, équipes en local et en ligne, webhook Discord, couleurs, habillages de cible, mode streaming et zoom sur les fléchettes.
Des scripts de contenu lisent le flux websocket ; des réglages Vue pilotent les modules et `socket/` héberge les salles d'équipes.
Disponible en anglais, allemand et néerlandais.

## Comment c'est branché
```mermaid
flowchart TD
  WX["wxt.config.ts"] --> MC["match.content/index.ts"]
  WX --> LC["lobby.content/index.ts"]
  WS["websocket-capture.ts"] --> WH["websocket-helpers.ts"]
  MC --> TE["utils/teams.ts"]
  LC --> TE
  TE --> SK["socket/rooms.ts"]
  SM["SettingsModal.vue"] --> CF["useConfig.ts"]
```

## Essayer
Installer depuis le Chrome Web Store, Firefox Add-ons ou l'App Store. Commandes du dépôt citées pour la traduction :
```bash
yarn i18n:check
```

## Coût et pièges
Extension communautaire, non officielle : une évolution d'autodarts peut la casser. Licence non identifiée.

## Ce que ce n'est pas
Ce n'est pas un produit d'autodarts ni un système de détection des fléchettes.
La traduction néerlandaise n'a pas été relue par un natif.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : extension de loisir très spécialisée, sans apport data ou IA.

