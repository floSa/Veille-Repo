---
schema: 1
depot: venera-app/venera-prime
source_readme_sha: 9552759adef5d69d
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# venera-app/venera-prime

> **Lecteur de bandes dessinées** Flutter, fork non officiel de Venera, à sources écrites en JavaScript.

## Le problème
Lire une collection locale, sur NAS ou distante demande un lecteur qui sache brancher des sources variées.

## Ce que ça fait vraiment
Lit des comics locaux ou réseau, gère favoris et téléchargements.
Les sources sont des scripts JavaScript ; commentaires, tags et connexion sont disponibles si la source le permet. Un mode sans interface est documenté.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> pages["lib/pages"]
  pages --> comp["lib/components"]
  pages --> found["lib/foundation"]
  found --> net["lib/network"]
  net --> rhttp["packages/rhttp"]
  utils["lib/utils"] --> saf["packages/flutter_saf"]
```

## Essayer
```bash
flutter build apk
```

## Coût et pièges
Gratuit, mais à compiler avec Flutter et Rust. Les sources tierces exécutent du JavaScript : n'ajouter que celles qu'on a relues.

## Ce que ce n'est pas
Pas le projet Venera officiel : c'est un fork maintenu par un tiers.
Pas un catalogue de contenu ; le README demande un usage légal.

## Alternatives
- Venera : le projet d'origine dont ce dépôt est un fork.

## Pour toi
Ignorer : lecteur de loisir sans lien avec la data ou l'IA.

