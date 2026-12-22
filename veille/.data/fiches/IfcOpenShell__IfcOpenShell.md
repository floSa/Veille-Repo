---
schema: 1
depot: IfcOpenShell/IfcOpenShell
source_readme_sha: 561d658024adc8d2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# IfcOpenShell/IfcOpenShell

> **Bibliothèque et outils pour lire, écrire et traiter les maquettes IFC du bâtiment.**

## Le problème
Le format IFC est complexe et sa géométrie difficile à calculer.
Sans bibliothèque, extraire des données d'une maquette reste lié à un logiciel propriétaire.

## Ce que ça fait vraiment
Un noyau C++ analyse IFC2x3, IFC4 et IFC4x3 et calcule la géométrie, exposé en Python.
Autour : IfcConvert, ifctester (audit IDS), ifcclash, ifcdiff, ifccsv, et Bonsai, extension Blender.
Un serveur MCP (ifcmcp) permet d'interroger et de modifier un modèle.

## Comment c'est branché
```mermaid
flowchart TD
  parse["src/ifcparse/"] --> geom["src/ifcgeom/"]
  parse --> py["src/ifcopenshell-python/"]
  geom --> py
  py --> bon["src/bonsai/"]
  py --> tester["src/ifctester/"]
  cmk["cmake/CMakeLists.txt"] --> parse
```

## Essayer
Aucune commande d'installation n'est écrite dans le README ; il renvoie à la documentation C++ et Python.

## Coût et pièges
Gratuit ; la bibliothèque est en LGPL mais Bonsai et ifcsverchok sont en GPL-3.0.
Compiler le C++ est lourd ; 2 130 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas un logiciel de CAO autonome : l'édition graphique passe par Blender.
La géométrie étendue n'est annoncée que pour IFC2x3 et IFC4.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : c'est la porte d'entrée Python vers les données du bâtiment, avec un serveur MCP, utile seulement si une mission touche au BIM.

