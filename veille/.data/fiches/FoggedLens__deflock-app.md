---
schema: 1
depot: FoggedLens/deflock-app
source_readme_sha: 9b2e30a74e25b701
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# FoggedLens/deflock-app

> **Application mobile pour cartographier les caméras de surveillance dans OpenStreetMap.**

## Le problème
Les lecteurs de plaques et caméras publiques se multiplient sans inventaire ouvert.
Les saisir à la main dans OpenStreetMap est fastidieux.

## Ce que ça fait vraiment
Ajoute, modifie et supprime des équipements avec direction et fabricant, via des profils.
Fonctionne hors ligne avec zones téléchargées et file d'envoi authentifiée en OAuth.
Alerte à l'approche d'un équipement recensé.

## Comment c'est branché
```mermaid
flowchart TD
  HOME["home_screen.dart"] --> MAP["map_view.dart"]
  MAP --> PROV["map_data_provider.dart"]
  PROV --> OVP["overpass_service.dart"]
  PROV --> OFF["offline_area_service.dart"]
  MAP --> SHEET["add_node_sheet.dart"]
  SHEET --> QUEUE["upload_queue_state.dart"]
  QUEUE --> UP["uploader.dart"]
```

## Essayer
```bash
brew install --cask flutter
brew install cocoapods
flutter pub get
./gen_icons_splashes.sh
cp build_keys.conf.example build_keys.conf
./do_builds.sh
```

## Coût et pièges
Gratuit, mais publier demande un compte OpenStreetMap. Compiler exige des identifiants OAuth2 OSM.

## Ce que ce n'est pas
Ce n'est pas un détecteur de caméras : il repose sur les contributions.
Les sites « suspectés » issus de permis ne sont pas des équipements confirmés.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller comme source de données géographiques ouvertes sur la surveillance ; l'application elle-même sert la contribution citoyenne.

