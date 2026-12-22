---
schema: 1
depot: apache/incubator-answer
source_readme_sha: 8304c51aad715c4a
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/incubator-answer

> **Plateforme de questions-réponses** auto-hébergée, pour équipes et communautés.

## Le problème
Les réponses aux mêmes questions se perdent dans les messageries.

## Ce que ça fait vraiment
Un front React appelle un backend Go organisé en contrôleurs, services et dépôts de données.
Des plugins étendent les fonctions.
Déploiement par image Docker ou chart Helm.

## Comment c'est branché
```mermaid
flowchart TD
  UI["ui/src"] --> CTRL["internal/controller"]
  MAIN["cmd/main.go"] --> CTRL
  CTRL --> SVC["internal/service"]
  SVC --> REPO["internal/repo"]
  SVC --> PLUG["plugin/"]
  CHART["charts/"] --> MAIN
```

## Essayer
```bash
docker run -d -p 9080:80 -v answer-data:/data --name answer apache/answer:2.0.2
```

## Coût et pièges
Gratuit. La compilation demande Go 1.23, Node 20 et pnpm 9. Prévoir la sauvegarde du volume de données.

## Ce que ce n'est pas
Pas un assistant IA qui répond seul.
Pas un wiki documentaire.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : option sobre pour capitaliser le savoir d'une équipe data, rapide à essayer en Docker.

