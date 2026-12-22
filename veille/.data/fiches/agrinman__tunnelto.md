---
schema: 1
depot: agrinman/tunnelto
source_readme_sha: 661391bd98e1f98c
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [service tiers]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée, dépend d'un SaaS, matière insuffisante]
verdict: ignorer
---

# agrinman/tunnelto

> **Un service qui expose un serveur local** par une URL HTTPS publique, pour développeurs.

## Le problème
Recevoir des webhooks ou montrer une démo locale demande une adresse publique.

## Ce que ça fait vraiment
Le code de ce dépôt a été retiré : il ne reste que le README, qui renvoie à tunnelto.dev.
Le service annonce HTTPS, WebSocket, sous-domaines, inspecteur de requêtes et serveur MCP.
Rien de cela n'est vérifiable dans le dépôt.

## Comment c'est branché
Schéma simplifié d'après la fiche, le dépôt ne contenant que le README.
```mermaid
flowchart TD
  local["serveur local :8000"] --> cli["tunnelto"]
  cli --> svc["tunnelto.dev"]
  svc --> url["URL HTTPS publique"]
  url --> hook["webhooks"]
  readme["README.md"] --> svc
```

## Essayer
```bash
curl -sL https://tunnelto.dev/install.sh | sh
tunnelto --port 8000
```

## Coût et pièges
Les tarifs ne sont pas documentés ici. Le trafic passe par un tiers, et l'installation exécute un script distant.

## Ce que ce n'est pas
Ce n'est plus un projet open source auditable : l'ancien code est retiré.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : dépôt vidé et service fermé, inacceptable pour exposer un modèle ou des données.

