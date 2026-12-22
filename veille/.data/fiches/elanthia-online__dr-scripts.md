---
schema: 1
depot: elanthia-online/dr-scripts
source_readme_sha: 3252218a9b1f0fc7
ecrite_le: 2026-12-22
nature: liste
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# elanthia-online/dr-scripts

> **Collection de scripts Lich** automatisant des tâches dans le jeu textuel DragonRealms.

## Le problème
Les activités répétitives du jeu demandent de nombreuses commandes manuelles.

## Ce que ça fait vraiment
Des scripts `.lic` lisent les profils YAML du personnage et des tables de données ; des specs et un linter les vérifient.

## Comment c'est branché
```mermaid
flowchart TD
  PROF["profiles/base.yaml"] --> SCR["scripts *.lic"]
  DATA["data"] --> SCR
  GEN["profile-gen"] --> PROF
  SPEC["spec"] --> SCR
  VER["bin/verify-syntax"] --> SCR
```

## Essayer
Aucune commande documentée : suivre le guide d'installation du wiki.

## Coût et pièges
Nécessite Lich et le jeu ; les règles du jeu sur l'automatisation ne sont pas documentées ici.

## Ce que ce n'est pas
Ce n'est pas un client de jeu ni un framework généraliste.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : scripts propres à un jeu, sans réemploi en data ou IA.

