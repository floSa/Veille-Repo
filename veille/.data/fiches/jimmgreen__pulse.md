---
schema: 1
depot: jimmgreen/pulse
source_readme_sha: 09d1faf74beedf4a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# jimmgreen/pulse

> **Gestionnaire de fichiers Windows** à onglets, recherche indexée et aperçu rapide.

## Le problème
L'Explorateur Windows peine à chercher vite sur tout le disque, comparer des dossiers et prévisualiser des formats variés.

## Ce que ça fait vraiment
Onglets, jusqu'à quatre panneaux, comparaison de dossiers et comparaison de textes.
Recherche de noms par index PulseIndex et recherche dans le contenu des PDF et documents Office.
Aperçu à la barre d'espace, dont CSV, XLSX, JSON et notebooks Jupyter.

## Comment c'est branché
```mermaid
flowchart TD
  APPD["src/app/"] --> UI["src/ui/ Direct2D"]
  APPD --> IDX["src/index/"]
  APPD --> NAT["native/ crates Rust"]
  APPD --> EXD["extensions/desktop/"]
  EXD --> SDK["sdk/"]
  CM["CMakeLists.txt"] --> APPD
```

## Essayer
```bash
.\build_release.bat
.\build\pulse.exe
```
Sinon, installateur `PulseSetup` depuis la page des versions.

## Coût et pièges
Windows 8.1, 10 ou 11 en 64 bits. Le service d'indexation demande des droits administrateur à l'installation.
Les mises à jour passent d'abord par des miroirs tiers (ghproxy.net, gh-proxy.com), avec contrôle de signature.

## Ce que ce n'est pas
Ce n'est pas multiplateforme.
Projet créé en août 2026 avec 415 tickets ouverts ; plus de version portable depuis la 1.0.58.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu travailles sous Windows, pour l'aperçu des CSV et notebooks, mais le projet reste jeune.

