---
schema: 1
depot: shadowsocks/shadowsocks-android
source_readme_sha: 9d93a208e2b47061
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# shadowsocks/shadowsocks-android

> **Client Android** du protocole de proxy chiffré Shadowsocks, pour mobile, TV et Chrome OS.

## Le problème
Acheminer le trafic d'un appareil Android via un serveur Shadowsocks demande un client dédié.

## Ce que ça fait vraiment
D'après le code : un service VPN ou proxy, une base de profils et un système de plugins.
S'appuie sur shadowsocks-rust et des composants natifs.

## Comment c'est branché
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> B["BaseService.kt"]
  B --> V["VpnService.kt"]
  B --> P["ProfileManager.kt"]
  B --> PL["PluginManager.kt"]
  B --> PI["ProxyInstance.kt"]
  PI --> R["shadowsocks-rust"]
```

## Essayer
```bash
rustup target add armv7-linux-androideabi aarch64-linux-android i686-linux-android x86_64-linux-android
git submodule update --init --recursive
```

## Coût et pièges
Compiler demande JDK 11+, SDK et NDK Android et Rust. Un serveur Shadowsocks est à fournir. L'usage d'un proxy peut être encadré par la loi locale.

## Ce que ce n'est pas
Pas un service VPN : aucun serveur n'est fourni. Le README ne documente que la compilation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : utilitaire réseau mobile sans rapport avec la data ou le MLOps.

