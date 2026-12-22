---
schema: 1
depot: wgtunnel/android
source_readme_sha: e50ecd5fc994a516
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# wgtunnel/android

> **Client Android alternatif pour WireGuard et AmneziaWG, avec tunnels automatiques.**

## Le problème
Le client WireGuard officiel n'active pas seul les tunnels et manque de coupe-circuit avancé.

## Ce que ça fait vraiment
Activation automatique selon le réseau actif, surveillance des handshakes et split tunneling.
Mode Lockdown qui bloque le trafic si le tunnel tombe, et proxy local SOCKS5 ou HTTP.
DNS séparé et chiffré, détection des changements d'IP, pilotage par intents (Tasker), support Android TV.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> NM["networkmonitor"]
  APP --> LC["logcatter"]
  APP --> PI["pinger"]
  APP --> SCH["app/schemas"]
  LV["gradle/libs.versions.toml"] --> APP
  FL["fastlane/Fastfile"] --> APP
```

## Essayer
```bash
git clone https://github.com/wgtunnel/android
cd android
./gradlew assembleDebug
```

## Coût et pièges
Il faut ton propre serveur WireGuard ou AmneziaWG.
La compilation complète avec le dépôt core demande JDK 21, le NDK Android et une chaîne C.

## Ce que ce n'est pas
Pas un service VPN : aucun serveur n'est fourni. C'est un client indépendant, pas l'application officielle.

## Alternatives
- Client Android officiel WireGuard : plus sobre, il a inspiré celui-ci.

## Pour toi
Utile si tu accèdes à un homelab ou à des ressources d'entraînement par VPN mobile, sans portée métier directe.

