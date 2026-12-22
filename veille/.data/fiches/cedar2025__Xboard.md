---
schema: 1
depot: cedar2025/Xboard
source_readme_sha: cb8e41dc1bcea126
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# cedar2025/Xboard

> **Panneau de gestion d'abonnements** proxy, pour opérateurs de serveurs vendant des accès.

## Le problème
Gérer à la main utilisateurs, forfaits, paiements et nœuds d'un service d'abonnement est ingérable.

## Ce que ça fait vraiment
Application Laravel : inscription, forfaits, commandes, paiements par plugins, tickets, statistiques de trafic, export de protocoles et échanges avec des agents de nœuds.

## Comment c'est branché
```mermaid
flowchart TD
  C["ClientController.php"] --> US["UserService.php"]
  C --> SS["ServerService.php"]
  O["OrderController.php"] --> PS["PaymentService.php"]
  N["NodeWorker.php"] --> SS
  P["PluginManager.php"] --> H["HookManager.php"]
```

## Essayer
```bash
git clone -b compose --depth 1 https://github.com/cedar2025/Xboard && \
cd Xboard && \
docker compose run -it --rm \
    -e ENABLE_SQLITE=true \
    -e ENABLE_REDIS=true \
    -e ADMIN_ACCOUNT=admin@demo.com \
    xboard php artisan xboard:install && \
docker compose up -d
```

## Coût et pièges
PHP 8.2.35 ou plus. Maintenance allégée, peu de nouvelles fonctions. Sauvegarder la base avant mise à jour.

## Ce que ce n'est pas
Pas un serveur proxy : il administre des nœuds. L'auteur le destine à l'apprentissage et laisse la responsabilité d'usage à l'utilisateur.

## Alternatives
- v2board : projet d'origine, avec guides de migration.

## Pour toi
Ignorer : gestion commerciale d'accès proxy, hors de ton métier et juridiquement délicate.

