---
schema: 1
depot: wez/govee2mqtt
source_readme_sha: f8a00cf61aa40689
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# wez/govee2mqtt

> **Passerelle entre appareils Govee et Home Assistant** via MQTT, pour la domotique.

## Le problème
Les éclairages et capteurs Govee ne s'intègrent pas bien à Home Assistant, et passent souvent par le cloud.

## Ce que ça fait vraiment
Interroge les appareils par le réseau local, l'API officielle, AWS IoT et une API non documentée, fusionne les états et publie des entités MQTT : lumières, capteurs, scènes, segments de couleur.

## Comment c'est branché
```mermaid
flowchart TD
  L["src/lan_api.rs"] --> D["service/device.rs"]
  P["src/platform_api.rs"] --> D
  I["service/iot.rs"] --> D
  D --> S["service/state.rs"]
  C["coordinator.rs"] --> H["hass.rs"]
  H --> LI["hass_mqtt/light.rs"]
```

## Essayer
Aucune commande dans le README : il renvoie vers les guides de l'add-on Home Assistant, de Docker et de configuration.

## Coût et pièges
Il faut Home Assistant avec un broker MQTT, et des appareils Govee. Les scènes demandent une clé d'API ; le mode IoT demande vos identifiants Govee. 355 issues ouvertes.

## Ce que ce n'est pas
Pas un support garanti de tout le catalogue Govee : le contrôle local dépend du modèle. L'interface IoT utilisée n'est ni documentée ni probablement supportée.

## Alternatives
- govee-lan-hass : travail antérieur du même auteur, limité au réseau local.
- homebridge-govee : à l'origine du support AWS IoT, pour HomeKit.

## Pour toi
Ignorer : domotique personnelle, sans apport data ou IA sauf si vous possédez ces appareils.

