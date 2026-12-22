---
schema: 1
depot: linlinjava/litemall
source_readme_sha: 14a2e9e49afe82be
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: ignorer
---

# linlinjava/litemall

> **Petite boutique en ligne** Spring Boot, Vue et mini programme WeChat, pour apprendre.

## Le problème
Comprendre un commerce en ligne complet exige un exemple qui relie back-end, administration et clients.

## Ce que ça fait vraiment
Offre catalogue, panier, commandes, coupons, achats groupés et après-vente, plus une administration (membres, produits, promotions, statistiques). Le back-end Maven multi-modules expose des API distinctes pour clients et admin, sur MySQL.

## Comment c'est branché
```mermaid
flowchart TD
  WX["litemall-wx"] --> A["litemall-wx-api"]
  AD["litemall-admin"] --> B["litemall-admin-api"]
  A --> C["litemall-core"]
  B --> C
  C --> DB["litemall-db"]
  AL["litemall-all"] --> A
  AL --> B
```

## Essayer
```bash
cd litemall
mvn install
mvn clean package
java -Dfile.encoding=UTF-8 -jar litemall-all/target/litemall-all-0.1.0-exec.jar
```

## Coût et pièges
Il faut JDK 1.8+, Maven, Node, MySQL et les scripts SQL à importer. Connexion et paiement WeChat demandent une configuration développeur.

## Ce que ce n'est pas
Pas un produit prêt à l'emploi : le README le destine à l'apprentissage, le dit inachevé et décline toute responsabilité. La documentation est sous licence distincte sans dérivés.

## Alternatives
- Taro_Mall : variante multi-terminaux fondée sur ce back-end.
- Flutter_Mall : boutique en Flutter, citée par le README.

## Pour toi
À ignorer, car c'est un projet d'exercice Java et WeChat sans apport pour la data ou le MLOps.

