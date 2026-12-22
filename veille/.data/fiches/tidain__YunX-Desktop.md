---
schema: 1
depot: tidain/YunX-Desktop
source_readme_sha: 3a7fad1433959bb0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# tidain/YunX-Desktop

> **Téléchargeur Windows** pour liens de disques cloud chinois, vidéos de plateformes et liens P2P.

## Le problème
Les disques cloud chinois brident le téléchargement et imposent leurs clients. Les vidéos des plateformes ne se sauvegardent pas directement.

## Ce que ça fait vraiment
Analyse des liens de partage et de vidéos, puis télécharge en segments parallèles avec reprise.
Gère plusieurs comptes avec identifiants chiffrés localement.
Confie magnets et torrents au moteur Gopeed, et la prévisualisation à ffplay.
Une extension navigateur transmet les téléchargements par la boucle locale.

## Comment c'est branché
```mermaid
flowchart TD
  CONT["content.js"] --> BG["background.js"]
  BG --> SRC["desktop/src"]
  SRC --> LIBS["desktop/libs sqlite"]
  SRC --> NAT["darkmode.cpp"]
  PS["installer-package.ps1"] --> ISS["YunX-Desktop.iss"]
  PS --> LAU["Launcher.cs"]
```

## Essayer
```powershell
git clone https://github.com/tidain/YunX-Desktop.git
cd YunX-Desktop
.\run.ps1 run
```

## Coût et pièges
Windows 10 ou 11, et un compilateur C++ pour construire. Il faut des comptes sur les services visés. Le README prévient que Baidu peut bloquer le compte, et le projet repose sur des protocoles rétro-conçus.

## Ce que ce n'est pas
Ce n'est pas un service officiel de ces plateformes. Les conditions d'usage et le droit des contenus téléchargés restent à vérifier.

## Alternatives
Aucune alternative nommée dans le README, hormis les versions Android et Docker du même projet.

## Pour toi
À ignorer : outil grand public lié à des plateformes chinoises, avec un risque sur les comptes et sans apport pour la data.

