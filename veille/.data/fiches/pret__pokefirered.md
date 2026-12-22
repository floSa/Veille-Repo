---
schema: 1
depot: pret/pokefirered
source_readme_sha: ab59004406fa7c68
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# pret/pokefirered

> **Décompilation** de Pokémon Rouge Feu et Vert Feuille en code C recompilable à l'identique.

## Le problème
Comprendre ou modifier un jeu à partir du seul binaire est très laborieux.

## Ce que ça fait vraiment
Le code C et les données (cartes, scripts, graphismes, sons) reconstruisent des ROM identiques octet pour octet, vérifiées par SHA1, y compris les révisions et les versions Switch.

## Comment c'est branché
```mermaid
flowchart TD
  H["Makefile"] --> I["tools/gbagfx"]
  H --> J["tools/mid2agb"]
  A["src"] --> H
  D["data/maps"] --> H
  H --> K["ld_script.ld"]
  K --> L["firered.sha1"]
```

## Essayer
Aucune commande dans le README ; voir INSTALL.md.

## Coût et pièges
Aucune licence déclarée, et le contenu appartient à ses ayants droit : risque juridique pour toute redistribution.

## Ce que ce n'est pas
Ce n'est pas un jeu à télécharger ni un moteur libre.

## Alternatives
Non documenté : le README renvoie seulement aux autres projets pret.

## Pour toi
À ignorer pour le travail, faute de licence ; la vérification par hash est un bon exemple de build reproductible.

