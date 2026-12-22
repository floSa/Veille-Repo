---
schema: 1
depot: tristinbaker/IdleFantasy
source_readme_sha: e843a403fb8a27e9
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# tristinbaker/IdleFantasy

> **RPG passif hors ligne pour Android, sans compte ni publicité.**

## Le problème
Les jeux passifs mobiles poussent souvent aux achats, à l'énergie et à la connexion permanente.
Ce jeu retire ces contraintes.

## Ce que ça fait vraiment
Le héros s'entraîne jusqu'à une heure application fermée, puis on récupère expérience et butin.
23 compétences, 37 donjons, quêtes, guildes, habitation et familiers.
Écrit en Kotlin avec Jetpack Compose et Room, traduit en 23 langues.

## Comment c'est branché
```mermaid
flowchart TD
  GRD["build.gradle.kts"] --> SRC["app/src"]
  SCH["app/schemas"] --> SRC
  SRC --> WS["wiki/src"]
  WS --> GEN["docs/gen"]
  REL["release.sh"] --> FD["docs/fdroid"]
  SRC --> SYN["sync-server/server.py"]
```

## Essayer
```bash
git clone https://github.com/tristinbaker/IdleFantasy.git
cd IdleFantasy
./gradlew :app:assembleDebug
```

## Coût et pièges
Gratuit ; installation par le dépôt F-Droid ou l'APK des releases.
Compiler demande Android Studio, JDK 17 et le SDK Android 35.

## Ce que ce n'est pas
Pas un jeu en ligne.
Pas une bibliothèque réutilisable de mécaniques de jeu.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est un loisir, sans intérêt technique pour la data ou l'IA.

