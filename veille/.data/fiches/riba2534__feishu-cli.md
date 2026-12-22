---
schema: 1
depot: riba2534/feishu-cli
source_readme_sha: 475580820c46e4a1
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# riba2534/feishu-cli

> **CLI pour la plateforme Feishu**, pensée pour les agents IA, avec conversion Markdown.

## Le problème
Un agent ne peut pas facilement écrire dans Feishu : l'API par blocs est fastidieuse.

## Ce que ça fait vraiment
Convertit Markdown vers documents Feishu et inversement, rend Mermaid et PlantUML en tableaux blancs, couvre messages, tableurs, calendrier, tâches et mails. Fournit des skills pour Claude Code, des sorties structurées et un `--dry-run`.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.go"] --> R["cmd/root.go"]
  R --> I["import_markdown.go"]
  I --> CV["markdown_to_block.go"]
  R --> API["client.go"]
  R --> AU["oauth.go"]
  API --> F["Feishu Open Platform"]
```

## Essayer
```bash
go install github.com/riba2534/feishu-cli@latest
feishu-cli config create-app --save
feishu-cli doc import README.md --title "Mon document"
```

## Coût et pièges
Compte Feishu et application avec permissions à accorder. Un agent muni de larges droits peut envoyer ou supprimer : limiter les scopes. Documentation en chinois.

## Ce que ce n'est pas
Pas un outil pour Slack ou Google Docs. La conversion dite sans perte et les taux de réussite viennent de l'auteur ; des diagrammes peuvent retomber en blocs de code.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer si votre équipe n'utilise pas Feishu ; sinon sa conception pour agents vaut l'examen.

