---
schema: 1
depot: AndroidCoderPeng/DailyTask
source_readme_sha: 70fcbf2d52682a2d
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à clauses commerciales, licence à vérifier, mainteneur unique]
verdict: ignorer
---

# AndroidCoderPeng/DailyTask

> **Outil** Android qui pointe automatiquement la présence au travail depuis un téléphone laissé allumé.

## Le problème
Un salarié veut éviter de pointer lui-même matin et soir.

## Ce que ça fait vraiment
Lance l'application de pointage à l'heure prévue, lit le résultat par notification ou capture d'écran, l'envoie par messagerie et accepte des commandes distantes `DT#`.

## Comment c'est branché
```mermaid
flowchart TD
  G["gradlew"] --> B["build.gradle"]
  B --> AB["app/build.gradle"]
  K["DailyTask.jks"] --> AB
  AB --> S["app/src Kotlin"]
  S --> APP["application de pointage"]
  S --> MSG["messagerie"]
```

## Essayer
```bash
./gradlew :app:assembleRelease
```

## Coût et pièges
Licence PolyForm Noncommercial et aucun APK fourni. Risque disciplinaire ou juridique : l'usage consiste à simuler sa présence.

## Ce que ce n'est pas
Ne modifie ni le GPS ni l'application de pointage. L'écran doit rester allumé et rien ne reprend seul après redémarrage.

## Alternatives
non documenté

## Pour toi
À ignorer : il sert à tromper un contrôle de présence, avec un risque professionnel réel et aucun apport technique pour la data.

