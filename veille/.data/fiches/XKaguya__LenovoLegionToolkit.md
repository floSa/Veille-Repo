---
schema: 1
depot: XKaguya/LenovoLegionToolkit
source_readme_sha: da4ba5ce01256e6b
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

# XKaguya/LenovoLegionToolkit

> **Utilitaire Windows** remplaçant Lenovo Vantage sur les portables Legion et proches.

## Le problème
Les logiciels Lenovo ajoutent des services en arrière-plan pour régler puissance, batterie et éclairage.

## Ce que ça fait vraiment
Change modes de puissance et de charge, pilote le RGB, surveille le GPU NVIDIA, affiche un OSD et lance des actions automatisées. Une CLI `llt.exe` parle à l'application par IPC. Sans service ni télémétrie, selon le README.

## Comment c'est branché
```mermaid
flowchart TD
  WPF["WPF"] --> LIB["Lib (Features)"]
  WPF --> AUT["Lib.Automation"]
  AUT --> LIB
  MAC["Lib.Macro"] --> LIB
  CLI["CLI"] --> CLIL["CLI.Lib IpcRequest"]
  CLIL --> WPF
  INS["make_installer.iss"] --> WPF
```

## Essayer
Aucune commande d'installation documentée dans l'extrait : télécharger depuis les releases. Exemple de CLI :
```bash
llt feature --list
```

## Coût et pièges
Windows, droits administrateur et .NET 9. Gen 6 à 11 supportées ; désactiver Vantage. Des antivirus peuvent le signaler à tort.

## Ce que ce n'est pas
Ce n'est pas un produit Lenovo et il ne supporte pas les autres marques. Fork du projet d'origine archivé.

## Alternatives
- BartoszCichecki/LenovoLegionToolkit : original, archivé.
- LenovoLegionLinux : à préférer sous Linux.

## Pour toi
À ignorer sauf portable Legion sous Windows : utile alors pour gérer GPU et puissance pendant des calculs locaux.

