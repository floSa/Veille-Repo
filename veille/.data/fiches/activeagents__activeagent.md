---
schema: 1
depot: activeagents/activeagent
source_readme_sha: 1c74920f1b07472c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: [télémétrie]
verdict: surveiller
---

# activeagents/activeagent

> **Cadre** d'agents IA pour Ruby on Rails, où un agent se programme comme un contrôleur.

## Le problème
Rails n'a pas de convention pour les appels aux modèles : prompts, outils et traces s'éparpillent.

## Ce que ça fait vraiment
Agents à actions avec gabarits ERB, outils, sortie structurée et flux via ActionCable.
Fournisseurs OpenAI, Anthropic, Ollama, DeepSeek, RubyLLM et autres ; délégation à des sous-agents avec budgets.
Gem `actionagent` séparée : traces, coûts, évaluations, seuil de réussite en CI.

## Comment c'est branché
```mermaid
flowchart TD
  GEN["lib/generators"] --> BASE["lib/active_agent/base.rb"]
  BASE --> PROV["providers"]
  CLI["exe/activeagent"] --> PROV
  PROV --> DASH["actionagent/app"]
  PROV --> SIDE["browser-sidecar"]
```

## Essayer
```bash
bundle add activeagent
bundle add anthropic
rails generate active_agent:install
rails generate active_agent:agent TravelAgent search book confirm
```

## Coût et pièges
Clé du fournisseur à ta charge, Rails requis (Ollama évite la clé). La plateforme hébergée est payante après un essai limité. La télémétrie s'active dans la configuration.

## Ce que ce n'est pas
Pas une bibliothèque Python ni un agent prêt à l'emploi.
Le tableau de bord n'est pas inclus dans la gem de base.

## Alternatives
- RubyLLM : API unifiée pour plus de 15 fournisseurs, ici utilisable comme fournisseur.

## Pour toi
À surveiller pour ses évaluations en CI et ses budgets de sous-agents, mais inutile à adopter hors d'une application Rails.

