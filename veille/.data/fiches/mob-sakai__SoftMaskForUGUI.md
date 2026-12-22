---
schema: 1
depot: mob-sakai/SoftMaskForUGUI
source_readme_sha: b6a24c1afe5372cf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante]
verdict: ignorer
---

# mob-sakai/SoftMaskForUGUI

> **Composant Unity de masquage à bords doux pour les interfaces uGUI.**

## Le problème
Le masque standard d'une interface Unity découpe à bords nets.
Les fondus demandent un shader spécifique.

## Ce que ça fait vraiment
La forme du masque est rendue dans une texture temporaire.
Les éléments masqués reçoivent un matériau dont le shader lit cette texture.
Des inspecteurs et un outil de migration sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  sm["SoftMask.cs"] --> rt["RenderTextureRepository.cs"]
  smb["SoftMaskable.cs"] --> mat["MaterialRepository.cs"]
  rt --> s1["SoftMask.shader"]
  mat --> s2["SoftMaskable.shader"]
  s2 --> cg["SoftMask.cginc"]
  ed["SoftMaskEditor.cs"] --> sm
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Il faut Unity ; le README racine renvoie seulement à `Packages/src/README.md`.
Versions compatibles non documentées ici.

## Ce que ce n'est pas
Ce n'est pas un outil hors Unity.
Ce n'est pas un moteur d'interface.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : effet graphique Unity, sans lien avec la data ou le ML.

