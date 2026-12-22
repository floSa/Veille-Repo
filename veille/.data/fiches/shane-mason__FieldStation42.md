---
schema: 1
depot: shane-mason/FieldStation42
source_readme_sha: 6bf1633cec83d16d
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# shane-mason/FieldStation42

> **Simulateur de télévision** par câble à grille programmée, pour Raspberry Pi ou Linux.

## Le problème
Le choix à la demande fatigue, et personne ne veut recréer à la main une grille avec publicités et habillage.

## Ce que ça fait vraiment
Il construit des grilles avec créneaux, marathons et saisons, à partir d'un catalogue de fichiers, et les joue via MPV comme des chaînes en continu.
Console web, télécommande web ou infrarouge, habillage à l'écran et API REST.

## Comment c'est branché
```mermaid
flowchart TD
  ST["station_manager.py"] --> CA["catalog.py"]
  LS["liquid_schedule.py"] --> CA
  LM["liquid_manager.py"] --> BL["liquid_blocks.py"]
  SP["station_player.py"] --> LM
  SP --> MPV["MPV"]
  WS["fs42_server.py"] --> ST
```

## Essayer
```bash
git clone https://github.com/shane-mason/FieldStation42
cd FieldStation42
bash install.sh
source env/bin/activate
python3 station_42.py
```

## Coût et pièges
Demande Linux ou WSL, Python 3.10 et MPV ; les vidéos sont à fournir.
La console écoute sur le port 4242.

## Ce que ce n'est pas
Ce n'est pas un serveur multimédia à la demande ni une source de contenus.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer, sauf envie de bricolage nostalgique : aucun usage data ou IA.

