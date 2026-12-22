---
schema: 1
depot: yuaotian/antigravity-proxy
source_readme_sha: 32bdd439f8f62430
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# yuaotian/antigravity-proxy

> **Correctif DLL Windows** qui fait passer le trafic d'Antigravity par un proxy choisi.

## Le problème
Antigravity ne suit pas facilement un proxy sans mode TUN, qui détourne tout le trafic de la machine.

## Ce que ça fait vraiment
Une `version.dll` posée dans le dossier d'installation détourne les sockets (MinHook) vers un proxy SOCKS5 ou HTTP, pour les seuls processus d'Antigravity.
Une extension IDE affiche l'état, édite `config.json` et remet le correctif après mise à jour.
Des scripts PowerShell installent et diagnostiquent.

## Comment c'est branché
```mermaid
flowchart TD
  O1["install-online.ps1"] --> D3["VersionProxy.cpp"]
  D3 --> D1["src/main.cpp"]
  D1 --> D2["Hooks.cpp"]
  D2 --> D4["Socks5.hpp"]
  D2 --> D5["FakeIP.hpp"]
  E1["extension.js"] --> E3["patchGuard.js"]
```

## Essayer
```bash
.\build.ps1
```
La compilation exige Visual Studio 2022 et CMake ; l'installation en ligne proposée télécharge un script via un miroir tiers.

## Coût et pièges
Il faut un proxy à soi. Injecter une DLL peut déclencher l'antivirus, et l'usage peut contrevenir aux conditions du service.
Exécuter un script distant récupéré par un miroir est risqué.

## Ce que ce n'est pas
Pas un VPN ni un fournisseur de proxy. Ne fonctionne pas sous WSL.
Le dossier `pseudocode_dll/` contient du code décompilé d'un tiers, à part du build.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : correctif d'injection Windows lié à un seul éditeur, avec un risque de sécurité qui ne se justifie pas.

