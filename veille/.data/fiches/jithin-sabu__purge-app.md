---
schema: 1
depot: jithin-sabu/purge-app
source_readme_sha: d558df585b3c0f86
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# jithin-sabu/purge-app

> **Nettoyeur de caches pour macOS**, envoyant tout à la corbeille, utile aux développeurs.

## Le problème
Caches, `node_modules`, environnements Python et modèles locaux remplissent le disque sans qu'on le voie.

## Ce que ça fait vraiment
Analyse caches d'applications et d'outils de développement, gros fichiers, doublons et modèles Ollama ou LM Studio. Étiquette chaque élément, désinstalle des applications avec leurs restes, planifie le nettoyage. Suppression limitée à une liste autorisée.

## Comment c'est branché
```mermaid
flowchart TD
  UI["ContentView.swift"] --> S["PurgeStore.swift"]
  S --> C["CacheScanner.swift"]
  S --> D["DevScanner.swift"]
  S --> FD["FileDeleter.swift"]
  FD --> T["Corbeille"]
  I["IntentRouter.swift"] --> S
```

## Essayer
```bash
brew install --cask jithin-sabu/tap/purge
```

## Coût et pièges
macOS 13 minimum et accès complet au disque requis. L'espace n'est libéré qu'après vidage de la corbeille. Une vérification de mise à jour quotidienne sort sur le réseau, désactivable.

## Ce que ce n'est pas
Pas un antivirus ni un optimiseur. Les dossiers non reconnus sont ignorés : le total n'est pas tout ce qui est récupérable.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller si vous développez sur Mac : la gestion des modèles locaux et des environnements Python répond à un vrai besoin de place.

