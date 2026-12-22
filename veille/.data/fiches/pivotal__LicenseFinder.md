---
schema: 1
depot: pivotal/LicenseFinder
source_readme_sha: 64e3c44af1e1b394
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# pivotal/LicenseFinder

> **Outil en ligne de commande** qui inventorie les licences des dépendances d'un projet et signale les non approuvées.

## Le problème
Une dépendance sous licence interdite peut entrer dans un projet sans que personne la voie.
La vérifier à la main à chaque mise à jour ne tient pas.

## Ce que ça fait vraiment
Il interroge les gestionnaires de paquets (pip, npm, bundler, maven, go mod, cargo, conda et d'autres) et identifie la licence de chaque dépendance.
Les approbations sont enregistrées dans `doc/dependency_decisions.yml`, à versionner.
Il sort en erreur s'il reste des dépendances non approuvées, et produit des rapports texte, CSV, HTML ou Markdown.

## Comment c'est branché
```mermaid
flowchart TD
  a["bin/license_finder"] --> b["cli/main.rb"]
  b --> d["scanner.rb"]
  d --> e["package_managers/npm.rb"]
  e --> i["license_aggregator.rb"]
  h["decisions.rb"] --> i
  i --> j["reports/html_report.rb"]
```

## Essayer
```bash
gem install license_finder
license_finder
license_finder approvals add awesome_gpl_gem
```

## Coût et pièges
Gratuit, mais demande Ruby 2.6 ou plus et les gestionnaires de paquets du projet installés (ou le script Docker `dlf`).
Le dépôt est archivé : plus de correctifs à attendre.

## Ce que ce n'est pas
Ce n'est pas un scanner de vulnérabilités ni un avis juridique.
La détection dépend des métadonnées des paquets, et certaines licences ressortent « unknown ».

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer pour un nouveau pipeline, parce que le dépôt est archivé ; l'idée de bloquer la CI sur une licence non approuvée reste à reprendre.

