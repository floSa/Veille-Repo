---
schema: 1
depot: eclipse-mosquitto/mosquitto
source_readme_sha: a214fc32f8d23e62
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# eclipse-mosquitto/mosquitto

> **Courtier MQTT** léger avec bibliothèques clientes C et C++, pour l'IoT.

## Le problème
Des capteurs et des applications ont besoin d'échanger des messages sans connaître leurs adresses respectives.

## Ce que ça fait vraiment
Implémente le serveur MQTT 5.0, 3.1.1 et 3.1.
Fournit `mosquitto_pub`, `mosquitto_sub`, `mosquitto_rr` et des outils d'administration des mots de passe et du courtier.
Des plugins ajoutent authentification et sécurité dynamique.
La persistance s'appuie sur sqlite3, en option.

## Comment c'est branché
```mermaid
flowchart TD
  ext["External MQTT Clients"] --> net["Network I/O (src)"]
  net --> proto["Protocol Parsing"]
  proto --> sec["Security/Authentication"]
  sec --> route["Message Routing"]
  route --> persist["Persistence Layer"]
  route --> plug["plugins/"]
  tools["apps/ et lib/"] --> net
```

## Essayer
```bash
mosquitto
mosquitto_sub -t 'test/topic' -v
mosquitto_pub -t 'test/topic' -m 'hello world'
mosquitto -c /path/to/mosquitto.conf
```

## Coût et pièges
Gratuit. Sans configuration, l'accès est anonyme et limité à la machine locale ; pour l'ouvrir il faut définir un listener et une authentification.
Compilation : cJSON requis, `make` ou `cmake`.

## Ce que ce n'est pas
Pas un journal d'événements rejouable à la manière d'une plateforme de flux.
Pas de tableau de bord ni de traitement des messages.

## Alternatives
Aucune citée dans le README.

## Pour toi
Le choix à connaître si un projet ML consomme des données de capteurs : il alimente un pipeline d'ingestion à faible coût ; hors IoT, sans objet.

