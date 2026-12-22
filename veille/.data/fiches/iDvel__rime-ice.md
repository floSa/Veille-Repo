---
schema: 1
depot: iDvel/rime-ice
source_readme_sha: 818e752e0e4bc38e
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# iDvel/rime-ice

> **Configuration et dictionnaires** pour la saisie en chinois simplifié avec le moteur Rime.

## Le problème
Rime est très réglable mais nu : sans dictionnaire entretenu ni schémas, la saisie du pinyin est médiocre.

## Ce que ça fait vraiment
Fournit pinyin complet, double pinyin, clavier 9 touches et anglais, un million d'entrées bilingues, emoji, dates, calculatrice, recherche par composants et scripts Lua. Des outils Go génèrent et vérifient les dictionnaires. Usage hors ligne.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> R["Client Rime"]
  R --> S["rime_ice.schema.yaml"]
  R --> D["cn_dicts/base.dict.yaml"]
  R --> L["lua/"]
  G["others/script/main.go"] --> C["check.go"]
  C --> D
```

## Essayer
```bash
git clone https://github.com/rime/plum.git plum
cd ~/plum
bash rime-install iDvel/rime-ice
```

## Coût et pièges
Gratuit. Le README demande de vider le répertoire utilisateur de Rime avant une copie manuelle : sauvegarder ses réglages d'abord. Lua doit être chargé sous Linux.

## Ce que ce n'est pas
Pas une méthode de saisie autonome : il faut installer Rime. Sans intérêt pour qui n'écrit pas le chinois.

## Alternatives
- lotem/rime-octagram-data : modèle de langage pour le schéma luna pinyin.
- amzxyz/RIME-LMDG : modèle grammatical entraîné sur plus de données.

## Pour toi
À ignorer sauf saisie en chinois, car le dictionnaire n'est pas présenté comme un corpus pour l'entraînement.

