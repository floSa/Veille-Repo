---
schema: 1
depot: osTicket/osTicket
source_readme_sha: a991a329a842522a
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# osTicket/osTicket

> Système web de tickets de support en PHP, pour équipes d'assistance.

## Le problème
Les demandes arrivant par mail, téléphone et formulaires se perdent sans suivi commun.

## Ce que ça fait vraiment
Crée des tickets depuis le web, le mail ou le téléphone et les affecte à des agents.
Portail client, panneau agent `scp/`, API et tâches cron.
Interface traduisible.

## Comment c'est branché
```mermaid
flowchart TD
  U(("Client")) --> WS["index.php"]
  WS --> CI["include/client"]
  WS --> SI["scp/"]
  API["api/index.php"] --> BL["include/"]
  CI --> BL
  SI --> BL
  BL --> DB[("MySQL")]
```

## Essayer
```bash
git clone https://github.com/osTicket/osTicket
cd osTicket
php manage.php deploy --setup /var/www/htdocs/osticket/
```

## Coût et pièges
Gratuit, GPL-2.0, support commercial disponible. PHP 8.2 à 8.4, MySQL et Apache ou IIS ; 1 233 issues ouvertes.

## Ce que ce n'est pas
Pas un service hébergé par ce dépôt.
Pas un outil de supervision technique.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : helpdesk PHP, utile seulement si ton équipe doit en monter un.

