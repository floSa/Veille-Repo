---
schema: 1
depot: eclipse-iceoryx/iceoryx2
source_readme_sha: 72ba1729d9dd4832
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: surveiller
---

# eclipse-iceoryx/iceoryx2

> **Communication entre processus** sans copie, cœur Rust, liaisons C, C++ et Python.

## Le problème
Échanger de gros volumes entre processus par sockets copie les données et ajoute de la latence.
La mémoire partagée gérée à la main est délicate.

## Ce que ça fait vraiment
Publication/abonnement, requête/réponse, événements et tableau noir par mémoire partagée.
Le cœur est empilé : portage POSIX, briques de base, abstraction, API de services.
Une CLI et des passerelles ROS2 et Zenoh complètent l'ensemble.

## Comment c'est branché
```mermaid
flowchart TD
  P["iceoryx2-pal/posix"] --> B["iceoryx2-bb"]
  B --> C["iceoryx2-cal"]
  C --> K["iceoryx2/src"]
  K --> F["iceoryx2-ffi/c"]
  F --> PY["ffi/python"]
  F --> CX["iceoryx2-cxx"]
  K --> I["ros2 et zenoh"]
```

## Essayer
Aucune commande documentée dans cet extrait du README ; voir le livre iceoryx2 et le dossier d'exemples.

## Coût et pièges
Gratuit ; support commercial proposé.
Vérifier la couverture de ta plateforme ; le pipeline est seulement prévu.

## Ce que ce n'est pas
Ce n'est pas un courtier de messages réseau : la liaison hôte à hôte est un composant séparé.
Go, Java et TypeScript ne sont que planifiés.

## Alternatives
- eclipse-iceoryx/iceoryx : l'ancienne version, plus complète en plateformes selon le README.

## Pour toi
À surveiller pour passer des images ou des tenseurs entre processus d'inférence en Python ou Rust sans les recopier.

