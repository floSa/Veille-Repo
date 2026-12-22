---
schema: 1
depot: pannal/CoreELEC
source_readme_sha: 5c32f93fa6292eb1
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# pannal/CoreELEC

> **Distribution Kodi personnalisée pour boîtiers Amlogic, surtout à puce S922X.**

## Le problème
Les distributions de base ne portent pas toutes les améliorations récentes de Kodi sur ces boîtiers.

## Ce que ça fait vraiment
Dérive de la version U3k B11 : Kodi 21.3 avec rétroportages, FFmpeg 8.1.2, Python 3.13.
Les paquets centraux se compilent depuis des copies locales des sources.

## Comment c'est branché
```mermaid
flowchart TD
  U["utilisateur"] --> K["Kodi"]
  K --> F["FFmpeg"]
  K --> P["Amlogic-ce"]
  D["addon docker default.py"] --> M["dockermon.py"]
  O["obu_util.c"] --> B["bitreader_buffer.h"]
```

## Essayer
```bash
PROJECT=Amlogic-ce DEVICE=Amlogic-ng ARCH=arm make release
```

## Coût et pièges
Sans les trois variables, la compilation vise une autre cible ; le premier build ajoute environ une heure.
La RAM nécessaire est une estimation : le README ne la chiffre pas.

## Ce que ce n'est pas
Pas le CoreELEC officiel.
Le README déclare GPLv2 pour le code soumis, mais aucune licence n'est détectée.

## Alternatives
Aucun dépôt alternatif nommé avec lien ; CPM et U3k sont les lignées citées.

## Pour toi
À ignorer : firmware de lecteur multimédia, sans rapport avec tes projets data.

