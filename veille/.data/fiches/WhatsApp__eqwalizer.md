---
schema: 1
depot: WhatsApp/eqwalizer
source_readme_sha: 2c284a8dcd5cc3cf
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé]
verdict: ignorer
---

# WhatsApp/eqwalizer

> Vérificateur de types pour Erlang, désormais intégré à Erlang Language Platform.

## Le problème
Erlang est dynamique : des erreurs de types passent jusqu'à l'exécution.

## Ce que ça fait vraiment
Vérifie un module ou tout le projet à partir des spécifications de types, via `elp eqwalize`.
Fonctionne avec rebar3 ou avec un fichier `project.json`.
Le cœur est écrit en Scala.

## Comment c'est branché
```mermaid
flowchart TD
  RB["eqwalizer_support/rebar.config"] --> ESUP["eqwalizer.erl"]
  ESUP --> SPECS["eqwalizer_specs.erl"]
  BS["build.sbt"] --> SRC["eqwalizer/src"]
  SPECS --> SRC
  SRC --> REF["docs/reference"]
```

## Essayer
```bash
elp eqwalize-all
elp eqwalize-all --project project.json
```

## Coût et pièges
OTP 26 ou plus et ELP à installer. Issues et contributions se font désormais dans le dépôt erlang-language-platform.

## Ce que ce n'est pas
Ce dépôt n'est plus actif : il est archivé.

## Alternatives
- erlang-language-platform : là où le développement se poursuit.
- Dialyzer : l'outil historique, comparé dans la FAQ.

## Pour toi
À ignorer : dépôt archivé et propre à Erlang ; passer par ELP si le besoin existe.

