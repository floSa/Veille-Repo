---
schema: 1
depot: mubashardev/WaEnhancer
source_readme_sha: da7ea4b976f2124e
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# mubashardev/WaEnhancer

> **Module LSPosed** qui personnalise WhatsApp sur Android rooté : confidentialité, médias, statuts, interface.

## Le problème
WhatsApp offre peu de réglages sur les accusés de lecture, les statuts, les médias et l'interface.
Les modifier demande d'intervenir dans l'application, sur un appareil rooté.

## Ce que ça fait vraiment
Masque accusés de lecture et indicateur de saisie, conserve les messages supprimés et contourne la vue unique.
Télécharge les statuts, envoie des médias non compressés et prolonge la durée des statuts.
Le code présente des fragments de préférences alimentés par des fichiers `pref_*.xml`, ouverts par `MainActivity`.
Ce dépôt est la branche V1, en maintenance ; le développement actif est passé à WaEnhancerX (V2).

## Comment c'est branché
```mermaid
flowchart TD
  A["app/build.gradle.kts"] --> D["MainActivity.kt"]
  D --> I["res/navigation/nav_graph.xml"]
  I --> F["PrivacyPrefFragment.kt"]
  I --> G["MediaPrefFragment.kt"]
  F --> H["BasePrefFragment.kt"]
  G --> H
  F --> J["res/xml/pref_privacy.xml"]
```

## Essayer
```bash
./gradlew assembleDebug
```

## Coût et pièges
Android 9 au minimum, root (Magisk, KernelSU ou APatch) et LSPosed actif. La V1 annonce plus de 500 Mo de surcoût mémoire.
Elle ne prend en charge que d'anciennes versions de WhatsApp.

## Ce que ce n'est pas
Pas une application officielle ni un client de remplacement.
Le contournement de la vue unique et de la suppression touche à la vie privée des correspondants ; le README ne traite pas le risque de bannissement du compte.

## Alternatives
- WaEnhancerX (V2) : version maintenue par l'auteur, annoncée plus légère et compatible avec les WhatsApp récents.

## Pour toi
Ignorer : retouche d'une application mobile rootée, sans aucun lien avec la data ou le MLOps, et version déjà remplacée.

