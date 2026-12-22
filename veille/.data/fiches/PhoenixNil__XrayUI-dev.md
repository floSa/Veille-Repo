---
schema: 1
depot: PhoenixNil/XrayUI-dev
source_readme_sha: 78b55e8bce48018d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# PhoenixNil/XrayUI-dev

> **Client Windows** graphique pour le cœur Xray, destiné aux utilisateurs de proxy.

## Le problème
Le cœur Xray se configure par fichiers, ce qui est pénible à la main.
Gérer abonnements et règles de routage demande une interface.

## Ce que ça fait vraiment
Il gère Shadowsocks, VMess, VLESS, Trojan, Hysteria2, WireGuard et les chaînes de proxys.
Il propose mode TUN, import d'abonnements, règles geoip/geosite et démarrage automatique.
Un petit programme en Rust assure les mises à jour.

## Comment c'est branché
```mermaid
flowchart TD
  MW["MainWindow.xaml"] --> VMD["MainViewModel.cs"]
  VMD --> SUB["SubscriptionParser.cs"]
  SUB --> NL["NodeLinkParser.cs"]
  VMD --> XS["XrayService.cs"]
  XS --> CB["XrayConfigBuilder.cs"]
  VMD --> TUN["TunService.cs"]
```

## Essayer
```powershell
dotnet build -c Release -p:Platform=x64
dotnet publish -c Release -r win-x64 -p:Platform=x64
```

## Coût et pièges
Windows 10 1809 ou plus ; compiler exige Visual Studio et, pour publier, Rust.
Il faut fournir ses propres serveurs.

## Ce que ce n'est pas
Ce n'est pas un service VPN : aucun serveur n'est fourni.
La légalité de l'usage dépend du pays.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : client proxy de bureau, sans rôle dans un travail data ou MLOps.

