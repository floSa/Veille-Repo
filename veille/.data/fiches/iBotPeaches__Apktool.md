---
schema: 1
depot: iBotPeaches/Apktool
source_readme_sha: a12dbea8be721e72
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# iBotPeaches/Apktool

> **Outil de rétro-ingénierie** d'applications Android, pour analyser, traduire ou adapter un APK.

## Le problème
Un APK est un binaire fermé : ressources et code ne sont pas lisibles directement.

## Ce que ça fait vraiment
Décode les ressources vers une forme proche de l'original et le code en smali.
Reconstruit l'APK après modification.
Permet le débogage pas à pas du smali et organise le résultat comme un projet.

## Comment c'est branché
```mermaid
flowchart TD
  M["Main.java"] --> D["ApkDecoder"]
  M --> B["ApkBuilder"]
  D --> R["ResourcesDecoder"]
  D --> S["SmaliDecoder"]
  B --> SB["SmaliBuilder"]
  R --> A["ARSCDecoder"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie à la documentation du site.

## Coût et pièges
Outil Java (environnement Java requis). Modifier une application tierce peut violer sa licence.

## Ce que ce n'est pas
Pas un décompilateur vers Java.
Le README exclut le piratage et les usages illégaux.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : analyse d'applications Android, sans lien avec un flux data ou MLOps.

