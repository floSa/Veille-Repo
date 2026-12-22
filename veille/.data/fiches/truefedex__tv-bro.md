---
schema: 1
depot: truefedex/tv-bro
source_readme_sha: e43e6733e50e3073
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# truefedex/tv-bro

> **Navigateur** Android pensé pour être piloté à la télécommande sur une télévision.

## Le problème
Les navigateurs classiques sont pénibles à utiliser sans écran tactile ni souris.

## Ce que ça fait vraiment
Onglets, favoris, recherche vocale, changement d'agent utilisateur, téléchargements et historique. Moteur WebView ou Gecko selon la variante, avec blocage de publicités.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> C["app/common"]
  W["app/generic WebView"] --> C
  G["app/gecko"] --> C
  A --> AD["adblock/src"]
  AD --> P["public_suffix_list.dat"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. 129 issues ouvertes.

## Ce que ce n'est pas
Pas un navigateur pour ordinateur ou téléphone au sens usuel, et pas un moteur de rendu propre.

## Alternatives
non documenté

## Pour toi
À ignorer : usage télévisuel, sans lien avec la data ou l'IA.

