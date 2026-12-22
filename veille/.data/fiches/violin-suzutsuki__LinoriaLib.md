---
schema: 1
depot: violin-suzutsuki/LinoriaLib
source_readme_sha: 14b10a255e8336d0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# violin-suzutsuki/LinoriaLib

> **Bibliothèque d'interface** pour Roblox : onglets, curseurs et menus, pour auteurs de scripts.

## Le problème
Construire une interface en jeu élément par élément est répétitif.
Les réglages et thèmes doivent être sauvegardés.

## Ce que ça fait vraiment
Onglets, boîtes de groupe, interrupteurs, curseurs, menus déroulants.
Défilement automatique et boîtes de dépendance qui masquent des éléments selon l'état.
Des modules ajoutent la sauvegarde des réglages et la gestion des thèmes.

## Comment c'est branché
```mermaid
flowchart TD
EX["Example.lua"] --> LL["Library.lua"]
EX --> SM["addons/SaveManager.lua"]
EX --> TM["addons/ThemeManager.lua"]
SM --> LL
TM --> LL
```

## Essayer
Aucune commande documentée : le README renvoie à `Example.lua`.

## Coût et pièges
Le README la dit utilisée dans le hub de scripts Linoria ; l'exécution de scripts tiers sur Roblox peut enfreindre ses conditions.
Dernier push en août 2024.

## Ce que ce n'est pas
Pas un outil Roblox Studio officiel.
La documentation est quasi absente.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est une interface de script de jeu sans rapport avec la data ou l'IA.

