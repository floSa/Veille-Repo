---
schema: 1
depot: zou-group/sleepfm-clinical
source_readme_sha: 0fb0c54fe9a695b3
ecrite_le: 2026-12-22
nature: modèle
deploiement: autre
prerequis: [GPU, beaucoup de RAM, version de Python]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# zou-group/sleepfm-clinical

> **Modèle de fondation** sur polysomnographie, pour chercheurs en santé et signaux physiologiques.

## Le problème
Les enregistrements de sommeil sont riches mais hétérogènes, et peu exploités pour prédire des maladies.

## Ce que ça fait vraiment
Convertit les fichiers EDF en hdf5, pré-entraîne par apprentissage contrastif, génère des embeddings puis affine la classification des stades ou un modèle CoxPH de risque. Poids de base et affinés fournis. L'article est paru dans Nature Medicine.

## Comment c'est branché
```mermaid
flowchart TD
  PP["preprocessing.py"] --> DS["models/dataset.py"]
  DS --> PT["pretrain.py"]
  PT --> CB["model_base/best.pt"]
  CB --> GE["generate_embeddings.py"]
  GE --> FS["finetune_sleep_staging.py"]
  GE --> FD["finetune_diagnosis_coxph.py"]
  FS --> EV["evaluate_sleep_staging.py"]
```

## Essayer
```bash
git clone https://github.com/zou-group/sleepfm-clinical.git
cd sleepfm-clinical
conda env create -f env.yml
conda activate sleepfm_env
```

## Coût et pièges
GPU (A40, A100 ou RTX 2080 Ti en réduisant le lot), 32 Go de RAM, Python 3.10. Les données MESA sont à télécharger soi-même ; les résultats du démo ne reproduisent pas l'article.

## Ce que ce n'est pas
Ce n'est pas un dispositif médical ni un paquet prêt à installer. Pour la prédiction de maladies, il faut vos propres données et chargeurs.

## Alternatives
Aucune hébergée citée ; le README compare aux modèles U-Sleep et YASA sans lien de dépôt.

## Pour toi
À surveiller : un bon cas d'école de modèle de fondation sur signaux multimodaux, à tester seulement après avoir vérifié la licence.

