---
schema: 1
depot: cbh123/replicate-elixir
source_readme_sha: 356061e5d8623bf0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API, compte à créer]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS, dernier commit ancien]
verdict: ignorer
---

# cbh123/replicate-elixir

> **Client Elixir de l'API Replicate** pour lancer des modèles hébergés depuis son code.

## Le problème
Appeler l'API HTTP de Replicate à la main oblige à gérer prédictions, attente et pagination soi-même.

## Ce que ça fait vraiment
Exécute un modèle en synchrone ou en arrière-plan, avec webhook, annulation et attente. Couvre modèles, versions, déploiements et pagination. Un client mock permet de tester sans appeler l'API.

## Comment c'est branché
```mermaid
flowchart TD
  API["lib/replicate.ex"] --> PRED["predictions.ex"]
  API --> MOD["models.ex"]
  PRED --> CLI["client.ex"]
  MOD --> CLI
  DEP["deployments.ex"] --> CLI
  CLI --> BEH["client/behaviour.ex"]
  MOCK["mock_client.ex"] --> BEH
```

## Essayer
```bash
export REPLICATE_API_TOKEN=<your token>
```
Puis ajouter `{:replicate, "~> 1.3.0"}` dans `mix.exs`.

## Coût et pièges
L'usage de l'API est facturé sur ton compte Replicate. Ne pas écrire le jeton dans le code.

## Ce que ce n'est pas
Ce n'est pas un moteur d'inférence : tout s'exécute chez Replicate. Le dernier push remonte à mars 2025.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf application Elixir : en Python, tu passerais par le client officiel de Replicate.

