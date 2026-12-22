---
schema: 1
depot: mRemoteNG/mRemoteNG
source_readme_sha: b6aa53c4c21b8d74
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

# mRemoteNG/mRemoteNG

> **Gestionnaire de connexions distantes** à onglets pour Windows : RDP, SSH, VNC et autres.

## Le problème
Administrer de nombreuses machines avec un client différent par protocole éparpille les accès.

## Ce que ça fait vraiment
Regroupe RDP, VNC, SSH, Telnet, HTTP, rlogin, sockets, PowerShell et AnyDesk dans une fenêtre.
Des plugins ajoutent transfert SSH, AWS et d'autres fonctions.
Des connecteurs lisent des secrets dans des coffres externes.
Livré en MSI ou en ZIP portable.

## Comment c'est branché
```mermaid
flowchart TD
  ui["mRemoteNG/UI"] --> conn["mRemoteNG/Connection"]
  conf["mRemoteNG/Config"] --> conn
  vault["ExternalConnectors"] --> conf
  plug["Plugins.SshTransfer"] --> contr["PluginContracts"]
  contr --> ui
```

## Essayer
```powershell
winget install -e --id mRemoteNG.mRemoteNG
```

## Coût et pièges
Gratuit ; dons sollicités. Windows seulement, avec .NET Desktop Runtime 10 et Visual C++ Redistributable.
Le fichier de connexions concentre des accès sensibles ; 834 issues ouvertes.

## Ce que ce n'est pas
Pas un VPN ni un bastion : il ouvre des connexions, il ne les contrôle pas.
Compiler demande Visual Studio 2026.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : outil d'administration Windows, alors qu'un terminal et un fichier de configuration SSH couvrent l'accès aux serveurs de calcul.

