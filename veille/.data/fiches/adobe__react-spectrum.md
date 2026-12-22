---
schema: 1
depot: adobe/react-spectrum
source_readme_sha: f960a969da920635
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# adobe/react-spectrum

> **Bibliothèques React** de composants accessibles, stylés Adobe ou sans style, pour développeurs d'interfaces.

## Le problème
Rendre un composant maison accessible au clavier et aux lecteurs d'écran est long et piégeux.

## Ce que ça fait vraiment
React Aria fournit comportements et composants sans style.
React Stately gère l'état ; React Spectrum ajoute le design d'Adobe.
Des bibliothèques d'internationalisation couvrent plus de 30 langues et l'écriture de droite à gauche.

## Comment c'est branché
```mermaid
flowchart TD
  ARIA["react-aria"] --> RAC["react-aria-components"]
  RAC --> RSP["@react-spectrum"]
  ADOBE["@adobe"] --> RSP
  RAC --> ST["starters"]
  RSP --> EX["examples"]
  RSP --> SB[".storybook"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie aux sites de chaque bibliothèque.

## Coût et pièges
Gratuit, Apache-2.0. Il faut un projet React ; le choix entre les trois bibliothèques n'est pas anodin.

## Ce que ce n'est pas
Pas utilisable en Python ni dans Streamlit ou Gradio.
React Spectrum impose le langage visuel d'Adobe.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile si tu construis une interface React pour un produit IA, inutile pour du pur backend.

