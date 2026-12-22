---
schema: 1
depot: bobsupra/NuvioTVOS
source_readme_sha: 6960d1b50881c8f0
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, télémétrie]
verdict: ignorer
---

# bobsupra/NuvioTVOS

> **Lecteur média Apple TV** pour parcourir des catalogues et lire des sources configurées.

## Le problème
Sur Apple TV, lire ses propres sources avec certains formats audio et vidéo passe souvent par des lecteurs payants et propriétaires.

## Ce que ça fait vraiment
Application SwiftUI en bêta avec catalogues, bibliothèque, profils synchronisés et suivi Trakt ou Simkl. La lecture passe par AetherEngine, avec MPVKit en repli. Les sources viennent d'extensions que l'utilisateur configure.

## Comment c'est branché
```mermaid
flowchart TD
  shell["NuvioTVApp.swift"] --> home["Accueil et catalogues"]
  addons["Sources des extensions"] --> resolve["Résolution de flux"]
  home --> details["Fiche de contenu"]
  details --> resolve
  resolve --> engine["AetherEngine ou MPVKit"]
  auth["AuthConfig.swift : Supabase"] --> home
```

## Essayer
```bash
mise install
cd tvosApp
tuist generate
```

## Coût et pièges
L'IPA doit être signée et installée par sideload ; compiler demande macOS et Xcode. Les notes de version mentionnent de la télémétrie, sans détail dans le README.

## Ce que ce n'est pas
Ce n'est pas un service de streaming : aucun contenu n'est hébergé ni fourni, et la légalité des sources relève de l'utilisateur.

## Alternatives
Aucun dépôt alternatif nommé ; le README compare seulement avec l'application propriétaire Infuse.

## Pour toi
À ignorer : loisir sur Apple TV, en bêta, sans apport pour un travail data ou IA.

