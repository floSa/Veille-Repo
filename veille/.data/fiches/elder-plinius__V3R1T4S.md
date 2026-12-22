---
schema: 1
depot: elder-plinius/V3R1T4S
source_readme_sha: c94407dde56fb96a
ecrite_le: 2026-12-22
nature: outil
deploiement: rien à installer
prerequis: [service tiers, compte à créer]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# elder-plinius/V3R1T4S

> Kit et catalogue de problèmes ouverts confiés à un agent de code, avec vérification des résultats.

## Le problème
Des jetons d'agent restent inutilisés, et un résultat « découvert » par un modèle est facile à surévaluer.

## Ce que ça fait vraiment
On colle une ligne à un agent : il pose six questions, puis attaque un problème parmi 287 répartis en 18 catégories.
Chaque résultat doit passer un test nul, trois relecteurs sceptiques et `check_run.py` avant publication.
Le dépôt annonce 53 résultats, dont la plupart vérifiés seulement en interne.

## Comment c'est branché
```mermaid
flowchart TD
  AG["AGENTS.md"] --> KIT["kit/"]
  KIT --> BANK["bank/"]
  BANK --> KU["known-unknowns/"]
  KU --> KK["known-knowns/"]
  KK --> TROPHY["TROPHY_CASE.md"]
  KK --> SITE["site/build.py"]
```

## Essayer
```bash
cc -O3 -o ddcheck known-knowns/biggest-graphs/verify-it-yourself/ddcheck.c -lpthread
./ddcheck known-knowns/biggest-graphs/graphs/G_15_4_n13365.edges 15 4 4
```

## Coût et pièges
Les exécutions consomment ton forfait, tes crédits API et ton calcul. L'agent exécute du code sur ta machine : surveiller permissions et planification.

## Ce que ce n'est pas
Ce n'est pas un résultat validé par la communauté : la plupart des nuits ne trouvent rien, et plusieurs victoires ne sont pas inscrites par les tenants des tables.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller pour le protocole de vérification (leurres, relecteurs indépendants, contrôle mécanique), transposable à tes évaluations d'agents, avec prudence sur les annonces.

