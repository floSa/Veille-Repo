---
schema: 1
depot: google/copybara
source_readme_sha: 53342a4bb951295a
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# google/copybara

> Outil qui transforme et déplace du code entre dépôts, notamment entre privé et public.

## Le problème
Maintenir un dépôt interne et son miroir public à la main provoque oublis et fuites. Les contributions externes sont difficiles à réintégrer.

## Ce que ça fait vraiment
Un fichier `copy.bara.sky` décrit origine, destination et transformations (remplacements, déplacements de fichiers). Un dépôt fait autorité, mais les contributions peuvent venir de tous. L'état est stocké dans les messages de commit de la destination. Seul Git est pris en charge ; la lecture Mercurial est expérimentale.

## Comment c'est branché
```mermaid
flowchart TD
  M["MODULE.bazel"] --> J["java/com"]
  R["repositories.bzl"] --> J
  T["javatests/com"] --> J
  CB["cloudbuild.yaml"] --> CI["ci/ubuntu"]
  CI --> IT["copybara/integration"]
  IT --> J
```

## Essayer
```bash
git clone https://github.com/google/copybara.git
bazel build //java/com/google/copybara
docker build --rm -t copybara .
docker run -it -v "$(pwd)":/usr/src/app copybara help
```

## Coût et pièges
Java requis, et Bazel pour compiler. Les versions hebdomadaires sortent sans test manuel ni garantie de compatibilité.

## Ce que ce n'est pas
Ce n'est pas un simple miroir Git. La documentation est encore en cours et l'usage Docker expérimental.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : utile le jour où vous publiez une partie d'un monodépôt de modèles ou de pipelines, au prix d'un outillage Java.

