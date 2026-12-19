---
schema: 1
depot: misakano7545/workbuddy2api-panel
source_readme_sha: 48f5f6b42646258d
ecrite_le: 2026-12-19
nature: service
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# misakano7545/workbuddy2api-panel

> Passerelle auto-hébergée qui expose des comptes Tencent CodeBuddy comme API compatible OpenAI.

## Le problème
CodeBuddy n'offre pas d'API ouverte au format OpenAI ; utiliser plusieurs comptes demande de les gérer à la main.

## Ce que ça fait vraiment
Reverse-proxy avec routes `/v1/chat/completions`, `/v1/responses` et `/v1/messages`, pool de comptes, bascule en cas d'échec, disjoncteurs, affinité de session, console web, images, vidéos et un point MCP. Il automatise aussi les tâches de croissance pour gagner des crédits, avec des empreintes de client imitées.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Client OpenAI / Anthropic"] --> B["Passerelle Go"]
  B --> C["Pool de comptes + proxys"]
  C --> D["CodeBuddy (copilot.tencent.com)"]
  B --> E["Panel web"]
  B --> F["POST /mcp"]
```

## Essayer
```bash
curl -s http://127.0.0.1:7863/v1/images/generations \
  -H "Authorization: Bearer $WB2API_KEY" -H 'Content-Type: application/json' \
  -d '{"prompt":"一只戴礼帽的柴犬，像素风","size":"1024x1024"}'
```

## Coût et pièges
Passerelle non officielle : risque de blocage de compte à ta charge, usage réservé à tes propres comptes. Le dépôt source d'origine a été supprimé, le parent a cessé la maintenance, et l'auteur prévient d'un possible arrêt. Un pipeline AutoBot est en développement. README fourni tronqué.

## Ce que ce n'est pas
Pas un service officiel Tencent ni une offre de revente de quota. Les fonctions de simulation d'empreinte et de crédits automatiques sont à haut risque côté conditions d'usage.

## Alternatives
Sliverkiss/workbuddy2api (supprimé), linguo2625469/workbuddy2api-panel (arrêté) et HanawaBanana/workbuddy2api, cités dans le README.

## Pour toi
À ignorer : dépend d'un accès non officiel qui peut être coupé à tout moment, avec une chaîne de forks sans garantie, et un risque de conformité pour ton compte.

