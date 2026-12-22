---
schema: 1
depot: nextcloud/android
source_readme_sha: dd99ccf03252052a
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# nextcloud/android

> **Client Android Nextcloud** pour accéder à ses fichiers sur son propre serveur.

## Le problème
Sans client mobile, les fichiers d'un serveur Nextcloud restent peu pratiques à consulter et synchroniser depuis un téléphone.

## Ce que ça fait vraiment
Application disponible sur Google Play, F-Droid et Obtainium. D'après l'architecture : base Room locale, tâches de fond pour envois et synchronisation hors ligne, lecture de médias, numérisation de documents et notifications push.

## Comment c'est branché
Schéma simplifié d'après le diagramme.
```mermaid
flowchart TD
  ui["FileDisplayActivity"] --> vm["AssistantViewModel"]
  vm --> repo["ClientRepository"]
  repo --> db["NextcloudDatabase"]
  repo --> fact["ClientFactoryImpl"]
  fact --> srv["Serveur Nextcloud"]
  up["FileUploadWorker"] --> repo
```

## Essayer
```bash
adb logcat --pid=$(adb shell pidof -s 'com.nextcloud.client') > logcatOutput.txt
```
Seule commande documentée utile : la collecte de logs ; l'installation passe par les magasins.

## Coût et pièges
Gratuit, mais il faut un serveur Nextcloud. Pas de notifications push dans les versions F-Droid.

## Ce que ce n'est pas
Pas le serveur : les bugs côté backend se signalent ailleurs. L'en-tête du README annonce AGPL-3.0 ou GPL-2.0.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer comme code à étudier pour la data : n'est utile qu'en tant qu'application si tu héberges déjà Nextcloud.

