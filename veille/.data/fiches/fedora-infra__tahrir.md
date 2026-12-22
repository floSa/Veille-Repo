---
schema: 1
depot: fedora-infra/tahrir
source_readme_sha: 5a0d474534acf197
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# fedora-infra/tahrir

> **Application Flask** du projet Fedora pour émettre des badges numériques Open Badges.

## Le problème
Reconnaître les contributions d'une communauté demande un émetteur de badges vérifiables.

## Ce que ça fait vraiment
Vues et API Flask qui lisent et écrivent la base et envoient des notifications.
Frontal React avec authentification OIDC.
Ansible déploie l'environnement de développement.

## Comment c'est branché
```mermaid
flowchart TD
F["frontend React"] --> EP["tahrir/endpoints"]
APP["tahrir/app.py"] --> V["tahrir/views"]
APP --> EP
EP --> DB["database.py"]
EP --> N["notifications.py"]
AN["devel/ansible"] --> APP
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation.

## Coût et pièges
Fournisseur OIDC et base de données à prévoir.
Licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas un service clé en main générique : il est taillé pour Fedora.
README très succinct.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf besoin de gamifier une communauté, hors du champ data et MLOps.

