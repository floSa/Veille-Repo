---
schema: 1
depot: tronprotocol/java-tron
source_readme_sha: 861fb5800dcda8cd
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: ignorer
---

# tronprotocol/java-tron

> Implémentation Java du nœud de la blockchain TRON, pour opérateurs et développeurs.

## Le problème
Participer au réseau TRON ou l'interroger sans dépendre d'un fournisseur hébergé exige un nœud complet.

## Ce que ça fait vraiment
FullNode qui synchronise la chaîne et expose HTTP, gRPC et JSON-RPC.
Peut produire des blocs en Super Representative avec `--witness`.
Modules Gradle : `actuator` exécute les transactions, `consensus` le DPoS, `chainbase` le stockage.

## Comment c'est branché
```mermaid
flowchart TD
  ST["start.sh"] --> FW["framework FullNode"]
  FW --> AC["actuator"]
  FW --> CO["consensus"]
  AC --> CB["chainbase"]
  CO --> CB
  CB --> PR["protocol"]
  PL["plugins Toolkit"] --> CB
```

## Essayer
```bash
git clone https://github.com/tronprotocol/java-tron.git
cd java-tron
git checkout -t origin/master
./gradlew clean build -x test
java -jar ./build/libs/FullNode.jar
```

## Coût et pièges
JDK 8 en x86_64, JDK 17 en ARM64, Windows non supporté. Mainnet : 16 Go de RAM au minimum et 200 Go de SSD, jusqu'à 4 To recommandés.

## Ce que ce n'est pas
Pas un portefeuille ni un kit de contrats clé en main.
Exposer les API publiquement sans authentification ni limitation est à votre charge.

## Alternatives
- TronGrid : si des points d'accès hébergés suffisent.

## Pour toi
À ignorer : infrastructure blockchain lourde, sans lien avec un profil data ou MLOps.

