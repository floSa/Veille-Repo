---
schema: 1
depot: Suwayomi/Suwayomi-Server
source_readme_sha: 3e7e4408038ce1d0
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# Suwayomi/Suwayomi-Server

> **Serveur de lecture de mangas qui exécute les extensions conçues pour Mihon.**

## Le problème
Les extensions Mihon ne tournent que sur Android : bibliothèque et progression restent liées à un appareil.

## Ce que ça fait vraiment
Installe et exécute ces extensions, gère bibliothèque, mises à jour, téléchargements, sauvegardes, suivi MyAnimeList ou AniList et OPDS. Plusieurs clients web, bureau et mobiles s'y connectent ; FlareSolverr est pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  web["WebUI ou VUI"] --> http["Javalin"]
  http --> gql["GraphQL"]
  gql --> logic["Services"]
  logic --> db["DBManager.kt"]
  logic --> compat["AndroidCompat"]
  logic --> net["network"]
```

## Essayer
```bash
java -jar Suwayomi-Server-vX.Y.Z-rxxxx.jar
```

## Coût et pièges
Java 21 pour le jar ; paquets et image Docker disponibles. Certains paquets Debian et Ubuntu sont abandonnés. Licence MPL-2.0. Accès sur http://localhost:4567.

## Ce que ce n'est pas
Pas un fournisseur de contenu ni un fork de Mihon. La légalité des sources dépend des extensions choisies.

## Alternatives
Aucune alternative serveur nommée dans le README.

## Pour toi
À ignorer : service de loisir, sans lien avec la data ou le MLOps.

