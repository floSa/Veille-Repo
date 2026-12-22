---
schema: 1
depot: throneproj/Throne
source_readme_sha: 53e355be1a59caba
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# throneproj/Throne

> **Client proxy de bureau multiplateforme en Qt, propulsé par sing-box, avec profils et abonnements.**

## Le problème
Configurer sing-box à la main, avec ses profils, abonnements et règles de routage, est fastidieux.

## Ce que ça fait vraiment
Gère profils et abonnements et route le trafic selon des règles.
Fonctionne en proxy système ou en VPN Tun, ou sans interface (service ou conteneur) avec `thronectl`.
Lit les liens de partage, les JSON sing-box et le format v2rayN, avec un support limité de Shadowsocks et Clash.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.cpp"] --> UI["src/ui"]
  UI --> CFG["src/configs"]
  CFG --> DB["src/database SQLite"]
  CFG --> PROTO["libcore.proto"]
  PROTO --> CORE["core/main.go"]
  CORE --> INT["core/internal sing-box"]
```

## Essayer
```bash
brew install --cask throneproj/tap/throne
```

## Coût et pièges
Gratuit sous GPL-3.0, mais il faut disposer soi-même d'un serveur ou d'un abonnement proxy.
Sur macOS, l'application n'est pas signée : retirer la quarantaine et la placer dans `/Applications`.

## Ce que ce n'est pas
Pas un fournisseur de proxy ni de VPN : seulement un client.
Le mode Tun demande une élévation de privilèges.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf besoin personnel de proxy : sans rapport avec la data ou le MLOps.

