---
schema: 1
depot: ggbond268/MacTools
source_readme_sha: 2e07fe88a4d821f0
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# ggbond268/MacTools

> **Boîte à outils** native pour la barre de menus macOS, extensible par plugins, pour utilisateurs de Mac.

## Le problème
Fenêtres, presse-papiers, captures, affichage et nettoyage demandent chacun leur utilitaire.
Ces outils se chevauchent dans la barre de menus et se configurent séparément.

## Ce que ça fait vraiment
Une application unique propose palette de commandes, grille d'actions, historique chiffré du presse-papiers et captures annotées.
Elle règle luminosité, volume par application, dispositions de fenêtres et réglages système, avec profils réversibles.
Des workflows, des scripts enregistrés et les Raccourcis Apple se déclenchent par raccourcis ou gestes au trackpad.
Des plugins installables étendent l'ensemble.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> M["MenuBarStatusItemController.swift"]
  M --> H["PluginHost.swift"]
  H --> P["DynamicPluginManager.swift"]
  U --> S["GlobalShortcutManager.swift"]
  U --> G["ActionGridOverlayController.swift"]
  U --> A["AutomationController.swift"]
  P --> C["ClipboardHistoryController.swift"]
```

## Essayer
Aucune commande d'installation dans l'extrait du README.

## Coût et pièges
Gratuit, macOS seulement (14 minimum pour les captures, 15 pour l'enregistrement et le volume par application). Plusieurs autorisations système sont demandées, dont l'enregistrement d'écran et l'accès complet au disque pour certaines fonctions.

## Ce que ce n'est pas
Pas un outil multiplateforme. Certaines fonctions, comme le mode capot fermé, sont annoncées comme expérimentales.
La traduction passe par un service compatible OpenAI, à fournir soi-même.

## Alternatives
Aucune citée dans le README comme alternative (Thaw / Ice n'y figurent que comme attribution).

## Pour toi
À surveiller si tu travailles sur Mac, car il regroupe beaucoup d'utilitaires, mais il n'apporte rien de spécifique au travail data ou MLOps.

