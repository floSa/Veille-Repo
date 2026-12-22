---
schema: 1
depot: PortsMaster/PortMaster-New
source_readme_sha: 278e538207d3ce74
ecrite_le: 2026-12-22
nature: liste
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# PortsMaster/PortMaster-New

> **Dépôt des portages** de jeux installables sur consoles portables Linux avec PortMaster.

## Le problème
Installer un jeu porté sur une console portable demande des scripts et des bibliothèques adaptés à chaque firmware.

## Ce que ça fait vraiment
Il regroupe un dossier par portage, avec métadonnées, capture et script de lancement. Les outils vérifient chaque port et produisent les zips modifiés. Les bibliothèques particulières restent dans le dossier du port.

## Comment c'est branché
```mermaid
flowchart TD
  ports["ports/"] --> rel["releases/"]
  data["tools/build_data.py"] --> ports
  info["tools/build_gameinfo.py"] --> ports
  util["tools/libs/util.py"] --> data
  runtimes["runtimes/"] --> rel
```

## Essayer
```bash
tools/prepare_repo.sh
python3 tools/build_release.py --do-check
python3 tools/build_release.py
```

## Coût et pièges
Le dépôt est volumineux, un sparse checkout est conseillé. Chaque portage garde ses propres licences.

## Ce que ce n'est pas
Ce n'est pas l'application PortMaster que l'on installe sur la console, mais le contenu et l'outillage des portages.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : jeux sur consoles portables, sans rapport avec ton travail.

