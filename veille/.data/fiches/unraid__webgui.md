---
schema: 1
depot: unraid/webgui
source_readme_sha: 5845b6ebb2b54c46
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# unraid/webgui

> **Interface web** d'administration du système Unraid, pour ses utilisateurs et contributeurs.

## Le problème
Un serveur Unraid se gère depuis le navigateur, et le code de cette interface doit pouvoir être corrigé.

## Ce que ça fait vraiment
Les dossiers emhttp, etc, sbin et src sont extraits dans `/usr/local/` à la construction d'une version.
Les pages PHP et les plugins envoient des commandes via `sbin/emcmd` au démon emhttp.
Les scripts `etc/rc.d` démarrent les services.

## Comment c'est branché
```mermaid
flowchart TD
  A["etc/rc.d/"] --> B["sbin/emhttp et sbin/emcmd"]
  B --> C["emhttp/ pages PHP"]
  D["emhttp/auth-request.php"] --> C
  C --> E["emhttp/plugins/"]
  E --> B
  F["tests/"] --> C
```

## Essayer
Aucune commande documentée : on clone le dépôt, on copie les modifications sur son serveur et on teste avant la pull request.

## Coût et pièges
Il faut un serveur Unraid, système commercial. Aucune licence déclarée.
Le README prévient d'une barrière d'entrée élevée et de la rétro-ingénierie nécessaire.

## Ce que ce n'est pas
Ce n'est pas une application installable seule.
Le code a grandi au fil des ans et reste peu documenté.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu héberges ton labo sur Unraid et veux corriger son interface PHP.

