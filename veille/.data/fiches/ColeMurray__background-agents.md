---
schema: 1
depot: ColeMurray/background-agents
source_readme_sha: 786769f439ce3889
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [clé d'API, compte à créer, service tiers]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# ColeMurray/background-agents

> Système auto-hébergé d'agents de code en arrière-plan, pour une équipe d'une même organisation.

## Le problème
Un agent local monopolise le poste et ne se partage pas entre collègues.

## Ce que ça fait vraiment
Exécute chaque session dans un bac à sable avec Node, Python, git et navigateur.
Se pilote par web, Slack, GitHub, Linear, webhooks ou tâches planifiées, et ouvre des PR.
Plan de contrôle sur Cloudflare, bacs à sable chez Modal, Daytona, E2B ou autres.
Permet sessions multi-dépôts, collaboration à plusieurs et sous-agents parallèles.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["packages/web"] --> CP["control-plane"]
  CP --> SB["sandbox-runtime"]
  CP --> D1["terraform/d1"]
  CP --> SH["shared"]
  TF["terraform/environments"] --> CP
```

## Essayer
Aucune commande d'installation dans le README, qui renvoie à `docs/SETUP_GUIDE.md`.

## Coût et pièges
Factures Cloudflare, fournisseur de bac à sable et modèle (clé ou abonnement).
Les identifiants git sont mis en cache sur disque et les instantanés peuvent les conserver.

## Ce que ce n'est pas
Pas multi-locataire : tous les utilisateurs doivent être de confiance.
Le cloisonnement par équipe est par défaut en mode `shadow`, donc non appliqué.

## Alternatives
Ramp Inspect est l'inspiration citée, mais ce n'est pas un dépôt à installer.

## Pour toi
À suivre de près pour outiller une équipe avec des agents, après revue sérieuse de la sécurité.

