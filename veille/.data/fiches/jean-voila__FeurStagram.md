---
schema: 1
depot: jean-voila/FeurStagram
source_readme_sha: 2f5236e1ca5480ff
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# jean-voila/FeurStagram

> **Patch Android** qui retire d'Instagram le fil, les Reels, Explore et les publicités.

## Le problème
Instagram mêle messagerie utile et flux conçus pour retenir l'attention.
On ne peut pas désactiver ces derniers dans l'application officielle.

## Ce que ça fait vraiment
Des patchs Morphe modifient l'APK officiel et filtrent les réponses du service.
Chaque blocage est un interrupteur, avec minuteur de déverrouillage, verrou permanent et options de discrétion.
Messages, stories, recherche et profils restent accessibles.

## Comment c'est branché
```mermaid
flowchart TD
  BS["build.sh"] --> SG["settings.gradle.kts"]
  SG --> PB["patches/build.gradle.kts"]
  PB --> PS["patches/src"]
  PS --> EXT["extensions/extension"]
  TST["tests/test_response_filter.py"] --> PS
```

## Essayer
Aucune commande dans l'extrait : APK prêt à installer depuis les Releases, ou compilation selon le guide Build from source.

## Coût et pièges
Gratuit. APK modifié installé hors Play Store, qui peut violer les conditions d'Instagram et exposer le compte ; l'ancien compte du projet a été banni.

## Ce que ce n'est pas
Pas un produit affilié à Meta. Ce n'est pas un client web ni un bloqueur d'accessibilité.
Chaque mise à jour d'Instagram peut demander une nouvelle version du patch.

## Alternatives
Aucune alternative maintenue citée ; DFInstagram est mentionné comme abandonné.

## Pour toi
À ignorer sur le plan professionnel, car c'est un usage personnel avec un risque pour le compte et aucun apport data.

