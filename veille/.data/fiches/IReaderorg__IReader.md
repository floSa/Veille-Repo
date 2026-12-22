---
schema: 1
depot: IReaderorg/IReader
source_readme_sha: 025ebc4f86ebdcad
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# IReaderorg/IReader

> **Liseuse** de romans web et ebooks pour Android et ordinateur, à sources extensibles.

## Le problème
Les romans en ligne sont éparpillés sur des sites différents et difficiles à lire hors connexion.

## Ce que ça fait vraiment
Agrège des sources par extensions et plugins JavaScript, dont LNReader et l'import Legado.
Télécharge les chapitres, organise la bibliothèque, recherche multi-sources.
Synthèse vocale Piper sur ordinateur.

## Comment c'est branché
```mermaid
flowchart TD
  AND["android/"] --> PRES["presentation/"]
  DSK["desktop/"] --> PRES
  PRES --> DOM["domain/"]
  DOM --> DATA["data/"]
  DOM --> SAPI["source-api/"]
  SAPI --> PAPI["plugin-api/"]
  DATA --> SUP["supabase/"]
```

## Essayer
Aucune commande dans le README : APK et versions bureau dans les releases GitHub.

## Coût et pièges
Gratuit. Les sources sont à ajouter manuellement et la licéité des contenus dépend d'elles. Android 7.0 minimum.

## Ce que ce n'est pas
Pas un fournisseur de livres.
L'intégration iOS n'est pas terminée.

## Alternatives
- LNReader : d'où viennent les plugins de sources.
- Tachiyomi : inspiration d'architecture, orientée manga.
- Legado : liseuse de romans chinoise aux sources importables.

## Pour toi
À ignorer : c'est une application de loisir, sans apport pour un travail data ou IA.

