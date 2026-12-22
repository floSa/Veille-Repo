---
schema: 1
depot: traycerai/traycer
source_readme_sha: 40f28e9bd755fc0f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [télémétrie, dépend d'un SaaS]
verdict: surveiller
---

# traycerai/traycer

> **Application d'orchestration** d'agents de code en parallèle, pour équipes utilisant plusieurs abonnements IA.

## Le problème
Jongler entre Claude Code, Codex ou Cursor fait perdre le contexte à chaque changement. Faire relire un agent par un autre se fait à la main.

## Ce que ça fait vraiment
On branche ses abonnements existants ou l'inférence de Traycer, et on lance plusieurs agents.
Le contexte est partagé quand on change de modèle, et les agents peuvent s'écrire entre eux.
Des tableaux partagés, des tickets et une synchronisation entre appareils servent au travail d'équipe.

## Comment c'est branché
```mermaid
flowchart TD
  D["clients/desktop"] --> G["clients/gui-app"]
  G --> S["clients/shared"]
  M["clients/mobile"] --> S
  C["clients/traycer-cli"] --> S
  S --> P["protocol/src"]
  SN["protocol/scripts"] --> P
  NX["nx.json"] --> G
```

## Essayer
Aucune commande documentée dans le README : on télécharge l'installeur (.dmg, .AppImage, .deb, .rpm ou .exe).

## Coût et pièges
Les abonnements des fournisseurs restent à ta charge. Le mode confidentialité n'est activé par défaut que pour les offres Team ; désactivé, les prompts peuvent être journalisés. Sentry et PostHog peuvent être actifs.

## Ce que ce n'est pas
Pas un modèle ni un agent de code à lui seul. La capacité d'un agent à lire ou écrire à un autre dépend de l'hôte et de l'environnement. La licence MIT du dépôt ne dit pas que les services hébergés sont libres.

## Alternatives
Aucun orchestrateur alternatif nommé dans le README ; seuls les agents compatibles sont listés.

## Pour toi
À surveiller si tu enchaînes plusieurs agents de code : l'idée de contexte partagé mérite un essai, après réglage de la confidentialité.

