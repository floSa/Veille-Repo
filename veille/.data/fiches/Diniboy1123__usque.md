---
schema: 1
depot: Diniboy1123/usque
source_readme_sha: c349ac54895ec6fc
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers, compte à créer]
cout: freemium
maturite: expérimental
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique]
verdict: surveiller
---

# Diniboy1123/usque

> **Client Cloudflare WARP** en mode MASQUE, réécrit en Go, pour tunnel ou proxy local.

## Le problème
Le client officiel WARP n'offre pas tous les modes voulus, comme un simple proxy sans droits root. On veut un tunnel léger et scriptable.

## Ce que ça fait vraiment
Enregistre un compte WARP, enrôle une clé, puis ouvre un tunnel Connect-IP (RFC 9484). L'expose en SOCKS5, proxy HTTP, proxies L4 TCP, interface TUN native ou redirection de ports. Des scripts peuvent être lancés à la connexion et à la déconnexion.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.go"] --> R["cmd/root.go"]
  R --> REG["cmd/register.go"]
  REG --> CF["api/cloudflare.go"]
  R --> S["cmd/socks.go"]
  S --> MQ["api/masque.go"]
  MQ --> T["api/tunnel.go"]
```

## Essayer
```bash
docker build -t usque:latest .
./usque register
./usque socks -b 127.0.0.1 -p 8080 -u myuser -w mypass
curl -x socks5://myuser:mypass@localhost:8080 https://cloudflare.com/cdn-cgi/trace
```

## Coût et pièges
Les proxies écoutent par défaut sur `0.0.0.0` sans authentification : lier à `127.0.0.1`. La configuration contient des secrets. La compilation demande Go 1.26.3 ou plus. Seul le binaire Linux amd64 a été testé.

## Ce que ce n'est pas
Pas un produit officiel Cloudflare. Pas une bibliothèque stable : l'auteur déconseille cet usage. Le trafic SOCKS5 et HTTP local n'est pas chiffré, et aucune route n'est posée en mode natif.

## Alternatives
Le client officiel WARP, cité dans le README, implémenté en Rust avec quiche.

## Pour toi
Surveiller : utile pour sortir un job de collecte par un proxy local, mais le projet se dit précoce et dépend d'un service tiers non garanti.

