---
schema: 1
depot: lemomo-ai/lemo-opuscar
source_readme_sha: 66d5470cc2f02ff7
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [version de Python, Node]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# lemomo-ai/lemo-opuscar

> Skill Claude qui fabrique un film animé en code, dans l'un des 99 styles visuels au choix.

## Le problème
Produire une vidéo cohérente (image, voix, musique) demande un studio ; les générateurs de vidéo donnent un style imprévisible.

## Ce que ça fait vraiment
Tu choisis un style dans la galerie et décris ton sujet en une phrase. L'agent lit trois guides (`DIRECTOR.md`, `TECHNIQUE.md`, le `STYLE.md` du style), puis dessine chaque image en canvas ou WebGL, compose la musique, ajoute une voix synthétique et assemble la vidéo. Pas de génération vidéo ni d'images de stock. On peut aussi créer et conserver ses propres styles.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  U["Demande + style"] --> DIR["DIRECTOR.md"]
  DIR --> TECH["TECHNIQUE.md"]
  STY["styles/nom/STYLE.md"] --> TECH
  TECH --> RND["Rendu image par image"]
  RND --> MIX["Voix, musique, mixage"]
  MIX --> OUT["Film 1920x1080"]
```

## Essayer
```bash
claude plugin marketplace add lemomo-ai/lemo-opuscar
claude plugin install lemo-opuscar@lemolab
```

## Coût et pièges
Un film prend 30 à 60 minutes d'agent et beaucoup de jetons. Il faut Node 20+, ffmpeg 7+ (la 6.1 d'Ubuntu 24.04 est trop vieille) et Python 3.11+. Trois styles exigent un générateur d'images à fournir. Réglé pour les modèles Claude, effort élevé.

## Ce que ce n'est pas
Pas une liste de ressources : les films sont produits dans le dépôt. D'autres modèles peuvent mal reproduire les styles. La licence n'est pas identifiée par GitHub.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : curieux pour du contenu vidéo automatisé, mais coûteux en jetons et éloigné d'un travail data ou MLOps.

