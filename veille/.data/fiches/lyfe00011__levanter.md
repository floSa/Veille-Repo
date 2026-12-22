---
schema: 1
depot: lyfe00011/levanter
source_readme_sha: 34f2aa7e1ff5f177
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [Node, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# lyfe00011/levanter

> Bot WhatsApp multi-sessions à plugins, avec API HTTP et webhooks optionnels.

## Le problème
Automatiser des messages WhatsApp et modérer des groupes demande une couche que l'application n'offre pas.

## Ce que ça fait vraiment
Gère plusieurs comptes, des commandes par plugins, la modération de groupes et des outils média.
En mode API : envoi de texte et de fichiers par URL, liste des sessions, webhooks sur message reçu.
Réponses en 11 langues.

## Comment c'est branché
```mermaid
flowchart TD
  S["index.js"] --> C["config.js"]
  S --> CL["lib/client.js"]
  CL --> RT["lib/index.js"]
  P["plugins/"] --> RT
  API["lib/api.js"] --> CL
  CL --> DB["lib/db"]
```

## Essayer
```bash
git clone https://github.com/lyfe00011/levanter botName
cd botName
yarn install
pm2 start . --name botName --attach --time
```

## Coût et pièges
Node 20, ffmpeg et un identifiant de session. Une clé API donne accès à toutes les sessions.
Le script `curl | bash` via bit.ly n'est pas vérifiable d'un coup d'œil.

## Ce que ce n'est pas
Pas l'API officielle WhatsApp : repose sur Baileys, avec un risque de blocage du compte (non mentionné au README).
Sans licence.

## Alternatives
- Baileys : bibliothèque sous-jacente, pour écrire son propre bot.
- WhatsAsena : projet d'origine crédité.

## Pour toi
À ignorer : non officiel et sans licence, inadapté à un usage professionnel.

