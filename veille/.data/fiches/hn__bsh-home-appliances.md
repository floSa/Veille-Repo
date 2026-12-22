---
schema: 1
depot: hn/bsh-home-appliances
source_readme_sha: 85a9636c4265a4cc
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# hn/bsh-home-appliances

> **Rétro-ingénierie** du bus D-Bus des électroménagers Bosch et Siemens, pour bricoleurs domotiques.

## Le problème
Le fonctionnement interne et le protocole de ces appareils ne sont pas publics, ce qui force à passer par le cloud.

## Ce que ça fait vraiment
Documente le matériel, le câblage et le format de trames D-Bus-2 (9600 bauds, CRC16-XMODEM).
Fournit des enregistreurs de trames, une page d'analyse, une pile Arduino open-dbus2 et un composant ESPHome.
Explique aussi la lecture du firmware et le décodage des numéros de série.

## Comment c'est branché
```mermaid
flowchart TD
  LOG["bsh-dbus-logger"] --> HTML["bsh-dbus-analyzer.html"]
  YAML["bsh-dbus-wm14s750.yaml"] --> CMP["bshdbus.cpp"]
  CTB["contrib/*.yaml"] --> CMP
  CMP --> SEN["sensor"]
  MGR["DBus2Manager.cpp"] --> MQ["MqttGateway.cpp"]
```

## Essayer
Aucune commande documentée. La page `bsh-dbus-analyzer.html` s'ouvre dans le navigateur.

## Coût et pièges
Danger électrique réel : le bus peut ne pas être isolé de la terre. Ne jamais relier l'ordinateur et l'appareil en même temps. Il faut un ESP32 et un adaptateur.

## Ce que ce n'est pas
Pas un produit officiel ni une spécification complète. Les constats valent pour les cartes « EP » d'une génération. Une partie est explicitement hypothétique.

## Alternatives
Aucune retenue : le README cite des adaptateurs complémentaires et les recherches de Trammell Hudson, sans dépôt nommé.

## Pour toi
Surveiller si tu fais de la domotique locale : belle source de données capteurs, à condition de maîtriser l'électricité.

