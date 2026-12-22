---
schema: 1
depot: xchacha20-poly1305/husi
source_readme_sha: 3dac5370b06276d5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# xchacha20-poly1305/husi

> **Client proxy** multiplateforme à interface Compose, pour Android et bureau.

## Le problème
Configurer à la main des protocoles de proxy variés sur plusieurs systèmes est fastidieux.

## Ce que ça fait vraiment
Interface Kotlin pilotant un noyau Go séparé via gRPC sur le bureau, avec démon pour le mode TUN et greffons (hysteria2, juicity, mieru, shadowquic). Fournit paquets Linux, macOS, Windows et Android, dont des formats sans droits root.

## Comment c'est branché
```mermaid
flowchart TD
  A["composeApp/src"] --> B["proto gRPC"]
  B --> C["libcore/daemonhost"]
  C --> D["libcore"]
  D --> E["plugin/api"]
  E --> F["plugin/hysteria2"]
  G["launcher/main.zig"] --> A
```

## Essayer
```bash
git clone https://github.com/xchacha20-poly1305/husi.git --depth=1
cd husi/
./run lib source
make core_desktop
make desktop
```

## Coût et pièges
Serveur proxy à fournir toi-même. Java 21 pour le bureau, compilation exigeante (JDK, NDK, Zig, correctifs Go). Données GeoIP soumises à la licence MaxMind.

## Ce que ce n'est pas
Pas un VPN clé en main ; l'auteur le qualifie de non professionnel. Signature Windows auto-émise.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : outil de réseau personnel, sans apport pour la data.

