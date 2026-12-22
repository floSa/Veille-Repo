---
schema: 1
depot: code3-dev/ProxyCloud
source_readme_sha: 0fdc081946c4baeb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# code3-dev/ProxyCloud

> **Client** VPN et proxy V2Ray et MTProto en Flutter, pour contourner des restrictions réseau.

## Le problème
Utiliser des serveurs V2Ray ou des proxys Telegram demande un client capable de gérer les abonnements.

## Ce que ça fait vraiment
Importe des abonnements, teste le ping, choisit un serveur et lance le tunnel Xray.
Tunnel par application, DNS personnalisé, proxys MTProto pour Telegram.
Android, Windows, macOS et Linux.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> SCR["screens"]
  SCR --> PROV["v2ray_provider.dart"]
  PROV --> SVC["v2ray_service"]
  SVC --> DART["flutter_v2ray.dart"]
  DART --> URL["lib/url"]
  DART --> JAVA["V2rayVPNService.java"]
```

## Essayer
```bash
git clone https://github.com/code3-dev/ProxyCloud.git
cd ProxyCloud
flutter pub get
flutter run
```

## Coût et pièges
Gratuit, mais les serveurs proviennent de tiers dont rien ne garantit la fiabilité : ton trafic les traverse. Légalité selon le pays.

## Ce que ce n'est pas
Pas un fournisseur VPN garanti : les formules de sécurité du README ne sont pas étayées.
Aucun audit annoncé.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer : faire transiter des données professionnelles par des serveurs inconnus est un risque sans bénéfice pour ton travail.

