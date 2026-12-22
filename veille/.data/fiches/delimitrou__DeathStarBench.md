---
schema: 1
depot: delimitrou/DeathStarBench
source_readme_sha: e7953aad8c672a46
ecrite_le: 2026-12-22
nature: dataset
deploiement: docker
prerequis: [Docker, beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: surveiller
---

# delimitrou/DeathStarBench

> **Suite** de benchmarks de microservices cloud, pour chercheurs et ingénieurs de performance.

## Le problème
Évaluer une infrastructure avec des applications jouets ne reflète pas les chaînes de microservices réelles.

## Ce que ça fait vraiment
Réseau social, média et réservation d'hôtel sont publiés ; e-commerce, banque et drones restent en cours.
Déploiement par Helm, OpenShift ou Docker ; wrk2 injecte la charge et les traces sont collectées.
Adossée à un article ASPLOS 2019.

## Comment c'est branché
```mermaid
flowchart TD
  WRK["wrk2/src"] --> SN["socialNetwork"]
  WRK --> HR["hotelReservation"]
  SN --> SRC["services C++"]
  HR --> GO["services Go"]
  SN --> HELM["helm-chart"]
  SN --> MSC["ms_collecter"]
```

## Essayer
Aucune commande documentée dans le README racine.

## Coût et pièges
Gratuit, mais faire tourner des dizaines de services demande un cluster ou une machine bien dotée. Dernier push en 2024.

## Ce que ce n'est pas
Pas un banc d'essai pour modèles d'IA.
La moitié des applications annoncées n'est pas publiée.

## Alternatives
Non documenté.

## Pour toi
À surveiller si tu as besoin d'une charge réaliste pour tester observabilité ou autoscaling, sinon sans usage direct.

