---
schema: 1
depot: libre-tube/LibreTube
source_readme_sha: 1e66a9b632183189
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# libre-tube/LibreTube

> **Client YouTube pour Android, axé sur la vie privée.**

## Le problème
L'application officielle collecte beaucoup de données d'usage et affiche de la publicité.

## Ce que ça fait vraiment
Recherche, lecture, abonnements, listes, téléchargements et lecture en arrière-plan, sans publicité ni pistage. Extraction via NewPipe ou Piped ; SponsorBlock, DeArrow et dislikes en option.

## Comment c'est branché
```mermaid
flowchart TD
  M["MainActivity.kt"] --> R["MediaServiceRepository"]
  R --> NP["NewPipeMediaServiceRepository"]
  R --> PI["PipedMediaServiceRepository"]
  P["OnlinePlayerService.kt"] --> R
  D["DownloadService.kt"] --> DB["AppDatabase.kt"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. L'instance Piped choisie a sa propre politique de données, et un changement de YouTube peut casser l'extraction.

## Ce que ce n'est pas
Pas un produit officiel ; YouTube est la seule source, et l'anonymat n'est pas garanti.

## Alternatives
- NewPipe : couvre aussi SoundCloud, PeerTube et Bandcamp.

## Pour toi
Usage personnel, sans intérêt pour un travail data ou IA.

