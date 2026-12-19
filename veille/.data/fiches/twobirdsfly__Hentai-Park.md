---
schema: 1
depot: twobirdsfly/Hentai-Park
source_readme_sha: 4bb8bbdf841db423
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# twobirdsfly/Hentai-Park

> Application cliente qui agrège du contenu adulte de sites tiers, réservée aux adultes, surtout sur Android.

## Le problème
Chercher, lire et suivre du contenu réparti sur de nombreux sites oblige à passer de l'un à l'autre.

## Ce que ça fait vraiment
Recherche multi-sites, lecture et visionnage, favoris avec suivi des nouveautés, téléchargement hors ligne, export CBZ et PDF, traduction, verrouillage de l'application, sauvegarde `.parkbak`. Le contenu vient de sites tiers, non hébergé. Seule la version Android téléphone est recommandée ; les autres plateformes sont à l'état de prototype.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  U["Utilisateur"] --> APP["Application HentaiPark"]
  APP --> S["Sites tiers"]
  APP --> LOC["Favoris, progression, téléchargements"]
  APP --> BK["Sauvegarde .parkbak"]
  APP --> AI["Service IA choisi : Taverne"]
```

## Essayer
Aucune commande documentée : installer l'APK Android depuis la page des releases.

## Coût et pièges
Gratuit, AGPL-3.0. Les conversations de la fonction « Taverne » partent vers le service IA choisi et peuvent coûter. La recherche d'images envoie l'image au service choisi. Le README est en chinois.

## Ce que ce n'est pas
Pas un hébergeur de contenu. Pas un projet stable : le mainteneur indique que le rythme de mise à jour a ralenti.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : sans rapport avec ton métier data/IA ; contenu adulte, usage à ta responsabilité selon le droit local.

