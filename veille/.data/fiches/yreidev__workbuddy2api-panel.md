---
schema: 1
depot: yreidev/workbuddy2api-panel
source_readme_sha: 822bc22e5adb58a3
ecrite_le: 2026-12-19
nature: service
deploiement: docker
prerequis: [Docker, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# yreidev/workbuddy2api-panel

> Passerelle auto-hébergée qui expose des comptes Tencent WorkBuddy comme API compatible OpenAI, avec panneau d'administration.

## Le problème
Les comptes WorkBuddy ne s'utilisent pas directement avec Claude Code, Codex ou les SDK OpenAI, et la gestion de plusieurs comptes est manuelle.

## Ce que ça fait vraiment
Regroupe plusieurs comptes dans un pool avec choix, refroidissement et bascule. Expose `/v1/chat/completions`, `/v1/messages` (Claude Code) et `/v1/responses` (Codex) avec routage de modèles. Gère un proxy par compte, des clés clients limitées, et réalise automatiquement signature quotidienne et tâches de points. Les requêtes imitent le client officiel.

## Comment c'est branché
```mermaid
flowchart LR
    A["Client : SDK, Claude Code, Codex"] --> B["Passerelle WorkBuddy2API"]
    B --> C["Pool de comptes"]
    B --> D["Tâches planifiées"]
    B --> E["Panneau web"]
    C --> F["WorkBuddy Chine"]
    C --> G["WorkBuddy international"]
```

## Essayer
```bash
mkdir -p workbuddy2api/auths workbuddy2api/data && cd workbuddy2api
docker run -d --name workbuddy2api --restart unless-stopped \
  --user "$(id -u):$(id -g)" -p 7863:7863 -e TZ=Asia/Shanghai \
  -v "$PWD/auths:/app/auths" -v "$PWD/data:/app/data" \
  ghcr.io/yreidev/workbuddy2api-panel:latest
```

## Coût et pièges
Il faut des comptes WorkBuddy. Les jetons sont stockés en clair dans `auths/`. Les interfaces amont sont non publiques : risque de blocage de compte ou de cassure à tout moment. Le README est en chinois. La licence est AGPL avec clauses d'attribution.

## Ce que ce n'est pas
Pas un service officiel ni un outil de revente : revendre l'accès ou ouvrir des comptes en masse est interdit par le projet et les conditions de la plateforme. Il contourne l'identification du client officiel.

## Alternatives
Le dépôt amont linguo2625469/workbuddy2api-panel (arrêté le 2026-10-21) et new-api, cités dans les crédits.

## Pour toi
À ignorer : dépend de comptes tiers dans une zone grise des conditions d'utilisation, sans valeur durable pour un profil data, IA ou MLOps.

