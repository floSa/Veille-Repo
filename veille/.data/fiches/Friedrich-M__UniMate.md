---
schema: 1
depot: Friedrich-M/UniMate
source_readme_sha: 7f0325404891751c
ecrite_le: 2026-12-22
nature: modèle
deploiement: autre
prerequis: [GPU, version de Python]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: surveiller
---

# Friedrich-M/UniMate

> **Modèle de recherche** qui anime à partir de texte des squelettes 3D de topologies quelconques.

## Le problème
Les modèles d'animation sont liés à un squelette donné, souvent humain.

## Ce que ça fait vraiment
Génère par flow matching un mouvement à partir d'un asset riggé et d'une phrase, sans réentraînement.
Fait aussi l'interpolation entre poses, l'édition par articulations et l'enchaînement de mouvements.
Fournit le jeu UniML3D (13 769 clips) et le code d'entraînement avec Accelerate.

## Comment c'est branché
```mermaid
flowchart TD
  RP["rig_preprocess"] --> DS["unimate/dataset"]
  JA["joint_annotation LLM"] --> DS
  DS --> TR["training"]
  MOD["models"] --> TR
  CFG["configs JSON"] --> TR
  TR --> INF["inference"]
  INF --> AN["run_animate_motion.sh"]
```

## Essayer
```bash
conda create -n unimate python=3.10 -y
conda activate unimate
pip install "setuptools<81"
pip install -r requirements.txt --no-build-isolation
```

## Coût et pièges
Jeu complet d'environ 88 Go. Les animaux Truebones sont payants et non redistribués. Animer ton propre asset demande une annotation par LLM.

## Ce que ce n'est pas
Ce n'est pas fiable sur tout : le README dit que beaucoup de mouvements et de squelettes échouent.
Les données Objaverse contiennent des clips défectueux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller comme exemple soigné de flow matching sur graphes de squelettes, plus que comme outil.

