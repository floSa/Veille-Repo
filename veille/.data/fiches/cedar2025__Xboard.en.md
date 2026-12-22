# cedar2025/Xboard

> **Proxy subscription management panel**, for server operators selling access.

## The problem
Managing users, plans, payments and nodes of a subscription service by hand is unmanageable.

## What it actually does
Laravel application: sign-up, plans, orders, plugin-based payments, tickets, traffic statistics, protocol export and exchanges with node agents.

## How it is wired
```mermaid
flowchart TD
  C["ClientController.php"] --> US["UserService.php"]
  C --> SS["ServerService.php"]
  O["OrderController.php"] --> PS["PaymentService.php"]
  N["NodeWorker.php"] --> SS
  P["PluginManager.php"] --> H["HookManager.php"]
```

## Trying it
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

## Cost and gotchas
PHP 8.2.35 or higher. Light maintenance, few new features. Back up the database before updating.

## What it is not
Not a proxy server: it administers nodes. The author intends it for learning and leaves responsibility for use to the user.

## Alternatives
- v2board: the original project, with migration guides.

## For you
Skip: commercial management of proxy access, outside your field and legally delicate.
