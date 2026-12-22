---
schema: 1
depot: apache/pekko-grpc
source_readme_sha: e5c08dc1831f60f9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# apache/pekko-grpc

> **Serveurs et clients gRPC en streaming** sur Apache Pekko Streams, pour Java et Scala.

## Le problème
Brancher gRPC sur une application Pekko impose de générer et relier le code à la main.

## Ce que ça fait vraiment
À partir de fichiers proto, génère modèles, interfaces en `Source`, routes Pekko HTTP côté serveur et clients. Plugins sbt, Maven et Gradle. Le client repose sur grpc-netty-shaded.

## Comment c'est branché
```mermaid
flowchart TD
  SBT["sbt-plugin"] --> CG["codegen"]
  MVN["maven-plugin"] --> CG
  CG --> TW["templates Twirl"]
  TW --> SCALA["runtime scaladsl"]
  TW --> JAVA["runtime javadsl"]
  SCALA --> INT["internal Codecs"]
  TEST["interop-tests"] --> SCALA
```

## Essayer
```bash
sbt compile
sbt test
sbt publishLocal
```

## Coût et pièges
JDK 17+ et sbt ; Maven et Gradle pour tester leurs plugins. Les API et plugins peuvent encore changer.

## Ce que ce n'est pas
Ce n'est pas un serveur autonome ni une bibliothèque gRPC pour Python.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf services Scala sur Pekko ; pour servir des modèles en Python, gRPC natif suffit.

