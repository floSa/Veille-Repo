---
schema: 1
depot: linguo2625469/workbuddy2api-panel
source_readme_sha: cd49d5493b332aee
ecrite_le: 2026-12-19
nature: service
deploiement: docker
prerequis: [Docker, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# linguo2625469/workbuddy2api-panel

> Passerelle multi-comptes qui expose des comptes Tencent CodeBuddy en API compatible OpenAI, avec panneau web.

## Le problème
CodeBuddy n'offre pas d'API ouverte de type OpenAI, et gérer plusieurs comptes à la main (connexion, signature quotidienne, quotas) est fastidieux.

## Ce que ça fait vraiment
Un serveur Go qui renvoie `/v1/chat/completions` vers CodeBuddy en tournant sur un pool de comptes : refresh des jetons, refroidissement et coupe-circuit sur erreurs, session collante, signature et tâches planifiées, panneau d'administration. Il réécrit le prompt système et nettoie des empreintes dans les requêtes pour éviter les blocages amont.

## Comment c'est branché
```mermaid
flowchart LR
  CL["Client OpenAI"] --> H["HTTP Handler :7863"]
  H --> P["Pool de comptes"]
  H --> S["Session collante"]
  T["Planificateur"] --> P
  P --> AUTH[("auths/*.json")]
  P --> U["Client amont"]
  U --> CB["CodeBuddy (copilot.tencent.com)"]
```

## Essayer
```bash
mkdir -p auths data && cp config.example.json config.json
docker run -d --name workbuddy2api -p 7863:7863 -e TZ=Asia/Shanghai \
  -v ./auths:/app/auths -v ./data:/app/data -v ./config.json:/app/config.json \
  ghcr.io/linguo2625469/workbuddy2api-panel:latest
curl -s http://localhost:7863/healthz
```

## Coût et pièges
Projet déclaré arrêté depuis le 2026-10-21 : plus de mises à jour ni de suivi. Les jetons sont stockés en clair dans `auths/`. Risque de blocage des comptes par l'amont, à ta charge. L'auteur précise que le code est en partie écrit avec des agents IA.

## Ce que ce n'est pas
Pas un produit officiel ni destiné à la revente : le README interdit les comptes en masse et les accès vendus. Le README est en chinois.

## Alternatives
Aucune alternative nommée dans le README ; le dépôt amont Sliverkiss/workbuddy2api est supprimé.

## Pour toi
À ignorer : projet abandonné, fragile face aux restrictions amont et à risque pour tes comptes, sans intérêt pour un profil data, IA ou MLOps.

