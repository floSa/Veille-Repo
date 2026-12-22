---
schema: 1
depot: comfyanonymous/ComfyUI_examples
source_readme_sha: 2f6735f785606671
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, dernier commit ancien]
verdict: surveiller
---

# comfyanonymous/ComfyUI_examples

> **Collection de workflows ComfyUI**, par technique et par modèle, pour générer images et vidéos.

## Le problème
Assembler un graphe de nœuds pour un nouveau modèle par tâtonnement fait perdre du temps.

## Ce que ça fait vraiment
Un dossier par sujet : img2img, inpainting, LoRA, ControlNet, SDXL, Flux, Wan, audio, 3D.
Les images et vidéos contiennent le workflow dans leurs métadonnées : on les charge dans ComfyUI pour retrouver le graphe.
Le README racine sert d'index.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> B1["2_pass_txt2img/"]
  R --> I1["sdxl/"]
  R --> V1["wan22/"]
  B1 --> B2["img2img/"]
  B2 --> B3["inpaint/"]
  I1 --> I3["flux/"]
  V1 --> V2["ltxv/"]
```

## Essayer
Aucune commande documentée. On glisse une image d'exemple dans la fenêtre de ComfyUI ou on utilise le bouton « Load ».

## Coût et pièges
ComfyUI et les poids des modèles sont à installer à part ; un GPU est nécessaire en pratique.
Dernier push de plus d'un an au catalogue : les modèles récents peuvent manquer.

## Ce que ce n'est pas
Pas un logiciel ni un tutoriel complet : le guide de base est signalé comme inachevé.
La documentation des nœuds est ancienne.

## Alternatives
wyrde/wyrde-comfyui-workflows : autres workflows et informations générales.
atlasunified/Templates-ComfyUI- : modèles de workflows.

## Pour toi
Référence pratique si tu montes un pipeline de génération d'images, à consulter en vérifiant la date du modèle visé.

