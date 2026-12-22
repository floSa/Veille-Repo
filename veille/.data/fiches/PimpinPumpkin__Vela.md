---
schema: 1
depot: PimpinPumpkin/Vela
source_readme_sha: 06956ffd4301d80d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: surveiller
---

# PimpinPumpkin/Vela

> **Cartes Android** ouvertes avec trafic et avis Google sans compte, pour téléphones dégooglisés.

## Le problème
Sans services Google, pas de Google Maps ; les données ouvertes seules manquent d'avis, d'horaires et de trafic.

## Ce que ça fait vraiment
Affiche une carte OpenStreetMap avec des lieux issus d'Overture et AllThePlaces.
Recherche, fiches de lieux et itinéraires avec trafic interrogent les points web publics de Google, anonymement.
Cartes et navigation hors ligne, voix locale, transports en commun, un mode sans aucun appel à Google.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src Compose"] --> CORE["core/src"]
  CORE --> OSM["osmand-shaded"]
  TOOLS["tools/bake-schedule.json"] --> CORE
  REG["tools/region-cuts"] --> TOOLS
  CAL["calibration.json"] --> CORE
  DPAD["dpad_test_suite"] --> APP
```

## Essayer
```bash
apksigner verify --print-certs vela-maps-*.apk
```
L'installation passe par Obtainium, le dépôt F-Droid de Vela ou l'APK des Releases.

## Coût et pièges
Gratuit, GPL-3.0, en bêta. Google voit ton IP, tes requêtes et la zone affichée.
Si Google modifie ses réponses, les fonctions dépendantes peuvent casser malgré le mécanisme de réparation à distance.

## Ce que ce n'est pas
Pas un client Google Maps officiel ni une solution totalement hors Google par défaut.
La qualité hors ligne dépend de la couverture OpenStreetMap locale.

## Alternatives
Aucune application concurrente nommée comme dépôt dans le README.

## Pour toi
À suivre pour son pipeline de données géographiques ouvertes (Overture, AllThePlaces) ; comme dépendance, les appels non officiels restent fragiles.

