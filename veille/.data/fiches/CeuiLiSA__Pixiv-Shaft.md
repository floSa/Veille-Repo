---
schema: 1
depot: CeuiLiSA/Pixiv-Shaft
source_readme_sha: 3882a6adc862e4ac
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# CeuiLiSA/Pixiv-Shaft

> **Client Android non officiel pour Pixiv : illustrations, mangas, romans, FANBOX et pixiv COMIC.**

## Le problème
L'accès mobile à Pixiv limite les filtres, les téléchargements et le tri par popularité sans abonnement.

## Ce que ça fait vraiment
Recommandations, classements, recherche filtrée, lecteurs de manga et de romans, téléchargement en lot avec reprise et envoi vers aria2. Des fonctions IA agrandissent les images, détourent, traduisent les mangas (point d'accès compatible OpenAI possible) et interpolent les animations.

## Comment c'est branché
```mermaid
flowchart TD
  app["app/src"] --> feeds["feeds"]
  feeds --> models["models"]
  app --> aq["actionqueue"]
  aq --> pm["progressmanager"]
  app --> ws["websocket"]
  ws --> comm["communication"]
```

## Essayer
```bash
git clone https://github.com/CeuiLiSA/Pixiv-Shaft.git
cd Pixiv-Shaft
./gradlew assembleDebug
```

## Coût et pièges
Gratuit, avec abonnement Pro ou Max pour augmenter le quota de tri par popularité. Compte Pixiv. Compilation : JDK 17 et Android SDK 36. GPL-2.0.

## Ce que ce n'est pas
Pas une application officielle. Les œuvres restent protégées par le droit d'auteur ; le projet se dit à but d'apprentissage.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application de loisir Android, sans apport pour un travail data ou MLOps.

