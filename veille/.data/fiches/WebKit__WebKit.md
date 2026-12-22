---
schema: 1
depot: WebKit/WebKit
source_readme_sha: 2f3bafa6fc925e8b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# WebKit/WebKit

> **Moteur de navigateur multiplateforme**, au cœur de Safari, pour développeurs de navigateurs et d'applications web embarquées.

## Le problème
Afficher le web demande un moteur complet ; sans code ouvert, on ne peut ni l'intégrer ni le corriger.

## Ce que ça fait vraiment
Fournit le moteur utilisé par Safari, Mail et Apple Books.
Ports GTK et WPE pour Linux, port Windows à compiler soi-même.
Les scripts de `Tools/Scripts` compilent et lancent le moteur.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  SRC["Sources WebKit"] --> BUILD["Tools/Scripts/build-webkit"]
  BUILD --> MAC["Ports Apple"]
  BUILD --> GTK["Port GTK"]
  BUILD --> WPE["Port WPE"]
  MAC --> RUN["Tools/Scripts/run-safari"]
```

## Essayer
```bash
git clone https://github.com/WebKit/WebKit.git WebKit
Tools/Scripts/build-webkit --debug
Tools/Scripts/run-safari --debug
```

## Coût et pièges
Dépôt très volumineux et compilation très lourde ; Xcode et la chaîne Metal requis côté Apple.
Les bugs vont sur Bugzilla, pas sur GitHub. Le catalogue ne relève aucune licence globale.

## Ce que ce n'est pas
Ce n'est pas un navigateur prêt à l'emploi.
Pour du scraping ou des tests, un outil d'automatisation est plus adapté que compiler le moteur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : un profil data consomme un moteur de rendu à travers un outil, il ne le compile pas.

