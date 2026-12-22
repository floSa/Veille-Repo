---
schema: 1
depot: victornpb/undiscord
source_readme_sha: 22c5006aa2d0cb17
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# victornpb/undiscord

> **Script navigateur** qui supprime en masse des messages Discord.

## Le problème
Discord n'offre pas de suppression groupée de son propre historique de messages.

## Ce que ça fait vraiment
Userscript assemblé par Rollup à partir de modules.
Ajoute une interface dans la page, récupère les identifiants et permet de choisir des messages.
Parcourt puis supprime les messages en tenant un journal.

## Comment c'est branché
```mermaid
flowchart TD
  RC["rollup.config.mjs"] --> US["deleteDiscordMessages.user.js"]
  IDX["src/index.js"] --> UI["undiscord-ui.js"]
  IDX --> CORE["undiscord-core.js"]
  UI --> IDS["getIds.js"]
  UI --> MP["messagePicker.js"]
  CORE --> LOG["log.js"]
```

## Essayer
Aucune commande documentée dans le README fourni ; il renvoie au wiki pour l'installation.

## Coût et pièges
Gratuit. Il manipule le jeton d'authentification : ne jamais le partager. Automatiser un compte utilisateur touche aux règles de Discord sur les self-bots, avec risque pour le compte.

## Ce que ce n'est pas
Ce n'est pas un outil officiel ni un bot Discord.
La suppression est définitive.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : usage personnel avec risque pour le compte, sans apport technique pour la data ou le MLOps.

