---
schema: 1
depot: usemoss/moss
source_readme_sha: ea2a41ecaed32f18
ecrite_le: 2026-12-19
nature: service
deploiement: SaaS
prerequis: [compte à créer, clé d'API]
cout: payant
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# usemoss/moss

> API d'inférence LLM hébergée à faible latence avec recherche intégrée, pour agents vocaux et temps réel.

## Le problème
Les agents vocaux ont besoin d'un premier jeton très rapide et de données à jour, ce que l'enchaînement recherche puis modèle ralentit.

## Ce que ça fait vraiment
Le dépôt contient les clients (Python, Node, Elixir, Swift), des recettes et des intégrations (LiveKit, Pipecat, Vapi, LangChain, Vercel AI SDK), pas la passerelle ni les modèles. Un appel sur `moss/fastlane-1` peut nommer des index que Moss interroge avant que le modèle réponde. Compatible avec un client OpenAI en changeant l'URL et la clé.

## Comment c'est branché
```mermaid
flowchart LR
  C["SDK Moss ou client OpenAI"] --> GW["Moss Inference (hébergé)"]
  GW --> IDX["Index nommés dans indexes"]
  IDX --> GW
  GW --> MOD["moss/fastlane-1"]
  MOD --> OUT["Réponse ou appels d'outils"]
```

## Essayer
```bash
export MOSS_PROJECT_ID="your-project-id"
export MOSS_PROJECT_KEY="your-project-key"
curl --fail-with-body -sS https://inference.moss.dev/v1/responses \
  -H "Authorization: Bearer ${MOSS_PROJECT_ID}:${MOSS_PROJECT_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model":"moss/fastlane-1","input":"Reply with the word ready."}'
```

## Coût et pièges
Appels facturés sur les crédits du projet (tarifs sur leur site). La licence BSD-2 ne couvre que les clients, pas le service. Classement CALLM cité (premier sur 31, 242 ms) : mesure du benchmark tiers, pas vérifiée ici.

## Ce que ce n'est pas
Pas un moteur auto-hébergeable : la passerelle et les modèles ne sont pas dans le dépôt.

## Alternatives
Tell-1 (Retell AI) et Claude Haiku 5.5 : seconds et troisième du classement cité, à préférer selon ton fournisseur existant.

## Pour toi
À surveiller : intéressant pour un agent vocal à budget de latence serré, au prix d'un fournisseur unique et d'une facturation à l'appel.

