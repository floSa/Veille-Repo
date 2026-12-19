---
schema: 1
depot: alejandrobujan/tendedero
source_readme_sha: bff8d45321125a09
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# alejandrobujan/tendedero

> Application macOS qui accroche captures d'écran et copies récentes sur une ligne cachée en haut de l'écran.

## Le problème
Les captures s'empilent sur le Bureau et le presse-papiers n'a pas d'historique visible.

## Ce que ça fait vraiment
Une ligne apparaît quand le pointeur reste au milieu de la barre des menus. On y retrouve captures, enregistrements d'écran, textes copiés (en notes Markdown) et liens. Clic pour copier, glisser vers une appli ou un dossier, annotation dans Markup, recherche par texte lu dans les images (reconnaissance locale), épinglage. Aucun accès réseau, aucun compte, aucune analyse d'usage selon le README.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[AppDelegate] --> B[LinePanel et LineView]
  A --> C[ScreenshotWatcher]
  A --> D[ClipboardWatcher]
  C --> E[Line]
  D --> E
  E --> F[SearchIndex local]
```

## Essayer
```bash
brew install tendedero
git clone git@github.com:alejandrobujan/tendedero.git
cd tendedero
scripts/build-app.sh
open build/Tendedero.app
```

## Coût et pièges
Gratuit. macOS 14+, toolchain Swift pour compiler. Il reprend le réglage des captures d'écran et le restitue à la fermeture. Le README dit MIT pour le code (nom et icône exclus), alors que GitHub ne reconnaît pas la licence.

## Ce que ce n'est pas
Pas un gestionnaire de presse-papiers synchronisé : il ignore les champs de mot de passe et le presse-papiers universel. Rien n'est partagé entre machines.

## Alternatives
Aucune alternative citée dans le README.

## Pour toi
À ignorer : utilitaire de confort macOS sans lien avec data / IA / MLOps, et licence à vérifier avant de reprendre le code.

