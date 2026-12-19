---
schema: 1
depot: Jakeschincariol/youtube-agent-skill
source_readme_sha: 6ca16ff2c83405ea
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Jakeschincariol/youtube-agent-skill

> Onze skills Claude pour préparer scripts, titres, miniatures, montage et analyse d'une chaîne YouTube.

## Le problème
Gérer une chaîne demande de nombreuses tâches répétitives : accroches, titres, chapitres, tri des commentaires, lecture de la rétention.

## Ce que ça fait vraiment
Onze commandes (`/yt-script`, `/yt-package`, `/yt-edit`, `/yt-retention`, `/yt-shorts`, `/yt-audit`...). Six outils Python sans dépendance : note d'accroche, contrôle du couple titre/miniature, liste de coupes depuis un transcript, chapitres validés, analyse de rétention, repérage de vidéos atypiques. Chaque skill lit un fichier `voice.md` qui décrit ta voix. Rien n'est publié : tu publies toi-même.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  VOICE["voice.md"] --> SK["Skills yt-*"]
  SK --> PY["Outils Python"]
  PY --> HS["hookscore.py"]
  PY --> RT["retention.py"]
  SK --> OUT["Bloc à copier"]
```

## Essayer
```bash
git clone https://github.com/Jakeschincariol/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/
python3 skills/yt-script/hookscore.py --hook "one line"
```

## Coût et pièges
Gratuit, sans clé. Python 3 pour les outils. Dix minutes à passer sur `voice.md`. `hookscore.py` est une heuristique calibrée sur 74 accroches : une note basse invite à relire, une haute ne promet rien.

## Ce que ce n'est pas
Pas un outil de publication ni de scraping : il lit des listes publiques et ne se connecte pas à ta chaîne. Les étiquettes (tags) comptent peu, le README le dit.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : pour la production de contenu YouTube, sans lien avec un travail data, IA ou MLOps.

