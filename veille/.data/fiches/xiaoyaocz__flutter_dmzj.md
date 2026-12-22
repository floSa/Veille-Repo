---
schema: 1
depot: xiaoyaocz/flutter_dmzj
source_readme_sha: 163242662d899702
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# xiaoyaocz/flutter_dmzj

> **Client Flutter tiers** du site de mangas Dmzj, pour mobile et ordinateur.

## Le problème
Lire les bandes dessinées et romans de Dmzj hors de l'application officielle, sur plusieurs plateformes.

## Ce que ça fait vraiment
Modules par fonctionnalité : bandes dessinées, romans, actualités, utilisateur.
Les requêtes passent par un client HTTP commun et des modèles décodent les réponses.
Des services gèrent la base locale, les téléchargements et le compte.
Android et iOS, plus Windows, macOS et Linux en bêta.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> routes["app_pages.dart"]
  routes --> comic["modules/comic/"]
  routes --> user["modules/user/"]
  comic --> req["comic_request.dart"]
  req --> http["http_client.dart"]
  comic --> dl["comic_download_service.dart"]
  dl --> db["db_service.dart"]
```

## Essayer
```bash
# Aucune commande documentée : télécharger la version dans Releases
# (ipa à signer soi-même sur iOS).
```

## Coût et pièges
Gratuit, GPL-3.0, usage commercial proscrit par la déclaration de l'auteur.
Dépend d'un service tiers non maîtrisé ; dernier push en avril 2025.

## Ce que ce n'est pas
Pas l'application officielle.
Les droits sur les œuvres restent aux auteurs et à Dmzj.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un lecteur de mangas en chinois, vieillissant, sans rapport avec ton profil.

