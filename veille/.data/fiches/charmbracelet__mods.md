---
schema: 1
depot: charmbracelet/mods
source_readme_sha: 58f7bd23cdb345af
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: [archivé]
verdict: ignorer
---

# charmbracelet/mods

> **Outil en ligne de commande** qui envoie la sortie d'un programme à un LLM.

## Le problème
Interroger un modèle sur une sortie de commande impose sinon des copier-coller.

## Ce que ça fait vraiment
Lit l'entrée standard, ajoute le prompt et affiche la réponse, éventuellement en Markdown.
Compatible avec les points d'accès de type OpenAI, LocalAI, Cohere, Groq, Gemini.
Conversations enregistrées localement, rôles personnalisés, serveurs MCP.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.go"] --> M["mods.go"]
  M --> OA["internal/openai"]
  M --> AN["internal/anthropic"]
  OA --> STR["internal/stream"]
  M --> CACHE["internal/cache"]
  CACHE --> DB["db.go"]
  M --> MCP["mcp.go"]
```

## Essayer
```bash
brew install charmbracelet/tap/mods
mods --role shell list files in the current directory
```

## Coût et pièges
Clé d'API à ta charge, sauf modèle local. Projet arrêté le 9 mars 2026.

## Ce que ce n'est pas
Plus maintenu : aucun correctif à attendre.

## Alternatives
Crush : le successeur désigné, via `crush run`.

## Pour toi
Ne pas adopter un outil archivé ; regarder Crush pour le même usage en pipeline.

