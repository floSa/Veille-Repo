---
schema: 1
depot: rwv/chinese-dos-games
source_readme_sha: a586b56fc638abe7
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# rwv/chinese-dos-games

> **Catalogue de jeux DOS en chinois avec script de téléchargement**, pour amateurs de rétrogaming.

## Le problème
Les anciens jeux DOS en chinois sont dispersés et difficiles à retrouver.

## Ce que ça fait vraiment
`games.json` décrit les jeux et `download_data.py` télécharge leurs fichiers.
Le site qui les fait jouer dans un émulateur vit dans un autre dépôt.
La liste est consultable sur dos.lol.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> DL["download_data.py"]
  DL --> GAMES["games.json"]
  CON["CONTRIBUTING.md"] --> GAMES
  GAMES --> DATA["Fichiers de jeux"]
```

## Essayer
```bash
python download_data.py
```

## Coût et pièges
Python 3. L'auteur reconnaît lui-même que le contenu enfreint des droits d'auteur.
La GPL-3.0 du dépôt ne donne aucun droit sur les jeux.

## Ce que ce n'est pas
Ce n'est pas un émulateur.
Ce n'est pas un jeu de données réutilisable légalement.

## Alternatives
- rwv/chinese-dos-games-web : le code du site, si l'on cherche à jouer dans le navigateur.

## Pour toi
À ignorer : contenu juridiquement fragile et sans usage data.

