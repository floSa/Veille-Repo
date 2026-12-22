---
schema: 1
depot: mne-tools/mne-python
source_readme_sha: ea9fdd39c8a500db
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# mne-tools/mne-python

> **Analyse de signaux cérébraux MEG et EEG en Python**, pour chercheurs en neurosciences.

## Le problème
Les enregistrements neurophysiologiques ont des formats variés et demandent un nettoyage spécialisé.

## Ce que ça fait vraiment
Lit les données, gère les capteurs, prétraite et visualise.
Estime les sources, analyse temps-fréquence et connectivité, statistiques et apprentissage automatique.

## Comment c'est branché
```mermaid
flowchart TD
  DS["mne/datasets"] --> IO["mne/io"]
  IO --> CH["mne/channels"]
  CH --> PP["mne/preprocessing"]
  PP --> VZ["mne/viz"]
  TU["tutorials/preprocessing"] --> PP
```

## Essayer
```bash
pip install --upgrade mne
```

## Coût et pièges
Gratuit ; Python 3.11 ou plus, NumPy 2.1, SciPy 1.14. L'installation minimale n'apporte pas toutes les dépendances optionnelles.

## Ce que ce n'est pas
Pas un dispositif médical ni un logiciel d'acquisition. Demande des notions de neurophysiologie.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Référence à sortir si un projet porte sur EEG ou MEG ; hors signal cérébral, sans usage.

