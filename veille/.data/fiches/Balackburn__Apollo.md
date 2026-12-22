---
schema: 1
depot: Balackburn/Apollo
source_readme_sha: c86b81796874c75d
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, dépend d'un SaaS]
verdict: ignorer
---

# Balackburn/Apollo

> **Source AltStore** qui redistribue Apollo pour Reddit avec le tweak Apollo-Reborn sur iOS.

## Le problème
L'application Apollo ne s'installe plus par les voies habituelles.
Il faut une source de sideloading qui suive les mises à jour du tweak.

## Ce que ça fait vraiment
Le dépôt publie quatre sources JSON compatibles AltStore, SideStore et Feather : standard, sans extensions, GLASS, et la combinaison des deux.
Les IPA sont les builds officiels d'Apollo-Reborn, recopiés dans les releases du dépôt.
Des scripts Python régénèrent les JSON à partir des manifestes, et un petit site Vite les présente.

## Comment c'est branché
```mermaid
flowchart TD
  cfg["config.json"] --> bm["scripts/build_manifest.py"]
  rm["release-manifest.json"] --> bm
  bm --> uj["update_json.py"]
  uj --> apps["apps.json"]
  uj --> glass["apps_glass.json"]
  uj --> noext["apps_noext.json"]
  idx["index.html"] --> main["src/main.js"]
```

## Essayer
Aucune commande documentée : on ajoute l'une des sources dans AltStore, SideStore ou Feather.

## Coût et pièges
Gratuit, mais le sideloading dépend d'un compte développeur Apple ; la variante sans extensions consomme moins d'App ID avec un compte gratuit.
Les variantes GLASS exigent iOS 26 ou plus.

## Ce que ce n'est pas
Ce n'est pas le projet Apollo ni celui de Christian Selig, et ce n'est pas le dépôt du tweak : il ne fait que distribuer.
Apollo-Reborn publie désormais son propre site et ses propres sources.

## Alternatives
- Apollo-Reborn : pour les sources officielles du tweak et le signalement des bugs.

## Pour toi
Sans rapport avec la data ou l'IA, et la redistribution d'une application sans licence déclarée ne donne rien de réutilisable.

