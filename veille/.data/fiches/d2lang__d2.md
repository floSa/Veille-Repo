---
schema: 1
depot: d2lang/d2
source_readme_sha: d1a3fc4ad43dc925
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# d2lang/d2

> Langage de script qui transforme du texte en diagrammes, pour documentation et équipes techniques.

## Le problème
Les diagrammes dessinés à la souris sont difficiles à versionner, à relire et à régénérer.

## Ce que ça fait vraiment
Écrire `x -> y -> z` dans un fichier `.d2` et produire un SVG avec `d2 hello.d2`. Prévisualisation en direct, commande de validation avec sortie JSON, bibliothèque Go et JavaScript. Fournit un serveur MCP, un skill d'agent et un plugin Claude Code pour que les agents écrivent et rendent des diagrammes.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  F["Fichier .d2"] --> V["d2 validate"]
  F --> CLI["CLI d2"]
  CLI --> SVG["Sortie SVG"]
  LIB["d2lib Go ou @d2lang/d2"] --> SVG
  MCP["d2 mcp"] --> CLI
```

## Essayer
```bash
curl -fsSL https://d2lang.com/install.sh | sh -s --
d2 hello.d2
d2 validate hello.d2
d2 --watch hello.d2
uvx d2lang mcp
```

## Coût et pièges
Gratuit, MPL-2.0. Le script d'installation est exécuté via `curl | sh`. Aucune télémétrie selon le README, hors vérification périodique des versions sur GitHub.

## Ce que ce n'est pas
Pas un outil de dessin graphique : tout passe par du texte. Pas de rendu en direct dans un navigateur sans lancer `--watch`.

## Alternatives
Le README renvoie à text-to-diagram.com pour comparer d'autres outils texte vers diagramme, sans en nommer.

## Pour toi
Surveiller : utile pour schématiser des pipelines MLOps dans la doc, avec un MCP prêt pour les agents.

