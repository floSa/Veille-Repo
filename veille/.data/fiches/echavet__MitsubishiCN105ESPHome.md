---
schema: 1
depot: echavet/MitsubishiCN105ESPHome
source_readme_sha: d969d8b380f71967
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# echavet/MitsubishiCN105ESPHome

> **Firmware ESPHome** pour piloter localement une pompe à chaleur Mitsubishi via le port CN105.

## Le problème
Le contrôle à distance officiel passe par le réseau du fabricant.
La télécommande offre peu de visibilité sur le fonctionnement de l'unité.

## Ce que ça fait vraiment
Un composant externe dialogue en UART avec l'unité, sans bloquer la boucle ESPHome.
Il expose une entité climat à Home Assistant ou MQTT, avec volets, fréquence du compresseur et énergie selon le modèle.
Les Lossnay sont pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  CL["components/cn105/climate.py"] --> CN["cn105.cpp"]
  CN --> RS["request_scheduler.cpp"]
  RS --> HW["hp_writings.cpp"]
  CN --> HR["hp_readings.cpp"]
  HR --> FP["frame_parser.h"]
  CN --> HA["Home Assistant"]
```

## Essayer
```bash
esphome run myfirmware/clim-chambre-awox.yaml --device
```
Le port ou l'adresse de l'appareil suit `--device`. Le composant s'ajoute en YAML par `external_components`.

## Coût et pièges
Il faut un ESP32 ou ESP8266, un convertisseur de niveaux 5 V / 3,3 V, un connecteur et un peu de soudure. ESPHome 2025.7 minimum.

## Ce que ce n'est pas
Pas une solution officielle : protocole obtenu par rétro-ingénierie, à tes risques.
Toutes les unités ne gèrent pas toutes les fonctions.

## Alternatives
- geoffdavis/esphome-mitsubishiheatpump : le composant d'origine dont celui-ci est une adaptation.
- SwiCago/HeatPump : la bibliothèque Arduino de protocole sous-jacente.

## Pour toi
À surveiller si tu veux des séries temporelles de consommation chez toi avec une Mitsubishi, sinon hors sujet.

