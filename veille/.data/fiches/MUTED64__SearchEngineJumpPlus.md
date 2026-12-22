---
schema: 1
depot: MUTED64/SearchEngineJumpPlus
source_readme_sha: cd85454620d6f7b6
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# MUTED64/SearchEngineJumpPlus

> **Userscript** ajoutant une barre pour relancer sa recherche sur d'autres moteurs.

## Le problème
Comparer une requête entre moteurs oblige à la retaper à chaque site.

## Ce que ça fait vraiment
Affiche des boutons de saut sur les pages de recherche, avec la requête courante.
Recherche par sélection de texte ailleurs, mode sombre, moteurs configurables.
Fork indépendant du script d'iqxin, orienté surtout vers des sites chinois.

## Comment c'est branché
```mermaid
flowchart TD
E["engineList.js"] --> U["searchEngineJump.user.js"]
R["rules.js"] --> U
C["GlobalStyle.css"] --> U
G["toGBK.user.js"] --> U
```

## Essayer
Aucune commande : installer dans un gestionnaire de scripts (GreasyFork ou OpenUserJS).

## Coût et pièges
Un userscript lit les pages visitées : à relire avant installation.
Les adaptations aux sites cassent quand ils changent.

## Ce que ce n'est pas
Pas un moteur de recherche ni une extension native.
Documentation en chinois.

## Alternatives
Aucune nommée hors le script d'origine d'iqxin.

## Pour toi
Ignorer : confort de navigation sans lien avec la data, et aucune licence.

