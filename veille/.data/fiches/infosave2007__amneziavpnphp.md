---
schema: 1
depot: infosave2007/amneziavpnphp
source_readme_sha: 115b475f3cf58ad0
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# infosave2007/amneziavpnphp

> **Panneau web PHP** pour déployer et administrer des serveurs VPN AmneziaWG et autres.

## Le problème
Gérer à la main des serveurs VPN, leurs clients, quotas et expirations devient vite fastidieux.

## Ce que ça fait vraiment
Il installe des protocoles par SSH, crée des clients avec QR code, applique expirations et limites de trafic et sauvegarde les serveurs. Il importe wg-easy ou 3x-ui et expose une API REST avec jetons. Un assistant IA optionnel passe par OpenRouter.

## Comment c'est branché
```mermaid
flowchart TD
  index["public/index.php"] --> router["Router.php"]
  router --> ctrl["ProtocolManagementController.php"]
  ctrl --> proto["ProtocolService.php"]
  proto --> ssh["Ssh.php"]
  server["VpnServer.php"] --> ssh
  cron["check_traffic_limits.php"] --> client["VpnClient.php"]
```

## Essayer
```bash
git clone https://github.com/infosave2007/amneziavpnphp.git
cd amneziavpnphp
cp .env.example .env
docker compose up -d
docker compose exec web composer install
```

## Coût et pièges
Changer les identifiants par défaut et `JWT_SECRET` avant toute exposition : le panneau détient des accès SSH aux serveurs. L'assistant IA demande une clé OpenRouter.

## Ce que ce n'est pas
Ce n'est pas un fournisseur VPN : les serveurs et leur conformité légale sont à ta charge.

## Alternatives
Aucune comparée ; le README cite wg-easy et 3x-ui comme sources d'import.

## Pour toi
À ignorer : administration réseau hors champ data, avec un panneau sensible à durcir.

