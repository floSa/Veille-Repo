---
schema: 1
depot: AurelioB/ClusterTune
source_readme_sha: d4b40d190638f1e1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# AurelioB/ClusterTune

> **Plafonne les fréquences CPU et GPU des consoles Android pour chauffer moins.**

## Le problème
Les consoles portables Android consomment et chauffent trop quand le jeu n'a pas besoin de la pleine puissance.

## Ce que ça fait vraiment
Règle la fréquence maximale par cluster CPU et GPU, avec profils par application, tuile rapide et surimpression. Un Auto Tune expérimental abaisse les plafonds selon le FPS visé. Via root ou le service PServer d'AYN et Retroid.

## Comment c'est branché
```mermaid
flowchart TD
  ST["settings.gradle.kts"] --> AP["app/src"]
  ST --> AC["api-contract/src"]
  ST --> TA["test-apps/src"]
  AP --> AC
  TA --> AC
  SC["scripts/detect-soc.sh"] --> AP
  WK["docs/wiki"] --> AC
```

## Essayer
```bash
./gradlew :app:testDebugUnitTest
./gradlew :app:lintDebug
./gradlew :app:assembleDebug
```

## Coût et pièges
Android 12+ rooté ou console AYN/Retroid compatible. Modifier les limites peut affecter la stabilité ; le profil Stock restaure les valeurs. Build avec JDK 21.

## Ce que ce n'est pas
Pas d'undervolt ni de changement de gouverneur. Auto Tune est désactivé par défaut. Développé avec l'aide d'une IA, selon l'auteur.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : réglage matériel de console de jeu, sans lien avec tes machines de calcul.

