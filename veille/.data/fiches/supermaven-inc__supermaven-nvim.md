---
schema: 1
depot: supermaven-inc/supermaven-nvim
source_readme_sha: f0d343e052987e77
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS, dernier commit ancien]
verdict: ignorer
---

# supermaven-inc/supermaven-nvim

> **Greffon Neovim** qui affiche les complétions de Supermaven, pour les développeurs travaillant dans cet éditeur.

## Le problème
Sans greffon, le service de complétion Supermaven n'est pas accessible depuis Neovim.
Les suggestions doivent apparaître pendant la frappe et s'accepter au clavier.

## Ce que ça fait vraiment
Il télécharge le binaire Supermaven, lui transmet les modifications du tampon et affiche les suggestions en texte fantôme.
Il propose aussi une source pour nvim-cmp, l'acceptation mot à mot et des filtres par type de fichier.
Des commandes `:Supermaven*` et une API Lua pilotent le démarrage, l'arrêt et la version gratuite ou Pro.

## Comment c'est branché
```mermaid
flowchart TD
  init["init.lua"] --> fetch["binary_fetcher.lua"]
  fetch --> handler["binary_handler.lua"]
  doc["document_listener.lua"] --> handler
  handler --> preview["completion_preview.lua"]
  handler --> cmp["cmp.lua"]
  init --> cmds["commands.lua"]
  cmds --> api["api.lua"]
```

## Essayer
Aucune commande shell documentée. L'installation passe par le gestionnaire de greffons (lazy.nvim ou packer.nvim), puis `:SupermavenUseFree` dans Neovim.

## Coût et pièges
Offre gratuite ou abonnement Pro lié à un compte Supermaven.
Le dernier push date d'octobre 2024, avec 68 issues ouvertes. La touche d'acceptation par défaut peut entrer en conflit avec une configuration existante.

## Ce que ce n'est pas
Ce n'est pas un modèle de complétion : le greffon dépend d'un binaire externe.
Ce n'est pas non plus un assistant de discussion ; le README ne décrit que la complétion.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour une nouvelle installation, car le greffon n'a pas bougé depuis plus d'un an et dépend entièrement d'un service tiers.

