---
schema: 1
depot: AlirezaKJ/BetterSoundCloud
source_readme_sha: 87dca582ed079644
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# AlirezaKJ/BetterSoundCloud

> **Application de bureau** Electron autour du lecteur web SoundCloud, avec paroles, thèmes et plugins.

## Le problème
Un onglet de navigateur n'offre ni paroles synchronisées, ni présence Discord, ni scrobbling.

## Ce que ça fait vraiment
Affiche le site de SoundCloud avec paroles LRCLIB, thèmes CSS, plugins isolés, Last.fm et Discord.
Saute les publicités audio entre les titres.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["main/index.ts"] --> WIN["window.ts"]
  WIN --> CON["preload/content.ts"]
  IDX --> PLH["plugin-host.ts"]
  PLH --> PLG["resources/plugins"]
  CON --> IPC["shared/ipc.ts"]
  IPC --> IDX
```

## Essayer
Aucune commande de build documentée ; télécharger depuis les releases, et `bettersoundcloud --safe-mode` en cas de fenêtre vide.

## Coût et pièges
Gratuit ; binaires non signés sous Windows, pas de macOS. Les blocages de connexion par SoundCloud ne sont pas résolus.

## Ce que ce n'est pas
Pas un produit SoundCloud.
Pas un téléchargeur de titres dans la version 0.8.0 ; sauter la publicité peut contrevenir aux conditions d'usage.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : confort d'écoute, sans rapport avec ton travail.

