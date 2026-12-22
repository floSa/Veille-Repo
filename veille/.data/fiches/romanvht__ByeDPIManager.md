---
schema: 1
depot: romanvht/ByeDPIManager
source_readme_sha: ba0f210c156a3acc
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# romanvht/ByeDPIManager

> **Interface Windows** qui lance ByeDPI et dirige des applications vers ce proxy local.

## Le problème
Lancer ByeDPI à la main et router des applications choisies vers lui est fastidieux.

## Ce que ça fait vraiment
Démarre `ciadpi.exe`, puis route le trafic par ProxiFyre pour certaines applications ou par le proxy système. Un onglet de test compare des stratégies sur une liste de sites pour retenir celles qui passent le filtrage.

## Comment c'est branché
```mermaid
flowchart TD
  MW["MainWindow.xaml.cs"] --> TABS["Onglets"]
  TABS --> PM["ProcessManager.cs"]
  TABS --> SPM["SystemProxyManager.cs"]
  TABS --> PTM["ProxyTestManager.cs"]
  PTM --> PROXY["proxytest"]
  PM --> SET["AppSettings.cs"]
```

## Essayer
Télécharger `All_In_One_w64.zip` depuis les versions publiées. Pour compiler :
```bash
powershell -NoProfile -ExecutionPolicy Bypass -File .\build-release.ps1
```

## Coût et pièges
Windows 7 SP1 ou plus et .NET Framework 4.8. Le mode ProxiFyre exige un pilote de filtrage réseau et un redistribuable Visual C++. Un antivirus peut bloquer le programme.

## Ce que ce n'est pas
Pas un VPN : aucun chiffrement ni masquage d'IP annoncé. Vérifiez la légalité du contournement de filtrage dans votre pays.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : c'est un utilitaire réseau Windows sans rapport avec la data ou l'IA.

