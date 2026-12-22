---
schema: 1
depot: therepanic/openleetcode
source_readme_sha: 4c8061dd372306b7
ecrite_le: 2026-12-22
nature: outil
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# therepanic/openleetcode

> **Juge local de problèmes LeetCode avec jeux de tests ouverts, pour s'entraîner hors ligne.**

## Le problème
Le juge en ligne garde ses tests fermés et impose sa plateforme.

## Ce que ça fait vraiment
Le CLI Haskell retrouve le manifeste du problème, construit un harnais par langage et l'exécute sur Piston.
Le verdict est calculé en local.
Douze langages ont un gabarit.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["cli/Main.hs"] --> CMD["CLI/Commands.hs"]
  CMD --> CFG["CLI/Config.hs"]
  CMD --> T["tests/ manifestes"]
  CMD --> RT["runtimes - gabarits"]
  RT --> P["backends/piston"]
  CMD --> CORE["Core/Types.hs"]
```

## Essayer
```bash
curl -fsSL https://raw.githubusercontent.com/therepanic/openleetcode/main/install.sh | sh
openleetcode download all
openleetcode submit ./two_sum.py --id 1
docker compose -f backends/piston/docker-compose.yml up -d
```

## Coût et pièges
Gratuit (Unlicense). Docker requis pour Piston, long au premier démarrage.
Le script d'installation est exécuté depuis le réseau : à lire avant.

## Ce que ce n'est pas
Pas les tests officiels de LeetCode, et certains manifestes sont inégaux selon le README.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller si tu prépares des entretiens ou veux un banc de code pour évaluer des LLM ; vérifier d'abord la qualité des tests.

