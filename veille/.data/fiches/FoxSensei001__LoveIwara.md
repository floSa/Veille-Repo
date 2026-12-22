---
schema: 1
depot: FoxSensei001/LoveIwara
source_readme_sha: 8b7c7edb8f249e96
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# FoxSensei001/LoveIwara

> **Client Flutter** non officiel pour le site de vidéos Iwara, sur mobile, bureau et Quest.

## Le problème
Le site web est moins confortable qu'une application native, surtout en casque VR.

## Ce que ça fait vraiment
Recherche, vidéos, galeries, forums, favoris et téléchargements.
Lecteur libmpv avec vues panoramiques et environnement spatial sur Meta Quest.
Traduction des textes et des tags, verrouillage par code, sauvegarde de la configuration.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> A["lib/app"]
  A --> DB["lib/db"]
  A --> U["lib/utils"]
  A --> I["lib/i18n"]
  A --> F["native/frame_interp"]
  M --> AND["android/app"]
  AND --> Q["android/questui"]
```

## Essayer
```bash
git clone https://github.com/FoxSensei001/LoveIwara.git
cd LoveIwara
flutter doctor
flutter pub get
flutter run --flavor standard
```

## Coût et pièges
Contenu pour adultes dépendant du site tiers. Besoin réel : SDK Flutter. L'auteur interdit toute promotion publique et déconseille un usage en production.

## Ce que ce n'est pas
Pas un client officiel et aucun contenu hébergé. La version Linux est non testée.

## Alternatives
- iwrqk/iwrqk : autre client Iwara en Flutter.

## Pour toi
À ignorer : client d'un site pour adultes, sans apport data ou IA.

