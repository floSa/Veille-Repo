---
schema: 1
depot: NaiboWang/EasySpider
source_readme_sha: 48e6eef0258fb316
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# NaiboWang/EasySpider

> Logiciel de bureau pour concevoir sans code des robots de collecte web, pour non-développeurs.

## Le problème
Écrire un scraper demande du code et du débogage. Sans outil visuel, un analyste non technique ne peut pas automatiser une collecte.

## Ce que ça fait vraiment
On sélectionne des éléments dans une page, le logiciel détecte les blocs similaires et construit un flux de tâches (boucles, clics, conditions) enregistré en JSON. Les tâches se lancent ensuite depuis l'interface ou en ligne de commande. Le README mentionne aussi OCR, IP tournantes, planification, écriture MySQL et JS personnalisé.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> UI["ElectronJS Interface"]
  UI --> T["Task Files ElectronJS/tasks"]
  T --> E["ExecuteStage easyspider_executestage.py"]
  E --> C["myChrome.py"]
  E --> X["Extension manifest_v3"]
  UI --> EX["Examples"]
```

## Essayer
```bash
# Aucune commande documentée dans l'extrait : télécharger la dernière version
# depuis la page Releases, puis importer un exemple du dossier Examples
# dans le dossier tasks (renommé avec un nombre > 0) et l'ouvrir dans l'application.
```

## Coût et pièges
Gratuit, y compris en usage commercial. Binaires par OS à télécharger. Les cibles protégées (captcha, login) demandent des réglages manuels ; le README interdit les sites gouvernementaux et décline toute responsabilité.

## Ce que ce n'est pas
Pas une bibliothèque Python à importer : c'est une application de bureau avec GUI Electron. La licence AGPL-3.0 impose le code source si on l'expose comme service. Une partie de la doc est en chinois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile pour prototyper une collecte de données sans coder, mais l'AGPL et le flux visuel limitent l'intégration dans un pipeline MLOps versionné.

