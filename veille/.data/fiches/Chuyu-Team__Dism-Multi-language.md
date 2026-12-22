---
schema: 1
depot: Chuyu-Team/Dism-Multi-language
source_readme_sha: 839d3f583e4fbb74
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# Chuyu-Team/Dism-Multi-language

> **Fichiers de traduction et règles** de l'utilitaire Windows Dism++, pour ses contributeurs.

## Le problème
Un utilitaire développé en chinois simplifié reste inaccessible aux autres. Il faut un endroit où traduire et maintenir les règles.

## Ce que ça fait vraiment
Héberge les fichiers de langue XML, les règles de nettoyage et d'optimisation de `Data.xml`, le site officiel www.chuyu.me et le backend PHP de statistiques de plantage `chuyu-analysis`. RCMake empaquette les ressources.

## Comment c'est branché
```mermaid
flowchart TD
  DX["Data.xml"] --> LG["Languages/fr.xml"]
  LG --> RC["RCMake/RCMake.cpp"]
  SL["Languages.sln"] --> RC
  IDX["www.chuyu.me index.html"] --> DOC["en/library/start.md"]
  CR["crash_report.php"] --> ST["statistics.php"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit sous MIT. Ce dépôt ne sert qu'à qui utilise ou traduit Dism++ sous Windows.

## Ce que ce n'est pas
Ce n'est pas le code source de Dism++ lui-même. On n'y trouve pas de programme à télécharger ou à lancer selon le README.

## Alternatives
Non documenté.

## Pour toi
À ignorer, car ce sont des ressources de traduction d'un outil système Windows, sans usage data ou IA.

