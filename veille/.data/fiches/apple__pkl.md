---
schema: 1
depot: apple/pkl
source_readme_sha: f849dbaa820bb521
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# apple/pkl

> Langage de configuration validé et outillé, avec CLI et générateurs de code, pour équipes d'infrastructure.

## Le problème
Les configurations en YAML ou JSON n'ont ni validation ni réutilisation. Les erreurs apparaissent au déploiement.

## Ce que ça fait vraiment
Pkl est un langage de configuration avec validation intégrée. D'après l'architecture, un moteur central (pkl-core : parseur, évaluateur, résolution de modules) est utilisé par une CLI, un plugin Gradle, un serveur et un exécuteur. Des générateurs produisent du code Java et Kotlin, et un module génère de la documentation. Une bibliothèque standard couvre JSON, YAML et XML.

## Comment c'est branché
```mermaid
flowchart TD
  A["Utilisateur"] --> B["pkl-cli"]
  A --> C["pkl-gradle"]
  B --> D["pkl-core"]
  C --> D
  D --> E["stdlib"]
  D --> F["pkl-codegen-java / kotlin"]
  D --> G["pkl-doc"]
```

## Essayer
```bash
# Aucune commande dans le README : l'installation et la référence du langage
# sont sur pkl-lang.org (liens « Installation » et « Language Reference »).
```

## Coût et pièges
Gratuit. Le projet est un build Gradle multi-modules, donc compiler depuis les sources demande une chaîne JVM. Les artefacts de CI sont sur un dépôt Sonatype.

## Ce que ce n'est pas
Pas un outil de déploiement : il produit de la configuration, il ne l'applique pas. Les intégrations (Go, Swift, Kubernetes, éditeurs) vivent dans d'autres dépôts apple/pkl-*.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : intéressant pour structurer des configs de pipelines ou de déploiements ML, mais rien d'IA en soi ; à tester si YAML te fait souffrir.

