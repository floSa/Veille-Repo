---
schema: 1
depot: microsoft/wslg
source_readme_sha: 5f6e936d50364f02
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: adopter
---

# microsoft/wslg

> **Affichage des applications Linux** graphiques sous Windows via WSL 2, intégré au bureau.

## Le problème
Utiliser des outils Linux à interface graphique sous Windows imposait une VM ou un serveur X à configurer.

## Ce que ça fait vraiment
Une distro système lance Weston, XWayland et PulseAudio, surveillés par WSLGd.
Les fenêtres sont transmises par RDP au bureau Windows, avec menu Démarrer, copier-coller et audio.
Le rendu OpenGL peut être accéléré par GPU via Mesa d3d12.

## Comment c'est branché
```mermaid
flowchart TD
  D["WSLGd/main.cpp"] --> W["Weston"]
  D --> PA["PulseAudio"]
  D --> CFG["config/weston.ini"]
  W --> R["rdpapplist"]
  R --> DVC["WSLDVCPlugin.cpp"]
  DVC --> WIN["Bureau Windows"]
```

## Essayer
```bash
wsl --install -d Ubuntu
wsl --update
wsl --list -v
sudo apt install x11-apps -y
```
Les commandes `wsl` se lancent côté Windows, la dernière dans Linux.

## Coût et pièges
Windows 10 à jour ou Windows 11, WSL 2 obligatoire, pilote GPU récent conseillé.
En haute fréquence sur GPU dédié, la copie mémoire peut coûter jusqu'à 50 %.

## Ce que ce n'est pas
Pas un bureau Linux complet, et rien pour WSL 1.
Probablement déjà inclus dans ton installation WSL récente.

## Alternatives
Un XServer sous Windows, mentionné sans nom de dépôt : moins intégré.

## Pour toi
À adopter si tu développes sous WSL, car il affiche tes outils graphiques Linux sans configuration.

