---
schema: 1
depot: HarunRRayhan/content-machine
source_readme_sha: 5d50ab10a2e9c5f4
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node, service tiers, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# HarunRRayhan/content-machine

> **Tableau de bord auto-hébergé** pour capter des idées, puis planifier et publier posts et vidéos.

## Le problème
Idées, brouillons, validations et publications se dispersent entre notes, messageries et outils sociaux.

## Ce que ça fait vraiment
Application Laravel avec API `/api/v1` et endpoint MCP. Capture par tableau de bord ou Telegram, brouillons générés par un modèle (formats OpenAI ou Anthropic), transcription vocale en file d'attente, puis publication via PostSyncer. Les brouillons exigent une approbation avant envoi.

## Comment c'est branché
```mermaid
flowchart TD
  RAPI["routes/api.php"] --> HTTP["app/Http"]
  RDASH["routes/dashboard.php"] --> HTTP
  HTTP --> ACT["app/Actions"]
  CMD["app/Console"] --> ACT
  ACT --> MIG["database/migrations"]
  DOCK["deploy/Dockerfile"] --> SUP["supervisord.conf"]
```

## Essayer
```bash
cp .env.example .env
composer run setup
composer run dev
```

## Coût et pièges
PHP 8.3+, PostgreSQL et Node. La publication passe par PostSyncer, l'IA par ta clé ; Telegram et PostSyncer exigent une URL HTTPS publique. Via API ou MCP, omettre `when` publie immédiatement.

## Ce que ce n'est pas
Il ne fabrique pas de vidéos à partir d'un prompt et ne publie pas sans PostSyncer. Le seeder par défaut crée un compte sans espace de travail.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller pour l'exemple : un MCP qui permet à un agent de rédiger avec validation humaine, mais la pile PHP limite la reprise directe.

