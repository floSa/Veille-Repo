# OpenVK/openvk

> Social network CMS imitating the old VKontakte, to host yourself.

## The problem
Recreating an old-style social network, outside a proprietary platform, requires complete software.

## What it actually does
PHP application with presenters and models on a MySQL database.
Exposes a VK-compatible API and a service API.
`openvkctl` handles migrations; Redis brings real-time notifications.

## How it is wired
```mermaid
flowchart TD
  HT["htdocs/index.php"] --> ROUTES["Web/routes.yml"]
  ROUTES --> PRES["Web/Presenters"]
  PRES --> MOD["Web/Models"]
  VKAPI["VKAPI/Handlers"] --> MOD
  CLI["openvkctl"] --> INST["install/sqls"]
  MOD --> INST
```

## Trying it
```bash
git clone https://github.com/openvk/openvk /opt/openvk
cd /opt/openvk && composer install
./openvkctl upgrade
```

## Cost and gotchas
PHP 8.4, MySQL or MariaDB, 2 GB of RAM minimum. The default administrator account has the password `admin`: change it immediately.

## What it is not
It is neither a VK product nor a stable version: the README says the code is not stabilised.

## Alternatives
No alternative named in the README.

## For you
Skip: a nostalgia PHP social network, unrelated to your topics.
