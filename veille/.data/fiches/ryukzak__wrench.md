---
schema: 1
depot: ryukzak/wrench
source_readme_sha: b14293f733ed9367
ecrite_le: 2026-12-22
nature: outil
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# ryukzak/wrench

> **Simulateur et assembleur** pédagogique à plusieurs architectures, pour cours d'architecture des ordinateurs.

## Le problème
Comparer les paradigmes de processeurs exige d'ordinaire une chaîne d'outils différente par ISA.

## Ce que ça fait vraiment
Un seul outil pour six ISA simplifiées (accumulateur, pile, RISC, CISC, VLIW, Wasm).
Configuration et assertions en YAML, statistiques d'exécution et mémoire.
`wrench-fmt` formate, `wrench-serv` corrige les travaux, `variants.py` génère des sujets uniques.

## Comment c'est branché
```mermaid
flowchart TD
  CAB["wrench.cabal"] --> SW["src/wrench"]
  SS["src/wrench-serv"] --> SW
  EX["example/"] --> SW
  SW --> TG["test/golden"]
  VAR["script/variants.py"] --> EX
```

## Essayer
```bash
docker run -it --rm ryukzak/wrench:latest wrench --help
stack build
```

## Coût et pièges
Sans Docker, installer Haskell Stack ou prendre un binaire.
Le service en ligne publie des statistiques d'usage via PostHog.

## Ce que ce n'est pas
Aucune ISA n'est un vrai matériel.
Pas adapté à du travail de compilateur ou de mise au point matérielle.

## Alternatives
Non documenté.

## Pour toi
À ignorer pour un usage pro : utile à l'enseignement ou pour réviser l'architecture, pas à la data.

