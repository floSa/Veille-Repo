---
schema: 1
depot: uber/NullAway
source_readme_sha: 546be757debfcdae
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# uber/NullAway

> Vérificateur de nullité à la compilation pour code Java annoté, pour équipes Java.

## Le problème
Les `NullPointerException` ne se découvrent qu'à l'exécution, souvent en production.

## Ce que ça fait vraiment
Plugin Error Prone qui considère tout non nul sauf annotation `@Nullable`.
Contrôles locaux à chaque build, surcoût annoncé par les auteurs inférieur à 10 %.
Handlers par framework et modèles de bibliothèques complètent l'analyse.

## Comment c'est branché
```mermaid
flowchart TD
  A["annotations Nullable"] --> N["NullAway.java"]
  N --> D["AccessPathNullnessAnalysis"]
  N --> G["GenericsChecks"]
  N --> H["handlers"]
  J["JarInfer"] --> S["StubxWriter"]
  S --> H
```

## Essayer
```bash
cp sample/src/main/java/com/uber/mylib/MyClass.java.buggy sample/src/main/java/com/uber/mylib/MyClass.java
./gradlew build
```

## Coût et pièges
Gratuit, MIT. Exige JDK 17 ou plus et Error Prone 2.36.0 ou plus ; compatibilité Lombok au mieux et Android à configurer.

## Ce que ce n'est pas
Ne garantit pas l'absence totale de NPE, les auteurs le disent.
Ne concerne pas Python.

## Alternatives
Checker Framework et Eradicate sont cités, sans dépôt donné.

## Pour toi
À ignorer sauf si tu maintiens du Java : rien pour une chaîne Python.

