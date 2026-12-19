---
schema: 1
depot: SysAdminDoc/HushFacebook
source_readme_sha: fcf4947517e098bf
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# SysAdminDoc/HushFacebook

> Patches Morphe pour l'application Facebook Android, qui masquent pubs et contenus suggérés.

## Le problème
L'application Facebook affiche pubs, publications suggérées et Reels que l'on ne peut pas désactiver.

## Ce que ça fait vraiment
Un lot de 133 patches (v0.28.0) appliqué par Morphe Manager à ton APK Facebook. Il supprime les pubs et les contenus suggérés, permet d'enregistrer reels, vidéos et photos, ouvre les liens dans ton navigateur et réduit la télémétrie. Un écran de réglages propre est ajouté dans l'application.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["APK Facebook (APKMirror)"] --> B["Morphe Manager"]
  C["Patches Hushfacebook (.mpp)"] --> B
  B --> D["Facebook patché"]
  D --> E["Écran de réglages Hushfacebook"]
```

## Essayer
Ajouter la source dans Morphe Manager : `https://morphe.software/add-source?github=SysAdminDoc%2FHushfacebook`, puis ouvrir l'APK Facebook et patcher avec la sélection par défaut.

## Coût et pièges
Gratuit. Tu dois sauvegarder ta clé de signature après le premier patch, sinon une mise à jour impose de désinstaller Facebook et d'en perdre les données. Les builds Facebook supportées sont précises. Build possible depuis les sources avec JDK 17, SDK Android et un jeton GitHub.

## Ce que ce n'est pas
Pas affilié à Meta ni à Morphe. Les conditions de Meta interdisent de modifier ses applications : le README admet que le compte pourrait être suspendu. Les pubs restent envoyées par Meta, seulement masquées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : patch d'application mobile grand public, sans rapport avec la data, l'IA ou le MLOps, et avec un risque pour le compte.

