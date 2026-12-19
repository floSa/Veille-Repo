---
schema: 1
depot: neomjs/neo
source_readme_sha: 2752709873c38770
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# neomjs/neo

> Moteur d'application JavaScript multi-threads pour le web, entretenu en public par des agents IA sous merge humain.

## Le problème
Les grilles, diagrammes de Gantt et planificateurs lourds bloquent le thread principal du navigateur et les interfaces gèlent.

## Ce que ça fait vraiment
Un moteur à composants persistants dont la logique tourne dans des workers (application, VDOM, données, canvas, SharedWorker) : 514 classes, aucune dépendance d'exécution, modules ES natifs sans transpilation. Grille jusqu'à 100 000 lignes, Gantt, calendrier, planificateur, docks multi-fenêtres. Les applications se décrivent en JSON. Le lien « Neural Link » laisse un agent inspecter et modifier un composant vivant sans recharger la page. Le dépôt est maintenu par une équipe d'agents de plusieurs éditeurs, avec un humain qui fusionne.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[App Worker] --> B[VDom Worker]
  A --> C[Data Worker]
  A --> D[Canvas Worker]
  A --> E[SharedWorker multi-fenêtres]
  B --> F[Thread principal DeltaUpdates]
  A --> G[Neural Link pour agents]
```

## Essayer
```bash
npx neo-app@latest
```

## Coût et pièges
Gratuit. Node pour l'outillage. Le moteur seul n'exige pas d'IA ; le cerveau d'agents vit dans des dépôts séparés (neo-agent-brain, neo-agent-institution) et sa version nuage est annoncée, pas livrée. Les chiffres d'activité (1 296 PR en 30 jours) sont ceux du projet.

## Ce que ce n'est pas
Pas un équivalent drop-in de React : modèle de composants et de threads différent. Pas un produit d'agents prêt à déployer : Agent Institution est en 0.1.0.

## Alternatives
Angular, React, Vue, cités par le README comme ce que le moteur prétend remplacer : bien plus répandus et mieux outillés.

## Pour toi
À surveiller : l'idée d'agents qui inspectent et modifient une appli vivante est intéressante pour des tableaux de bord de données, mais le récit « institution d'agents » reste à vérifier avant d'adopter.

