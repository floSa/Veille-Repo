---
schema: 1
depot: Goob-Station/Goob-Station
source_readme_sha: 817e5a454c96d22a
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# Goob-Station/Goob-Station

> **Fork de Space Station 14** avec ses propres mécaniques, pour joueurs et contributeurs.

## Le problème
Un serveur communautaire veut son propre contenu sans forker le moteur.

## Ce que ça fait vraiment
C'est un paquet de contenu chargé par le client et le serveur.
Les modules `Content.Goobstation.*` complètent client, serveur et code partagé.
Les définitions de contenu vivent dans `Resources/`.

## Comment c'est branché
```mermaid
flowchart TD
  A["RobustToolbox"] --> B["Content.Shared"]
  B --> C["Content.Server"]
  B --> D["Content.Client"]
  E["Content.Goobstation.Shared"] --> F["Content.Goobstation.Server"]
  C --> F
  G["Resources/Prototypes"] --> B
  C --> H["Content.Server.Database"]
```

## Essayer
```bash
git clone https://github.com/Goob-Station/Goob-Station
cd Goob-Station
python RUN_THIS.py
```

## Coût et pièges
Il faut compiler la solution C# (.NET). Le README porte un en-tête AGPL, mais le catalogue n'identifie aucune licence.
Les contributions générées par IA sont refusées.

## Ce que ce n'est pas
Ce n'est pas la base pour créer son propre jeu : le README renvoie vers Space Station 14.

## Alternatives
Aucune autre que le dépôt principal Space Station 14.

## Pour toi
À ignorer, car c'est du développement de jeu en C#, et les contributions assistées par IA y sont exclues.

