---
schema: 1
depot: Vincentwei1021/video-talkcraft
source_readme_sha: 0b4b207fa4a0184f
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [Node, version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales, mainteneur unique]
verdict: surveiller
---

# Vincentwei1021/video-talkcraft

> Skill d'agent qui transforme un script parlé et une voix en vidéo animée avec Remotion.

## Le problème
Habiller une vidéo de type « talking head » avec des animations synchronisées mot à mot demande des heures de montage.

## Ce que ça fait vraiment
Le skill aligne un script sur l'audio (FireRedASR2 ou faster-whisper), écrit un storyboard SHOTBOOK, puis rend la vidéo avec Remotion à partir de 108 cartes d'animation. Une validation en trois temps contrôle image, son et revue. Un atelier `workbench/` permet de retoucher après coup.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Script + voix"] --> B["scripts/timestamps_cpu.py"]
  B --> C["SHOTBOOK"]
  C --> D["template/cards (Remotion)"]
  D --> E["Rendu"]
  E --> F["Triple validation"]
```

## Essayer
```bash
npx skills add Vincentwei1021/video-talkcraft
# ou
git clone https://github.com/Vincentwei1021/video-talkcraft.git
cd video-talkcraft
ln -s "$(pwd)" ~/.claude/skills/video-talkcraft
```

## Coût et pièges
Node 18+, Python 3.10+, ffmpeg. Modèle d'alignement de 767 Mo à télécharger ; une installation `node_modules` pèse environ 760 Mo. Fish Audio en option demande une clé d'API.

## Ce que ce n'est pas
Pas un éditeur vidéo ni un site de templates. Licence PolyForm Noncommercial : tout usage commercial exige l'accord de l'auteur. README principalement en chinois.

## Alternatives
Aucune alternative nommée dans le README (il se présente comme sœur de video-shotcraft).

## Pour toi
À surveiller : intéressant pour automatiser des vidéos d'explication par un agent, mais la licence non commerciale et le mainteneur unique limitent un usage pro.

