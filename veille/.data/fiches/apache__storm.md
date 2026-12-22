---
schema: 1
depot: apache/storm
source_readme_sha: cba132a9fc2de567
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/storm

> **Moteur de calcul distribué** pour traiter des flux de données en temps réel.

## Le problème
Traiter un flux continu sur plusieurs machines impose de gérer répartition, reprise sur panne et connecteurs.

## Ce que ça fait vraiment
D'après le code : des topologies écrites avec `storm-client` ou Flux (YAML) sont exécutées par `storm-server`.
Connecteurs Kafka, HDFS et Redis.
Composants possibles en Python, Ruby ou JavaScript.
Interface web de suivi.

## Comment c'est branché
```mermaid
flowchart TD
  FLUX["flux-core"] --> CL["storm-client"]
  MULTI["storm-multilang"] --> CL
  KAFKA["storm-kafka-client"] --> CL
  CL --> SRV["storm-server"]
  SRV --> WEB["storm-webapp"]
  EX["storm-starter"] --> CL
```

## Essayer
```bash
mvn javadoc:javadoc -Dnotimestamp=true
cd docs
jekyll serve -w
```
Ces commandes ne génèrent que le site de documentation ; lancer Storm n'est pas documenté dans ce README.

## Coût et pièges
Gratuit (Apache-2.0). Besoin réel : Java, Maven et un cluster à exploiter ; Jekyll et Ruby pour la documentation.

## Ce que ce n'est pas
Le README fourni décrit le site web, pas l'installation du moteur.
Ce n'est pas un courtier de messages : Kafka reste à part.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller pour l'existant : à connaître si tu héritez d'un pipeline Storm, pas à choisir sans comparaison.

