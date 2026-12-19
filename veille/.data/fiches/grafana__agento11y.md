---
schema: 1
depot: grafana/agento11y
source_readme_sha: fdd63c2eb2b6adf9
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: pip
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: adopter
---

# grafana/agento11y

> SDK et plug-ins Grafana pour observer les agents que tu construis et tes agents de code.

## Le problème
Sans télémétrie, impossible de suivre coût, jetons, outils et dérives des agents, ni de rejouer une conversation.

## Ce que ça fait vraiment
Fournit des SDK (Go, Python, JS, .NET, Java) et des adaptateurs (OpenAI, Anthropic, Gemini, LangChain, LlamaIndex et d'autres) qui envoient générations, outils et traces vers Grafana Agent Observability. Un lanceur `agento11y` capte aussi les sessions de Claude Code, Codex, Copilot CLI et d'autres. Des garde-fous peuvent refuser ou expurger une requête avant l'appel au modèle.

## Comment c'est branché
```mermaid
flowchart LR
    A["Application ou agent de code"] --> B["SDK agento11y"]
    B --> C["Export de générations"]
    B --> D["Traces et métriques OTel"]
    C --> E["Grafana Cloud : Agent Observability"]
    D --> E
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```sh
curl -fsSL https://raw.githubusercontent.com/grafana/agento11y/main/plugins/agento11y/scripts/install.sh | sh
agento11y login
agento11y codex
```

## Coût et pièges
Il faut une pile Grafana Cloud et un jeton avec les portées d'écriture. Les SDK envoient par défaut les messages complets (sans le contenu des outils) ; les plug-ins d'agents de code n'envoient que des métadonnées. 171 issues ouvertes.

## Ce que ce n'est pas
Pas un cadre d'agents ni un outil d'évaluation autonome : c'est le côté client d'un service hébergé. Hermes demande un plug-in Python séparé.

## Alternatives
Aucune alternative nommée dans le README (la voie OpenTelemetry directe y est décrite).

## Pour toi
À adopter : si tu suis des agents en production, c'est un moyen établi de voir coût, outils et régressions, porté par une entreprise active.

