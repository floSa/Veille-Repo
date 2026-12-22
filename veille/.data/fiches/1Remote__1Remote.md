---
schema: 1
depot: 1Remote/1Remote
source_readme_sha: d48f72b16084edac
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# 1Remote/1Remote

> **Gestionnaire de sessions distantes** et lanceur pour Windows, réunissant RDP, SSH, VNC et SFTP.

## Le problème
Les connexions se dispersent entre plusieurs clients et fichiers de configuration.
Retrouver la bonne machine prend du temps.

## Ce que ça fait vraiment
Gère RDP, SSH, VNC, Telnet, (S)FTP, RemoteApp et NoMachine depuis une seule interface.
Lanceur par Alt+M, onglets détachables, tags, icônes et scripts de connexion.
Importe depuis mRemoteNG et permet de remplacer les runners internes par vos outils.
Version portable à décompresser.

## Comment c'est branché
```mermaid
flowchart TD
  BS["Bootstrapper.cs"] --> MW["MainWindowViewModel.cs"]
  MW --> DS["DataSourceService.cs"]
  DS --> DB["DapperDataBase.cs"]
  MW --> SC["SessionControlService.cs"]
  SC --> RN["Runner.cs"]
  SC --> TW["TabWindowViewModel.cs"]
```

## Essayer
Aucune commande documentée : télécharger la version et la décompresser.

## Coût et pièges
Gratuit, GPL-3.0. Application WPF, donc Windows.
Les identifiants sont stockés par l'application : le README ne précise pas leur protection.

## Ce que ce n'est pas
Ce n'est pas un serveur de bureau à distance ni un bastion d'équipe.
Pas de version Linux ou macOS documentée.

## Alternatives
mRemoteNG : outil dont 1Remote sait importer les connexions.

## Pour toi
À ignorer sauf si tu administres beaucoup de machines depuis Windows : confort de poste, pas un outil data.

