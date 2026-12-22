---
schema: 1
depot: thejaustin/ShizukuPlus
source_readme_sha: 03049d11b12fd3ae
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# thejaustin/ShizukuPlus

> **Fork** de Shizuku donnant aux applications Android des API système via adb ou root.

## Le problème
Sans processus privilégié, une application Android ne peut pas utiliser les API système réservées.

## Ce que ça fait vraiment
Lance un serveur privilégié (adb, root ou Device Owner) que des applications autorisées utilisent. Ajoute des API propres au fork, une gestion groupée des permissions, un journal d'activité et un pont `su`.

## Comment c'est branché
```mermaid
flowchart TD
  MG["manager/src"] --> SV["server/src"]
  SV --> AP["app-process/src"]
  SV --> CP["compat/src"]
  SV --> DH["dhizuku-compat/src"]
  SH["shell/src et starter/src"] --> SV
  CP --> CM["common/src"]
```

## Essayer
Aucune commande documentée : installer l'APK depuis les Releases, puis démarrer le service en adb, débogage sans fil ou root.

## Coût et pièges
Accès système accordé à des applications tierces, avec usurpation d'identité d'appareil possible. Les versions stables se font attendre.

## Ce que ce n'est pas
Ce n'est pas un root. Le mode adb ne permet pas d'accéder à `/data/data/`.

## Alternatives
thedjchi/Shizuku : la base du fork.
Shizuku (RikkaApps) : le projet d'origine.

## Pour toi
À ignorer : outil de personnalisation Android à privilèges élevés, sans lien avec la data ou le MLOps.

