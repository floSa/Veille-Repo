---
schema: 1
depot: MirrorNetworking/Mirror
source_readme_sha: c6236fbc6eef0958
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# MirrorNetworking/Mirror

> **Bibliothèque réseau** pour jeux Unity multijoueurs, serveur et client dans un seul projet.

## Le problème
Synchroniser des joueurs demande de gérer transport, appels distants, état partagé et latence, ce qui est long à écrire.

## Ce que ça fait vraiment
Remplace `MonoBehaviour` par `NetworkBehaviour`, avec `SyncVar`, commandes et RPC injectés par post-traitement IL. Transport KCP par défaut, TCP, WebSocket et relais Steam ou Epic possibles. Gestion d'intérêt, interpolation et simulation de latence.

## Comment c'est branché
Schéma simplifié d'après la fiche ; le diagramme fourni ne montre aucun code C#.
```mermaid
flowchart TD
  P["NetworkBehaviour"] --> S["NetworkServer"]
  P --> C["NetworkClient"]
  S --> T["Transport KCP"]
  C --> T
  I["Interest Management"] --> S
```

## Essayer
Aucune commande documentée : télécharger Mirror, ouvrir un exemple dans Unity et lancer.

## Coût et pièges
Gratuit, sous MIT. Le besoin réel est Unity (2019 à 2022 LTS ou 6000.1) et C#. L'anti-triche Guard se prend à part sur l'Asset Store. Chiffrement et compensation de latence sont en bêta.

## Ce que ce n'est pas
Ce n'est pas un hébergement ni un service de mise en relation. La prédiction est encore à l'étude. Les chiffres d'audience viennent du projet.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Réseau de jeu Unity : rien à en tirer pour la data ou l'IA.

