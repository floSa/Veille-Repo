---
schema: 1
depot: rana-gmbh/NetFluss
source_readme_sha: 2803732913628286
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# rana-gmbh/NetFluss

> **Moniteur réseau** dans la barre de menus macOS, avec débits, statistiques, VPN et test de vitesse.

## Le problème
macOS n'affiche pas en permanence les débits ni les applications qui consomment la connexion. Il faut jongler entre plusieurs utilitaires.

## Ce que ça fait vraiment
Affiche les débits montant et descendant, les cartes d'interfaces et un historique jusqu'à un an.
La fenêtre Network Slice classe hôtes, services et applications via `netstat`, sans capture de paquets.
Intègre un client VPN (OpenVPN, WireGuard, IKEv2) et lit la bande passante de routeurs Fritz!Box, UniFi, OpenWRT et OPNsense.
L'arborescence montre aussi une application Windows dans `windows/`.

## Comment c'est branché
```mermaid
flowchart TD
  App["Netfluss.swift"] --> UI["StatusBarController.swift"]
  UI --> Mon["NetworkMonitor.swift"]
  Mon --> Cli["PrivilegedHelperManager.swift"]
  Cli --> Helper["NetflussPrivilegedHelper/main.swift"]
  UI --> VPN["VPNManager.swift"]
  UI --> Slice["NetworkSliceManager.swift"]
  UI --> Speed["SpeedTestManager.swift"]
```

## Essayer
```bash
brew tap rana-gmbh/netfluss
brew trust rana-gmbh/netfluss
brew install --cask netfluss
```

## Coût et pièges
Gratuit, macOS 13 minimum. Le DNS et la réinitialisation Ethernet passent par un assistant privilégié à approuver. L'IP externe est demandée à `ipwho.is`.

## Ce que ce n'est pas
Ni un pare-feu ni un analyseur de paquets. Le test de vitesse suit la route par défaut, sans choix d'interface. La compilation demande Swift 5.10 ou plus.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer pour le travail data : confort de poste macOS, utile seulement si tu surveilles tes transferts de jeux de données.

