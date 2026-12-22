---
schema: 1
depot: AIGODLIKE/AIGODLIKE-ComfyUI-Translation
source_readme_sha: cb79ec388919ea60
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# AIGODLIKE/AIGODLIKE-ComfyUI-Translation

> **Greffon ComfyUI** traduisant l'interface et les nœuds, pour utilisateurs non anglophones.

## Le problème
L'interface et les nœuds de ComfyUI étaient uniquement en anglais.

## Ce que ça fait vraiment
Traduit menus, recherche, clic droit et nœuds à partir de fichiers JSON par langue, avec bascule en un clic.
Couvre de nombreux nœuds tiers, surtout en chinois simplifié.
L'auteur annonce l'arrêt : ComfyUI propose désormais une traduction intégrée.

## Comment c'est branché
```mermaid
flowchart TD
  PY["__init__.py"] --> MAIN["main.js"]
  MAIN --> LM["LocaleMap.js"]
  MAIN --> MT["MenuTranslate.js"]
  LM --> ZH["zh-CN"]
  LM --> JA["ja-JP"]
  EX["example/Menu.json"] -.-> ZH
```

## Essayer
```bash
cd ComfyUI/custom_nodes
git clone https://github.com/AIGODLIKE/AIGODLIKE-COMFYUI-TRANSLATION.git
```
Puis redémarrer ComfyUI.

## Coût et pièges
Gratuit, aucune licence déclarée. Changer de langue fait perdre les noms personnalisés.
Certaines options de type Enum restent non traduites.

## Ce que ce n'est pas
Pas maintenu : à ne pas installer pour un nouveau poste.
Le français n'apparaît pas dans les dictionnaires listés par le diagramme.

## Alternatives
- Comfy-Org/ComfyUI : utiliser sa traduction native, vers laquelle le projet renvoie.

## Pour toi
À ignorer : abandonné par son auteur, la localisation intégrée de ComfyUI fait le travail.

