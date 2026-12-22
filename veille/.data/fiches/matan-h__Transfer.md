---
schema: 1
depot: matan-h/Transfer
source_readme_sha: fcc490b6cf974be8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# matan-h/Transfer

> **Serveur de fichiers** local sur Android, accessible par navigateur ou curl en Wi-Fi.

## Le problème
Passer un fichier entre appareils sans clé USB, Samba ni cloud est étonnamment pénible.

## Ce que ça fait vraiment
L'application sert un dossier choisi en HTTP sur le réseau local, avec envoi et téléchargement. Une fenêtre autorise ou refuse chaque nouvel appareil ; mot de passe optionnel ; collage du presse-papiers vers un fichier texte.

## Comment c'est branché
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  LIB["libs.versions.toml"] --> AB
  KEY["transfer-key.jks.gpg"] --> AB
  AB --> SRC["app/src - serveur HTTP et UI"]
  FAST["fastlane/metadata"] --> SRC
```

## Essayer
```bash
curl -T yourfile.txt <ip>:8000
curl <ip>:8000/yourfile.txt
```
L'adresse s'affiche dans l'application après « Start Server ».

## Coût et pièges
Gratuit. Le trafic est en HTTP non chiffré : réserver aux réseaux de confiance et garder la confirmation par appareil.

## Ce que ce n'est pas
Ce n'est pas un service cloud ni une synchronisation, et il ne marche qu'au sein du même réseau. Le port n'est pas encore réglable.

## Alternatives
Aucune nommée comme dépôt ; le README cite `uploadserver` dans Termux.

## Pour toi
À surveiller comme outil de dépannage pour envoyer un fichier depuis un téléphone avec curl ; sans incidence sur vos pipelines.

