---
schema: 1
depot: checkstyle/checkstyle
source_readme_sha: a11987c82cb96f5e
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# checkstyle/checkstyle

> **Vérificateur de style Java** qui applique une norme de code configurable.

## Le problème
Sans contrôle automatique, les conventions Java dérivent et encombrent les revues.

## Ce que ça fait vraiment
Lit des fichiers Java et une configuration XML, puis signale les violations.
Les règles s'appliquent sur l'arbre syntaxique : codage, Javadoc, indentation.
Utilisable en ligne de commande, dans un build Maven, avec une interface pour explorer l'arbre.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["Main.java"] --> CFG["Configuration"]
  CLI --> CH["Checker"]
  CH --> PAR["Analyse Java"]
  PAR --> AST["Arbre syntaxique"]
  AST --> CK["checks : coding, javadoc"]
  CK --> V["Violations"]
  V --> L["Audit listeners"]
```

## Essayer
```bash
java -jar checkstyle-10.18.1-all.jar -c config.xml Test.java
```

## Coût et pièges
Besoin réel : Java. La valeur dépend du temps passé à écrire la configuration.

## Ce que ce n'est pas
Pas un formateur automatique : il signale, il ne corrige pas.
Pas un détecteur général de bogues ni de failles.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer sauf si tu maintiens du Java, par exemple autour de Spark ou Flink.

