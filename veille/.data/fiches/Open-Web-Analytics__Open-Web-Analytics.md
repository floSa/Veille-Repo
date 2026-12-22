---
schema: 1
depot: Open-Web-Analytics/Open-Web-Analytics
source_readme_sha: 529848a29ccedfe2
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# Open-Web-Analytics/Open-Web-Analytics

> **Serveur d'analyse d'audience** auto-hébergé en PHP, alternative à Google Analytics.

## Le problème
Les outils d'audience commerciaux gardent la main sur les données de vos visiteurs.

## Ce que ça fait vraiment
Suit visiteurs, pages, transactions et actions sur plusieurs sites avec un traceur JavaScript maison.
Tableaux de bord, cartes de chaleur, enregistrement de sessions, géolocalisation.
API REST d'administration et d'accès aux données, modules extensibles.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.php"] --> ENV["owa_env.php"]
  API["api/index.php"] --> ENV
  CLI["cli.php"] --> ENV
  ENV --> CTL["Core/Controller"]
  CTL --> DB["Core/Db MySQL"]
  ENV --> BASE["modules/Base"]
  BASE --> DOM["modules/Domstream"]
```

## Essayer
```bash
composer install
npm install && npm run build
```

## Coût et pièges
Serveur PHP et base MySQL à fournir. Les ressources front ne sont pas versionnées : les construire après clonage.
Cookies d'un an par défaut et enregistrement de sessions : à régler pour le RGPD.

## Ce que ce n'est pas
Ce n'est pas un service hébergé ni un entrepôt de données généraliste.

## Alternatives
Aucune nommée dans le README hormis Google Analytics, qu'il vise à remplacer.

## Pour toi
À surveiller si tu veux des données d'usage brutes chez toi, accessibles par API.

