---
schema: 1
depot: swiftlang/swift-java
source_readme_sha: a293e20513770743
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# swiftlang/swift-java

> **Des outils pour faire appeler Swift et Java l'un par l'autre.**

## Le problème
Relier les deux langages impose d'écrire du code JNI à la main.

## Ce que ça fait vraiment
Macros et générateur `wrap-java` pour appeler Java depuis Swift.
`jextract` génère des liaisons Java vers des bibliothèques Swift, en mode FFM ou JNI.
Des plugins SwiftPM lancent ces générateurs.
Des exemples montrent les allers-retours complets.

## Comment c'est branché
```mermaid
flowchart TD
  PJ["Plugins/JExtractSwiftPlugin"] --> JX["Sources/JExtractSwiftLib"]
  PS["Plugins/SwiftJavaPlugin"] --> TL["Sources/SwiftJavaToolLib"]
  TL --> SJ["Sources/SwiftJava"]
  JX --> KC["SwiftKitCore"]
  JX --> KF["SwiftKitFFM"]
  SMP["Samples"] --> PJ
```

## Essayer
```bash
cd Samples/JavaProbablyPrime
./ci-validate.sh
swift test
./gradlew Samples:SwiftJavaExtractFFMSampleApp:run
```

## Coût et pièges
Swift 6.2 et JDK 25 pour compiler le projet ; JDK 17+ suffit pour le mode JNI.
Pas de garantie de stabilité d'API avant la 1.0.

## Ce que ce n'est pas
Ce n'est pas un portage de code d'un langage à l'autre.
Le mode FFM ne fonctionne pas sur d'anciennes JVM ni sur Android.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : interopérabilité Swift et Java sans recoupement avec une pile data ou MLOps.

