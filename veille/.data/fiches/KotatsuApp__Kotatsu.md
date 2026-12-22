---
schema: 1
depot: KotatsuApp/Kotatsu
source_readme_sha: f97d93ccfea0ef37
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, archivé, dernier commit ancien]
verdict: ignorer
---

# KotatsuApp/Kotatsu

> **Lecteur de mangas Android à sources en ligne, abandonné sous pression juridique.**

## Le problème
Lire des mangas répartis sur de nombreux sites oblige à jongler entre pages et publicités.
La progression se perd.

## Ce que ça fait vraiment
Cherche dans plus de 1200 sources, lit en ligne ou hors ligne, importe des CBZ.
Gère favoris, historique, marque-pages, synchronisation et services de suivi (AniList, MyAnimeList, etc.).
Protection par mot de passe ou empreinte.

## Comment c'est branché
```mermaid
flowchart TD
  ROUT["AppRouter.kt"] --> REPO["MangaRepository.kt"]
  REPO --> NET["HttpClients.kt"]
  REPO --> DB["MangaDatabase.kt"]
  IMP["ImportService.kt"] --> LOC["LocalStorageManager.kt"]
  BR["BrowserActivity.kt"] --> NET
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Projet arrêté, après des menaces de Kakao Entertainment et la nouvelle politique d'installation de Google.
Les sources tierces peuvent diffuser du contenu sans droits.

## Ce que ce n'est pas
Pas un logiciel maintenu : les sources cesseront de fonctionner au fil du temps.
Pas un hébergeur de contenu selon les auteurs.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : archivé, sans lien avec la data, avec un risque juridique sur les contenus.

