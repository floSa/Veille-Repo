---
schema: 1
depot: loong/go-concurrency-exercises
source_readme_sha: ba94a7a211ed4ef3
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# loong/go-concurrency-exercises

> **Exercices pratiques** sur les motifs de concurrence en Go, pour apprendre en codant.

## Le problème
Lire la documentation sur les goroutines et les canaux ne suffit pas à savoir les employer dans un cas concret.

## Ce que ça fait vraiment
Six défis : limiter un robot d'exploration, producteur-consommateur, condition de course sur un cache, limite de temps, arrêt propre sur SIGINT, nettoyage de sessions. On ne modifie que `main.go` ; des mocks sont fournis et certains dossiers ont des tests. Des fichiers `AGENTS.md` et des skills guident un agent de code en tuteur.

## Comment c'est branché
```mermaid
flowchart TD
  A["AGENTS.md"] --> B[".agents/skills/take-exercise"]
  A --> C["exercises.json"]
  C --> D["0-limit-crawler/main.go"]
  D --> E["mockfetcher.go"]
  F["2-race-in-cache/main.go"] --> G["mockdb.go"]
  F --> H["check_test.go"]
```

## Essayer
Après avoir modifié `main.go` dans le dossier d'un exercice :
```bash
go test
```

## Coût et pièges
Installation de Go nécessaire. La licence n'est pas identifiée par GitHub : à lire avant de réutiliser. Tous les exercices n'ont pas forcément un test.

## Ce que ce n'est pas
Pas un cours : aucune théorie détaillée ni solutions à recopier. Il ne couvre pas tout Go, seulement quelques motifs de concurrence.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu apprends Go : le langage est peu présent en data, même si le format guidé par agent est une idée à noter.

