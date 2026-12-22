---
schema: 1
depot: pmndrs/react-three-rapier
source_readme_sha: 68613574268e36ad
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# pmndrs/react-three-rapier

> Liaison entre le moteur physique Rapier et react-three-fiber, pour la 3D web.

## Le problème
Ajouter de la physique à une scène React Three demande de relier manuellement le moteur.

## Ce que ça fait vraiment
D'après le code : Physics crée le monde, RigidBody et les colliders y enregistrent les objets.
Des hooks donnent accès au monde et aux joints ; un addon Attractor ajoute des forces.

## Comment c'est branché
```mermaid
flowchart TD
  H["hooks.ts"] --> P["Physics.tsx"]
  J["joints.ts"] --> R["RigidBody.tsx"]
  M["MeshCollider.tsx"] --> A["AnyCollider.tsx"]
  I["InstancedRigidBodies.tsx"] --> R
  AT["Attractor.tsx"] --> P
  D["demo/App.tsx"] --> P
```

## Essayer
Aucune commande documentée : le README racine ne contient qu'un chemin vers le README du paquet.

## Coût et pièges
Projet React Three requis. Installation non documentée ici.

## Ce que ce n'est pas
Pas un moteur physique en soi : c'est Rapier qui calcule.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : 3D web, hors périmètre data et MLOps.

