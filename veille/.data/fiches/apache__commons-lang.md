---
schema: 1
depot: apache/commons-lang
source_readme_sha: e7dbb8901f14e12c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# apache/commons-lang

> **Utilitaires Java** complétant `java.lang`, pour tout développeur sur la machine virtuelle Java.

## Le problème
Le JDK laisse de côté des manipulations courantes sur chaînes, nombres ou réflexion.

## Ce que ça fait vraiment
Classes utilitaires qui complètent les paquets `java.lang`.
Testée sur les JDK LTS 8, 11, 17, 21 et 25, cible Java 8.
Disponible sur Maven Central sous `commons-lang3`.
Qualité contrôlée par PMD et SpotBugs.

## Comment c'est branché
```mermaid
flowchart TD
  POM["pom.xml"] --> MAIN["src/main/"]
  POM --> TEST["src/test/"]
  TEST --> MAIN
  CONF["pmd-ruleset.xml"] --> POM
  POM --> ASM["src/assembly/bin.xml"]
  POM --> SITE["src/site/site.xml"]
```

## Essayer
```bash
mvn
mvn clean site -Dcommons.jacoco.haltOnFailure=false -Pjacoco
```

## Coût et pièges
Gratuit, Apache-2.0. Demande Java, et Maven pour compiler depuis les sources.
Le passage de la version 2.x à 3.x demande une migration.

## Ce que ce n'est pas
Pas un cadre applicatif, seulement des fonctions utilitaires.
Rien pour Python.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer si ta pile est Python ; elle n'a d'intérêt que dans du code JVM, par exemple des jobs Spark en Java.

