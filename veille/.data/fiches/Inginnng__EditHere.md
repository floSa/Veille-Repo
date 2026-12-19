---
schema: 1
depot: Inginnng/EditHere
source_readme_sha: d6a69bb642682662
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales, mainteneur unique]
verdict: surveiller
---

# Inginnng/EditHere

> Outil d'annotation d'écrans qui transmet à une IA des retouches visuelles précises, avec positions et captures.

## Le problème
Décrire par écrit « le deuxième bouton à droite » ou « le sous-titre à la 3e seconde » est long et ambigu pour une IA.

## Ce que ça fait vraiment
Tu cliques, encadres ou déplaces des composants sur une capture ou une vidéo. L'outil exporte un JSON (coordonnées, déplacements, horodatage) avec les images originales. Groupes jusqu'à 64 pages, OCR local, option « AI解析 » qui résume en texte via ta propre clé d'API.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Captures / vidéo"] --> B["EditHere"]
  B --> C["Annotations + Big Bang"]
  C --> D["JSON + images"]
  D --> E["Agent (skill + CLI)"]
  E --> F["Correction du code"]
```

## Essayer
```bash
edithere-cli annotate "<chemin du média>" --output "<chemin du JSON>"
```
Installation : installeur Windows, DMG macOS ou AppImage Linux depuis les Releases.

## Coût et pièges
Gratuit, mais licence PolyForm Noncommercial : usage commercial soumis à l'auteur. Binaires macOS non notarisés, Linux en préversion. L'analyse IA optionnelle consomme ton quota de fournisseur. Développeur étudiant individuel.

## Ce que ce n'est pas
Ne modifie pas le code ni le DOM de ta page et ne détecte pas les composants sémantiquement. Ce n'est pas un éditeur vidéo.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile pour boucler des retours visuels avec un agent de code, mais la licence non commerciale restreint un usage en entreprise.

