---
schema: 1
depot: rekryt/iplist
source_readme_sha: 5de7656244d7994c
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

# rekryt/iplist

> **Service de collecte** d'adresses IP et CIDR par domaine, pour configurer routeurs et VPN.

## Le problème
Les adresses derrière un domaine changent, et les règles de routage par IP deviennent vite périmées.

## Ce que ça fait vraiment
Serveur PHP asynchrone qui résout les domaines des fichiers `config`, interroge `whois` et `ipcalc`, puis sert les listes en JSON, texte, Mikrotik, sing-box, Keenetic, PAC et autres, avec exclusions et gabarits personnalisés.

## Comment c'est branché
```mermaid
flowchart TD
  A["config JSON"] --> B["Site.php"]
  B --> C["DNSHelper.php"]
  C --> D["CIDRStorage.php"]
  D --> E["IPListService.php"]
  E --> F["MikrotikController.php"]
  E --> G["SingboxController.php"]
```

## Essayer
```bash
git clone https://github.com/rekryt/iplist.git
cd iplist
cp .env.example .env
docker compose up -d
```

## Coût et pièges
Mémoire limitée à 1024M par défaut, écoute sur toutes les interfaces au port 8080 : protège-le. `sing-box` est requis pour le format `srs`. Documentation surtout en russe.

## Ce que ce n'est pas
Ni un VPN ni un pare-feu : il fournit des listes. Des CIDR larges peuvent englober des services non visés.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : outil d'administration réseau, sans rapport avec ton travail data sauf routage domestique.

