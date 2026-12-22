---
schema: 1
depot: paper-design/shaders
source_readme_sha: 173ce4c0ca3a3891
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# paper-design/shaders

> Shaders canvas sans dépendance, en React ou JavaScript, pour habiller des sites web.

## Le problème
Écrire des shaders pour un fond animé demande des compétences graphiques rares. Passer d'une maquette au code perd du temps.

## Ce que ça fait vraiment
La bibliothèque fournit des effets animés ou fixes réglables par paramètres (couleurs, vitesse, distorsion). Un paquet React enveloppe la version vanilla. Les effets se conçoivent aussi dans l'outil Paper puis s'exportent en code. Ils servent de fonds ou de textures masquées.

## Comment c'est branché
```mermaid
flowchart TD
  B["build.js"] --> C["packages/shaders"]
  B --> R["packages/shaders-react"]
  C --> R
  R --> G["docs/registry"]
  G --> D["docs/src"]
  P["publish.js"] --> R
```

## Essayer
```bash
npm i @paper-design/shaders-react
npm i @paper-design/shaders
```

## Coût et pièges
Gratuit. Épingler la version : des changements cassants sont annoncés pendant la série 0.0.x.

## Ce que ce n'est pas
Ce n'est pas un moteur 3D ni un éditeur de shaders en local : la conception visuelle passe par Paper.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : décoration web, qui ne concerne ni les tableaux de bord sérieux ni le service de modèles.

