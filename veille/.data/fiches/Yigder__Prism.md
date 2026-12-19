---
schema: 1
depot: Yigder/Prism
source_readme_sha: ba75c82a2799105a
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Yigder/Prism

> Lecteur de musique Android indépendant sur YouTube Music, avec paroles mot à mot, karaoké et recommandations locales.

## Le problème
Les clients de musique en ligne enferment l'historique, les paroles et les recommandations sur leurs serveurs.

## Ce que ça fait vraiment
Client non officiel pour YouTube Music : paroles synchronisées de plusieurs sources, mode chant avec séparation de la voix (modèle Spleeter via sherpa-onnx), mixes et statistiques calculés sur le téléphone, téléchargements hors ligne, Android Auto, TV, Chromecast. Aperçu Windows jumelé par QR code.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[Prism Android] --> B[YouTube Music]
  A --> C[Services de paroles]
  A --> D[Spleeter ONNX local]
  A --> E[Historique sur le téléphone]
  A <-->|Wi-Fi| F[Prism Windows]
```

## Essayer
Le README ne donne aucune commande : télécharger `Prism.apk` sur le téléphone (Android 8.0+) puis l'installer en autorisant les sources inconnues.

## Coût et pièges
Gratuit, sans serveur Prism ni suivi. Certaines fonctions envoient du texte ou une empreinte audio à Google Translate ou Shazam. Android Auto cache les applications hors Play Store (mode développeur nécessaire). Traductions des 31 langues faites par IA. 190 issues ouvertes.

## Ce que ce n'est pas
Pas affilié à Google ni à YouTube. Pas disponible sur le Play Store. La version Windows reste un aperçu non signé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application musicale grand public, sans lien avec la data, l'IA ou le MLOps, hors son usage de modèles ONNX embarqués.

