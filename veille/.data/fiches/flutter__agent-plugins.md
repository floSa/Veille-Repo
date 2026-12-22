---
schema: 1
depot: flutter/agent-plugins
source_readme_sha: dd4d6aa147deeb78
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# flutter/agent-plugins

> Skills, règles et configuration MCP de l'équipe Flutter, pour les agents de code.

## Le problème
Un agent généraliste applique mal les conventions Flutter et se trompe sur les tâches répétitives.

## Ce que ça fait vraiment
Il regroupe des skills pour les tests, les aperçus de widgets, la mise en page, l'architecture, le routage, la traduction et HTTP.
Chaque skill est un dossier de fichiers qui décrit comment mener une tâche avec les outils.
Des manifestes de plugin visent Claude, Codex et Cursor.

## Comment c'est branché
```mermaid
flowchart TD
  agent["Agent de code"] --> meta["plugin.json"]
  meta --> skills["skills/"]
  meta --> rules["rules/"]
  skills --> test["flutter-add-widget-test"]
  skills --> fix["flutter-fix-layout-issues"]
  test --> proj["Projet Flutter"]
```

## Essayer
Aucune commande documentée : le README renvoie au guide d'installation propre à chaque agent.

## Coût et pièges
Gratuit sous BSD-3-Clause ; l'agent utilisé peut être payant.

## Ce que ce n'est pas
Pas un agent ni un SDK Flutter.
Aucun chiffre ne mesure la réduction d'erreurs annoncée.

## Alternatives
Aucune nommée dans le README, qui signale seulement les skills Dart à part.

## Pour toi
À surveiller comme modèle de découpage de skills par tâche, utile pour écrire les tiens, même sans faire de Flutter.

