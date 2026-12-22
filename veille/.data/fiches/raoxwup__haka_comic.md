---
schema: 1
depot: raoxwup/haka_comic
source_readme_sha: 45873ef9b488bd0c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# raoxwup/haka_comic

> **Client Flutter non officiel** du service de bandes dessinées HaKa, sur mobile et ordinateur.

## Le problème
Les lecteurs veulent un client unique sur toutes leurs plateformes.
L'auteur dit aussi s'en servir pour apprendre Flutter.

## Ce que ça fait vraiment
Il permet de parcourir les catégories, les listes et les fiches, puis de lire.
Du code Rust gère les archives ZIP et la conversion d'images en PDF, et des ponts natifs gèrent le choix de dossier et les téléchargements sur Android et iOS.

## Comment c'est branché
```mermaid
flowchart TD
  U["utilisateur"] --> F["client Flutter"]
  F --> A["MainActivity.kt"]
  A --> P["FolderPickerPlugin.kt"]
  F --> I["HakaFolderPickerPlugin.swift"]
  R["frb_generated.rs"] --> Z["compress.rs"]
```

## Essayer
Aucune commande de build n'est documentée ; les paquets se téléchargent depuis les Releases.
```bash
sudo apt install ./xxx.deb
```

## Coût et pièges
L'IPA iOS n'est pas signée et macOS ou Windows peuvent bloquer l'installation.
Le contenu appartient à ses auteurs ; le README demande de le supprimer sous 24 heures.

## Ce que ce n'est pas
Ce n'est pas l'application officielle et il n'a aucun lien avec HaKa.
L'usage commercial est interdit par le README, et les captures sont périmées.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer : client de lecture non officiel, dépendant d'un service tiers et sans rapport avec la data ou l'IA.

