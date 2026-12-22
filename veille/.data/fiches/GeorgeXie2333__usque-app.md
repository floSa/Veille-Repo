---
schema: 1
depot: GeorgeXie2333/usque-app
source_readme_sha: ba7799be2beb9f4a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# GeorgeXie2333/usque-app

> **Client** non officiel des services Cloudflare WARP, avec VPN et proxys, pour ordinateur et Android.

## Le problème
Se connecter à WARP sans le client officiel, avec routage fin, proxys locaux ou sortie chaînée, demande d'assembler plusieurs outils.

## Ce que ça fait vraiment
Interface Flutter et moteur Rust parlant MASQUE en HTTP/3 avec repli HTTP/2. Offre VPN système, proxy SOCKS5 et HTTP sur une même connexion. Permet de chaîner une sortie OpenVPN, WireGuard ou proxy, de définir des règles DIRECT, REJECT ou PROXY et du DNS chiffré. Diagnostics locaux sans télémétrie.

## Comment c'est branché
```mermaid
flowchart TD
  GUI["apps/usque_gui"] --> AG["crates/usque-agent"]
  GUI --> AND["crates/usque-android"]
  AG --> ENG["crates/usque-engine"]
  AND --> ENG
  ENG --> TRA["crates/usque-transport MASQUE"]
  ENG --> CORE["crates/usque-core"]
  TRA --> CORE
```

## Essayer
Aucune commande documentée : télécharger le paquet depuis les Releases GitHub, vérifier son SHA-256, puis enregistrer un compte WARP dans l'application.

## Coût et pièges
WARP gratuit, WARP+ avec licence. Certificats auto-signés (macOS non notarié), et les migrations de configuration ne sont pas réversibles.

## Ce que ce n'est pas
Ni affilié ni approuvé par Cloudflare. Pas d'agrégation de bande passante, et le Kill Switch Android ne protège pas si le processus VPN meurt.

## Alternatives
usque : l'outil en ligne de commande amont, dont le `config.json` est compatible.

## Pour toi
À ignorer : c'est un client réseau personnel, sans rapport avec la data ou le MLOps, et dépendant d'un service tiers non partenaire.

