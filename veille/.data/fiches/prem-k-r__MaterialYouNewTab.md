---
schema: 1
depot: prem-k-r/MaterialYouNewTab
source_readme_sha: 7421db4bb1f94e39
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# prem-k-r/MaterialYouNewTab

> **Extension qui remplace la page Nouvel onglet par un tableau de bord personnalisable.**

## Le problème
La page Nouvel onglet par défaut se personnalise peu et mélange souvent publicités et suggestions.

## Ce que ça fait vraiment
Recherche multi-moteurs avec saisie vocale, thèmes, fonds d'écran et horloge.
Météo, raccourcis, liste de tâches, favoris et liens vers des assistants IA.
Fonctionne sur Chromium et Firefox, avec sauvegarde des réglages.

## Comment c'est branché
```mermaid
flowchart TD
  MF["manifest.json"] --> IX["index.html"]
  IX --> SC["script.js"]
  SC --> TH["theme.js et wallpaper.js"]
  SC --> WG["clock, weather, todo"]
  SC --> LG["languages.js"]
  SC --> SL["save-load-states.js"]
```

## Essayer
```bash
git clone https://github.com/prem-k-r/MaterialYouNewTab.git
```
Puis charger le dossier non empaqueté dans la page des extensions.

## Coût et pièges
Gratuit, sans traqueur selon le README. Opera ne permet pas de remplacer le nouvel onglet. La météo et les images viennent de services externes.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire de tâches durable : les tâches sont nettoyées chaque jour. L'installation Firefox manuelle est temporaire.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est un confort de navigateur sans lien avec ton métier.

