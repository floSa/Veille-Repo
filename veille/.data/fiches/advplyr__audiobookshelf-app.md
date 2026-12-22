---
schema: 1
depot: advplyr/audiobookshelf-app
source_readme_sha: 25456aaea3073bd0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# advplyr/audiobookshelf-app

> **Application mobile pour écouter les livres audio d'un serveur Audiobookshelf auto-hébergé.**

## Le problème
Un serveur personnel de livres audio a besoin d'un client mobile.
La progression doit rester synchronisée.

## Ce que ça fait vraiment
Interface Nuxt et Vue partagée, emballée avec Capacitor.
Des plugins natifs gèrent la lecture sur Android et iOS.
La progression est synchronisée avec le serveur.

## Comment c'est branché
```mermaid
flowchart TD
  ui["AudioPlayer.vue"] --> pc["AbsAudioPlayer.js"]
  pc --> kt["AbsAudioPlayer.kt"]
  pc --> sw["AbsAudioPlayer.swift"]
  kt --> svc["PlayerNotificationService.kt"]
  sw --> pl["AudioPlayer.swift"]
  pl --> api["ApiClient.swift"]
```

## Essayer
```bash
npm install
npm run generate
npx cap sync
npx cap open android
```

## Coût et pièges
Un serveur Audiobookshelf est obligatoire ; Android est en bêta.
La bêta iOS est pleine ; 573 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas le serveur.
Ce n'est pas un lecteur autonome de fichiers d'après la documentation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : loisir auto-hébergé, sans apport pour un profil data / IA.

