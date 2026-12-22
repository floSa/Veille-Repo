---
schema: 1
depot: 7723mod/NPatch
source_readme_sha: 142817cbf267d119
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# 7723mod/NPatch

> **Cadre Xposed sans root** qui injecte des modules dans une application Android en la repackageant.

## Le problème
Les modules Xposed exigent normalement un téléphone rooté.

## Ce que ça fait vraiment
Greffe un chargeur et le noyau Vector dans l'APK cible.
Mode local : modules gérés par l'application NPatch, sans repatcher.
Mode intégré : modules embarqués dans l'APK, autonome.

## Comment c'est branché
```mermaid
flowchart TD
  MG["manager/src"] --> PA["patch/src"]
  JAR["jar CLI"] --> PA
  PA --> PL["patch-loader"]
  PA --> ML["meta-loader"]
  ML --> PL
  SH["share/java"] --> PA
```

## Essayer
```bash
java -jar jar-v<verName>-<verCode>-release.jar --manager target.apk
```

## Coût et pièges
Gratuit. L'APK repackagé change de signature : des applications peuvent refuser de fonctionner.
Modifier une application tierce peut enfreindre ses conditions d'usage.

## Ce que ce n'est pas
Ce n'est pas un accès root ni une modification du système.
Les modules viennent de tiers et s'exécutent dans l'application visée.

## Alternatives
Aucune nommée dans le README comme remplacement ; Xpatch est cité comme source du fork.

## Pour toi
À ignorer, car modifier des applications Android n'a pas d'usage en data ou MLOps.

