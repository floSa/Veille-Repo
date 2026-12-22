---
schema: 1
depot: cp-algorithms/cp-algorithms
source_readme_sha: e3c597e345b41fd9
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# cp-algorithms/cp-algorithms

> **Encyclopédie d'algorithmes** et de structures de données pour la programmation compétitive.

## Le problème
Les explications détaillées de nombreux algorithmes étaient surtout disponibles en russe, sur e-maxx.ru.

## Ce que ça fait vraiment
Traduit et étend ces articles : algèbre, graphes, géométrie, chaînes, structures de données.
Le site est assemblé par MkDocs et publié sur cp-algorithms.com.
Les extraits de code sont tirés des articles puis compilés et testés.
Les nouveaux articles sont datés dans le README.

## Comment c'est branché
```mermaid
flowchart TD
  art["src/graph, src/algebra"] --> mk["mkdocs.yml"]
  nav["src/navigation.md"] --> mk
  mk --> fb["firebase.json"]
  sh["test/test.sh"] --> ext["test/extract_snippets.py"]
  ext --> art
  sh --> tst["test/test_dijkstra.cpp"]
```

## Essayer
Aucune commande documentée : le contenu se lit sur https://cp-algorithms.com/.

## Coût et pièges
Gratuit et sans publicité. Licence CC-BY-SA-4.0 : toute reprise impose l'attribution et le même partage.

## Ce que ce n'est pas
Pas une bibliothèque à importer : des articles avec du code illustratif.
Pas un cours d'apprentissage automatique ; l'angle est le concours de programmation.

## Alternatives
- e-maxx.ru/algo : la source d'origine, en russe (site, pas un dépôt).

## Pour toi
Bonne référence à consulter quand un problème de graphe ou de programmation dynamique se pose, ou avant un entretien technique ; rien à installer.

